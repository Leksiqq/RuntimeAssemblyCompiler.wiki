# Класс ProjectOptions

Набор свойств для создания проекта.

### Свойства

- `public string? Name { get; set; }` - часть полного имени файла проекта и результирующей сборки.
- `public string? Namespace { get; set; }` - часть полного имени файла проекта и результирующей сборки.
- `public string? FullName { get; set; }`- полное имя файла проекта и результирующей сборки.
   
   Задаётся либо `FullName`, либо `Name` и `Namespace` (`Namespace` при этом может отсуствовать). 

- `public string? Sdk { get; set; }` - значение атрибута Sdk. Если не задано, создаётся проект `Microsoft.NET.Sdk`.
- `public string? TargetFramework { get; set; }` - значение свойства проекта TargetFramework. Если не задано, создаётся проект для `$"net{Environment.Version.Major}.{Environment.Version.Minor}"`.
- `public string? ProjectDir { get; set; }` - папка, содержащая файл проекта. Если задано, то может содержать исходные файлы, в противном случае проект создаётся как временный, и все исходные файлы нужно в него копировать или создавать, а после завершения работы приложения они будут удалены.
- `public OutputType? OutputType { get; set; }` - значение свойства проекта OutputType. Если не задано, создаётся проект Library.
- `public bool? GeneratePackage { get; set; }` - указывает, создавать ли пакет NuGet во время компиляции. В случае true создаётся пакет с именем `FullName` и версией `1.0.0`: $"{FullName}.1.0.0.nupkg". По умолчанию имеет значение `false`.
- `public string? PathToDotnetExe { get; set; }` - расположение файла `dotnet.exe`.  Требуется указывать только в случае отсутствия в переменной среды `PATH`.
- `public string? BuildOutputLang { get; set; }` - указывает язык вывода `dotnet.exe build ...`. Задаётся либо двухсимвольным кодом языка, либо кодом локали ([двухсимвольный код языка]-[двухсимвольный код страны]). По умолчанию используется текущая локаль Windows.
- `public string? Configuration { get; set; }` - значение конфигурации (например, `"Debug"` или `"Release"`). По умолчанию имеет значение `"RAC"`.


**Раньше:** ([Project](Project-ru)) **Начало:** ([Обзор](Обзор)) **Дальше:** ([OutputType](OutputType-ru))
