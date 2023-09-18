# Класс MissedTypeEventArgs 
Аргумент обработчика события [Project](Project-ru).MissedType.
### Свойства

- `public string MissedTypeName { get; }` - имя не найденного типа, как оно встретилось в исходном файле (обычно без пространства имён).
- `public Project Project { get; }` - проект, в котором встретилась данная ошибка.
- `public Assembly? Assembly { get; set; }` - свойство, которому подписчик может присвоить соответствующую сборку.

**Раньше:** ([OutputType](OutputType-ru)) **Начало:** ([Обзор](Обзор)) **Дальше:** ([MissedTypeEventHandler](MissedTypeEventHandler-ru))