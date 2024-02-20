
![image](https://github.com/pancake-llc/heart/assets/44673303/20346b68-861f-4358-9432-6ab9e8df3a70)


#### `IFactory`

Interface Contains a single method called `Create` to create an object of type `T`

#### `ScriptableFactory`

Abstract class inherite from `ScriptableObject` and interface `IFactory`

#### `GameObjectFactory`

Class inherite from abstract class `ScriptableFactory`. It contains a `prefab` property and implements the `Create` method by calling unity's `Instantiate` API

![image](https://github.com/pancake-llc/heart/assets/44673303/0e92737e-7440-40c4-a37c-536195aecece)

 
### Pool

![image](https://github.com/pancake-llc/heart/assets/44673303/4e73bf2c-b425-4405-afdf-fa9f798ec7d2)


Interface `IPool` will contain 3 main methods
- `Prewarm` will receive the pool size to be initialized and perform initialization first. if a pool is already initialized it will not initialize again
- `Request` request to get an element from pool
- `Return` perform element return to pool


### Usages

Suppose you need to create pool for `GameObject`, create a `ScriptableObject` from `GameObjectPool`
via menu `Create` > `Pancake` > `Misc` > `GameObjectPool`

It will require a `ScriptableObject` created from `GameObjectFactory`

![image](https://github.com/pancake-llc/foundation/assets/44673303/628935f1-1a9f-4b31-a4ab-cd6a15f263f8)

You will create GameObjectFactory via menu `Create` > `Pancake` > `Misc` > `GameObject Factory`

![image](https://github.com/pancake-llc/heart/assets/44673303/d2aa027c-e5f2-4d3d-b60d-b26e07ec6276)

Now you just need to fill in the prefab field of the object to which you want to apply the pool.

Name file GameObjectFactory, GameObjectPool you should match the object that will apply the pool to make it easy to find


- ResetOn - Reset flag IsPrewarmed, clear pool container

   + SceneLoaded : when the scene is loaded by LoadSceneMode.Single
   + AdditiveSceneLoaded : when the scene is loaded by LoadSceneMode.Additive
   + ApplicationStarts : Once, when the application starts.

- IsCacheSpawned : add object spawned by pool into managed list. You can return all spawned object by use method `ReturnAllSpawned`

- RootIsUI : If RootIsUI is true the pool root object will be generated with RectTransform

Now you can you by declaring a property of type `GameObejctPool`

```csharp
[SerializeField] private GameObjectPool coinFxPool;
```

Then

```csharp
coinFxPool.SetParent(newParent, true); // change parent

...

var coinFx = coinFxPool.Request(); // get from pool

coinFxPool.Return(coinFx); // return to pool
```
