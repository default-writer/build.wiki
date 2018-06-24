Welcome to the build wiki!

# Web

[build](https://build.experimentalcommunity.org)

# .NET Core 2.1 Dependency Injection framework

[![CircleCI](https://img.shields.io/circleci/project/github/hack2root/build.svg)](https://circleci.com/gh/hack2root/build)
[![Travis](https://img.shields.io/travis/hack2root/build/master.svg)](https://travis-ci.org/hack2root/build)
[![NuGet version](https://img.shields.io/nuget/v/dependency_injection_build.svg)](https://www.nuget.org/packages/dependency_injection_build)
[![NuGet downloads](https://img.shields.io/nuget/dt/dependency_injection_build.svg)](https://www.nuget.org/packages/dependency_injection_build)

## Examples

- [ASP.NET Core Middleware Extensibility Sample](https://github.com/hack2root/build/tree/master/aspnetcore/fundamentals/middleware/extensibility-third-party-container-build/sample/)

## Community

[#slack](https://join.slack.com/t/build-core/signup)
[#trello](https://trello.com/b/uv5QQOg7/build-slack)

## Repository

[build](https://github.com/hack2root/build)
[gitlab](https://gitlab.com/hack2root/build)

## Latest changes
* Automatic parameters cleanup
* Registered ValueType instantiation
* RuntimeAliasedTypes,RuntimeNonAliasedTypes,RuntimeTypes & RuntimeTypeAliases properties
* Reset() function
* Removed public type specificator requirement
* Automatic type resolution (type dependency resoution)
* Parameterless default constructor instantiation with parameters injection
* Elimination of overlapped attribute specificators (removes violation of the SOLID principles)
* Circular references detection phase moved to type registration rather instantiation
* Automatic type resolution for all supported types if used in type instantiation
* Pure type instantiation as descriptive string with particular constructor and passing corresponding parameters

## Features
* Declarative metadata attribute driven initialization
* Lazy type resolution and initialization (supports pure dependency decoupling anti-pattern)
* Circular references detection
* Singleton initialization
* Automated and manual type registration
* Type aliases
* External assembly types

# Goal
The goal of development of this framework is to build automation of complex types. [Build](https://hack2root.github.com/build) can use declarative approach to define dependencies between types and their requirememts. Constructor injection uses type resolution to resolve type devendencies

# Examples

## Create instance with parameters

Usage:
```c#
var commonPersonContainer = new Container();
commonPersonContainer.RegisterType<SqlDataRepository>();
commonPersonContainer.RegisterType<ServiceDataRepository>();
var sql = new SqlDataRepository();
var srv1 = (ServiceDataRepository)commonPersonContainer.CreateInstance(
  "some.ns.ServiceDataRepository(some.ns.SqlDataRepository)", sql);
```

## Load simple types (not attributes specified)

Usage:
```c#
IContainer commonPersonContainer = new Container();
commonPersonContainer.RegisterType<SqlDataRepository>();
commonPersonContainer.RegisterType<ServiceDataRepository>();
var srv1 = commonPersonContainer.CreateInstance<ServiceDataRepository>();
```

### Classes

Definition:
```c#
public interface IPersonRepository
{
    Person GetPerson(int personId);
}

public class Person
{
    readonly IPersonRepository _personRepository;

    public Person(IPersonRepository personRepository)
    {
        _personRepository = personRepository;
    }
}

public class SqlDataRepository : IPersonRepository
{
    public SqlDataRepository()
    {
    }

    public Person GetPerson(int personId)
    {
        // get the data from SQL DB and return Person instance.
        return new Person(this);
    }
}

public class ServiceDataRepository : IPersonRepository
{
    public ServiceDataRepository(SqlDataRepository repository)
    {
        Repository = repository;
    }
    public IPersonRepository Repository { get; }
    public Person GetPerson(int personId)
    {
        // get the data from Web service and return Person instance.
        return new Person(this);
    }
}
```

## Links

[Dependency injection in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-2.1)

[Inversion of Control Containers and the Dependency Injection pattern](https://www.martinfowler.com/articles/injection.html)