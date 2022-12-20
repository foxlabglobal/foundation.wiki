```csharp
using Pancake;
...


var ints = new int[1000000];

int value = 99999; // value need find in array
var result = BinarySearch.FindFirst(ints, value, x => x, Comparer<int>.Default);
```
