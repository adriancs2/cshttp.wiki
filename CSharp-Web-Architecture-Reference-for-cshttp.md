# C# Web Architecture Reference for cshttp

## Overview & Core Principles

This reference defines the **Pageless Web Architecture** for building high-performance C# web applications on **`cshttp`** (.NET Framework 4.8 and .NET 8/10+).

*   **Core Model**: Full HTML documents are rendered directly in C# using `StringBuilder` + `Response.Write`, dispatched from a central `OnRequest()` router in `Program.cs`.
*   **No Heavy Framework Layer**: No `.aspx` / `.cshtml` views, no ViewState, no MVC controller magic, no IIS or ASP.NET Core runtime setup.
*   **Dual Hosting**: The same architecture runs as a standalone web server (`WebApp.Run(port, OnRequest)`), a Windows Service, or an embedded local server inside a desktop app (`new HttpServer(options).Start(...)`).

### Architectural Constraints & Compensations
*   **Process-Local Session**: In-memory session state is lost on process restart --> `lsid` cookie rehydration restores logged-in users from the database automatically.
*   **Synchronous Request Handlers**: Handlers execute straight through on worker threads with zero async state-machine overhead. Keep request work short and offload long-running jobs to `WebApp.BackgroundWork(...)`.
*   **HTTP-Free Business Logic**: Keep database access and reusable business logic in plain repository/service classes with no `Request`/`Response` dependency so core logic can be tested directly outside HTTP.

---

## Entry Point, Static Files & Routing (`Program.cs`)

Every incoming request enters `OnRequest()`. Put **all** public static files (shared and per-module `css/`, `js/`, `images/`) inside a single `/assets/` folder so static routing is **one single `if` check** instead of scanning a list of folders on every dynamic request. Then restore user session state and route via `switch (path)`. Every feature uses **two routes**: a page handler (`/books`) and an API handler (`/bookapi`).

```csharp
using System;
using cshttp;
using MyApp.engine;
using MyApp.RH;

static class Program
{
    static void Main(string[] args)
    {
        WebApp.Options.MaxRequestBodySize = 10 * 1024 * 1024; // 10 MB upload cap
        WebApp.Run(8080, OnRequest);
    }

    static void OnRequest()
    {
        string path = Request.Path.ToLower().Trim().TrimEnd('/');
        if (string.IsNullOrEmpty(path)) path = "/";

        // 1. Block private/internal folders
        if (path.StartsWith("/app_data") || path.StartsWith("/bin") || path.StartsWith("/obj"))
        {
            NotFoundPage.HandleRequest();
            return;
        }

        // 2. Single static file branch: all public folders live under /assets/
        //    (SafeCombine returns null if the path leaves the assets folder)
        if (path.StartsWith("/assets/"))
        {
            string filePath = StaticFiles.SafeCombine(WebApp.MapPath("~/assets"), path.Substring(8));
            bool hasVersion = !string.IsNullOrEmpty(Request.QueryString["v"]);
            Response.SetHeader("Cache-Control", hasVersion
                ? "public, max-age=31536000, immutable"
                : "public, no-cache");
            if (!Response.TransmitFile(filePath))
            {
                NotFoundPage.HandleRequest();
            }
            return;
        }

        // 3. Rehydrate persistent login session if needed
        AppSession.TryRestoreFromCookie();

        // 4. Application route switch
        switch (path)
        {
            case "/":
            case "/home":        HomePage.HandleRequest();    return;
            case "/books":       BookPage.HandleRequest();    return;
            case "/bookapi":     BookPageApi.HandleRequest(); return;
            case "/favicon.ico": Response.TransmitFile(WebApp.MapPath("~/assets/images/favicon.ico")); return;
        }

        // 5. Prefix routes for parameterized URLs (avoid query strings on page URLs)
        if (path.StartsWith("/u/"))    { UserProfilePage.HandleRequest(path.Substring(3)); return; }
        if (path.StartsWith("/book/")) { BookDetailPage.HandleRequest(path.Substring(6));  return; }

        NotFoundPage.HandleRequest();
    }
}
```

