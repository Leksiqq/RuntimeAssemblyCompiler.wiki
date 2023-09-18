**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

# Project class

The main class that does all the work of configuring and compiling projects. Implements the `System.IDisposable` interface.
### Events

- `public event MissedTypeEventHandler? MissedType;` - occurs when a compilation error `CS0246` type not found occurs if the required library could not be found in the context. The delegate [MissedTypeEventHandler](MissedTypeEventHandler-ru) is called with an argument of type [MissedTypeEventArgs](MissedTypeEventArgs-ru) for the project in which the compilation error occurred, and then, if the library sought was not provided, for the root project.
### Methods

- `public static Project Create(ProjectOptions options)` - creates an instance of the `Project` class with properties that are not changed in the future, the values of which are passed in the properties of the `options` parameter.
- `public void AddProject(Project project)` - adds a reference to another project `project` created or modified at runtime.
- `public void AddProject(string path)` - adds a link to another project that is not changed at runtime. The `path` parameter points to the `.csproj` file.
- `public void AddPackage(string name, string version, string? source = null)` - adds a reference to a NuGet package with the name `name`, version `version` and possibly specifying the source `source`.
- `public void AddPackage(Project project)` - adds a reference to a NuGet package created at runtime by another `project` project. By the time `Compile()` is called, the package to be added must already have been created, that is, `project.Compile()` must already have been called.
- `public void AddReference(string path)` - adds a reference to the library (.dll, .exe).
- `public void AddContent(string path)` - adds a link to a file copied during compilation to the output folder.
**Important:** when accessing such a file, you must use an absolute path! For example:
````
...
         using Project config = Project.Create(new ProjectOptions
         {
             name="config",
             Sdk = "Microsoft.NET.Sdk.Web",
             TargetFramework="net6.0-windows7.0",
         });
         File.WriteAllText(Path.Combine(config.ProjectDir, "Configure.cs"), @"
using System.Reflection;

public static class Configure
{
     public static void Application(WebApplication app)
     {
         app.Run(
             async context => await context.Response.WriteAsync(
                 File.ReadAllText(
                     Path.Combine(
                         Path.GetDirectoryName(
                             Assembly.GetAssembly(typeof(Configure)).Location
                         ),
                         "Hello.txt"
                     )
                 )
             )
         );
     }

}
");
         File.WriteAllText(Path.Combine(config.ProjectDir, "Hello.txt"), @"
hello world!
");
         config.AddContent("Hello.txt");
...
````
i.e. `Path.Combine(Path.GetDirectoryName(Assembly.GetAssembly(typeof(Configure)).Location), "Hello.txt")` rather than `"Hello.txt"`
- `public void Define(string symbol)` - defines a symbol for conditional compilation.
- `public void Undef(string symbol)` - removes symbol for conditional compilation.
````
         File.WriteAllText(Path.Combine(config.ProjectDir, "Configure.cs"), @"
using System.Reflection;

public static class Configure
{
     public static void Application(WebApplication app)
     {
#if Defined
         Console.WriteLine(""Defined"");
#endif
...
     }

}
");
...
     config.Define("Defined");
...
````
- `public bool ContainsReference(string path)` - checks whether the link was previously added by the corresponding `Add...()` method.
- `public bool ContainsContent(string path)` - checks whether the link was previously added by the corresponding `Add...()` method.
- `public bool ContainsProject(string path)` - checks whether the link was previously added by the corresponding `Add...()` method.
- `public bool ContainsProject(Project project)` - checks whether the link was previously added by the corresponding `Add...()` method.
- `public bool ContainsPackage(string name)` - checks whether the link was previously added by the corresponding `Add...()` method.
- `public bool ContainsPackage(Project project)` - checks whether the link was previously added by the corresponding `Add...()` method.
- `public void Compile()` - compiles the project. Separate compilation of projects added with `AddProject(...)` is not needed, as these dependencies are taken into account when compiling. "Physically" this is a wrapper for calling `dotnet build ...`.
- `public string? GetLibraryFile(Project project)` - upon completion of `Compile()` returns the absolute path to the assembly whose project was previously added by calling `AddProject(Project project)`.
- `public string? GetLibraryFile(string path)` - after `Compile()` returns the absolute path to the assembly whose project was previously added by calling `AddProject(string path)`, or to an assembly from any associated project by name (with or without extension).
- `public string? GetPackageFile(Project project)` - after `Compile()` completes, returns the absolute path to the nuget package file if the project was marked as being packaged.
- `public void Dispose()` - implements the corresponding method of the `System.IDisposable` interface. Marks temporary folders ready for deletion, but the deletion itself occurs the next time, since assemblies are loaded and their files cannot be deleted.

### Properties

- `public string Sdk { get; }` - value of the `Sdk` attribute. If not set at creation, the value is `Microsoft.NET.Sdk`.
- `public string Name { get; }` - part of the full name of the project file and the resulting assembly.
- `public string Namespace { get; }` - part of the full name of the project file and the resulting assembly.
- `public string FullName { get; }` is the full name of the project file and the resulting assembly.
- `public string? TargetFramework {get; }` - value of the `TargetFramework` project property. If not set at creation, the value is `$"net{Environment.Version.Major}.{Environment.Version.Minor}"`.
- `public OutputType OutputType { get; }` - value of the `OutputType` project property. If not set at creation, the value is `Library`.
- `public bool GeneratePackage { get; }` - specifies whether to create the NuGet package at compile time. If `true`, a package is created with name `FullName` and version `1.0.0`: `$"{FullName}.1.0.0.nupkg"`. If not given at creation, it is `false`.
- `public string ProjectDir { get; }` - folder containing the project file. Source files are written to this folder:
````
         using Project server = Project.Create(new ProjectOptions
         {
             Name = "server",
             Sdk = "Microsoft.NET.Sdk.Web",
             TargetFramework="net6.0-windows7.0",
         });
         File.WriteAllText(Path.Combine(server.ProjectDir!, "Server.cs"), @"
using Net.Leksi.RACWebApp.Common;

public class Server: IServer
{
     public void Run()
     {
         var builder = WebApplication.CreateBuilder();
         var app = builder.build();
         configure.Application(app);
         app.run();
     }
}
"
         );
````
- `public string Configuration { get; }` - configuration (e.g. `"Debug"` or `"Release"`). The default value is `"RAC"`.
- `public string? LibraryFile {get; }` - after compilation takes the value of the path to the assembly dll-file.
- `public string? ExeFile {get; }` - after compilation it takes the value of the path to the assembly exe-file if `OutputType` is equal to `Exe` or `WinExe`.
- `public bool IsVerbose { get; set; }` - if set to `true`, specifies that the output of `dotnet build ...` is printed to the console.
- `public Encoding LogEncoding { get; set; }` - if set to `true`, the `IsVerbose` property allows you to achieve readable characters displayed on the console. The default is `Encoding.UTF8`.
- `public bool IsTemporary { get; }` - indicates whether the project is temporary, that is, it will be deleted upon completion of work. A temporary project is created in a special temporary folder, all source files must be copied or written there before calling `Compile()`. The project will be temporary if the `ProjectDir` property is not specified in the parameters for calling `Create(...)`. Otherwise, the source files may be permanently stored in the folder pointed to by `ProjectDir`, but the project file and a number of other auxiliary files will be created automatically when compiling.
- `public static bool IsUnitTesting { get; set; }` - if `true`, indicates that
     + temporary projects are placed in a different folder than when set to `false`,
     + all old temporary projects are cleared unconditionally when creating the first project after running the test application,
     + cleaning of all old temporary projects is done in the same thread.
- `public string AdditionalDotnetOptions { get; set; }` - allows you to specify additional options `dotnet.exe build ...`.
- `public string NoWarn { get; set; }` - allows via ';' list the numbers of compiler warnings to be ignored during compilation.
- `public bool ThrowAtBuildWarnings { get; set; }` - indicates that if there are compiler warnings other than those listed in the `NoWarn` property, an exception should be thrown.
- `public string LastBuildLog { get;}` - the content of the output of the last call to `dotnet.exe build ...`.
- `public string PathToDotnetExe { get; }` - specifies the location of the `dotnet.exe` file. Required only if the `PATH` environment variable is not present.
- `public string BuildOutputLang { get; }` - specifies the output language of `dotnet.exe build ...`.
- `public string ProjectPath { get; }` - contains the value of the full path to the project file. The file itself may not yet exist or may not be up to date.
- `public Action<Project>? onProjectFileGenerated { get; set; }` - a delegate property that is called after the project file is generated. Only the property of the project for which the `Compile` method is called is called, but for all projects included by the `AddProject(Porject)` method that are an argument.

**Important**: The `TargetFramework`, `Configuration`, `IsVerbose` and `LogEncoding` properties override the corresponding properties of included projects specified with the `Project` class when compiled!

**Start:** ([Overview](Overview)) **Next:** ([ProjectOptions](ProjectOptions-en))