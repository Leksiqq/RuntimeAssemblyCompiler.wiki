**Attention!** _This article, as well as this announcement, are automatically translated from Russian_.

The **Net.Leksi.RuntimeAssemblyCompiler** library allows you to compile and load assemblies while your application is running. This may be useful for testing.

All classes are contained in the `Net.Leksi.RuntimeAssemblyCompiler` namespace.

[Project](Project2-en) - the main class that does all the work of configuring and compiling projects.

[ProjectOptions](ProjectOptions2-en) - sets the project configuration.

[OutputType](OutputType2-en) - an enumeration whose elements correspond to the values of the property of the same name in the project file.

**Important:** the **.NET SDK** must be installed to work with the library!

It is also proposed to familiarize yourself with the demonstration projects:
- [Demo:WebApp](Demo-WebApp2) - "Hello world" is a web application that is generated at runtime.
- [Demo:UnitTesting](Demo-UnitTesting2) - a test set of projects that is used to test the library itself.

Sources are [here](../tree/master)

NuGet package: [Net.Leksi.RuntimeAssemblyCompiler](https://www.nuget.org/packages/Net.Leksi.RuntimeAssemblyCompiler/)

**Next:** ([Project](Project2-en))