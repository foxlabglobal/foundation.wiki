### Bag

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

- Graph showing the probability of selection when using None

![image](https://github.com/user-attachments/assets/3ee454ce-d65a-494a-aab1-fdf36cfd4a41)

- Graph showing the probability of selection when using Min

![image](https://github.com/user-attachments/assets/c92fbaf1-be43-4b55-8dbf-248004ff0247)

- Graph showing the probability of selection when using Max

![image](https://github.com/user-attachments/assets/b59e80f9-e2ce-4e9d-9061-050d893a099e)

- Graph showing the probability of selection when using Sum

![image](https://github.com/user-attachments/assets/851a4e90-4981-4202-bc84-4b3fdec82227)

### Random Float

```csharp
    public RandomFloat rand;

    private void Start()
    {
        float value = rand.Value();
    }
```
![image](https://github.com/user-attachments/assets/9b65498a-5e67-4468-ad63-c9b73d5db419)

### Random Int

```csharp
    public RandomInt rand;

    private void Start()
    {
        int value = rand.Value();
    }
```

![image](https://github.com/user-attachments/assets/fb37c9bd-967a-4750-aa8a-3a7e624a7d30)
