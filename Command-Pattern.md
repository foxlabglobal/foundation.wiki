### What
[Wikipedia's](https://en.wikipedia.org/wiki/Command_pattern) defintion of the command pattern:

>In object-oriented programming, the command pattern is a behavioral design pattern in which an object is used to encapsulate all information needed to perform an action or trigger an event at a later time. This information includes the method name, the object that owns the method and values for the method parameters.

https://gameprogrammingpatterns.com/command.html

### Usage

1, Create a new Type `Command` for a specific purpose by extending one of the following class:

 + `Command`
 + `Command<T>`
 + `Command<T0, T1>`
 + `Command<T0, T1, T2>`

 If 3 parameters are not enough for you, write your own implementation by inheriting directly from `ICommand`

```csharp
using Pancake.Pattern;

public class AddCommand : Command<int>
{
    public AddCommand(ICommandReceiver<int> receiver)
        : base(receiver)
    {
    }

    public AddCommand(ICommandReceiver<int> receiver, int value)
        : base(receiver, value)
    {
    }
}
```

2, Create a new Type `Receiver` for a specific purpose by extending one of the following interfaces:

 + `ICommandReceiver`
 + `ICommandReceiver<T>`
 + `ICommandReceiver<T0, T1>`
 + `ICommandReceiver<T0, T1, T2>`

 If 3 parameters are not enough for you, write your own implementation

```csharp
using Pancake.Pattern;

public class AddCommandReceiver : ICommandReceiver<int>
{
    private readonly Stack<int> _history = new();

    public bool DoAction(int value)
    {
        // TO_DO
        Debug.Log("DoAction With :" + value);
        _history.Push(value);
        return true;
    }

    public void UndoAction()
    {
        // TO_DO
        int value = _history.Pop();
        Debug.Log("UndoAction With :" + value);
    }
}
```

3, 

```csharp
using Pancake.Pattern;

public class Demo : MonoBehaviour
{
    private CommandInvoker _commandInvoker;
    private AddCommandReceiver _receiver;

    private void Start()
    {
        _commandInvoker = new CommandInvoker();
        _receiver = new AddCommandReceiver();
        _commandInvoker.Execute(new AddCommand(_receiver, 1));
        _commandInvoker.Execute(new AddCommand(_receiver, 3));
        _commandInvoker.Execute(new AddCommand(_receiver, 2));
    }

    public void Undo() { _commandInvoker.Undo(); }

    public void Redo() { _commandInvoker.Redo(); }
}
```


