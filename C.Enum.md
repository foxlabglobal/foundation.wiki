- `HasFlagUnsafe` : Faster and not create garbage allocation to check if two enums are the same?

```csharp
[SerializeField] private EGameLoopType gameLoop;

...

if (gameLoop.HasFlagUnsafe(EGameLoopType.Update))
{
   // TODO
}
```