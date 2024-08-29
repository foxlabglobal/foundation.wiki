### IGameObjectSource

Interface/contract for a type that is considered a GameObject source.Such as Components/IComponents, which are attached to GameObjects, so therefore are a source of a GameObject.


### IComponent

Base contract for any interface contract that should be considered a Component

```mermaid
flowchart LR

IGameObjectSource --- IComponent --> IGameObjectSource
IComponent --- IGameObjectSource

linkStyle 0,2 stroke:none
```


### ILoadComponent

A special interface that allows you to deploy `OnloadComponents` method, when this button load component in header script in Inspector will work, you can perform setups like Auto Binding Component here so that when clicking on this button everything will everything will Setup automatically avoids the error due to pulling

![image](https://github.com/user-attachments/assets/20acd4a5-3326-4d0d-a59f-f74edeefc039)

For components that do not deploy ILoadComponent, when clicking the button it does not perform anything, just announced that this component does not deploy ILoadComponent

![image](https://github.com/user-attachments/assets/1c2878f0-3149-42f7-8355-58345fb72861)


### IVisitable
Provide an `Accept` method with a visitor parameter

```csharp
public abstract class Entity : MonoBehaviour, IVisitable 
{
    public void Accept(IVisitor visitor) => visitor.Visit(this);
}
```


### IVisitor
Provide an `Visit` method with a visitable parameter
```csharp
public class Item : MonoBehaviour, IVisitor
{
    public void Visit<T>(T visitable) where T : Component, IVisitable
    {
        if (visitable is Entity entity)
        {
            // todo take item
        }
    }

    private void OnTriggerEnter(Collider other)
    {
        other.TryGetComponent<IVisitable>(out var visitable);
        visitable?.Accept(this);
    }
}
```

### IEventTrigger

Represents a mechanism for triggering an event.

```csharp
public sealed class FakeEvent : IEventTrigger
{
    public bool HasBeenTriggered { get; private set; }
    public void Trigger() => HasBeenTriggered = true;
}
```
