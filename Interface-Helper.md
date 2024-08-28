- Allows Assigning in inspector for UnityEngine.Objects that implement T (event for interfaces). It is only ensured by the inspector during edit-time that Target actually implements T. So don't abuse it :D

```csharp
public interface ITracking
{
    void Track();
}

....

[SerializeField] private InterfaceHelper<ITracking> tracking;

private void Start()
{
    tracking.Value.Track();
}

```

![image](https://github.com/user-attachments/assets/6b4b1cc3-4645-4272-bcf0-1e34993cd0ff)
