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
| [SimpleSoft.Mediator](https://www.nuget.org/packages/simplesoft.mediator) | core implementation | [![NuGet](https://img.shields.io/nuget/vpre/simplesoft.mediator.svg)](https://www.nuget.org/packages/simplesoft.mediator) |
| [SimpleSoft.Mediator.Microsoft.Extensions](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions) | specialized methods and classes for the Microsoft dependency injection container and logging facades | [![NuGet](https://img.shields.io/nuget/vpre/simplesoft.mediator.microsoft.extensions.svg)](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions) |
| [SimpleSoft.Mediator.Microsoft.Extensions.EFCoreTransactionPipeline](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions.efcoretransactionpipeline) | mediator pipeline to enforce Entity Framework Core transactions | [![NuGet](https://img.shields.io/nuget/vpre/simplesoft.mediator.microsoft.extensions.efcoretransactionpipeline.svg)](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions.efcoretransactionpipeline) |
| [SimpleSoft.Mediator.Microsoft.Extensions.LoggingPipeline](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions.loggingpipeline) | pipeline that serializes commands, queries, events and results into the logging | [![NuGet](https://img.shields.io/nuget/vpre/simplesoft.mediator.microsoft.extensions.loggingpipeline.svg)](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions.loggingpipeline) |
| [SimpleSoft.Mediator.Microsoft.Extensions.ValidationPipeline](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions.validationpipeline) | pipeline that enforces validation into commands, queries and events before entering the handlers by using `FluentValidation` | [![NuGet](https://img.shields.io/nuget/vpre/simplesoft.mediator.microsoft.extensions.validationpipeline.svg)](https://www.nuget.org/packages/simplesoft.mediator.microsoft.extensions.validationpipeline) |

### Package Manager
```powershell
Install-Package SimpleSoft.Mediator.Abstractions
Install-Package SimpleSoft.Mediator
Install-Package SimpleSoft.Mediator.Microsoft.Extensions
Install-Package SimpleSoft.Mediator.Microsoft.Extensions.EFCoreTransactionPipeline
Install-Package SimpleSoft.Mediator.Microsoft.Extensions.LoggingPipeline
Install-Package SimpleSoft.Mediator.Microsoft.Extensions.ValidationPipeline
```

### .NET CLI
```powershell
dotnet add package SimpleSoft.Mediator.Abstractions
dotnet add package SimpleSoft.Mediator
dotnet add package SimpleSoft.Mediator.Microsoft.Extensions
dotnet add package SimpleSoft.Mediator.Microsoft.Extensions.EFCoreTransactionPipeline
dotnet add package SimpleSoft.Mediator.Microsoft.Extensions.LoggingPipeline
dotnet add package SimpleSoft.Mediator.Microsoft.Extensions.ValidationPipeline
```
## Compatibility
This library is compatible with the following frameworks:

* `SimpleSoft.Mediator.Abstractions`
  * .NET Framework 4.0+;
  * .NET Standard 1.0+;
* `SimpleSoft.Mediator`
  * .NET Framework 4.0+;
  * .NET Standard 1.0+;
* `SimpleSoft.Mediator.Microsoft.Extensions`
  * .NET Standard 1.1+;
* `SimpleSoft.Mediator.Microsoft.Extensions.EFCoreTransactionPipeline`
  * .NET Standard 1.3+;
* `SimpleSoft.Mediator.Microsoft.Extensions.LoggingPipeline`
  * .NET Standard 1.1+;
* `SimpleSoft.Mediator.Microsoft.Extensions.ValidationPipeline`
  * .NET Standard 1.1+;

## Examples
Usage examples of the mediator:
* [Working examples](https://github.com/simplesoft-pt/Mediator/tree/master/work/);
* [Unit tests](https://github.com/simplesoft-pt/Mediator/tree/master/test/);


