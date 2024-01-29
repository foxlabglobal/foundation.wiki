### What

`EventBus` is lightweight event messaging for unity3D. data sent as struct

### Usages

#### Simple Sample

Because we will send message data as a struct, let's create a struct containing the data to send and it needs to implement the `IEvent` interface.

1, Create Model Event

```csharp
public struct SampleEvent : IEvent
{
  public int damage;
  public string message;
}
```

2, Binding

Create an object from `EventBinding` with the data type of the Event you want to listen for


```csharp
public class Player : MonoBehaviour
{
  private EventBinding<SampleEvent> _binding;

  private void Awake()
  {
        _binding = new EventBinding<SampleEvent>(OnSampleEventCallback); // OnSampleEventCallback will be call when EventBus raise event `SampleEvent`
        _binding.Add(OnSampleEventWithParamCallback);  // you can add more callback into _binding via `Add`
  }

  private void OnEnable()
  {
    _binding.Listen = true; // Register with EventBus
  }

  private void OnDisable()
  {
    _binding.Listen = false; // UnRegister with EventBus
  }

  private void OnSampleEventCallback()
  {
     // TO_DO
  }

  private void OnSampleEventWithParamCallback(SampleEvent args)
  {
     // TO_DO
  }
}
```


3, Now you can Raise event 

```csharp
EventBus<SampleEvent>.Raise(new SampleEvent() {damage = 10, message = "Enemy Attack"});
```

####
