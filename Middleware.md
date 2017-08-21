To enable the interception of commands, events and queries, the mediator supports specialized middleware classes, that will behave like a pipeline, passing the entity as a parameter to the next delegate, until it reaches the handler(s). At any time the middleware can change the mediator flow, by making a short-circuit, throw or ignore exceptions or even change the handler result, if applied.

The same behavior could be achieved using the decorator pattern over each handler, but that would require the support by the dependency injection provider or each handler extending from some base class.

## Components

The following interfaces and abstract classes are used to implement middleware instances:

| Interface/Class | Description |
| --- | --- |
| `ICommandMiddleware` | interface that enables the interception of commands before or after the publish to the handler |
| `IEventMiddleware` | interface that enables the interception of events before or after the broadcast to the handlers |
| `IQueryMiddleware` | interface that enables the interception of queries before or after the data being fetched from the handler |
| `IMiddleware` | interface used to aggregate all interception possibilities by implementing all the other interfaces |
| `Middleware` | abstract class implementing `IMiddleware` and exposing everything as virtual methods |

