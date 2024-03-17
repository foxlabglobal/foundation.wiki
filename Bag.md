Provide get item in array with weighted probability.

![image](https://github.com/pancake-llc/foundation/assets/44673303/bf4de2cf-d60b-476d-9131-e915c74cd876)


- Sample1

```csharp

var bag = new Bag<string>(
            new BagItem<string> {item = "a", weight = 0.3f},
            new BagItem<string> {item = "b", weight = 0.6f},
            new BagItem<string> {item = "c", weight = 0.14f});

bag.Pick(); // take random item form bag
bag.Pop(); // take random item form bag and remove it
```


- Sample2

```csharp
[SerializeField] private Bag<string> bag; // initialize bag outside inspector

private void Start()
{
    bag.Initialize(); // you need to call Initialize when using inspector to initialize the bag, not new

    bag.Pick(); // take random item form bag
    bag.Pop(); // take random item form bag and remove it
}
```