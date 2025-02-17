### What

Like an array but can be automatically resized like a list. Expand by padding instead of expanding exponentially like lists


+ public DynamicArray<RaycastHit> results = new();

+ public DynamicArray<int> arr = new();

+ public DynamicArray<string> names= new();

+ var arr = DynamicArray<Transform>.Get(); // using pool 

 when using pool you need call dispose to return pool when using completed

> arr.Dispose();

```csharp
        var results = PhysicsCast.RaycastNonAlloc(transform.position, Vector3.forward);
        
        // todo
        
        results.Dispose();
```
  