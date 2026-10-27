# Day 9: More Than HTML (Content Types: CSS, Pictures & Plain Text)

Up to Day 8, every single response our server sent back to the browser was an **HTML web page**.

However, when your browser opens a real website, it actually asks the server for **many different types of content**:
- The **HTML page** (the structure and text)
- A **CSS stylesheet** (the colors, fonts, and layout)
- **Pictures and icons** (logos, drawings, and photos)
- **Plain text or data**

Every one of those items is a **separate HTTP request** that goes right into our `OnRequest()` method and our `switch (path)` statement—just like a normal page does!

But how does the browser know whether the text our server sends back is an HTML page, a CSS stylesheet, a picture, or a plain text file? The server attaches a label to the response called **`Response.ContentType`**.

Today, we will:
1. **Start with a clean, focused `Program.cs`** (keeping only `/` and our `404` handler so we can focus 100% on Content Types without extra clutter).
2. **Understand `Response.ContentType`** and the most common content labels (`text/html`, `text/css`, `text/plain`, `image/svg+xml`).
3. **Add a `/hello.txt` route** (`text/plain`) to see how the browser treats plain text differently from HTML.
4. **Add a `/style.css` route** (`text/css`) and link it into `RenderPage()` to give our website a clean, modern look.
5. **Add a `/logo.svg` route** (`image/svg+xml`) to draw a round **C#** logo right in our navigation bar!

---

## 1. Starting with a Clean Slate

In Days 3 through 8, our `Program.cs` grew as we added `/greet`, `/about`, `/contact`, and `/guestbook`.

To keep our code crystal clear and easy to follow today, let's start Day 9 with a fresh, minimal `Program.cs` that keeps only our **Home page (`/`)**, our **404 Not Found handler**, and **`RenderPage()`**:

```csharp
using System;
using cshttp;

namespace ConsoleApp1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            WebApp.Run(8080, OnRequest);
        }

        static void OnRequest()
        {
            string path = Request.Path.ToLower();

            switch (path)
            {
                case "/":
                case "/home":
                    HandleHome();
                    break;
                default:
                    HandleNotFound();
                    break;
            }
        }

        static void RenderPage(string title, string bodyContent)
        {
            string html = $@"
<html>
    <head>
        <title>{title}</title>
    </head>
    <body>
        <nav>
            <a href='/'>Home</a>
        </nav>
        <hr />

        {bodyContent}

        <hr />
        <footer>
            <small>Server Time: {DateTime.Now:yyyy-MM-dd HH:mm:ss}</small>
        </footer>
    </body>
</html>";

            Response.Write(html);
        }

        static void HandleHome()
        {
            string content = @"
                <h1>Welcome Home</h1>
                <p>Today we are learning how a server sends CSS, pictures, and plain text!</p>";

            RenderPage("Home", content);
        }

        static void HandleNotFound()
        {
            Response.StatusCode = 404;
            string content = @"
                <h1>404 Not Found</h1>
                <p>The page that you are looking for does not exist.</p>";

            RenderPage("404 Not Found", content);
        }
    }
}
```

---

## 2. What Is `Response.ContentType`?

Whenever your server sends data to the browser using `Response.Write(...)`, it also sends a label called **`Content-Type`** (officially known as a **MIME type**). This label tells the browser how to interpret the data:

| What we want to send | `Response.ContentType` | Example URL Path |
| :--- | :--- | :--- |
| **A web page (HTML)** | `"text/html"` | `/home` or `/index.html` |
| **Plain text** | `"text/plain"` | `/hello.txt` |
| **A stylesheet (CSS)** | `"text/css"` | `/style.css` |
| **A vector drawing (SVG)** | `"image/svg+xml"` | `/logo.svg` |
| **A photo (JPEG / PNG)** | `"image/jpeg"` or `"image/png"` | `/photo.jpg` |
| **Data for JavaScript (JSON)** | `"application/json"` | *(We will learn this in Day 12!)* |

