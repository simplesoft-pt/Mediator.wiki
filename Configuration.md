The main objective of this library was to provide a simple mediator implementation that should be easy to use and configure. Using any dependency injection framework shouldn't be a problem because you don't even need decorators to add transversal behavior.

## NuGet dependencies

Because your business code probably only needs to know the mediator interfaces or helper abstract classes (`IMediator`, `ICommand`, `ICommandHandler<TCommand>`, and so on), you only need to reference the package [SimpleSoft.Mediator.Abstractions](https://www.nuget.org/packages/SimpleSoft.Mediator.Abstractions) for those projects. To use the mediator, then you must add a reference to [SimpleSoft.Mediator](https://www.nuget.org/packages/SimpleSoft.Mediator) in the project where you configure the dependency injection container and everything should work.

## Service configuration

The services can be configured in the following way, if using the provided implementations:

| Service | Lifetime | 
| --- | --- |
| `IMediator` | Singleton | 
| `IMediatorFactory` | Singleton | 


