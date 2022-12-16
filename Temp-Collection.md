This is intended for a short lived collection that needs to be memory efficient and fast

Call the static 'GetCollection' method to get a cached collection for use.
When you're done with the collection you call Release to make it available for reuse again later.
Do NOT use it again after calling Release.

Due to the design of this, it should only ever be used in a single threaded manner. Primarily intended
for the main Unity thread.

If you're in a separate thread, it's best to cache your own list local to there, and don't even bother with this.

### Sample Usage

```csharp
var simpleTempList = TempCollection.GetList<int>();

// TO_DO something
simpleTempList.Add(10);
simpleTempList.Add(0);
simpleTempList.Remove(5);
...

// Call Dispose when complete use simpleTempList
sinmpleTempList.Dispose();

```

You can you directly temp type like **TempArray**, **TempList**, **TempDictionary**, **TempHash**

```csharp
RaycastHit[] raycastHits = TempArray.TryGetTemp<RaycastHit>(4);

var ray3D = HandleUtility.GUIPointToWorldRay(guiPosition);
var raycastHitCount = Physics.RaycastNonAlloc(ray3D, raycastHits, Mathf.Infinity, layerMask);

for (var i = 0; i < raycastHitCount; i++)
{
    var raycastHit = raycastHits[i];
    // TO_DO
}

...

// Call Dispose when completed use
TempArray.Release(raycastHits);

```