To be able to change state, this library has support for commands that are published into a single and required command handler using generic variance.

## Interfaces

The following interfaces and abstract classes are used to implement the command pattern:
* `ICommand` - interface that represents a command that will be published asynchronously but does not requires a result to be returned by the handler;
* `ICommand<TResult>` - interface for commands that, when published asynchronously, a result is expected to be returned by the handler;
* `Command` - abstract class that implements the `ICommand` interface;
* `Command<TResult>` - abstract class implementing the `ICommand<TResult>` interface;
* `ICommandHandler<TCommand>` - interface that will handle asynchronously an `ICommand` without returning an operation result;
* `ICommandHandler<TCommand,TResult>` - interface to handle an `ICommand<TResult>`;

