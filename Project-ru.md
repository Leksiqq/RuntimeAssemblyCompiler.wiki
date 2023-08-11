# Класс Project 

Основной класс, выполняющий всю работу по конфигурации и компиляции проектов. Реализует интерфейс `System.IDisposable`.

### Методы

- `public static Project Create(ProjectOptions options)` - создаёт экземпляр класса `Project` с неизменяемыми в дальнейшем свойствами, значения которых переданы в свойствах параметра `options`.
- `public void AddProject(Project project)` - добавляет ссылку на другой проект `project`, создаваемый или изменяемый во время исполнения.
- `public void AddProject(string path)` - добавляет ссылку на другой проект, не изменяемый во время исполнения. Параметр `path` указывает на файл `.csproj`.
- `public void AddPackage(string name, string version, string? source = null)` - добавляет ссылку на NuGet-пакет с именем `name`, версией `version` и с возможным указанием имточника `source`.
- `public void AddPackage(Project project)` - добавляет ссылку на NuGet-пакет, создаваемый во время исполнения другим проектом `project`.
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
        File.WriteAllText(Path.Combine(config.SourceDirectory, "Configure.cs"), @"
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
        File.WriteAllText(Path.Combine(config.SourceDirectory, "Hello.txt"), @"
Hello World!
");
        config.AddContent("Hello.txt");
...
````
то есть `Path.Combine(Path.GetDirectoryName(Assembly.GetAssembly(typeof(Configure)).Location), "Hello.txt")`, а не `"Hello.txt"` 
- `public void Compile()` - Компилирует проект. Отдельная компиляция проектов, добавленных с помощью `AddProject(...)` не нужна, так эти зависимости учитываются при компиляции. "Физически" это обёртка для вызова `dotnet build ...`. 
- `public string? GetLibraryFile(Project project)` - после завершения `Compile()` возвращает абсолютный путь к сборке, проект которой бал ранее добавлен вызовом `AddProject(Project project)`.
- `public string? GetLibraryFile(string path)` - после завершения `Compile()` возвращает абсолютный путь к сборке, проект которой бал ранее добавлен вызовом `AddProject(string path)`.
- `public void Dispose()` - реализует соответствующий метод интерфейса `System.IDisposable`. Помечает временные папки готовыми к удалению, но само удаление происходит в следующий раз, так как загружены сборки и их файлы не удалить.

**Начало:** ([Обзор](Обзор)) **Дальше:** ([ProjectOptions](ProjectOptions-ru))