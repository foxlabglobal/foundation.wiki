### Simple shortcut for Physics cast non alloc

+ `RaycastNonAlloc`
+ `BoxCastNonAlloc`
+ `CapsuleCastNonAlloc`
+ `SphereCastNonAlloc`
+ `OverlapBoxNonAlloc`
+ `OverlapCapsuleNonAlloc`
+ `OverlapSphereNonAlloc`



### Simple

+ `RaycastNonAlloc`

It's similar to `Physics.RaycastNonAlloc` but you don't need to worry about initializing `RaycastHit[]` for results anymore

```csharp
public DynamicArray<RaycastHit> results = new();


PhysicsCast.RaycastNonAlloc(transform.position, Vector3.right, results);
```

+ using pool 

In this case you don't need to worry about initializing `DynamicArray<RaycastHit>` but you need to call dispose after use

```csharp
var results = PhysicsCast.RaycastNonAlloc(transform.position, Vector3.forward);
        
// todo
        
results.Dispose();
```