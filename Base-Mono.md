
BaseMono is fast update optimization-caching for Unity. It caches all Update methods in one thread, that gives ≈25% performance

# Usages

```csharp
using Pancake

public class Demo : BaseMono
{
    protected override void OnEnabled()
    {
        //Replaces base "OnEnable()" method
    }

    protected override void OnDisabled()
    {
        //Replaces base "OnDisable()" method
    }

    protected override void Tick()
    {
        //Replaces base "Update()" method
    }

    protected override void FixedTick()
    {
        //Replaces base "FixedUpdate()" method
    }

    protected override void LateTick()
    {
        //Replaces base "LateUpdate()" method
    }
}
```

## MonoAllocation

| Old | New |
| ------ | ------ |
| ```GetComponent<T>()``` | ```Get<T>()``` |
| ```GetComponents<T>()``` | ```Gets<T>()``` |
| ```GetComponentInChildren<T>()``` | ```ChildrenGet<T>()``` |
| ```GetComponentsInChildren<T>()``` | ```ChildrenGets<T>()``` |
| ```GetComponentInParent<T>()``` | ```ParentGet<T>()``` |
| ```GetComponentsInParent<T>()``` | ```ParentGets<T>()``` |
| ```FindObjectOfType<T>()``` | ```Find<T>()``` |
| ```FindObjectsOfType<T>()``` | ```Finds<T>()``` |

#### Old implementation:

```csharp
public class Player : MonoBehaviour
{
    private void Start()
    {
        var movement = GetComponent<PlayerMovement>();
        var boxAttack = GetComponentInChildren<BoxAttack>();
    }
}
```

#### New implementation

> Also you can use `EnableAllocation()` or `DisableAllocation()`. Allocation enabled initially

```csharp
public class Player : BaseMono //or MonoAllocation
{
    private void Start()
    {
        var movement = Get<PlayerMovement>();
        var boxAttack = ChildrenGet<BoxAttack>();
    }
}
```

## Extension


| Method | Info |
| ------ | ------ |
| `IfNotNull()` | `GetComponent<T>().IfNotNull(o => Debug.Log($"{typeof(T).Name} not null"))` |
| `IfNull()` | `GetComponent<T>().IfNull(o => Debug.Log($"{typeof(T).Name} is null"))` |
| `Enable()` | Replaces `SetActive(true)` |
| `Disable()` | Replaces `SetActive(false)` |
| `EnableParent()` | Tries to enable parent gameObject |
| `DisableParent()` | Tries to disable parent gameObject |
| `TryGetParent()` | Tries to get parent transform |
| `TryGetChild()` | Tries to get first child transform |
| `GetNearby<T>()` | Tries to get component in parent and in children |









Special thanks @meexasik