> **Why one `/assets/` folder instead of multiple static prefixes?** Grouping `assets/css/`, `assets/js/`, `assets/images/`, and module folders like `assets/acc/js/` or `assets/hostel/css/` under one `/assets/` prefix means every dynamic request does **1 prefix check** instead of N, creates one clear security boundary (public inside `assets/`, private everywhere else), and maps to a single `location /assets/` rule in Nginx or a CDN.

> **Checking the start of the URL is not enough.** `Request.Path` is already percent-decoded, so a request for `/assets/..%2fapp_data/config.json` arrives as `/assets/../app_data/config.json`: it passes the private-folder check and still starts with `/assets/`. Always resolve static files against their own folder with `StaticFiles.SafeCombine()` (or serve them with `StaticFiles.TryServe()`), never against the application root. `TransmitFile()` sends whatever physical path it is given and does no containment check of its own.

---

## Custom Session State (`AppSession`)

*   **Architecture Model**: `ssid` cookie -> in-process `ConcurrentDictionary<string, StateObject>` (RAM) -> persistent `login_sessions` DB record referenced by the `lsid` cookie.
*   **Fast Path**: Normal requests resolve the random hex `ssid` cookie directly against the in-memory `ConcurrentDictionary`.
*   **Persistent Login Recovery**: RAM state is cleared when the process restarts. A logged-in user presenting a valid `lsid` cookie is rehydrated from the DB-backed `login_sessions` table (storing a SHA-256 hash of the token) by `AppSession.TryRestoreFromCookie()` at the start of `OnRequest()`. Anonymous RAM-only state is not durable.
*   **Cookie Flags**: Use `cshttp.HttpCookie` with `HttpOnly = true`, `Secure = Request.IsSecureConnection`, and `SameSite = SameSiteMode.Lax`.
*   **Lifecycle**: Issue a new `ssid` on login. Roll expiry forward only when remaining lifetime is less than 1/12 of the window.
*   **Facade Access**:
    ```csharp
    if (!AppSession.IsLoggedIn) { Response.Redirect("/login"); return; }
    obUser me = AppSession.LoginUser;
    ```

---

## Class Conventions & File Structure

*   **One Handler Per File**: Maintain exactly 1 request handler per `.cs` file inside `/RH/`.
*   **Data Model Convention**: Models use `snake_case` private fields matching DB columns, public `PascalCase` properties, and class names prefixed with `ob` (e.g., `obBook`).

```text
/Program.cs                   <-- Entry point, static files & routing switch
/engine/
    Config.cs                 <-- Connection string & app settings
    ApiHelper.cs              <-- Shared JSON/HTML response & Cache-Control helpers
    Guard.cs                  <-- Auth / ownership guards
    StaticAsset.cs            <-- Cache-busting asset tag generator
    PageTemplate.cs           <-- Master HTML shell
    AppSession.cs             <-- ssid/lsid session store
    Models/
        obBook.cs             <-- Data Model (ob prefix)
/RH/
    HomePage.cs               <-- Page Handlers
    BookPage.cs
    BookPageApi.cs            <-- API Handlers
    NotFoundPage.cs
/assets/                      <-- Single public static root (1 if-check in OnRequest)
    css/    (site.css, books.css, components/book-picker.css)
    js/     (site.js, books.js, components/book-picker.js)
    images/ (favicon.ico, logo.png)
    acc/    (optional per-module subfolders: css/, js/, images/)
/App_Data/uploads/            <-- Private uploaded files (never served directly)
```

---

## API & JSON Standards

*   **Engine**: `Newtonsoft.Json` (`JsonConvert.SerializeObject`). Match C# properties (`PascalCase`) or DB columns (`snake_case`). **Never use `camelCase`**.
*   **Response Structure**: `{ "success": true, "message": "Success", "data": {}, "items": [] }`

