In this article, you will create and run a project using MinApp.

# Create Server/Backend project

First project you want in the solution is the Server (backend) project. It should be just a Class Library project with .NET version of your choice (the minimum supported is 4.5.2).

You only need to install [`MinApp` Nuget package](https://www.nuget.org/packages/MinApp/) on this project:

`> Install-Package MinApp`

## The Entry

This will be the startup (and exit) entry of your program. It is simply a static class to be called by the consumers later. I usually use the name `AppCore` for this class.

```
    public static class AppCore
    {

        public static IServer Server { get; private set; } 
        public static Uri RootUri
        {
            get
            {
                return Server.RootUri;
            }
        }

        public static void Startup()
        {
            // Code for startup
        }

        public static void Shutdown()
        {
            // Code for shutdown
        }
```

*Why is there RootUri?*

Sometimes you may need to access the `RootUri` property of the Server. However to save time, you may not need to reference `MinApp` package in other project, and the properties of `MvcServer` will not be available.

## Startup

This is the `Startup()` code:

```
#if DEBUG
            var uiFolder = @".\..\..\..\MinApp.Demo.Backend\UIDev";
#else
            var uiFolder = "UI";
#endif

            Server = new MvcServer(uiFolder);

            // Stay at a fixed port while debugging
#if DEBUG
            Server.Port = 2112;
#endif

            Server.Start();
```

Here, we use the #if pre-compile directives to ease the development process. During development, you want to use a static port and View (actually just files) folder.

On Release, you will need that UI folder copied as well as some script like Node, Babel, polyfill etc...).

For more information about the [MvcServer, check this article](https://github.com/datvm/MinApp/wiki/The-MvcServer).

## Shutdown

You should perform your logic on shutting down the app here. For the example, I do not need anything there, so simply just `Dispose` the server:

```
        public static void Shutdown()
        {
            Server.Dispose();
        }
```

## The UI/Views folder

The UI folder is actually just a folder for the server to serve as static files. There will be `.html`, `.css` and `.js` and other kinds of files like images. All path should be absolute from the root (for example, `/css/bootstrap.css`).

In the Demo, I have [jQuery](https://jquery.com/), [Bootstrap](https://getbootstrap.com/) and [FontAwesome](https://fontawesome.com/) available. You can also use your favorite frameworks like Angular or React or Aurelia.

The entry point should be index.html (the `MvcServer` will automatically find `index.html` if there is no other path registered before it).

```
<!DOCTYPE HTML>
<html oncontextmenu="return false;" ondragstart="return false;">
<head>
    <meta http-equiv="X-UA-Compatible" content="IE=10">
    <title></title>

    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <meta http-equiv="cache-control" content="no-cache">

    <link rel="stylesheet" href="/lib/fontawesome/css/font-awesome.min.css" />
    <link rel="stylesheet" href="/lib/bootstrap/css/bootstrap.min.css" />

    <link rel="stylesheet" href="/css/site.min.css" />
</head>
<body>

    <!-- Other HTML UI code -->

    <script src="/lib/polyfill/polyfill.min.js"></script>
    <script src="/lib/jquery/jquery-3.3.1.min.js"></script>
    <script src="/js/app.js"></script>
</body>
</html>
```

## Controllers

Now you already have a Web Application, but if you need processing or accessing native/.NET API, you will need to "contact" with the "server". In doing so, we use the `Controller`s.

Usually we group `Controller` classes in a folder named `Controllers`. For example, create `DialogController` with the following code:

```
    public class DialogController : ApiController
    {

        [Route("dialog/open")]
        public async Task<IActionResult> OpenFileDialog(string filter, bool? allowMultiple)
        {
            string[] result = null;

            // The Windows Dialog UI requires STA thread
            await this.RunInSTAThread(() =>
            {
                // Feel free to use System.Windows.Forms, this is end user's machine
                var diagOpen = new OpenFileDialog();

                if (!string.IsNullOrEmpty(filter))
                {
                    diagOpen.Filter = filter;
                }

                if (allowMultiple == true)
                {
                    diagOpen.Multiselect = true;
                }

                diagOpen.ShowDialog();

                result = diagOpen.FileNames;
            });

            return this.Json(result);
        }
    }
```

Note the class derives from `ApiController` (from `MinApp.Actions` namespace). This is to marked for the server to know that you are going to access this code from the Web UI.

The Action must returns an `IActionResult` or `void`. The `async` versions are also allowed. For more information, read [the article on `MvcServer`](https://github.com/datvm/MinApp/wiki/The-MvcServer).

NOTE: Unlike ASP.NET MVC, Actions **MUST** be decorated with a `RouteAttribute` with a path for it to be available.

## Calling from UI

From Javascript, you can then call the .NET-powered `Action` by using a HTTP-request (usually using Ajax request):

```
function onSelectFileClick() {
    $.ajax({
        url: "/dialog/open",
        data: {
            filter: "JSON files (*.json)|*.json",
        }
    })
        .done(response => {
            var firstFile = response[0];

            if (firstFile) {
                $("#txt-file-path").val(firstFile);
            }
        });
}
```

*Note on window.external*: Someone may suggest using `window.external` using `WebBrowser.ObjectForScripting`. This is very inconvenience during development because you cannot test it on browser. While it is possible, I recommend against it.

# The Server project

For testing purpose during development, create a Windows Console app, add reference to the Backend project.

Its code is very simple, just call the `Startup()` as well as print out logs with `Log` event (and offer options to open server):

```
        static void Main(string[] args)
        {
            AppCore.Startup();

            AppCore.Server.Log += (sender, e) =>
            {
                if (e.Scope < Server.ServerLogScope.Verbose)
                {
                    Console.WriteLine($"[{e.Scope.ToString()}] {e.Message}");
                }
            };

            Console.WriteLine("Server listening at: " + AppCore.Server.RootUri.AbsoluteUri);

            var run = true;
            do
            {
                Console.WriteLine();
                Console.WriteLine("Commands:");
                Console.WriteLine("  s: open server Url");
                Console.WriteLine("  c: shutdown");
                Console.WriteLine("-------------------------");
                Console.Write("> ");

                var input = Console.ReadLine().Split(' ');
                var command = input[0];
                switch (command.ToLower())
                {
                    case "s":
                        Process.Start(AppCore.Server.RootUri.AbsoluteUri);
                        break;
                    case "c":
                        run = false;
                        break;
                    default:
                        Console.WriteLine("Unknown command.");
                        break;
                }
            } while (run);

            AppCore.Shutdown();
        }
```

Now open the Url with any web browser and you should see your app running.