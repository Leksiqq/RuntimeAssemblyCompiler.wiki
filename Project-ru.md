# Класс Project 

Основной класс, выполняющий всю работу по конфигурации и компиляции проектов. Реализует интерфейс `System.IDisposable`.
### События

- `public event MissedTypeEventHandler? MissedType;` - происходит при возникновении ошибки компиляции `CS0246` не найден тип, если нужная библиотека не смогла быть найдена в контексте. Вызывается делегат [MissedTypeEventHandler](MissedTypeEventHandler-ru) с аргументом типа [MissedTypeEventArgs](MissedTypeEventArgs-ru) для проекта, в котором произошла ошибка компиляции, а затем, если искомая библиотека не была предоставлена, для корневого проекта.

### Методы

- `public static Project Create(ProjectOptions options)` - создаёт экземпляр класса `Project` с неизменяемыми в дальнейшем свойствами, значения которых переданы в свойствах параметра `options`.
- `public void AddProject(Project project)` - добавляет ссылку на другой проект `project`, создаваемый или изменяемый во время исполнения. 
- `public void AddProject(string path)` - добавляет ссылку на другой проект, не изменяемый во время исполнения. Параметр `path` указывает на файл `.csproj`.
- `public void AddPackage(string name, string version, string? source = null)` - добавляет ссылку на NuGet-пакет с именем `name`, версией `version` и с возможным указанием источника `source`.
- `public void AddPackage(Project project)` - добавляет ссылку на NuGet-пакет, создаваемый во время исполнения другим проектом `project`. К моменту вызова `Compile()` добавляемый пакет уже должен быть создан, то есть `project.Compile()` уже должен быть вызван.
- `public void AddReference(string path)` - добавляет ссылку на библиотеку (.dll, .exe).
- `public void AddContent(string path)` - добавляет ссылку на файл, копируемый при компиляции в выходную папку.
**Важно:** при обращении к такому файлу нужно использовать абсолютный путь! Например:
````
...
        using Project config = Project.Create(new ProjectOptions
        {
            Name = "Config",
            Sdk = "Microsoft.NET.Sdk.Web",
            TargetFramework = "net6.0-windows7.0",
        });
        File.WriteAllText(Path.Combine(config.ProjectDir, "Configure.cs"), @"
using System.Reflection;

public static class Configure
{
    public static void Application(WebApplication app)
    {
        app.Run(
            async context =>  await context.Response.WriteAsync(
                File.ReadAllText(
                    Path.Combine(
                        Path.GetDirectoryName(
                            Assembly.GetAssembly(typeof(Configure)).Location
                        ), 
                        ""Hello.txt""
                    )
                )
            )
        );
    }

}
");
        File.WriteAllText(Path.Combine(config.ProjectDir, "Hello.txt"), @"
Hello World!
");
        config.AddContent("Hello.txt");
...
````
то есть `Path.Combine(Path.GetDirectoryName(Assembly.GetAssembly(typeof(Configure)).Location), "Hello.txt")`, а не `"Hello.txt"` 
- `public bool ContainsReference(string path)` - проверяет была ли ссылка ранее добавлена соответствующим методом `Add...()`.
- `public bool ContainsContent(string path)` - проверяет была ли ссылка ранее добавлена соответствующим методом `Add...()`.
- `public bool ContainsProject(string path)` - проверяет была ли ссылка ранее добавлена соответствующим методом `Add...()`.
- `public bool ContainsProject(Project project)` - проверяет была ли ссылка ранее добавлена соответствующим методом `Add...()`.
- `public bool ContainsPackage(string name)` - проверяет была ли ссылка ранее добавлена соответствующим методом `Add...()`.
- `public bool ContainsPackage(Project project)` - проверяет была ли ссылка ранее добавлена соответствующим методом `Add...()`.
- `public void Define(string symbol)` - определяет символ для условной компиляции.
- `public void Undef(string symbol)` - удаляет символ для условной компиляции.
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
- `public void Compile()` - компилирует проект. Отдельная компиляция проектов, добавленных с помощью `AddProject(...)` не нужна, так эти зависимости учитываются при компиляции. "Физически" это обёртка для вызова `dotnet build ...`. 
- `public string? GetLibraryFile(Project project)` - после завершения `Compile()` возвращает абсолютный путь к сборке, проект которой бал ранее добавлен вызовом `AddProject(Project project)`.
- `public string? GetLibraryFile(string path)` - после завершения `Compile()` возвращает абсолютный путь к сборке, проект которой был ранее добавлен вызовом `AddProject(string path)`, либо к сборке из любого связанного проекта по имени (с расширением или без).
- `public string? GetPackageFile(Project project)` - после завершения `Compile()` возвращает абсолютный путь к файлу пакета nuget, если проект был помечен, как пакующийся.
- `public void Dispose()` - реализует соответствующий метод интерфейса `System.IDisposable`. Помечает временные папки готовыми к удалению, но само удаление происходит в следующий раз, так как загружены сборки и их файлы не удалить.

### Свойства

- `public string Sdk { get; }` - значение атрибута `Sdk`. Если не задано при создании, имеет значение `Microsoft.NET.Sdk`.
- `public string Name { get; }` - часть полного имени файла проекта и результирующей сборки.
- `public string Namespace { get; }` - часть полного имени файла проекта и результирующей сборки.
- `public string FullName { get; }` - полное имя файла проекта и результирующей сборки.
- `public string? TargetFramework { get; }` - значение свойства проекта `TargetFramework`. Если не задано при создании, имеет значение `$"net{Environment.Version.Major}.{Environment.Version.Minor}"`.
- `public OutputType OutputType { get; }` - значение свойства проекта `OutputType`. Если не задано при создании, имеет значение `Library`.
- `public bool GeneratePackage { get; }` - указывает, создавать ли пакет NuGet во время компиляции. В случае `true` создаётся пакет с именем `FullName` и версией `1.0.0`: `$"{FullName}.1.0.0.nupkg"`. Если не задано при создании, имеет значение `false`.
- `public string ProjectDir { get; }` - папка, содержащая файл проекта. В эту папку записываются исходные файлы:
````
        using Project server = Project.Create(new ProjectOptions
        {
            Name = "Server",
            Sdk = "Microsoft.NET.Sdk.Web",
            TargetFramework = "net6.0-windows7.0",
        });
        File.WriteAllText(Path.Combine(server.ProjectDir!, "Server.cs"), @"
using Net.Leksi.RACWebApp.Common;

public class Server: IServer
{
    public void Run()
    {
        var builder = WebApplication.CreateBuilder();
        var app = builder.Build();
        Configure.Application(app);
        app.Run();
    }
}
"
        );
````
- `public string Configuration { get; }` - значение конфигурации (например, `"Debug"` или `"Release"`). По умолчанию имеет значение `"RAC"`.
- `public string? LibraryFile { get; }` - после компиляции принимает значение пути к dll-файлу сборки. 
- `public string? ExeFile { get; }` - после компиляции принимает значение пути к exe-файлу сборки, если `OutputType` равен `Exe` или `WinExe`.
- `public bool IsVerbose { get; set; }` - в случае значения `true` указывает, что вывод `dotnet build ...` выводится на консоль.
- `public Encoding LogEncoding { get; set; }` - в случае значения `true` свойства `IsVerbose` позволяет добиться читаемых символов, выводимых на консоль. По умолчанию `Encoding.UTF8`.
- `public bool IsTemporary { get; }` - указывает, является ли проект временным, то есть будет удалён по завершении работы. Временный проект создаётся в специальной временной папке, все исходные файлы должны быть туда скопированы или записаны перед вызовом `Compile()`. Проект будет временным, если в параметрах для вызова `Create(...)` не указано свойство `ProjectDir`. В противном случае исходные файлы могут постоянно храниться в папке, на которую указывает `ProjectDir`, но файл проекта и ряд других вспомогательных файлов будут создаваться автоматически при компиляции.
- `public static bool IsUnitTesting { get; set; }` - в случае значения `true` указывает, что 
    + временные проекты размещаются в другой папке, чем при значении `false`,
    + очистка всех старых временных проектов производится безусловно при создании первого проекта после запуска тестового приложения,
    + очистка всех старых временных проектов производится в том же потоке.
- `public string AdditionalDotnetOptions { get; set; }` - позволяет указывать дополнительные опции `dotnet.exe build ...`.
- `public string NoWarn { get; set; }` - позволяет через ';' перечислить номера предупреждений компилятора, которые нужно проигнорировать при компиляции.
- `public bool ThrowAtBuildWarnings { get; set; }` - указывает, что при наличии предупреждений компилятора, кроме перечисленных в свойстве `NoWarn`, следует выбрасывать исключение.
- `public string LastBuildLog { get;}` - содержимое вывода последнего вызова `dotnet.exe build ...`.
- `public string PathToDotnetExe { get; }` - указывает расположение файла `dotnet.exe`. Требуется только в случае отсутствия в переменной среды `PATH`.
- `public string BuildOutputLang { get; }` - указывает язык вывода `dotnet.exe build ...`.
- `public string ProjectPath { get; }` - содержит значение полного пути к файлу проекта. Сам файл может ещё не существовать или не быть актуальным. 
- `public Action<Project>? OnProjectFileGenerated { get; set; }` - свойство-делегат который вызывается после генерации файла проекта. Вызывается только свойство проекта, для которого вызван метод `Compile`, но для всех включенных методом `AddProject(Porject)` проектов, которые являются аргументом.

**Важно**: Свойства `TargetFramework`, `Configuration`, `IsVerbose` и `LogEncoding` при компиляции переписывают соответствующие свойства включённых проектов, заданных с помощью класса `Project`!

**Начало:** ([Обзор](Обзор)) **Дальше:** ([ProjectOptions](ProjectOptions-ru))