Welcome to the build wiki!

# .NET Core 2.1 simple Dependency Injection micro framework

## Features

* Declarative metadata attribute driven initialization
* Lazy type resolution and initialization
* Circular references detection
* Singleton initialization
* Automated and manual type registration
* Type aliases
* External assembly types

The goal of development of this framework is build automation of complex types.

Build can use declarative approach to define dependencies between types and their requirememts.

Constructor injection uses type resolution to resolve devendencies

## Examples

### Simple load of type registered as default interface implementation from the external assembly

`
[Dependency(typeof(IA))]
public class A1: IA
{
}
`

`
//building external types

//Lib1 depends on Api and Build type resolution
Assembly lib1 = Assembly.LoadFrom("Lib1.dll");
Assembly lib2 = Assembly.LoadFrom("Lib2.dll");

Container container = new Container();
container.RegisterAssemblyTypes(lib1);
container.RegisterAssemblyTypes(lib2);

// Loads A1 type registered as an interface IA default implementation
IA a = container.CreateInstance<IA>();
`

[Dependency injection in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-2.1)

[Inversion of Control Containers and the Dependency Injection pattern](https://www.martinfowler.com/articles/injection.html)