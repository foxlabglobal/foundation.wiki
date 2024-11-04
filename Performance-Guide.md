### `For vs Foreach`
> [!TIP]
> **Lists**: for loop is generally faster.
>
> **Arrays**: foreach loop can be as fast or sometimes faster than for.

1, **Lists**: In Unity, for is usually faster than foreach when iterating over List<T> objects. This is because foreach creates an enumerator object, which can add a slight overhead, while for directly accesses the elements by index. This extra allocation in foreach can impact performance slightly, especially in scenarios where garbage collection (GC) overhead is a concern.

2, **Arrays**: For arrays, the foreach loop can sometimes be as fast as, or even faster than, a for loop. This is because the C# compiler optimizes foreach for arrays, making it nearly equivalent to a for loop. Since arrays are fixed-size and their elements are stored in a contiguous block of memory, the compiler can generate very efficient IL (Intermediate Language) code for foreach on arrays, often making it just as efficient as a for loop.

- When to Prefer One Over the Other
  + Use for with Lists: For cases where you’re iterating over large lists or have performance-sensitive code, for is generally preferred for List<T>. This can avoid the extra enumerator allocation that comes with foreach.
  + Use foreach with Arrays: If you are iterating over arrays, foreach is often just as performant as for, and it can make your code more readable.


### `IEnumerable<T>`

Be careful with classes or methods that take IEnumerable<T> as an argument (like `System.Linq`, or List's `AddRange`...) GC.Alloc is allocated here.

![image](https://github.com/user-attachments/assets/7089c4e7-5353-401c-9b1d-ac0ff41b9318)

You can create extension methods that accept input arguments of specific data types instead of `IEnumerable<T>`

```csharp
        [MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static List<T> Adds<T>(this List<T> source, List<T> entries)
        {
            for (int i = 0; i < entries.Count; i++)
            {
                source.Add(entries[i]);
            }

            return source;
        }

        [MethodImpl(MethodImplOptions.AggressiveInlining)]
        public static List<T> Adds<T>(this List<T> source, T[] entries)
        {
            foreach (var e in entries)
            {
                source.Add(e);
            }

            return source;
        }
```

### 