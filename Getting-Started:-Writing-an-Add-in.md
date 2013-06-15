This guide will demonstrate how to write a basic add-in.

### Create a New Project

In Visual Studio or MonoDevelop, create a new .NET 4.0 Class Library project.
![Creating a Project](images/creating_project.png)

### Reference Assemblies

In order to write an add-in, you will need to reference two assemblies:
* `Mono.Addins.dll` - this is the framework that Pinta uses to support add-ins.
* `Pinta.Core.dll` - this provides access to Pinta's API.

There are several other assemblies that you may want to reference:
* `gdk-sharp.dll`
* `glib-sharp.dll`
* `gtk-sharp.dll`
* `Mono.Cairo.dll`