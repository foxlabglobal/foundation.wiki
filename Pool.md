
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