### `ApiHelper` Utility Class
```csharp
using cshttp;
using Newtonsoft.Json;

public static class ApiHelper
{
    public static string GetBaseUrl()
    {
        var url = Request.Url;
        return $"{url.Scheme}://{url.Host}{(url.IsDefaultPort ? "" : ":" + url.Port)}";
    }

    public static void WriteHtml(string html, int statusCode = 200, bool publicCacheable = false)
    {
        Response.StatusCode = statusCode;
        Response.ContentType = "text/html; charset=utf-8";
        Response.SetHeader("Cache-Control", publicCacheable ? "no-cache" : "no-store");
        Response.Write(html);
    }

    public static void WriteJson(object obj, int statusCode = 200)
    {
        Response.StatusCode = statusCode;
        Response.ContentType = "application/json; charset=utf-8";
        Response.SetHeader("Cache-Control", "no-store");
        Response.Write(JsonConvert.SerializeObject(obj));
    }

    public static void WriteSuccess(string message = "Success")
        => WriteJson(new { success = true, message });

    public static void WriteSuccess(string message, object data)
        => WriteJson(new { success = true, message, data });

    public static void WriteError(string message, int statusCode = 400)
        => WriteJson(new { success = false, message }, statusCode);
}
```
> Unlike classic ASP.NET, `cshttp` sends the buffered response cleanly when the handler returns. There is no `ThreadAbortException` and no `CompleteRequest()` boilerplate needed.

---

## HTML String Composition Rules

Compose HTML as multiline interpolated verbatim strings (`$@"..."`) using **single-quoted attributes** (`'`). Avoid long chains of one-line `sb.Append` calls built with escaped quotes and `+` concatenation; they hide the HTML shape and make encoding mistakes easy to miss.

```csharp
// Avoid: HTML shape hidden, logic tangled into markup
sb.Append("<div class='card-book' data-id='" + book.Id + "'>");
sb.Append("<strong>" + WebApp.HtmlEncode(book.Title) + "</strong><br>");
sb.Append("Status: " + (book.Stock > 0 ? (book.Stock < 5 ? "Low stock" : "In stock") : "Sold out"));
sb.Append("</div>");
```

Work in two phases: **collect** values first (run logic, encode), then **compose** the HTML in one interpolated block.

```csharp
// Approved pattern - phase 1: collect and encode values
string title  = WebApp.HtmlEncode(book.Title);
string author = WebApp.HtmlEncode(book.Author);
string status = book.Stock == 0 ? "Sold out"
              : book.Stock < 5  ? "Low stock"
              : "In stock";

// Approved pattern - phase 2: compose in one go
sb.Append($@"
<div class='card-book' data-id='{book.Id}'>
    <strong>{title}</strong><br>
    Author: {author}<br>
    Status: {status}<br>
    <button type='button' class='btn-edit'>Edit</button>
</div>");
```

*   **Default**: Write the whole fragment in a single multiline `sb.Append($@"...")`.
*   **When to split**: Use several `sb.Append($@"...")` blocks only when block-level control flow is needed (`if`/`else`, `switch`, or a loop emitting repeated items). Each block should still be a readable multiline fragment.
*   **Approved String Forms**:
    1. `$@"..."`: Default for multiline with dynamic values (leading newline after `$@"`).
    2. `@"..."`: Static multiline HTML or blocks containing inline CSS/JS object literals (no `$`).
    3. `$"..."`: Single-line tag emitted conditionally.
*   **Encoding Rules**: HTML content -> `WebApp.HtmlEncode(v)`, attributes -> `WebApp.HtmlAttributeEncode(v)`, URLs -> `WebApp.UrlEncode(v)`, inside `<script>` -> `JsonConvert.SerializeObject(v)`.
*   **Button Type Rule**: Any `<button>` whose purpose is to fire JavaScript must explicitly declare `type='button'`. Use `type='submit'` only when native form submission is intentionally required.
*   **Accessibility & Separation**: Use semantic HTML and `aria-labelledby` or `aria-label`. Never interpolate raw user markup. Prefer `data-` attributes and delegated JS listeners over inline `onclick`.

---

## PageTemplate (Master Shell) & StaticAsset

### PageTemplate Surface
*   Set `Title`, `Description`, favicon, OG metadata, head tags, CSS links, navbar, container wrappers, script tags, and `BodyClass` (e.g., `page-books`).
*   Inject page-specific assets via `ExtraHeaderText` and `ExtraFooterText`.

