### What

Basic message bus for unity, 
+ Using struct for declare events - no garbage
+ Binding based or direct subscription, no interfaces
+ High performance

### Usages

#### Basic

1, Create message

```csharp
public readonly struct SpawnInGameNotiMessage : IMessage
{
}
```

2, Setup

```csharp
private MessageBinding<SpawnInGameNotiMessage> _binding;

private void OnEnable()
{
   _binding ??= new MessageBinding<SpawnInGameNotiMessage>(OnSpawn);
   _binding.Listen = true;
}

private void OnDisable() { _binding.Listen = false; }

private void OnSpawn(SpawnInGameNotiMessage mes)
{
   // TO_DO
}
```

3, Raise

```csharp
Messenger<SpawnInGameNotiMessage>.Raise(new SpawnInGameNotiMessage());
```

### Advance

1, You can add more callback for binding via method `Add` and remove callback by call `Remove`

```csharp
private void OnEnable()
{
   _binding ??= new MessageBinding<SpawnInGameNotiMessage>(OnSpawn);
   _binding.Listen = true;
            
   _binding.Add(AnotherCallback);
        
   ...
    
   _binding.Remove(AnotherCallback);
}

private void AnotherCallback(SpawnInGameNotiMessage mes)
{
   // TO_DO
}
```

