# Day 9: Static Files (`/assets/` Folder, CSS, Images & Scripts)

Up to Day 8, every response our server sent back to the browser was an **HTML web page** generated inside `Program.cs`.

However, when your browser opens a real website, a web page needs more than just HTML:
- A **CSS stylesheet** (`style.css`) for colors, fonts, and layout
- **Pictures and icons** (`logo.svg`, `.png`, `.jpg`)
- **JavaScript files** (`app.js`) for browser interactivity

In real web development, we store these files in a dedicated folder called **`assets`**, configure Visual Studio to copy that folder to our output **`bin`** directory, and serve any file inside `/assets/` using **`Response.TransmitFile(...)`**.

Today, we will:
1. **Start with a clean, focused `Program.cs`** (keeping only `/` and our `404` handler).
2. **Create an `assets` folder** in our project with `style.css`, `logo.svg`, and `app.js`.
3. **Understand how a 2-in-1 `.exe` web server works** and why static files must live alongside the `.exe` inside `bin\Debug\` (or `bin\Release\`).
4. **Configure Visual Studio to auto-copy `assets` to `bin`** (using either the easy **Copy if newer** property or the `.csproj` wildcard rule).
5. **Serve all `/assets/` files in one clean block** using `if (path.StartsWith("/assets/"))` and `Response.TransmitFile(filePath)`.
6. **Link `/assets/style.css`, `/assets/logo.svg`, and `/assets/app.js`** inside `RenderPage()` and watch how one web page triggers multiple HTTP requests!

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
                <p>Today we are learning how to serve CSS, pictures, and JavaScript from an <b>/assets/</b> folder!</p>";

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

## 2. Creating the `assets` Folder and Static Files

Inside Visual Studio's **Solution Explorer**, right-click your project (e.g., `ConsoleApp1`) → **Add** → **New Folder**, and name the folder **`assets`**.

Your project folder structure will look like this:

```text
ConsoleApp1/
├── Program.cs
└── assets/
    ├── style.css
    ├── logo.svg
    └── app.js
```

 Why do we put all of our CSS, JavaScript, and images inside a single **`assets`** folder instead of scattering them next to `Program.cs`?
1. **Organization:** Your C# code stays cleanly separated from your website's styling, scripts, and images.
2. **Easy & Safe Routing:** As you will see in Section 4, having every static file start with `/assets/` lets our C# code recognize and serve them with a single `if (path.StartsWith("/assets/"))` check—without accidentally exposing private files in your root folder (like `guestbook.txt` or `ConsoleApp1.exe`)!

Let's create three files inside the `assets` folder:

### File 1: `assets/style.css`
Right-click the `assets` folder → **Add** → **New Item...** (or **Style Sheet**), name it **`style.css`**, and paste the following CSS rules:

```css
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
}
```
*(Notice how Visual Studio gives you syntax highlighting and auto-complete when CSS is in its own `.css` file!)*

### File 2: `assets/logo.svg`
Right-click the `assets` folder → **Add** → **New Item...** → choose **Text File** (or **XML File**), name it **`logo.svg`**, and paste this simple SVG vector image that draws a blue circle with white **"C#"** text:

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="40" height="40" viewBox="0 0 40 40">
    <circle cx="20" cy="20" r="18" fill="#2c5282" />
    <text x="20" y="26" font-size="16" font-family="Arial" fill="white" text-anchor="middle">C#</text>
</svg>
```
*(Tip: You can also drop any real `.png` or `.jpg` picture into the `assets` folder!)*

### File 3: `assets/app.js`
Right-click the `assets` folder → **Add** → **New Item...** → choose **JavaScript File** (or **Text File**), name it **`app.js`**, and add a simple line of JavaScript:

```javascript
console.log("Hello from /assets/app.js!");
```

---

## 3. How Your Web Application Works

Before we write our C# code to serve `/assets/`, let's take a step back and understand how our web application actually runs.

When you press **Start** (or **Build**) in Visual Studio, the C# compiler compiles all of your C# code (`Program.cs`) into a single executable program—an **`.exe`** file (for example, `MyWeb.exe` or `ConsoleApp1.exe`).

### How Your `.exe` Works: The 2-in-1 Web Server & The `bin` Folder