```csharp
public class HomePage
{
    public static void HandleRequest()
    {
        var pt = new PageTemplate
        {
            Title = "Home",
            Description = "Welcome",
            BodyClass = "page-home",
            ExtraHeaderText = StaticAsset.Css("/assets/css/home.css"),
            ExtraFooterText = StaticAsset.Script("/assets/js/home.js")
        };

        var sb = new StringBuilder();
        sb.Append(pt.GenerateHtmlHeader());
        sb.Append(@"
<section class='content'>
    <h1>Welcome</h1>
</section>");
        sb.Append(pt.GenerateHtmlFooter());

        ApiHelper.WriteHtml(sb.ToString());
    }
}
```

### Cache-Busting (`StaticAsset`)
```csharp
using System.IO;
using cshttp;

public static class StaticAsset
{
    public static string Script(string path) => $"<script src='{path}?v={Version(path)}'></script>";
    public static string Css(string path) => $"<link rel='stylesheet' href='{path}?v={Version(path)}' />";
    public static string Component(string name) => Css($"/assets/css/components/{name}.css") + "\n" + Script($"/assets/js/components/{name}.js");

    static string Version(string path)
    {
        string phys = WebApp.MapPath(path);
        return (!string.IsNullOrEmpty(phys) && File.Exists(phys))
            ? File.GetLastWriteTimeUtc(phys).ToString("yyyyMMddHHmmss")
            : "0";
    }
}
```

*   **Use `StaticAsset` for every CSS/JS reference**, including shared `site.css` / `site.js`, page files, and component files.
*   **Do not memoize `Version()`** into a static dictionary. Reading the file's write timestamp per request is an inexpensive metadata lookup and ensures edits to `.css`/`.js` files bust browser caches immediately without restarting the `cshttp` process.

---

## JavaScript Organization Rules

1. **Data Island Only Inline**: C# emits dynamic server data into inline `<script>` globals. **All C# -> JavaScript values must cross the boundary through `JsonConvert.SerializeObject(value)`**, except values already guaranteed to be numeric (such as a parsed `int`). Never hand-build JavaScript string literals such as `const title = '{book.Title}';`. No inline functions or business logic.

   ```csharp
   const title = {JsonConvert.SerializeObject(book.Title)};
   const books = {JsonConvert.SerializeObject(lstBook)};
   const member_id = {member.Id}; // safe only because this is an int
   ```

2. **Static Behavior in External Files**: All logic and event listeners live in external `.js` files loaded via `StaticAsset.Script()`.
3. **File Scoping**:
   * `/assets/js/site.js`: App-wide logic (must guard element lookups: `if (!el) return`).
   * `/assets/js/<page>.js`: Page-specific logic.
   * `/assets/js/components/<name>.js`: Reusable widgets (IIFE exposing constructor on `window`, receives data via `options`, DOM queries scoped to mount point, implements `destroy()`).
4. **Execution Timing**: Data islands precede script tags. Defer DOM execution to `document.addEventListener('DOMContentLoaded', ...)` inside the external file.
5. **Print-Document Exception**: Routes whose primary output is a printable HTML document should be server-rendered as final static HTML and contain **no JavaScript at all**, avoiding timing/race issues in browser or headless Chromium printing.

---

## CSS Organization Rules

1. **App-wide (`/assets/css/site.css`)**: Shared layout, reset, colors, navbar/footer.
2. **Page-specific (`/assets/css/<page>.css`)**: Scoped under `BodyClass` (e.g., `.page-books .card { ... }`).
3. **Component (`/assets/css/components/<name>.css`)**: Scoped by component prefix (e.g., `.bookpicker-item`).
4. **Dynamic Styles**: Emit dynamic CSS values as custom properties in inline data islands (`<style>:root { --brand: #E0F3EF; }</style>`); keep rules in `.css` files.
5. **Print-Document Exception**: For print/PDF-oriented HTML documents, prefer a **self-contained `<style>...</style>` block inside `<head>`** rather than external CSS fetches, making headless rendering deterministic. Keep normal interactive pages on versioned external CSS via `StaticAsset.Css()`.

---

## Frontend Communication Patterns