> **Why didn't we have to set `Response.ContentType` in Days 1 to 8?**
> Because if you don't set `Response.ContentType`, **cshttp** automatically defaults it to `"text/html"`. That is why all of our HTML pages worked out of the box!

---

## 3. Sending Plain Text (`/hello.txt` with `"text/plain"`)

Let's see what happens when we change `Response.ContentType` to `"text/plain"`.

### Step 1: Create `HandleHelloText()`
Add this method to `class Program`:

```csharp
        static void HandleHelloText()
        {
            Response.ContentType = "text/plain";
            Response.Write("Hello! This is plain text.\n");
            Response.Write("<b>This is NOT bold</b>, because the browser knows this is not HTML.\n");
            Response.Write("Line breaks are kept exactly as they are.");
        }
```

Look closely at what `HandleHelloText()` does:
- First, it sets `Response.ContentType = "text/plain";`.
- Next, it writes three lines of text (using `\n` for a new line). Notice that the second line contains `<b>This is NOT bold</b>`.
- Because the label is `"text/plain"`, the browser **will not** run `<b>` as an HTML tag—it will display the literal characters `<b>This is NOT bold</b>` and preserve every `\n` line break just like Notepad!

### Step 2: Add `/hello.txt` to `OnRequest()`
Add `case "/hello.txt":` to your `switch` statement inside `OnRequest()`:

```csharp
                case "/":
                case "/home":
                    HandleHome();
                    break;
                case "/hello.txt":
                    HandleHelloText();
                    break;
```

Notice something cool: there is **no `hello.txt` file on your hard drive**! Your C# code generates it on the fly in memory. The browser only cares about the URL path (`/hello.txt`) and the `Response.ContentType` label (`"text/plain"`).

---

## 4. Sending a CSS Stylesheet (`/style.css` with `"text/css"`)

In web development, **CSS (Cascading Style Sheets)** is the language used to style HTML pages (changing fonts, colors, spacing, and page width).

Let's create a route at `/style.css` that sends CSS styling rules with the label `"text/css"`:

### Step 1: Create `HandleStyle()`
Add this method to `class Program`:

```csharp
        static void HandleStyle()
        {
            Response.ContentType = "text/css";
            Response.Write(@"
body {
    font-family: Arial, sans-serif;
    max-width: 700px;
    margin: 20px auto;
    background: #fdfdfd;
    color: #333;
}
nav {
    display: flex;
    align-items: center;
    gap: 10px;
}
nav a {
    color: #2b6cb0;
    text-decoration: none;
}
nav a:hover {
    text-decoration: underline;
}
h1 {
    color: #2c5282;
}
footer {
    color: gray;
}");
        }
```

### Step 2: Add `/style.css` to `OnRequest()`
Add `case "/style.css":` to the `switch` statement in `OnRequest()`:

```csharp
                case "/style.css":
                    HandleStyle();
                    break;
```

---

## 5. Sending a Vector Picture (`/logo.svg` with `"image/svg+xml"`)

Can our C# code also draw a picture without needing a `.png` or `.jpg` file on disk? Yes!

**SVG (Scalable Vector Graphics)** is a standard image format where pictures are described using simple XML tags (like `<circle>` and `<text>`). When sent with `Response.ContentType = "image/svg+xml"`, the browser treats it just like any other image file!

### Step 1: Create `HandleLogo()`
Add `HandleLogo()` to draw a 40×40 blue circle with white **"C#"** text in the center:

```csharp
        static void HandleLogo()
        {
            Response.ContentType = "image/svg+xml";
            Response.Write(@"
<svg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'>
    <circle cx='20' cy='20' r='18' fill='#2c5282' />
    <text x='20' y='26' font-size='16' font-family='Arial' fill='white' text-anchor='middle'>C#</text>
</svg>");
        }
```

### Step 2: Add `/logo.svg` to `OnRequest()`
Add `case "/logo.svg":` to the `switch` statement in `OnRequest()`:

```csharp
                case "/logo.svg":
                    HandleLogo();
                    break;
```

