```csharp
public BaseStat attackStatBase;

private StatMediator _mediator;
private Stat _attack;

private void Start()
{
    _mediator = new StatMediator();
    _attack = new Stat(_mediator, attackStatBase);

    var statModifierA = new StatModifier(attackStatBase.statType, new AddModifier(100), 0);
    var statModifierB = new StatModifier(attackStatBase.statType, new MultiplyModifier(2), 1);

    _mediator.AddModifier(statModifierA);
    _mediator.AddModifier(statModifierB);

    Debug.Log("Attack :" + _attack.Value);

    App.Delay(1,
        () =>
        {
            Debug.Log("Attack :" + _attack.Value);
            _mediator.RemoveModifier(statModifierA);
            Debug.Log("Attack :" + _attack.Value);
        });
}

private void Update() { _mediator.Update(App.DeltaTime(ETimeMode.Normal)); }
```

![image](https://github.com/user-attachments/assets/47365a42-13b1-4c98-ba31-d2f1f3bf199b)

![image](https://github.com/user-attachments/assets/06034eba-2490-43e4-97c4-f7768ed1c4cf)

- BaseStat : Contains basic stat information, you can create via menu `Create` > `Pancake` > `Misc` > `Base Stat`

