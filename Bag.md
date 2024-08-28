Provide get item in array with weighted probability.

![image](https://github.com/pancake-llc/foundation/assets/44673303/bf4de2cf-d60b-476d-9131-e915c74cd876)


- Sample 1

```csharp

var bag = new Bag<string>(
            new BagItem<string> {item = "a", weight = 0.3f},
            new BagItem<string> {item = "b", weight = 0.6f},
            new BagItem<string> {item = "c", weight = 0.14f});

bag.Pick(); // take random item form bag
bag.Pop(); // take random item form bag and remove it
```


- Sample 2

```csharp
[SerializeField] private Bag<string> bag; // initialize bag outside inspector

private void Start()
{
    bag.Initialize(); // you need to call Initialize when using inspector to initialize the bag, not new

    bag.Pick(); // take random item form bag
    bag.Pop(); // take random item form bag and remove it
}
```

- Sample 3

```csharp

var bag = new Bag<string>(ENumberRoll.Two,
    ERollResultType.Min,
    new BagItem<string> {item = "a", weight = 0.3f},
    new BagItem<string> {item = "b", weight = 0.6f},
    new BagItem<string> {item = "c", weight = 0.14f});

bag.Pick(); // take random item form bag
bag.Pop(); // take random item form bag and remove it
```

- ENumberRoll : An enum that specifies how many times to roll a random value and then compare it against the ERollResultType to pick the final value. 
   + One
   + Two
   + Three

- ERollResultType : Strategy to pick the final value if the number of rolls is greater than one
   + None  : Using this option implies that the number roll is one time.
   + Min : Select the smallest value in the rolls
   + Max : Select the largest value in the rolls
   + Sum : The final value will be equal to the sum of the values ​​of all the rolls.
