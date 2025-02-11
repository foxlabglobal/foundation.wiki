```csharp
    public BaseStat attackStatBase;

    private StatMediator _mediator;
    private Stat _attack;

    private void Start()
    {
        _mediator = new StatMediator();
        _attack = new Stat(_mediator, attackStatBase);

        var statModifierA = new StatModifier(attackStatBase.statType.Value, new AddModifier(100), 0);
        var statModifierB = new StatModifier(attackStatBase.statType.Value, new MultiplyModifier(2), 1);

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


### Using Factory

```csharp
using Pancake.Common;
using Pancake.StatModifier;
using Sisus.Init;
using UnityEngine;

public class Demo : MonoBehaviour<IStatModifierFactory>
{
    public BaseStat attackStatBase;

    private StatMediator _mediator;
    private Stat _attack;
    private IStatModifierFactory _factory;

    protected override void Init(IStatModifierFactory argument) { _factory = argument; }

    private void Start()
    {
        _mediator = new StatMediator();
        _attack = new Stat(_mediator, attackStatBase);

        var statModifierA = _factory.Create(EModifierType.Add, attackStatBase.statType.Value, 100);
        var statModifierB = _factory.Create(EModifierType.Multiply, attackStatBase.statType.Value, 2, 1);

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
}
```


