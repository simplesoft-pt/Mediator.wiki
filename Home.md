# Mediator
Small .NET library that helps with the implementation of mediator pattern for commands, events and queries.

Using a mediator instance, send commands, broadcast events and fetch queries from their respective generic handlers.

## Documentation
Check the rest of the documentation for more details:
* [Mediator](https://github.com/simplesoft-pt/Mediator/wiki/Mediator) - mediator concepts and how to use it;
* [Commands](https://github.com/simplesoft-pt/Mediator/wiki/Commands) - commands, command handlers and how send works;
* [Events](https://github.com/simplesoft-pt/Mediator/wiki/Events) - events, event handlers and how broadcast works;
* [Queries](https://github.com/simplesoft-pt/Mediator/wiki/Queries) - queries, query handlers and how fetch works;
* [Middleware](https://github.com/simplesoft-pt/Mediator/wiki/Middleware) - explanation about the command, event and query pipeline;
* [Configuration](https://github.com/simplesoft-pt/Mediator/wiki/Configuration) (and Dependency Injection) - how core instances behave and how can they be configured in a dependency injection container;
* [Logging](https://github.com/simplesoft-pt/Mediator/wiki/Logging) - how to enable mediator logging via wrappers or middleware;

## Installation
The library is available via [NuGet](https://www.nuget.org/packages?q=SimpleSoft.Mediator) packages:

| NuGet | Description | Version |
| --- | --- | --- |
| [SimpleSoft.Mediator.Abstractions](https://www.nuget.org/packages/simplesoft.mediator.abstractions) | interfaces and abstract implementations (commands, events, queries, mediator, ...) | [![NuGet](https://img.shields.io/nuget/vpre/simplesoft.mediator.abstractions.svg)](https://www.nuget.org/packages/simplesoft.mediator.abstractions) |
| [SimpleSoft.Mediator](https://www.nuget.org/packages/simplesoft.mediator) | library implementation that typically is only known by the main project (eg. dependency injection container) | [![NuGet](https://img.shields.io/nuget/vpre/simplesoft.mediator.svg)](https://www.nuget.org/packages/simplesoft.mediator) |
| [SimpleSoft.Mediator.Microsoft.Extensions.DependencyInjection](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions.dependencyinjection) | specialized methods and classes for the container `Microsoft.Extensions.DependencyInjection` | [![NuGet](https://img.shields.io/nuget/vpre/simplesoft.mediator.microsoft.extensions.dependencyinjection.svg)](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions.dependencyinjection) |
| [SimpleSoft.Mediator.Microsoft.Extensions.Logging](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions.logging) | implementation wrappers that support logging using `Microsoft.Extensions.Logging` interfaces | [![NuGet](https://img.shields.io/nuget/vpre/simplesoft.mediator.microsoft.extensions.logging.svg)](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions.logging) |

### Package Manager
```powershell
Install-Package SimpleSoft.Mediator.Abstractions
Install-Package SimpleSoft.Mediator
Install-Package SimpleSoft.Mediator.Microsoft.Extensions.DependencyInjection
Install-Package SimpleSoft.Mediator.Microsoft.Extensions.Logging
```

### .NET CLI
```powershell
dotnet add package SimpleSoft.Mediator.Abstractions
dotnet add package SimpleSoft.Mediator
dotnet add package SimpleSoft.Mediator.Microsoft.Extensions.DependencyInjection
dotnet add package SimpleSoft.Mediator.Microsoft.Extensions.Logging
```
## Compatibility
This library is compatible with the following frameworks:

* `SimpleSoft.Mediator.Abstractions`
  * .NET Standard 1.0;
* `SimpleSoft.Mediator`
  * .NET Standard 1.0;
* `SimpleSoft.Mediator.Microsoft.Extensions.DependencyInjection`
  * .NET Standard 1.0;
* `SimpleSoft.Mediator.Microsoft.Extensions.Logging`
  * .NET Standard 1.1;

## Examples
Usage examples of the mediator:
* [Working examples](https://github.com/simplesoft-pt/Mediator/tree/master/work/);
* [Unit tests](https://github.com/simplesoft-pt/Mediator/tree/master/test/);


