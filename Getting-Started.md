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
            // Use another folder if needed (for example, release version require pre-compile)
            // During dev, and even release, try to use absolute path from the Assembly in case they are at other places
            // In my case, the running assembly (MinApp.Demo.ServerOnly) is in another folder
            // So I need to use path from the MinApp.Demo.Backend folder
            // In Release project, you should have the Build to copy the end folder (and run script, for example, Node, Babel etc)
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

For more information about the [MvcServer, check this article](https://github.com/datvm/MinApp/wiki/The-MvcServer).

## Shutdown

You should perform your logic on shutting down the app here. For the example, I do not need anything there, so simply just `Dispose` the server:

```
        public static void Shutdown()
        {
            Server.Dispose();
        }
```

