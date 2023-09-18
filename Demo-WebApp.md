# Demo: WebApp

**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

The sources are [here](../tree/master/Demo/RACWebApp).

You need to run the `Starter` project.

The application demonstrates the creation of two temporary projects at runtime: "Server" and "Config". A reference to "Config" is added to "Server". Also in the "Server" is added a reference to the NuGet package `Net.Leksi.RACWebApp.Common`, which is located in the repository. A text file "Hello.txt" is added to the "Config" project. The "Server" project is compiled and its `Run()` method is called, which starts the web application.

The application is a console application, and the "Server" project has the property `IsVerbose = true`, so the messages of the `dotnet` application are displayed:

![2023-08-11_21-33-35](https://github.com/Leksiqq/RuntimeAssemblyCompiler/assets/103742789/ef420cda-e600-4fdc-9c79-84be24fa3533)

And the browser displays the result of the request:

![2023-08-11_21-35-48](https://github.com/Leksiqq/RuntimeAssemblyCompiler/assets/103742789/d9c9b5ac-d775-47c6-a908-1cdd5622dde3)

**Important**: Compile the Common project first!

**Before:** ([MissedTypeEventHandler](MissedTypeEventHandler-en)) **Start:** ([Overview](Overview)) **Next:** ([Demo:UnitTesting](Demo-UnitTesting))