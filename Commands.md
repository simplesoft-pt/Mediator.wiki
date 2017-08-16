To be able to change state, this library has support for commands that are published into a single and required command handler using generic variance.

## Interfaces

The following interfaces and abstract classes are used to implement the command pattern:
* `ICommand` - interface that represents a command;
* `ICommand<TResult>` - interface that represents a command that will have an operation result;
* `Command` - abstract class that implements the `ICommand` interface;
* `Command<TResult>` - abstract class that implements the `ICommand<TResult>` interface;
* `ICommandHandler<TCommand>` - interface that will handle asynchronously a `TCommand` instance extending from `ICommand`;
* `ICommandHandler<TCommand,TResult>` - interface that will handle asynchronously a `TCommand` instance extending from `ICommand<TResult>`, returning a given operation result;
