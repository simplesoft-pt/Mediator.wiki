Represented by the `IMediator` interface, this is the central component of this library. It adds support for sending commands, to broadcast events and to fetch query data while keeping your services completely decoupled. It also offers a pipeline for adding transversal behavior.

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

To send commands into their handlers, the mediator offers the following methods:

| Method | Description |
| --- | --- |
| `SendAsync<TCommand>` | sends an `ICommand` into its `ICommandHandler<TCommand>`. If the handler is not found, an `CommandHandlerNotFoundException` will be thrown |
| `SendAsync<TCommand,TResult>` | sends an `ICommand<TResult>` into its `ICommandHandler<TCommand,TResult>` and returns the action result. If the handler is not found, a `CommandHandlerNotFoundException` will be thrown |

Refer to the [command wiki](https://github.com/simplesoft-pt/Mediator/wiki/Commands) for more implementation details about commands and command handlers.

### Command Pipeline

The mediator supports the execution of pipelines when a command is sent, as shown by the following diagram:

<p align="center">
  <img src="https://raw.githubusercontent.com/simplesoft-pt/Mediator/master/resources/pipeline-commands.png" alt="command pipeline">
</p>

When a command is sent, the mediator will invoke all available instances of `IPipeline`, by the order they were registered, and then invoke the handler.

To know more details about how to intercept commands, please refer to the [command pipeline wiki](https://github.com/simplesoft-pt/Mediator/wiki/Middleware#commands).

## Events

To broadcast events into their handlers, the mediator offers the following method:

| Method | Description |
| --- | --- |
| `BroadcastAsync<TEvent>` | broadcasts an `IEvent` into a collection of `IEventHandler<TEvent>`. The handler collection may be empty, if no handlers for this event are known |

Refer to the [event wiki](https://github.com/simplesoft-pt/Mediator/wiki/Events) for more implementation details about events and event handlers.

### Event Lifecycle

The mediator supports the execution of pipelines when an event is broadcast, as shown by the following diagram:

<p align="center">
  <img src="https://raw.githubusercontent.com/simplesoft-pt/Mediator/master/resources/pipeline-events.png" alt="event pipeline">
</p>

When an event is broadcast, the mediator will invoke all available instances of `IPipeline`, by the order they were registered, and then invoke all known handlers in parallel.

To know more details about how to intercept events, please refer to the [event pipeline wiki](https://github.com/simplesoft-pt/Mediator/wiki/Middleware#events).

## Queries

To fetch query data from their handlers, the mediator offers the following methods:

| Method | Description |
| --- | --- |
| `FetchAsync<TQuery,TResult>` | fetches an `IQuery<TResult>` data from its `IQueryHandler<TQuery,TResult>` and returns the result. If the handler is not found, a `QueryHandlerNotFoundException` will be thrown |

Refer to the [query wiki](https://github.com/simplesoft-pt/Mediator/wiki/Queries) for more implementation details about queries and query handlers.

### Query Lifecycle

The mediator supports the execution of pipelines when a query is fetched, as shown by the following diagram:

<p align="center">
  <img src="https://raw.githubusercontent.com/simplesoft-pt/Mediator/master/resources/pipeline-queries.png" alt="query lifecycle">
</p>

When a query is fetched, the mediator will invoke all available instances of `IPipeline`, by the order they were registered, and then invoke the handler.

To know more details about how to intercept queries, please refer to the [query pipeline wiki](https://github.com/simplesoft-pt/Mediator/wiki/Middleware#queries).
