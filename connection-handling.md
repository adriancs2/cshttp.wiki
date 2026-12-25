# How cshttp Handles Connections

*...and how its Zero-Thread IOCP + Synchronous Worker architecture keeps your web app fast under load.*

[<- Back to Home](Home.md)

---

## Contents

1. [The short version](#1-the-short-version)
2. [The cast: who does what](#2-the-cast-who-does-what)
3. [A day in the life of a connection](#3-a-day-in-the-life-of-a-connection)
4. [Measured: what Zero-Thread IOCP buys you](#4-measured-what-zero-thread-iocp-buys-you)
5. [What Zero-Thread IOCP does not do](#5-what-zero-thread-iocp-does-not-do)
6. [When requests flood in (the .NET ThreadPool)](#6-when-requests-flood-in-the-net-threadpool)
7. [Protecting your CPU, database, and external APIs](#7-protecting-your-cpu-database-and-external-apis)
8. [How a server collapses from the inside out](#8-how-a-server-collapses-from-the-inside-out)
9. [The fix: long work becomes a background job](#9-the-fix-long-work-becomes-a-background-job)
10. [Questions that come up](#10-questions-that-come-up)
11. [Tuning cheat sheet](#11-tuning-cheat-sheet)

---

## 1. The short version

* `cshttp` splits every connection into **two distinct stages**:
  1. **Zero-Thread IOCP Idle State (`ArmIdleRead`):** While a newly accepted socket waits for its first byte, or a keep-alive browser connection sits idle between clicks, `cshttp` registers an asynchronous OS-level read (`_stream.BeginRead`) and releases the thread immediately. **10,000 idle keep-alive sockets hold 0 OS threads.**
  2. **Synchronous Worker Burst Execution (`RunActiveWorker`):** The instant the first packet arrives, the OS IOCP callback immediately hands off the connection to a pre-warmed `.NET ThreadPool` **Worker thread** (`ThreadPool.QueueUserWorkItem`). On that worker thread, header parsing, body reading, `HttpContext.Current`, your synchronous `Action<HttpContext>` handler, and response flushing run straight through with **zero `async/await` state-machine allocations**.
* Before releasing the worker thread, `RunActiveWorker` checks `_socket.Available > 0`. If the client (or an Nginx upstream pool) has already sent another request, the same hot worker thread serves it immediately with **zero context switches**.
* Because `cshttp` pre-warms the `.NET ThreadPool` (at least 256 worker threads by default) and `.NET` grows the pool dynamically, it handles sudden bursts of blocking I/O (like 128 concurrent database queries) without stalling. However, that also means you should still put a deliberate limit (bounded DB pool, `SemaphoreSlim`, or background job queue) in front of slow or expensive work.
* If your server slows down under load, the cause is almost always **inside your app**: something takes too long. Moving tasks longer than 5 to 10 seconds to a background job fixes it.

---

## 2. The cast: who does what

```text
                     +--------------------------------------------------+
 browsers --connect->|  ACCEPTOR           1 thread per binding,        |
                     |  (HttpServer.cs)    enforces MaxConnections,     |
                     |                     hands off to Connection      |
                     +------------------------+-------------------------+
                                              v
                     +--------------------------------------------------+
                     |  ZERO-THREAD IOCP   _stream.BeginRead() on OS    |<---------+
                     |  IDLE STATE         IOCP / epoll / kqueue;       |          |
                     |  (Connection.cs)    0 threads held while idle;   |          |
                     |                     200 ms timer sweeps timeouts |          |
                     +------------------------+-------------------------+          |
                                              | first bytes arrive                 | keep-alive:
                                              v                                    | _socket.Available == 0
                     +--------------------------------------------------+          | returns to
                     |  IOCP HAND-OFF      EndRead() -> immediately     |          | 0-thread idle
                     |  (nanoseconds)      QueueUserWorkItem() so sync  |          |
                     |                     code never blocks IOCP!      |          |
                     +------------------------+-------------------------+          |
                                              v                                    |
                     +--------------------------------------------------+          |
                     |  THREADPOOL WORKER  sync ParseHead + Body Read   |----------+
                     |  BURST LOOP         -> HttpContext.Current       |
                     |  (pre-warmed >=256) -> your Action<HttpContext>  |
                     |                     -> flush + Available > 0 loop|
                     +--------------------------------------------------+
```

| Who | Threads | Job |
|---|---|---|
| **Acceptor** (`HttpServer.AcceptLoop`) | 1 per listening binding | Accepts new TCP sockets, enforces `MaxConnections` (default 10,000), and starts each `Connection`. For HTTPS, TLS handshakes are queued to `ThreadPool` so a slow TLS client never blocks the accept loop. |
| **Idle IOCP Wait + Sweeper** (`Connection.ArmIdleRead`, `SweepIdleConnections`) | 0 per connection (+ 1 lightweight 200 ms timer) | Holds every newly accepted or idle keep-alive socket via OS IOCP/`epoll`/`kqueue` with zero threads. The 200 ms timer checks `Stopwatch` deadlines and aborts expired sockets. |
| **IOCP Callback** (`CompleteAsyncFirstRead`) | OS IOCP pool (pre-warmed >= 128) | Completes `EndRead` and immediately calls `ThreadPool.QueueUserWorkItem(RunActiveWorker)`, freeing the IOCP thread in nanoseconds so synchronous DB/file code never starves network completions. |
| **ThreadPool Workers** (`RunActiveWorker`) | Pre-warmed `max(256, cores * 32)` | Parses headers, reads body, sets `HttpContext.Current` (`AsyncLocal`), runs your synchronous handler, flushes the 16 KB `BufferedStream`, and loops immediately if `_socket.Available > 0`. |
| **Your handler** | Runs on a Worker thread | Plain synchronous C#: `void OnRequest(HttpContext ctx)` or ambient `void OnRequest()`. |

In everyday terms: think of a busy office with an electronic check-in kiosk. Visitors waiting between visits sit in the **lobby (IOCP)** and take up zero staff. The moment a visitor taps the kiosk, the **receptionist (IOCP callback)** immediately buzzes an available **clerk (ThreadPool worker)** and goes right back to the kiosk. The clerk handles the visitor's request straight through, checks if they already have another form in hand (`_socket.Available > 0`), and when they are done, sends them back to the lobby.

---

## 3. A day in the life of a connection

### Example 1: a visitor clicks around, then leaves

```text
time      what happens                                           who holds the connection
-------   ----------------------------------------------------   ------------------------
0.000 s   Browser connects. Acceptor registers socket, sets      IOCP idle (0 threads)
          NoDelay = true, calls ArmIdleRead().
0.002 s   Browser sends "GET /products". IOCP callback runs      IOCP -> Worker #7
          EndRead() and queues RunActiveWorker().
0.002 s   Worker #7 parses head, sets HttpContext.Current,       Worker #7
          runs handler (3 ms), flushes response.
0.005 s   _socket.Available == 0: Worker #7 re-arms              IOCP idle (0 threads!)
          ArmIdleRead() and is free immediately.
          ... user reads page for 4 seconds ...                  IOCP idle (0 threads)
4.005 s   User clicks "GET /products/42". IOCP wakes up,         IOCP -> Worker #22
          Worker #22 serves it (4 ms), re-arms ArmIdleRead().    -> IOCP idle (0 threads)
          ... user closes tab without closing the socket ...     IOCP idle (0 threads)
64.009 s  200 ms sweeper sees KeepAliveTimeout (60 s) expired:   closed
          Abort() closes the socket cleanly.
```

Worker threads held this connection for **7 ms out of 64 seconds**.

### Example 2: a client that never speaks

Someone opens a TCP socket and sends nothing (a browser pre-connect, a broken script, or a flood of silent sockets). `ArmIdleRead()` puts it straight into the zero-thread IOCP state with a `RequestHeadersTimeout` (30 s) deadline. When 30 seconds pass, `SweepIdleConnections` calls `Abort()`. **Zero worker threads are ever touched.**

### Example 3: a client that speaks very slowly (slowloris / slow upload)

* **Slow headers:** Once the first byte arrives, `RunActiveWorker` reads the rest of the header block synchronously up to `RequestHeadersTimeout` (default 30 s). If the full headers do not arrive in time, `cshttp` replies `408 Request Timeout` and closes the socket (with a brief 200 ms receive-drain in `Close()` so unread client bytes do not turn the close into a TCP RST that wipes out the error response).
* **Slow body:** `ReadExact` and `ReadChunked` enforce `MaxRequestBodySize` (30 MB -> `413`), `BodyReadTimeout` (30 s per read -> `408`), and `MinRequestBodyBytesPerSecond` (240 B/s after `MinDataRateGracePeriod` = 5 s -> `408`).
* **Slow download:** `_socket.SendTimeout` (default 60 s) aborts writes to stalled clients so a worker cannot hang forever.

---

## 4. Measured: what Zero-Thread IOCP buys you

Measured on a 4-core / 8-thread Windows machine (`Intel i7-4770S`, `.NET 10` Release build, `httpsuite` benchmark):

| Scenario | Throughput | Avg / p99 | Process Threads | Process RAM | Errors |
|---|---:|---:|---:|---:|---:|
| **Keep-Alive Throughput** (`GET /hello`, 32 conns) | **75,321 req/s** | 0.42 ms / 1.38 ms | 50 | 46.9 MB | 0 |
| **Static File Serving** (`GET /static/site.css`, 32 conns) | 7,222 req/s | 4.45 ms / 6.72 ms | 58 | 45.9 MB | 0 |
| **Blocking / Slow Handler Burst** (`GET /slow?ms=15`, 128 clients) | **4,104 req/s** | 30.98 ms / 44.13 ms | 153 | 72.9 MB | 0 |
| **Idle Keep-Alive Flood** (1,500 idle + 50 active on `/hello`) | **65,777 req/s** | p99 2.07 ms | 21 (+7) | 135.1 MB (+108.9) | 0 |

And in the earlier [.NET Framework 4.8 vs .NET 10 strategy comparison](4-Benchmark-Report.md), the same 1,500-idle-socket flood delivered **49,966 req/s (7.19 ms p99, +1 OS thread)** on `.NET Framework 4.8`, compared to **0 req/s (refused)** for thread-per-connection with `MaxConnections = 1000` and **7,444 req/s (738 ms p99, +1,501 OS threads)** when raised to `MaxConnections = 2000`.

---

## 5. What Zero-Thread IOCP does not do

Zero-Thread IOCP removes the cost of **idle keep-alive connections** and **silent sockets**. It cannot remove the cost of **your handler's real work**:

* If your handler takes 200 ms of real CPU or database work, each request still takes 200 ms.
* Even with 256+ pre-warmed worker threads, a 4-core CPU can only execute 4 to 8 CPU-bound tasks simultaneously, and a database with 100 connections can only execute 100 queries simultaneously.

**Opening the front gate wider does not make slow work finish sooner.** The front gate decides how many people can *wait* cheaply. Your CPU, database, and external APIs still decide how fast they are *served*.

---

## 6. When requests flood in (the .NET ThreadPool)

There is an important difference between `cshttp` and fixed-pool servers like `rusthttp`, `zighttp`, or `pythonhttp`:

* In `HttpServer.Start()`, `EnsureThreadPoolMinThreads()` pre-warms the `.NET ThreadPool` to at least `max(256, ProcessorCount * 32)` worker threads and `max(128, ProcessorCount * 16)` IOCP threads.
* That is why `cshttp` sailed through **128 concurrent 15 ms blocking queries** at **4,104 req/s** with a 44 ms p99 and zero hill-climbing delay.
* **The trade-off:** Because the `.NET ThreadPool` has a high floor (256+ workers) and can grow even further dynamically via hill-climbing, `cshttp` does **not** automatically cap your app at 64 concurrent slow handlers.

If a slow page takes 10 seconds and arrives at 40 requests/sec:
* `cshttp` will happily run 256+ copies of that handler concurrently on the `ThreadPool`, and then keep adding threads.
* All of those concurrent handlers will compete for your CPU cores, memory, database connection pool, and external API rate limits at the same time.

---

## 7. Protecting your CPU, database, and external APIs

### 7.1 `MaxConnections`: the outer spillway

`ServerOptions.MaxConnections` (default `10,000`) caps total open sockets (idle + active). Excess connections are closed immediately in `AcceptLoop` before allocating a `Connection` object or touching the `ThreadPool`.

### 7.2 Protecting downstream resources with an explicit dam

For expensive endpoints (heavy SQL reports, PDF generation, third-party APIs), add a lightweight `SemaphoreSlim` concurrency cap so excess callers get an instant `503 Service Unavailable` instead of flooding your database or CPU:

```csharp
static readonly SemaphoreSlim ReportGate = new SemaphoreSlim(16, 16);

static void HandleHeavyReport()
{
    if (!ReportGate.Wait(0)) // non-blocking check: fail fast if 16 are already running
    {
        Response.StatusCode = 503;
        Response.AppendHeader("Retry-After", "5");
        Response.Write("Server busy, please try again shortly.");
        return;
    }

    try
    {
        // Run the bounded work (at most 16 concurrent calls reach the DB/CPU)
        string result = BuildReport();
        Response.ContentType = "application/json";
        Response.Write(result);
    }
    finally
    {
        ReportGate.Release();
    }
}
```

### 7.3 Sizing your database pool

Always keep a bounded connection pool in your database driver (for example MySQL / SQL Server / PostgreSQL) with a reasonable command timeout. Remember: **if a flood does not stop at your app, it hits whatever your app calls.**

---

## 8. How a server collapses from the inside out

When a server accepts more work than its CPU, database, or external API can finish, failure feeds on itself:

```text
   1. App slows down (saturated CPU, slow DB query, or rate-limited external API)
        |
        v
   2. Requests take longer -> more ThreadPool workers stay occupied at once
        |
        v
   3. Browser spins with no news -> users click Refresh; clients retry automatically
        |
        v
   4. More requests arrive while workers still compute answers for abandoned requests
        |
        +-----> back to 1, worse every cycle (congestive collapse)
```

### Diagnosing a slowdown

| Symptom | Where to look |
|---|---|
| CPU at 100%, all routes sluggish | Heavy CPU work in a handler: cache it, cap it with `SemaphoreSlim`, or move it to a dedicated background worker pool |
| CPU low, `ActiveRequests` high, requests slow | Waiting on slow DB queries (missing indexes?), a slow external API, or a contested `lock` |
| High memory usage during traffic spikes | Large uploads buffered in RAM (`MaxRequestBodySize`, default 30 MB) or many concurrent responses buffered in memory |
| Only one route is slow | Profile that specific handler |

---

## 9. The fix: long work becomes a background job

**Rule of thumb:** If a task predictably takes longer than **5 to 10 seconds** (report generation, bulk exports, image/PDF processing, multi-step cloud uploads), do not run it inside an HTTP request. Split it into three layers:

```text
 browser                    HTTP worker (microseconds)       background workers (e.g. 4)
 -------                    --------------------------       ---------------------------
 POST /report/start  -----> create job #17 in tracker
                            TryAdd(#17) to bounded queue --> worker takes #17, runs the
 <-- 202 {"id":17}          returns immediately              10 s of real work
 connection free

 every 2 s:
 GET /report/status?id=17 -> read tracker #17                updates progress 30% -> 60%
 <-- {"progress":30}         returns in microseconds
```

A clean C# implementation uses a **bounded `BlockingCollection<string>`** and a **fixed number of dedicated background threads** started at app launch:

```csharp
using System;
using System.Collections.Concurrent;
using System.Threading;
using cshttp;

static class ReportJobs
{
    static readonly BlockingCollection<string> Queue = new BlockingCollection<string>(boundedCapacity: 100);
    static readonly ConcurrentDictionary<string, JobInfo> Tracker = new ConcurrentDictionary<string, JobInfo>();

    public static void StartWorkers(int workerCount = 4)
    {
        for (int i = 0; i < workerCount; i++)
        {
            new Thread(WorkerLoop) { IsBackground = true, Name = "report-bg-" + i }.Start();
        }
    }

    static void WorkerLoop()
    {
        foreach (string id in Queue.GetConsumingEnumerable())
        {
            JobInfo job;
            if (!Tracker.TryGetValue(id, out job)) continue;
            try
            {
                job.Status = "running";
                // ... perform the 10 s work, updating job.Progress ...
                job.Progress = 100;
                job.Status = "done";
            }
            catch (Exception ex)
            {
                job.Status = "failed";
                job.Result = ex.Message;
            }
        }
    }

    public static void HandleStart()
    {
        string id = Guid.NewGuid().ToString("N");
        var job = new JobInfo { Id = id, Status = "queued" };
        Tracker[id] = job;

        if (!Queue.TryAdd(id))
        {
            JobInfo ignored;
            Tracker.TryRemove(id, out ignored);
            Response.StatusCode = 503;
            Response.AppendHeader("Retry-After", "30");
            Response.Write("Job queue is full, please try again later.");
            return;
        }

        Response.StatusCode = 202;
        Response.ContentType = "application/json";
        Response.Write("{\"id\":\"" + id + "\"}");
    }
}

sealed class JobInfo
{
    public string Id;
    public volatile string Status;
    public volatile int Progress;
    public volatile string Result;
}
```

### Note on `WebApp.BackgroundWork`

`cshttp` includes `WebApp.BackgroundWork(ct => ...)` (backed by `Task.Run`), which tracks running tasks so `HttpServer.Stop()` cancels the `CancellationToken` and waits for them to finish within `ShutdownTimeout` (default 30 s).

* Use `WebApp.BackgroundWork` for **occasional, low-volume** tasks (sending an email, writing an audit record).
* Because `WebApp.BackgroundWork` queues directly onto the `.NET ThreadPool` without a concurrency cap, use a **fixed worker pool + bounded `BlockingCollection`** (as above) for heavy or public-facing long-running jobs so a traffic spike cannot flood the same `ThreadPool` serving HTTP requests.

### Housekeeping

* Expire old completed jobs from `Tracker` (for example after 10 minutes), or memory grows forever.
* Verify the requesting user/session owns the job ID on every status check.
* Store job state in a database table if jobs must survive restarts or be shared across servers.

---

## 10. Questions that come up

### "Why does `cshttp` hand off from IOCP to a `ThreadPool` worker instead of running the handler directly in `EndRead`?"

Because `.NET` maintains separate **IOCP completion threads** and **Worker threads**. During early `cshttp` benchmarking, running a 15 ms blocking SQL handler directly on the IOCP callback thread stalled network completions across all other sockets, spiking `p99` latency to 3,389 ms and cutting throughput by 60%. Handing off via `ThreadPool.QueueUserWorkItem` frees the IOCP thread in nanoseconds and eliminated the stall completely (see [4-Benchmark-Report.md](4-Benchmark-Report.md)).

### "Shouldn't I just use `async/await` (like Kestrel / ASP.NET Core) instead?"

Use an async server if your app relies heavily on **Server-Sent Events (SSE), WebSockets, or thousands of simultaneous long-lived streams** (chat, live dashboards). Each open SSE stream in `cshttp` holds one `ThreadPool` worker thread until the stream closes, so an app built around thousands of concurrent long-lived streams belongs on an async server.

For normal web requests (HTML pages, JSON APIs, database queries, file uploads) and slow multi-step tasks (where good UX already pushes you to return `202` and run the work in a background worker), `cshttp` gives you:
* Zero-thread idle keep-alive scalability (1,500+ idle sockets with +1 OS thread),
* Peak synchronous burst speed (75,000+ req/s on `.NET 10`, 51,000+ req/s on `.NET Framework 4.8`), and
* Simple, step-through-debuggable synchronous C# handlers with zero `async/await` ceremony.

### "How does graceful shutdown work?"

When `Ctrl+C` or `ProcessExit` fires (or you call `server.Stop()`):

1. Idle-sweep and TLS-reload timers are disposed, and all listening sockets are closed so no new TCP connections are accepted.
2. Every connection currently in the zero-thread `_idle == true` state is closed immediately via `CloseIfIdle()`.
3. In-flight requests executing inside `RunActiveWorker` are given up to `ShutdownTimeout` (default 30 s) to finish; any stragglers at the deadline are aborted.
4. Remaining shutdown time is passed to `WebApp.InitiateShutdown(...)`, which cancels `WebApp.ShutdownToken` and waits for tracked `WebApp.BackgroundWork` items to finish.

---

## 11. Tuning cheat sheet

| Situation | Recommendation |
|---|---|
| Normal website, fast handlers (< 100 ms) | Defaults are fine (`MaxConnections = 10000`, pre-warmed `ThreadPool`) |
| Many idle keep-alive visitors (1,000+) | Defaults are fine: idle sockets sit in zero-thread IOCP state |
| Handlers call slow DB queries or external APIs | Use a bounded DB pool and/or a `SemaphoreSlim` concurrency cap (section 7.2) |
| Handlers do heavy *CPU* work | Cap concurrency with `SemaphoreSlim` or move to a fixed background pool sized to CPU cores |
| Any task > 5 to 10 seconds | Background job (`202`) + status polling with a bounded `BlockingCollection` (section 9) |
| Behind Nginx / IIS / Caddy reverse proxy | Enable upstream `keepalive 32` in Nginx and add proxy IP to `options.TrustedProxies` |
| Cap total open sockets lower | Lower `options.MaxConnections` (default `10,000`) |
| Limit keep-alive reuse per socket | Set `options.MaxRequestsPerConnection` (default `0`, unlimited) |
| Slowloris / slow-client hardening | Tune `RequestHeadersTimeout` (30 s), `BodyReadTimeout` (30 s), `MinRequestBodyBytesPerSecond` (240 B/s), `SendTimeout` (60 s) |
| Thousands of concurrent SSE / WebSocket streams | Use an async server (or route `/events` to a dedicated async service) |

---

[<- Back to Home](Home.md) | [Tier 3: cshttp.server Engine](3-cshttp-server-Engine.md) | [Benchmark Report](4-Benchmark-Report.md)
