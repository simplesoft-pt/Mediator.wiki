Represented by the `IMediator` interface, this is the central component of this library. It adds support for publishing commands, to broadcast events and to fetch query data while keeping your services completely decoupled. It also offers a middleware pipeline for adding transversal behavior.

## Components

The following interfaces and classes are used to implement the mediator:

| Interface/Class | Description |
| --- | --- |
| `IMediator` | interface that exposes all the core functionality the mediator offers |
| `Mediator` | implementation of the `IMediator`. It also provides a middleware pipeline for adding transversal behavior |
| `IMediatorFactory` | interface used by the `Mediator` to build handlers and middleware instances or collections of instances |
| `DelegateMediatorFactory` | implementation of the `IMediatorFactory` that uses delegates to build the instances |

## Commands

To publish commands into their handlers, the mediator offers the following methods:

| Method | Description |
| --- | --- |
| `PublishAsync<TCommand>` | publishes an `ICommand` into its handler. If the handler is not found, an `CommandHandlerNotFoundException` will be thrown |
| `PublishAsync<TCommand,TResult>` | publishes an `ICommand<TResult>` into its handler, while returning the result. If the handler is not found, an `CommandHandlerNotFoundException` will be thrown |

Refer to the [command wiki](https://github.com/simplesoft-pt/Mediator/wiki/Commands) for more implementation details about commands and handlers.

### Command Lifecycle

The mediator has a support for command middleware, which work as a flow pipeline when a command in published, as shown by the following diagram:

<p align="center">
  <img src="https://raw.githubusercontent.com/simplesoft-pt/Mediator/master/resources/lifecycle-commands.png" alt="command lifecycle" width="144">
</p>

When a command is published, the mediator will invoke all available instances of `ICommandMiddleware` and then invoke the handler.

To know more details about how to intercept commands, please refer to the [command middleware wiki](https://github.com/simplesoft-pt/Mediator/wiki/Middleware#commands).
