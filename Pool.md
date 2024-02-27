### Usages

#### How get object from pool

You can get object from pool via extension method `Request`

```csharp
using Pancake;

[SerializeField] private GameObject prefab;

prefab.Request();

//request with set position
prefab.Request(Vector3.zero);

//request with return component
prefab.Request<Type Component>();
```

#### How return object to pool

You can return object to pool via extension method `Return`


```csharp
using Pancake;

[SerializeField] private GameObject prefab;

var instance = prefab.Request();
instance.Return(); // return instance into pool
```


#### How clear pool

You can clear pool via extension method Clear

```csharp
using Pancake;

[SerializeField] private GameObject prefab;

// If destroy active is true then even active instances will be destroyed
prefab.Clear(destroyActive: true);

```

#### Prewarm pool

You can prewarm pool with `Populate` method

```cs
using Pancake;
using UnityEngine;

public sealed class AudioManager : MonoBehaviour
{
        [SerializeField] private GameObject prefab;
        [SerializeField] private int prewarmSize = 10;
	
	private void Awake()
	{
		prefab.Populate(prewarmSize);
	}
}
```

You can also using `PoolInstaller` component to prewarm any Object in scene or prefab with size specify

![image](https://github.com/pancake-llc/foundation/assets/44673303/31534d08-58de-4daf-ad35-15d163b8044c)


#### Use callbacks

When using the pool, we have two callbacks: callback when an object is removed from the pool and callback when an object is returned to the pool.

- `OnRequest` : callback when an object is take out the pool
- `OnReturn` : callback when an object is put back the pool

To implement these two callbacks we need to implement the `IPoolable` interface

```csharp
using Pancake;
using UnityEngine;

public class Enemy: MonoBehaviour, IPoolable
{
	[SerializeField] private float maxHP = 100f;
	
	private float _currentHP = 0f;
	
	// Awake will be called on first prefab.Request()
	private void Awake() 
	{
		OnRequest();
	}
		
	/// <summary>
	/// This method will be called on 2nd Request call.
	/// Use Unity's Awake method for first initialization and this method for others
	/// </summary>
	public void OnRequest()
	{
		_currentHP = maxHP;
	}
		
	public void OnReturn()
	{
		// TO_DO
	}
}
```



