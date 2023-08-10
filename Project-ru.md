# Класс Project 

Основной класс, выполняющий всю работу по конфигурации и компиляции проектов. Реализует интерфейс `System.IDisposable`.

### Методы

- `public static Project Create(ProjectOptions options)` - создаёт экземпляр класса `Project` с неизменяемыми в дальнейшем свойствами, значения которых переданы в свойствах параметра `options`.
- `public void AddProject(Project project)` - добавляет ссылку на другой проект `project`, создаваемый или изменяемый во время исполнения.
- `public void AddProject(string path)` - добавляет ссылку на другой проект, не изменяемый во время исполнения. Параметр `path` указывает на файл `.csproj`.
- `public void AddPackage(string name, string version, string? source = null)` - добавляет ссылку на NuGet-пакет с именем `name`, версией `version` и с возможным указанием имточника `source`.
- `public void AddPackage(Project project)` - добавляет ссылку на NuGet-пакет, создаваемый во время исполнения другим проектом `project`.

**Начало:** ([Обзор](Обзор)) **Дальше:** ([ProjectOptions](ProjectOptions-ru))