# Loading scene

- Create custom prefab loading via menu 

> `Create` > `Pancake` > `Loading Prefab`

<p style="text-align: center;"><img src="https://user-images.githubusercontent.com/44673303/213645433-8ca05b56-c9e5-458c-8e7e-a906ef6f2da2.jpg" width="600"  alt=""/></p>

## After create prefab you can etit to make the right version of your game.

### Spinner

<p style="text-align: center;"><img src="https://user-images.githubusercontent.com/44673303/213645979-3b7c7083-e5bd-4c23-9f5d-57b09decee7a.png" width="600"  alt=""/></p>

- you can create new custom spinner 
> you need attach script SpinnerItem.cs or class Inheritance form it
<p style="text-align: center;"><img src="https://user-images.githubusercontent.com/44673303/213646253-626702f2-abd4-4a82-b7cd-9527804e83c2.png" width="600"  alt=""/></p>

- you can then select the spinner from the Spinner property

<p style="text-align: center;"><img src="https://user-images.githubusercontent.com/44673303/213646774-62e26734-a15f-4b21-80d7-e209455c8fc8.png" width="600"  alt=""/></p>


### Hints

<p style="text-align: center;"><img src="https://user-images.githubusercontent.com/44673303/213646902-90f0ccf3-5e54-4087-b185-82ca146d9eae.png" width="600"  alt=""/></p>

### Background

![image](https://user-images.githubusercontent.com/44673303/213647221-507e0fd0-19d6-4707-bba7-c22d3dd2d729.png)

![image](https://user-images.githubusercontent.com/44673303/213647258-cea1869f-3f58-4eb4-8b1b-4cd5f0d0f4df.png)


### Text Loading

![image](https://user-images.githubusercontent.com/44673303/213647381-244ae2a3-cf47-4146-bfcf-c2a3a565d56e.png)

You can change schema to change format text display while loading. ex: `Loading {0}%`


### Setting

![image](https://user-images.githubusercontent.com/44673303/213647664-844f99db-5a2d-4a4f-94f4-85401b8112f4.png)



## Usages

1. Attach script `Loading` to any gameObject

![image](https://user-images.githubusercontent.com/44673303/213648390-91d3fc9a-71e3-45a1-bb56-5f239bc9cec6.png)

now you can choose prefab loading you want in `template` property

![image](https://user-images.githubusercontent.com/44673303/213649850-b326b7df-077b-4478-b0ee-8f1c27277774.png)


2. Reference to class Loading to call api `LoadScene`

```csharp
public Loading loading;

...

loading.LoadScene("Gameplay"); 


loading.LoadScene("main", ValidateCondition, FuncWaitBeforeLoadScene);

public bool FuncWaitBeforeLoadScene()
{
  var go = Addressables.LoadAssetAsync<GameObject>("Level1").WaitForCompletion();
  return true;
 }


private bool ValidateCondition() 
{
 return DataBridge.instance.go != null; 
}

```


```csharp
/// <summary>
        /// <see cref="funcWaiting"/> and <see cref="prepareActiveScene"/> only use for fakeloading
        /// </summary>
        /// <param name="sceneName">name scene to load</param>
        /// <param name="funcWaiting"> condition to waiting done loading progress</param>
        /// <param name="actionWaitBeforeLoadScene">action wait done before call load scene async</param>
        /// <param name="prepareActiveScene">action prepare call before action scene</param>
        public void LoadScene(string sceneName, Func<bool> funcWaiting = null, Func<bool> actionWaitBeforeLoadScene = null, Action prepareActiveScene = null)
        {
            LoadingComponent.instance = Instantiate(prefabLoading);
            LoadingComponent.instance.LoadScene(sceneName,
                funcWaiting,
                actionWaitBeforeLoadScene,
                prepareActiveScene,
                onBeginEvents,
                onFinishEvents);

            foreach (var obj in dontDestroyOnLoad)
            {
                DontDestroyOnLoad(obj);
            }
        }
```

```csharp
/// <summary>
        /// <see cref="funcWaiting"/> and <see cref="prepareActiveScene"/> only use for fakeloading
        /// </summary>
        /// <param name="sceneName">main scene name to load</param>
        /// <param name="subScene">sub scene name to load</param>
        /// <param name="funcWaiting"> condition to waiting done loading progress</param>
        /// <param name="actionWaitBeforeLoadScene">action wait done before call load scene async</param>
        /// <param name="prepareActiveScene">action prepare call before action scene</param>
        public void LoadScene(
            string sceneName,
            string subScene,
            Func<bool> funcWaiting = null,
            Func<bool> actionWaitBeforeLoadScene = null,
            Action prepareActiveScene = null)
        {
            LoadingComponent.instance = Instantiate(prefabLoading);
            LoadingComponent.instance.LoadScene(sceneName,
                subScene,
                funcWaiting,
                actionWaitBeforeLoadScene,
                prepareActiveScene,
                onBeginEvents,
                onFinishEvents);

            foreach (var obj in dontDestroyOnLoad)
            {
                DontDestroyOnLoad(obj);
            }
        }
```


### Notes

> if you have a scene in the 'is Loading' state, the Addressable LoadAsset/LoadAssets Functions are blocked until you load the scenes in.
