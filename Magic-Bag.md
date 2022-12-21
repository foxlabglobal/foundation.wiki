Provide get item in array with weighted probability.

- Sample1

```csharp
using Pancake;

...

var weights = new float[] {10, 15, 50, 6, 2};
var bag = new MagicBag(weights);
var itemIndex = bag.Take();
```


- Sample2

```csharp
using Pancake;

...

public class Item
{
 public int id;
 public string name;
 public int cost;
 public float weight;
}


var items = new Item[] {
 new Item(){id = 0, name = "Item1", cost = 100, weight = 8},
 new Item(){id = 1, name = "Item2", cost = 50, weight = 20},
 new Item(){id = 2, name = "Item3", cost = 1000, weight = 2},
 new Item(){id = 3, name = "Item4", cost = 200, weight = 15},
};

var bag = new MagicBag<Item>(items, x => x.weight);
var itemIndex = bag.Take();
```