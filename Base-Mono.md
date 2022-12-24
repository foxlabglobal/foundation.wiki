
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

| Old | New | With Allocation |
| ------ | ------ | ------ |
| ```GetComponent<T>()``` | ```Get<T>()``` | ```GetCached<T>()``` |
| ```GetComponents<T>()``` | ```Gets<T>()``` | ```GetsCached<T>()``` |
| ```GetComponentInChildren<T>()``` | ```ChildrenGet<T>()``` | ```ChildrenGetCached<T>()``` |
| ```GetComponentsInChildren<T>()``` | ```ChildrenGets<T>()``` | ```ChildrenGetsCached<T>()``` |
| ```GetComponentInParent<T>()``` | ```ParentGet<T>()``` | ```ParentGetCached<T>()``` |
| ```GetComponentsInParent<T>()``` | ```ParentGets<T>()``` | ```ParentGetsCached<T>()``` |
| ```FindObjectOfType<T>()``` | ```Find<T>()``` | ```FindCached<T>()``` |
| ```FindObjectsOfType<T>()``` | ```Finds<T>()``` | ```FindsCached<T>()``` |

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


## `GetInfo<T>`

You can get component index or type by `static class GetInfo<T>`

> `using Pancake;`

```csharp
  var id = GetInfo<Player>.Index;
  var type = GetInfo<Player>.Type;
```










Special thanks @meexasik