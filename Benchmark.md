## Hierarchy

https://blog.unity.com/engine-platform/best-practices-from-the-spotlight-team-optimizing-the-hierarchy


![image](https://github.com/pancake-llc/foundation/assets/44673303/9025aa09-0645-4a24-a691-da9086d13007)


### Heavy Composition

![image](https://github.com/pancake-llc/foundation/assets/44673303/17210095-dfb0-4b72-8cb7-bb456b5cb4a7)


### Optimized Composition

![image](https://github.com/pancake-llc/foundation/assets/44673303/bfd767e0-efe2-42c3-810f-e9ba6c36a93d)


## Managed Update

### Traditional
```csharp
public class Mover : MonoBehaviour
{
	float _speed;

	void Awake()
	{
		_speed = Random.Range(1.0f, 1.1f);
	}

	void Update()
	{
		moveUpAndDown();
	}

	void moveUpAndDown()
	{
		var currPos = transform.position;
		transform.position = new Vector3(currPos.x, Mathf.PingPong(Time.time * _speed, 10f), currPos.z);
	}
}
```

### Managed
```csharp
public class ManagedMover : MonoBehaviour
{
	float _speed;

	void Awake()
	{
		_speed = Random.Range(1.0f, 1.1f);
	}
	
	void OnEnable()
	{
		// Registers the script into the UpdateManager
		UpdateManager.Add(this);
	}

	public void UpdateManager_Update()
	{
		moveUpAndDown();
	}

	void moveUpAndDown()
	{
		var currPos = transform.position;
		transform.position = new Vector3(currPos.x, Mathf.PingPong(Time.time * _speed, 10f), currPos.z);
	}

	void OnDisable()
	{
		// Unregisters the script from the UpdateManager
		UpdateManager.Remove(this);
	}
}
```

![image](https://github.com/pancake-llc/foundation/assets/44673303/2f8b3293-0d3c-4f02-9cc9-7854869c8210)