### API Wrapper (`apiPost`) & Mutating Calls
```javascript
// site.js - Returns parsed JSON response object directly
async function apiPost(url, formData) {
    var res = await fetch(url, { method: 'POST', body: formData });
    if (!res.ok && res.status !== 400) throw new Error('Server error ' + res.status);
    return await res.json();
}

async function saveBook() {
    var fd = new FormData();
    fd.append('action', 'save-book');
    fd.append('id', document.getElementById('book-id').value);
    fd.append('title', document.getElementById('book-title').value);

    var data = await apiPost('/bookapi', fd);

    // Core Response Pattern: always branch on data.success
    if (data.success) {
        alert(data.message);
    } else {
        alert('Validation error: ' + data.message);
    }
}
```

### Pre-rendered HTML Fragment Consumption (`apiPostText`)
```javascript
// site.js - Helper for pre-rendered HTML fragment endpoints
async function apiPostText(url, formData) {
    var res = await fetch(url, { method: 'POST', body: formData });
    if (!res.ok && res.status !== 400) throw new Error('Server error ' + res.status);
    return await res.text();
}

async function getAllBooksHtml() {
    var fd = new FormData();
    fd.append('action', 'get-books-html');
    var html = await apiPostText('/bookapi', fd);
    document.getElementById('div-my-books').innerHTML = html;
}
```

---

## Backend API Patterns

### Request Action Dispatcher
```csharp
public class BookPageApi
{
    public static void HandleRequest()
    {
        string action = (Request.Form["action"] ?? Request.QueryString["action"] ?? "").ToLower().Trim();
        try
        {
            switch (action)
            {
                case "get-books-json": GetBooksJson(); break;
                case "get-books-html": GetBooksHtml(); break;
                case "save-book":      Guard.Mutating(); SaveBook();   break;
                case "delete-book":    Guard.Mutating(); DeleteBook(); break;
                default: ApiHelper.WriteError($"Unknown action: {action}", 400); break;
            }
        }
        catch (GuardException gx) { ApiHelper.WriteError(gx.Message, gx.StatusCode); }
        catch (Exception ex)      { Log.Error(ex); ApiHelper.WriteError("An error occurred", 500); }
    }
}
```

### Data Access & Ownership Scoping Rules
*   **Row Ownership**: Scope entity operations by `userId` directly in SQL (`WHERE id = @id AND user_id = @uid`) or verify ownership before mutating. Return `404` on ownership failure.
*   **Unified Save Action**: `id <= 0` -> Insert; otherwise Update.
*   **Thin Handlers / HTTP-Free Core**: Handlers only read `Request` values and session context, invoke plain repository/service classes, and write the `Response`. Core classes must have no `cshttp` dependency so they can be unit-tested or scripted directly.

```csharp
static void SaveBook()
{
    int id = 0;
    int.TryParse(Request.Form["id"] ?? "", out id);
    string title = (Request.Form["title"] ?? "").Trim();
    if (string.IsNullOrEmpty(title)) { ApiHelper.WriteError("Title is required"); return; }

    int userId = AppSession.LoginUser.Id;
    if (id > 0 && !BookRepo.IsOwnedBy(id, userId)) { ApiHelper.WriteError("Not found", 404); return; }

    if (id <= 0) { BookRepo.Insert(userId, title); ApiHelper.WriteSuccess("Book added"); }
    else         { BookRepo.Update(id, title);     ApiHelper.WriteSuccess("Book updated"); }
}
```

---

## Security Baseline

### `Guard` Framework
```csharp
public static class Guard
{
    public static void LoggedIn()
    {
        if (!AppSession.IsLoggedIn) throw new GuardException("Not signed in", 401);
    }

    public static void Mutating() { LoggedIn(); }
}
```

### File Upload Safety Checklist (`Request.Files`)
1. Store uploaded files **outside public static routes** (e.g., `WebApp.MapPath("~/App_Data/uploads/")`).
2. Whitelist allowed file extensions before saving.
3. Generate stored filenames via `Guid.NewGuid()` + extension (never trust `file.FileName` as a disk path).
4. Enforce upload size limits via `WebApp.Options.MaxRequestBodySize` and per-file length checks in C#.

