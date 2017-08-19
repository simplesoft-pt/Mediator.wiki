# Mediator
Small .NET library that helps with the implementation of mediator pattern.

Using a mediator instance, publish commands and broadcast events to their respective generic handlers.

## Installation
The library is available via [NuGet](https://www.nuget.org/packages?q=SimpleSoft.Mediator) packages:

| NuGet | Description |
| --- | --- |
| [SimpleSoft.Mediator.Abstractions](https://www.nuget.org/packages/SimpleSoft.Mediator.Abstractions/) | interfaces and abstract implementations for commands, events, handlers, middleware and mediator |
| [SimpleSoft.Mediator](https://www.nuget.org/packages/SimpleSoft.Mediator/) | implementation of the mediator pattern. Typically is only known by the main project (eg. dependency injection container) |

### Package Manager
```powershell
Install-Package SimpleSoft.Mediator.Abstractions
Install-Package SimpleSoft.Mediator
```

### .NET CLI
```powershell
dotnet add package SimpleSoft.Mediator.Abstractions
dotnet add package SimpleSoft.Mediator
```
## Compatibility
This library is compatible with the folowing frameworks:

* .NET Framework 4.5;
* .NET Standard 1.1;
* .NET Core 5.0

## Documentation
Check the rest of the documentation for more details:
* [Commands](https://github.com/simplesoft-pt/Mediator/wiki/Commands);
* [Events](https://github.com/simplesoft-pt/Mediator/wiki/Events);
* [Queries](https://github.com/simplesoft-pt/Mediator/wiki/Queries);
* [Middleware](https://github.com/simplesoft-pt/Mediator/wiki/Middleware);
* [Mediator](https://github.com/simplesoft-pt/Mediator/wiki/Mediator);
* [Dependency Injection](https://github.com/simplesoft-pt/Mediator/wiki/Dependency-Injection);

## Examples
Usage examples of the mediator:
* [Working examples](https://github.com/simplesoft-pt/Mediator/tree/master/work/);
* [Unit tests](https://github.com/simplesoft-pt/Mediator/tree/master/test/);