---

## 6. Connecting `/style.css` and `/logo.svg` inside `RenderPage()`

Now that our server knows how to respond to `/style.css`, `/logo.svg`, and `/hello.txt`, how do we tell our HTML page to actually **load and use** the stylesheet and logo?

Let's update `RenderPage()` with four small additions:
1. **`<!DOCTYPE html>`** at the very top of the HTML: This standard declaration tells the browser to follow modern, strict HTML and CSS rules.
2. **`<link rel='stylesheet' href='/style.css' />`** inside `<head>`: Tells the browser to fetch `/style.css` from our server and apply its styles to the page!
3. **`<img src='/logo.svg' alt='Logo' width='40' height='40' />`** inside `<nav>`: Tells the browser to fetch `/logo.svg` from our server and display it as an image!
4. **`<a href='/hello.txt'>Hello.txt</a>`** inside `<nav>`: A clickable link so we can easily test our plain text route.

Here is the updated `RenderPage()` method:

```csharp
        static void RenderPage(string title, string bodyContent)
        {
            string html = $@"<!DOCTYPE html>
<html>
    <head>
        <title>{title}</title>
        <link rel='stylesheet' href='/style.css' />
    </head>
    <body>
        <nav>
            <img src='/logo.svg' alt='Logo' width='40' height='40' />
            <a href='/'>Home</a> | 
            <a href='/hello.txt'>Hello.txt</a>
        </nav>
        <hr />

        {bodyContent}

        <hr />
        <footer>
            <small>Server Time: {DateTime.Now:yyyy-MM-dd HH:mm:ss}</small>
        </footer>
    </body>
</html>";

            Response.Write(html);
        }
```

---

## 7. Watching "One Page = Many Requests" in the Console

When you open `http://localhost:8080/` in your browser, your browser doesn't just make 1 request anymore!
1. First, the browser requests `/` and receives our HTML.
2. While reading the HTML, the browser discovers `<link rel='stylesheet' href='/style.css' />` and `<img src='/logo.svg' ... />`.
3. So the browser immediately makes **two more requests** back to our server: one for `/style.css`, and one for `/logo.svg`!

To watch this happen live, let's add one `Console.WriteLine` line at the top of `OnRequest()`:

```csharp
        static void OnRequest()
        {
            string path = Request.Path.ToLower();

            // NEW IN DAY 9: Print every request so you can see how many requests one page makes!
            Console.WriteLine("Request: " + path);
```

---

## 8. Complete Code for Day 9

Here is the complete `Program.cs` for Day 9:

