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

```csharp
public static class UpdateManager
{
    public static Stopwatch SW { get; private set; } = new Stopwatch();
    public static Action StopWatchStoppedCallback;

    static HashSet<ManagedMover> _updateables = new HashSet<ManagedMover>();

    /// <summary>
    /// Adds a <see cref="Mover"/> to the list of updateables
    /// </summary>
    /// <param name="obj">The object that will be added</param>
    public static void Add(ManagedMover mover)
    {
        _updateables.Add(mover);
    }

    /// <summary>
    /// Removes a <see cref="Mover"/> from the list of updateables
    /// </summary>
    /// <param name="obj">The object that will be removed</param>
    public static void Remove(ManagedMover mover)
    {
        _updateables.Remove(mover);
    }

    class UpdateManagerInnerMonoBehaviour : MonoBehaviour
    {
        void Update()
        {
            SW.Restart();
            foreach (var mover in _updateables)
            {
                mover.UpdateManager_Update();
            }
            SW.Stop();
            StopWatchStoppedCallback?.Invoke();
        }
    }

    #region Static constructor and field for inner MonoBehaviour

    static UpdateManager()
    {
        var gameObject = new GameObject();
        _innerMonoBehaviour = gameObject.AddComponent<UpdateManagerInnerMonoBehaviour>();
#if UNITY_EDITOR
        gameObject.hideFlags = HideFlags.HideInHierarchy | HideFlags.HideInInspector;
        _innerMonoBehaviour.hideFlags = HideFlags.HideInHierarchy | HideFlags.HideInInspector;
#endif
    }
    static UpdateManagerInnerMonoBehaviour _innerMonoBehaviour;

    #endregion
}
```