```csharp
HttpPostedFile upload = Request.Files["file"];
if (upload == null || upload.ContentLength == 0) { ApiHelper.WriteError("No file uploaded"); return; }
string ext = Path.GetExtension(upload.FileName).ToLowerInvariant();
if (ext != ".png" && ext != ".jpg" && ext != ".pdf") { ApiHelper.WriteError("File type not allowed"); return; }

string destDir = WebApp.MapPath("~/App_Data/uploads");
Directory.CreateDirectory(destDir);
string storedName = Guid.NewGuid().ToString("N") + ext;
upload.SaveAs(Path.Combine(destDir, storedName));
```

---

## HTTP Cache-Control Policy

Apply one consistent policy centrally through `ApiHelper` and the static file branch in `Program.cs`:

| Response | `Cache-Control` | Paired with |
| :--- | :--- | :--- |
| Public-facing HTML pages | `no-cache` | `ETag` (hash of rendered HTML) -> `If-None-Match` answered with `304 Not Modified` |
| Versioned static files (`.css`, `.js` with `?v=...`) and images | `public, max-age=31536000, immutable` | Versioned URLs via `StaticAsset` (`?v=timestamp`) |
| Unversioned static files (e.g., `/favicon.ico`, direct images) | `public, no-cache` | Revalidates on change while allowing public caching |
| Admin pages, APIs, dynamic forms, 404s, redirects | `no-store` | (none) |

```csharp
static void SendPublicHtml(string html)
{
    string etag = "\"" + Sha1Hex(html).Substring(0, 24) + "\"";
    Response.SetHeader("ETag", etag);
    Response.SetHeader("Cache-Control", "no-cache");

    string inm = Request.Headers["If-None-Match"] ?? "";
    if (inm.Contains(etag))
    {
        Response.StatusCode = 304;
        return;
    }

    Response.ContentType = "text/html; charset=utf-8";
    Response.Write(html);
}
```

---

## Background Tasks & State Tracking

### Graceful Background Work (`WebApp.BackgroundWork`)
Use `cshttp`'s built-in `WebApp.BackgroundWork` for long-running jobs. The server tracks active background tasks and waits for them during graceful shutdown:

```csharp
WebApp.BackgroundWork(ct => DoWork(taskId, ct));
```

### Task State Tracking
*   Track progress in a `ConcurrentDictionary<int, TaskInfo>` keyed by task ID.
*   Authorize status polling endpoints by `OwnerUserId`.
*   Polling clients should handle missing task IDs gracefully after a server restart.

---

## Request Lifecycle Diagram

```text
HTTP Request (cshttp Socket Listener)
  │
  ▼
OnRequest() (Program.cs)
  │
  ├──► Block private folders (/app_data, /bin, /obj -> 404)
  │
  ├──► Static files (single check: /assets/ -> StaticFiles.SafeCombine -> Response.TransmitFile + Cache-Control: public, immutable if ?v= else public, no-cache)
  │
  ├──► AppSession.TryRestoreFromCookie() (ssid -> RAM; lsid -> DB rehydrate)
  │
  ├──► Route Switch -> prefix-route fallthrough (dispatches to /RH/ Handler)
  │      │
  │      ▼
  │    [API handler] Guard.Mutating() -> validate -> authorize row -> repo call -> ApiHelper.WriteJson()
  │      │
  │      ▼
  │    [Page handler] PageTemplate.GenerateHtmlHeader() + StringBuilder body + GenerateHtmlFooter()
  │      │
  │      ▼
  │    ApiHelper.WriteHtml() (sets Content-Type, Cache-Control, Response.Write)
  │
  ▼
Handler returns -> cshttp flushes HTTP/1.1 Response to Client
```

---

## C# Performance Constraints

*   **No `dynamic` Types**: Avoid `dynamic` due to DLR overhead and loss of static analysis.
*   **No LINQ in Hot Paths**: Avoid LINQ allocations (delegates/closures) inside hot HTML rendering loops. Use explicit `for`/`foreach`.
*   **Keep Handlers Short**: Offload heavy work (exports, emails, batch jobs) to `WebApp.BackgroundWork(...)` so worker threads return immediately.
