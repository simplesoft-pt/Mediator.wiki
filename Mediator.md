Represented by the `IMediator` interface, this is the central component of this library. It adds support for publishing commands, to broadcast events and to fetch query data while keeping your services completely decoupled. It also offers a middleware pipeline for adding transversal behavior.

Explanation per type:
* [Commands](https://github.com/simplesoft-pt/Mediator/wiki/Mediator#commands)
* [Events](https://github.com/simplesoft-pt/Mediator/wiki/Mediator#events)
* [Queries](https://github.com/simplesoft-pt/Mediator/wiki/Mediator#queries)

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
| `PublishAsync<TCommand>` | publishes an `ICommand` into its `ICommandHandler<TCommand>`. If the handler is not found, an `CommandHandlerNotFoundException` will be thrown |
| `PublishAsync<TCommand,TResult>` | publishes an `ICommand<TResult>` into its `ICommandHandler<TCommand,TResult>` and returns the action result. If the handler is not found, a `CommandHandlerNotFoundException` will be thrown |

Refer to the [command wiki](https://github.com/simplesoft-pt/Mediator/wiki/Commands) for more implementation details about commands and command handlers.

### Command Lifecycle

The mediator has a support for command middleware, which work as a flow pipeline when a command in published, as shown by the following diagram:

<p align="center">
  <img src="https://raw.githubusercontent.com/simplesoft-pt/Mediator/master/resources/lifecycle-commands.png" alt="command lifecycle" width="144">
</p>

When a command is published, the mediator will invoke all available instances of `ICommandMiddleware` and then invoke the handler.

To know more details about how to intercept commands, please refer to the [command middleware wiki](https://github.com/simplesoft-pt/Mediator/wiki/Middleware#commands).

## Events

To broadcast events into their handlers, the mediator offers the following method:

| Method | Description |
| --- | --- |
| `BroadcastAsync<TEvent>` | publishes an `IEvent` into a collection of `IEventHandler<TEvent>`. The handler collection may be empty, if no handlers for this event are known |

Refer to the [event wiki](https://github.com/simplesoft-pt/Mediator/wiki/Events) for more implementation details about events and event handlers.

### Event Lifecycle

The mediator has a support for event middleware, which work as a flow pipeline when an event is broadcast, as shown by the following diagram:

<p align="center">
  <img src="https://raw.githubusercontent.com/simplesoft-pt/Mediator/master/resources/lifecycle-events.png" alt="event lifecycle" width="288">
</p>

When an event is broadcast, the mediator will invoke all available instances of `IEventMiddleware` and then invoke the collection of handlers.

To know more details about how to intercept events, please refer to the [event middleware wiki](https://github.com/simplesoft-pt/Mediator/wiki/Middleware#events).

## Queries

To fetch query data from their handlers, the mediator offers the following methods:

| Method | Description |
| --- | --- |
| `FetchAsync<TQuery,TResult>` | fetches an `IQuery<TResult>` data from its `IQueryHandler<TQuery,TResult>` and returns the result. If the handler is not found, a `QueryHandlerNotFoundException` will be thrown |

Refer to the [query wiki](https://github.com/simplesoft-pt/Mediator/wiki/Queries) for more implementation details about queries and query handlers.

### Query Lifecycle

The mediator has a support for query middleware, which work as a flow pipeline when a query is fetched, as shown by the following diagram:

<p align="center">
  <img src="https://raw.githubusercontent.com/simplesoft-pt/Mediator/master/resources/lifecycle-queries.png" alt="query lifecycle" width="144">
</p>

When a query is fetched, the mediator will invoke all available instances of `IQueryMiddleware` and then invoke the handler.

To know more details about how to intercept queries, please refer to the [query middleware wiki](https://github.com/simplesoft-pt/Mediator/wiki/Middleware#queries).