This compiled `.exe` file is **2-in-1**:
- It is **your web application logic** (your C# methods like `OnRequest()` and `HandleHome()`).
- It is **also the web server itself!**

That is why **cshttp** is called a **zero-dependency standalone framework**. Your compiled `.exe` runs completely on its own—it does not need IIS, Apache, Nginx, or ASP.NET Core Kestrel installed to serve a website!

### Everything Runs Alongside the `.exe` inside `bin\Debug\` (or `bin\Release\`)
When Visual Studio compiles your project, where does it put that `.exe` file?

By default, Visual Studio places the compiled `.exe` inside the **`bin\Debug\`** folder (during development) or **`bin\Release\`** folder (for final deployment):

```text
D:\MyWebApp\                          <-- Root source code folder (where you edit Program.cs)
└── D:\MyWebApp\bin\Debug\MyWeb.exe   <-- The compiled EXE output folder (where your server actually runs!)
```

*(Tip: In Visual Studio's **Solution Explorer**, the `bin` folder is hidden by default. You can click the **Show All Files** button at the top of Solution Explorer to see `bin\Debug\ConsoleApp1.exe` right inside Visual Studio!)*

![Click Show All Files in Solution Explorer to view bin/Debug/ConsoleApp1.exe](https://raw.githubusercontent.com/wiki/adriancs2/cshttp/CSHTTP%20Tutorial/images/cshttp-solution-explorer-01.png)

Because `MyWeb.exe` runs inside `D:\MyWebApp\bin\Debug\`, it looks for all of its resources (**CSS, JavaScript, and images**) right next to itself inside that exact `bin\Debug\` folder!

That means for your web server to find your static files, they must exist inside `bin\Debug\assets\`:

```text
D:\MyWebApp\                                  <-- Root source code folder
D:\MyWebApp\bin\Debug\MyWeb.exe               <-- The compiled EXE output folder
D:\MyWebApp\bin\Debug\assets\style.css        <-- Static files must be copied here!
D:\MyWebApp\bin\Debug\assets\logo.svg
D:\MyWebApp\bin\Debug\assets\app.js
```
*(Or if you organize your `assets` into subfolders, they must be copied to:)*
```text
D:\MyWebApp\bin\Debug\assets\css\*.css
D:\MyWebApp\bin\Debug\assets\js\*.js
D:\MyWebApp\bin\Debug\assets\images\*.jpg
```

### The Problem with Copying Files Manually
By default, Visual Studio only outputs compiled `.exe` and `.dll` files into `bin\Debug\`—it leaves your `assets` folder behind in `D:\MyWebApp\assets\`.

You *could* open Windows File Explorer and manually copy-and-paste your `assets` folder from `D:\MyWebApp\assets\` into `D:\MyWebApp\bin\Debug\assets\`.

However, copying manually creates an annoying problem:
> **Every single time you edit a `.css` or `.js` file in Visual Studio, you would have to manually copy-and-paste it into `bin\Debug\assets\` again to see your changes!**

Thankfully, Visual Studio provides built-in **"Auto-Copy"** features so your files are copied into `bin\Debug\assets\` automatically every time you press **Start**!

Let's look at the two ways to enable Auto-Copy: **Way 1 (Easy — File by File)** and **Way 2 (Advanced & Recommended — Wildcard Folder Rule)**.

---

### Way 1 (Easy): Mark Individual Files to "Copy if newer"
1. In **Solution Explorer**, right-click your file inside `assets` (for example, `style.css`) and select **Properties** (or press `Alt + Enter`):

   ![Right click the file in Solution Explorer and select Properties](https://raw.githubusercontent.com/wiki/adriancs2/cshttp/CSHTTP%20Tutorial/images/day09/cshttp-day09-01.png)

2. In the **Properties** window, find **Copy to Output Directory** and change it from `Do not copy` to **`Copy if newer`**:

   ![Set Copy to Output Directory to Copy if newer](https://raw.githubusercontent.com/wiki/adriancs2/cshttp/CSHTTP%20Tutorial/images/day09/cshttp-day09-02.png)

3. Repeat this for `logo.svg` and `app.js`.

> **Why choose `Copy if newer`?**
> Every time you press **Start**, Visual Studio checks if you edited `style.css`. If you changed it (or if it doesn't exist in `bin` yet), Visual Studio automatically copies the latest version into `bin\Debug\assets\style.css`!

---

### Way 2 (Advanced & Recommended): Wildcard Auto-Copy in `.csproj`
Marking **Copy if newer** one file at a time is easy when you only have 3 files. But what if you add 20 images and 5 scripts to `assets/` later? It is very easy to forget to set **Copy if newer** on every new file!

Instead, we can add **one wildcard rule** to our project file (`.csproj`) so that **every file** placed inside `assets/` (including any subfolders like `assets/css/`, `assets/js/`, and `assets/images/`) is copied to `bin\Debug\assets\` automatically forever:

1. In **Solution Explorer**, right-click your project (`ConsoleApp1`) and select **Open Folder in File Explorer**:

   ![Right click project and select Open Folder in File Explorer](https://raw.githubusercontent.com/wiki/adriancs2/cshttp/CSHTTP%20Tutorial/images/day09/cshttp-day09-03.png)

2. In File Explorer, find **`ConsoleApp1.csproj`** and open it with a text editor (such as Notepad, VS Code, or directly in Visual Studio):

   ![Locate ConsoleApp1.csproj in File Explorer and edit it](https://raw.githubusercontent.com/wiki/adriancs2/cshttp/CSHTTP%20Tutorial/images/day09/cshttp-day09-04.png)

3. Add this `<ItemGroup>` block anywhere inside `<Project> ... </Project>`, right before the closing `</Project>` tag:

```xml
  <ItemGroup>
    <Content Include="assets\**\*">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </Content>
  </ItemGroup>
```

Look at what `Include="assets\**\*"` and `PreserveNewest` mean:
- **`assets\**\*`**: Match every file (`*`) inside `assets\` and any subfolder inside it (`**`).
- **`PreserveNewest`**: The internal setting name for **"Copy if newer"**.

From now on, any file you drop into your `assets` folder will automatically be copied into `bin\Debug\assets\` whenever you build!

---

## 4. Serving `/assets/` Files with `Response.TransmitFile()`

Now that our `assets` folder is automatically copied into `bin\Debug\assets\`, how do we send those files to the browser when it requests `/assets/style.css`, `/assets/logo.svg`, or `/assets/app.js`?

Instead of writing a separate `case` in our `switch` statement for every single file, we can handle the **entire `/assets/` folder** with one clean `if` block right before our `switch (path)` inside `OnRequest()`:

```csharp
            if (path.StartsWith("/assets/"))
            {
                string filePath = StaticFiles.SafeCombine(WebApp.MapPath("~/assets"), path.Substring("/assets/".Length));
                if (!Response.TransmitFile(filePath))
                {
                    Response.StatusCode = 404;
                }
                return;
            }
```

Let's trace how these 8 lines work step by step:

1. **`if (path.StartsWith("/assets/"))`**:
   Checks whether the requested URL begins with `"/assets/"` (for example, `"/assets/style.css"` or `"/assets/logo.svg"`).
2. **`string filePath = StaticFiles.SafeCombine(...);`**:
   This line turns the web path into a full hard-drive path, and makes sure it stays inside the `assets` folder.
   - `WebApp.MapPath("~/assets")` gives the full path of our `assets` folder, just like `WebApp.MapPath("~/guestbook.txt")` did for a file in Day 8.
   - `path.Substring("/assets/".Length)` is the rest of the URL. For `"/assets/style.css"`, that is `"style.css"`.
   - **`StaticFiles.SafeCombine(folder, rest)`** joins the two: `"C:\...\bin\Debug\assets\style.css"`.
   - **Why "safe"?** In a path, `..` means "go up one folder". A visitor could ask for `/assets/../guestbook.txt`, which starts with `/assets/` but points at our private file! `SafeCombine` notices this and returns `null`, `TransmitFile(null)` returns `false`, and the visitor gets a `404`.
3. **`if (!Response.TransmitFile(filePath))`**:
   **`Response.TransmitFile(filePath)`** is a built-in **cshttp** method that sends a file from disk directly to the browser. It does all the heavy lifting automatically:
   - If the file exists, `Response.TransmitFile(filePath)` automatically detects the file extension (`.css`, `.svg`, `.js`, `.png`, `.jpg`, etc.), sets the proper content type header for the browser, streams the file, and returns **`true`**.
   - If the file does **not** exist on disk (for example, if someone requests `/assets/missing.png`), `Response.TransmitFile(filePath)` returns **`false`**, and our `if (!Response.TransmitFile(filePath))` block sets **`Response.StatusCode = 404;`**.
4. **`return;`**:
   Once the static file (or `404` status) has been handled, `return;` exits `OnRequest()` immediately so it doesn't fall through to the HTML page `switch` below.

---

## 5. Connecting `/assets/` inside `RenderPage()`

Now that our server can serve any file from `/assets/`, let's update `RenderPage()` so our HTML page loads `/assets/style.css`, `/assets/logo.svg`, and `/assets/app.js`:

1. **`<!DOCTYPE html>`** at the very top of the HTML: Tells the browser to follow modern HTML and CSS standards.
2. **`<link rel='stylesheet' href='/assets/style.css' />`** inside `<head>`: Tells the browser to download `/assets/style.css` and apply its styles to the page.
3. **`<img src='/assets/logo.svg' alt='Logo' width='40' height='40' />`** inside `<nav>`: Tells the browser to download `/assets/logo.svg` and display it in the navigation bar.
4. **`<script src='/assets/app.js'></script>`** at the bottom of `<body>`: Tells the browser to download and run `/assets/app.js`.

Here is the updated `RenderPage()` method:

```csharp
        static void RenderPage(string title, string bodyContent)
        {
            string html = $@"<!DOCTYPE html>
<html>
    <head>
        <title>{title}</title>
        <link rel='stylesheet' href='/assets/style.css' />
    </head>
    <body>
        <nav>
            <img src='/assets/logo.svg' alt='Logo' width='40' height='40' />
            <a href='/'>Home</a>
        </nav>
        <hr />

        {bodyContent}

        <hr />
        <footer>
            <small>Server Time: {DateTime.Now:yyyy-MM-dd HH:mm:ss}</small>
        </footer>

        <script src='/assets/app.js'></script>
    </body>
</html>";

            Response.Write(html);
        }
```

---

## 6. Watching "One Page = Many Requests" in the Console

When you open `http://localhost:8080/` in your browser, your browser doesn't just make 1 request anymore!
1. First, the browser requests `/` and receives our HTML page.
2. While reading the HTML, the browser discovers `<link href='/assets/style.css'>`, `<img src='/assets/logo.svg'>`, and `<script src='/assets/app.js'>`.
3. The browser automatically makes **three additional requests** back to our server to fetch those three files!

To watch this happen live in our console window, let's add `Console.WriteLine("Request: " + path);` at the top of `OnRequest()`.

---

## 7. Complete `Program.cs` for Day 9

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

            // NEW IN DAY 9: Serve any static file inside the /assets/ folder
            if (path.StartsWith("/assets/"))
            {
                string filePath = StaticFiles.SafeCombine(WebApp.MapPath("~/assets"), path.Substring("/assets/".Length));
                if (!Response.TransmitFile(filePath))
                {
                    Response.StatusCode = 404;
                }
                return;
            }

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
            // NEW IN DAY 9: Load style.css, logo.svg, and app.js from /assets/
            string html = $@"<!DOCTYPE html>
<html>
    <head>
        <title>{title}</title>
        <link rel='stylesheet' href='/assets/style.css' />
    </head>
    <body>
        <nav>
            <img src='/assets/logo.svg' alt='Logo' width='40' height='40' />
            <a href='/'>Home</a>
        </nav>
        <hr />

        {bodyContent}

        <hr />
        <footer>
            <small>Server Time: {DateTime.Now:yyyy-MM-dd HH:mm:ss}</small>
        </footer>

        <script src='/assets/app.js'></script>
    </body>
</html>";

            Response.Write(html);
        }

        static void HandleHome()
        {
            string content = @"
                <h1>Welcome Home</h1>
                <p>Our CSS, SVG logo, and JavaScript are now served as real files from the <b>/assets/</b> folder!</p>
                <p>Look at your server console: how many requests did this one page make?</p>";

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

## 8. Verify the `bin` Folder and Test in Your Browser

1. Build and run your application (**Start** in Visual Studio or `dotnet run`).
2. **Check your `bin` folder first!** Open Windows File Explorer and navigate to your project's `bin\Debug\` folder (or `bin\Debug\net8.0\`). Verify that a real **`assets`** folder was copied right next to your `.exe`, containing `style.css`, `logo.svg`, and `app.js`!
3. Open `http://localhost:8080/` in your browser:
   - Your page is now centered with a clean Arial font, blue headings (`style.css`), and a round **C#** logo (`logo.svg`) in the navigation bar!
   - Press **`F12`** in your browser and click the **Console** tab: you will see `Hello from /assets/app.js!` printed by your external JavaScript file!
4. Look at your **C# server console window**. For that single page visit, you will see four separate requests printed:
   ```text
   Request: /
   Request: /assets/style.css
   Request: /assets/logo.svg
   Request: /assets/app.js
   ```
5. Try dropping any `.png` or `.jpg` image (for example, `photo.png`) into your project's `assets` folder, press **Start**, and visit `http://localhost:8080/assets/photo.png` in your browser—it works immediately without adding a single extra line of C# code!

In **Day 10**, we will learn how a web server can **remember an individual visitor** across requests using **Cookies**!
