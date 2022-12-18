
**C# vs .NET**
C# is a programing language
.NET is a framework for building application on Windows


## **.NET Framework**
It consist of two components
1. **CLR** - called as Common Language Runtime, like JRE in Java, is an application sitting in the memory to translate intermediatory code into machine code. This translation process is called Just-in-time(JIT) Compilation. So using this we don't need to worry about compilating a code into native code for different machine. if machine has CLR it will automatically compile into its native code.

2. **Framework Class Library (FCL)** It is a standard library that is a collection of thousands of classes and used to build an application.

3. **Core Languages** (WinForms, ASP.NET, and ADO.NET)

4. **Other Modules** (WCF, WPF, WF, Card Space, LINQ, Entity Framework, Parallel LINQ, Task Parallel Library, etc.)

## Architecture of .NET Application
A .NET application is build of classes. These application collaborate and give you a desired functionality

* **Class** - a container that has data(also called as attributed) and functions(also called as method). Each class is responsible for a piece of functionality.
* **Data/Attribute** represent state of application.
* **Function/Methods** are behavior. They execute code and do things for us.
* **Namespace** used to wrap or scope classes under a name. It is a container of related classes.
* **Assembly **(DLL or EXE) is container for related namespaces. Physically it is a file on the disk. It is an executable or linkable.
* **Application** is built of one or multiple assemblies. This is an executable.

## Creating Console Applications
Open Visual Studio and go to New Project option. Then choose C#/Windows template and Console Application options. The name your project and set the location. Also choose the solution name and Hit OK to create project.
