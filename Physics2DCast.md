### Simple shortcut for Physics2D cast non alloc

+ `RaycastNonAlloc`
+ `LinecastNonAlloc`
+ `BoxCastNonAlloc`
+ `CapsuleCastNonAlloc`
+ `OverlapBoxNonAlloc`
+ `CircleCastNonAlloc`
+ `OverlapAreaNonAlloc`
+ `OverlapCapsuleNonAlloc`
+ `OverlapCircleNonAlloc`
+ `OverlapPointNonAlloc`


### Simple

+ `RaycastNonAlloc`

It's similar to `Physics2D.RaycastNonAlloc` but you don't need to worry about initializing `RaycastHit2D[]` for results anymore

```csharp
public DynamicArray<RaycastHit2D> results = new();


Physics2DCast.v(transform.position, Vector2.right, results);
```