```csharp
using System;
using cshttp;

namespace ConsoleApp1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            WebApp.Run(8080, OnRequest);
        }

        static void OnRequest()
        {
            string path = Request.Path.ToLower();

            // NEW IN DAY 9: Print every request so you can see how many requests one page makes!
            Console.WriteLine("Request: " + path);

            switch (path)
            {
                case "/":
                case "/home":
                    HandleHome();
                    break;

                // NEW IN DAY 9: Routes that are NOT HTML pages
                case "/style.css":
                    HandleStyle();
                    break;
                case "/logo.svg":
                    HandleLogo();
                    break;
                case "/hello.txt":
                    HandleHelloText();
                    break;

                default:
                    HandleNotFound();
                    break;
            }
        }

        // NEW IN DAY 9: A stylesheet, sent with the "text/css" label
        static void HandleStyle()
        {
            Response.ContentType = "text/css";
            Response.Write(@"
body {
    font-family: Arial, sans-serif;
    max-width: 700px;
    margin: 20px auto;
    background: #fdfdfd;
    color: #333;
}
nav {
    display: flex;
    align-items: center;
    gap: 10px;
}
nav a {
    color: #2b6cb0;
    text-decoration: none;
}
nav a:hover {
    text-decoration: underline;
}
h1 {
    color: #2c5282;
}
footer {
    color: gray;
}");
        }

        // NEW IN DAY 9: A picture drawn with SVG code, sent with the "image/svg+xml" label
        static void HandleLogo()
        {
            Response.ContentType = "image/svg+xml";
            Response.Write(@"
<svg xmlns='http://www.w3.org/2000/svg' width='40' height='40' viewBox='0 0 40 40'>
    <circle cx='20' cy='20' r='18' fill='#2c5282' />
    <text x='20' y='26' font-size='16' font-family='Arial' fill='white' text-anchor='middle'>C#</text>
</svg>");
        }

        // NEW IN DAY 9: Plain text, sent with the "text/plain" label
        static void HandleHelloText()
        {
            Response.ContentType = "text/plain";
            Response.Write("Hello! This is plain text.\n");
            Response.Write("<b>This is NOT bold</b>, because the browser knows this is not HTML.\n");
            Response.Write("Line breaks are kept exactly as they are.");
        }

        static void RenderPage(string title, string bodyContent)
        {
            // NEW IN DAY 9: <!DOCTYPE html>, the <link> to our stylesheet, and the logo <img>
            string html = $@"<!DOCTYPE html>
<html>
    <head>
        <title>{title}</title>
        <link rel='stylesheet' href='/style.css' />
    </head>
    <body>
        <nav>
            <img src='/logo.svg' alt='Logo' width='40' height='40' />
            <a href='/'>Home</a> | 
            <a href='/hello.txt'>Hello.txt</a>
        </nav>
        <hr />

        {bodyContent}

        <hr />
        <footer>
            <small>Server Time: {DateTime.Now:yyyy-MM-dd HH:mm:ss}</small>
        </footer>
    </body>
</html>";

            Response.Write(html);
        }

        static void HandleHome()
        {
            string content = @"
                <h1>Welcome Home</h1>
                <p>This page now has a stylesheet and a logo. Look at your server console: how many requests did this one page make?</p>";

            RenderPage("Home", content);
        }

        static void HandleNotFound()
        {
            Response.StatusCode = 404;
            string content = @"
                <h1>404 Not Found</h1>
                <p>The page that you are looking for does not exist.</p>";

            RenderPage("404 Not Found", content);
        }
    }
}
```

---

## 9. Test It in Your Browser

1. Run the application (`dotnet run` or press **Start** in Visual Studio) and visit `http://localhost:8080/`.
2. Look at the web page: it is now centered on the screen with a clean Arial font, blue headings, and a round **C#** logo in the navigation bar!
3. Look at your **server console window**. For that single page visit, you will see three separate requests printed:
   ```text
   Request: /
   Request: /style.css
   Request: /logo.svg
   ```
   *(You might also see `Request: /favicon.ico`—browsers automatically ask for a small tab icon. Since we haven't added one, it hits our 404 handler, which is completely normal!)*
4. Now click **Hello.txt** in the navigation bar (or visit `http://localhost:8080/hello.txt`). Notice that `<b>This is NOT bold</b>` is shown as raw text, because `Response.ContentType` is `"text/plain"`.
5. You can also visit `http://localhost:8080/style.css` and `http://localhost:8080/logo.svg` directly in your browser's address bar to see the raw CSS code and the standalone SVG drawing!

---

## 10. Bonus Experiment: What Happens If `Response.ContentType` Is Wrong?

Let's prove that the browser truly relies on the `Response.ContentType` label!

1. Inside `HandleStyle()`, comment out the `ContentType` line by putting `//` in front of it:
   ```csharp
   // Response.ContentType = "text/css";
   ```
2. Stop and restart the server, then hard-refresh your browser (`Ctrl + F5`).
3. **All the styling disappears!** Why? Because without that line, the server sends the CSS code with the default label `"text/html"`. Because our page starts with `<!DOCTYPE html>`, the browser strictly checks the label, sees `"text/html"` instead of `"text/css"`, and refuses to apply the stylesheet!
4. Uncomment `Response.ContentType = "text/css";` when you are done so your styles return.

In **Day 10**, we will learn how a web server can **remember an individual visitor** across requests using **Cookies**!
