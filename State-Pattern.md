### What

>The state pattern, which closely resembles Strategy Pattern, is a behavioral software design pattern, also known as the objects for states pattern. This pattern is used in computer programming to encapsulate varying behavior for the same object based on its internal state.

### Key Concepts
 
- State
- Condition
- Transition
- StateMachine

### Usage

Define a new state type by inheriting from the `State` class

```csharp
using Pancake.Pattern;

public class IdleState : State
{
    public override void OnEnter()
    {
        Debug.Log("Enter Idle State");
        base.OnEnter();
    }

    public override void OnUpdate()
    {
        Debug.Log("Update Idle State");
        base.OnUpdate();
    }

    public override void OnExit()
    {
        Debug.Log("Exit Idle State");
        base.OnExit();
    }
}
```


```csharp
using Pancake.Pattern;

public class MoveState : State
{
    public override void OnEnter()
    {
        Debug.Log("Enter Move State");
        base.OnEnter();
    }

    public override void OnUpdate()
    {
        Debug.Log("Update Move State");
        base.OnUpdate();
    }

    public override void OnExit()
    {
        Debug.Log("Exit Move State");
        base.OnExit();
    }
}
```

- Declare an instance variable of the `StateMachine` class
- Perform a transition to a specific state by calling the `ChangeState` method
- A transition provides a condition (`IConsition`) that determines the transition from state A to B, add a transition to the `StateMachine` using the `AddTransition` method

```csharp
public class Sample : MonoBehaviour
{
    public bool flag;
    private StateMachine _stateMachine;

    private void Start()
    {
        _stateMachine = new StateMachine();
        var idleState = new IdleState();
        var moveState = new MoveState();

        _stateMachine.AddTransition(idleState, moveState, ConditionMove);
        _stateMachine.AddTransition(moveState, idleState, ConditionIdle);

        _stateMachine.ChangeState(idleState);
    }

    private void Update()
    {
        _stateMachine.Update();
    }

    private bool ConditionMove() { return flag; }
    private bool ConditionIdle() { return !flag; }
}
```


