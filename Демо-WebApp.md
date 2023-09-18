# Демо: WebApp

Исходники лежат [здесь](../tree/master/Demo/RACWebApp).

Запускать нужно проект `Starter`.

Приложение демонстрирует создание во время исполнения двух временных проектов: "Server" и "Config". Ссылка на "Config" добавляется в "Server". Также в "Server" добавляется ссылка на NuGet-пакет `Net.Leksi.RACWebApp.Common`, который находится в репозитории. В проект "Config" добавляется текстовый файл "Hello.txt". Проект "Server" компилируется и вызывается его метод `Run()`, который запускает веб-приложение.

Приложение является консольным, а проект "Server" имеет свойство `IsVerbose = true`, поэтому выводятся сообщения приложения `dotnet`:

![2023-08-11_21-33-35](https://github.com/Leksiqq/RuntimeAssemblyCompiler/assets/103742789/ef420cda-e600-4fdc-9c79-84be24fa3533)

А браузер выводит результат запроса:

![2023-08-11_21-35-48](https://github.com/Leksiqq/RuntimeAssemblyCompiler/assets/103742789/d9c9b5ac-d775-47c6-a908-1cdd5622dde3)

**Важно**: первым следует скомпилировать проект Common!



**Раньше:** ([MissedTypeEventHandler](MissedTypeEventHandler-ru)) **Начало:** ([Обзор](Обзор)) **Дальше:** ([Демо:UnitTesting](Демо-UnitTesting))
