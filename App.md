## What

Struct helper reference to `GlobalComponent`. It provides the following support methods

- `GetAppFirstOpenTimestamp` : Returns `DateTime` of first open app
- `AddListener` : Insert action in specified `UpdateMode`, `UpdateMode` is an enum that includes : 
  - Update
  - FixedUpdate
  - LateUpdate

Example: Call method `CalculatePower` inside `Update`
```csharp
     App.AddListener(UpdateMode.Update, CalculatePower);
``` 

- `RemoveListener` : Remove action in specified `UpdateMode`
Example: remove method `CalculatePower` inside `Update` if it exists
```csharp
     App.RemoveListener(UpdateMode.Update, CalculatePower);
``` 

- `AddPauseCallback` : insert callback inside OnApplicationPause
- `RemovePauseCallback` : remove callback inside OnApplicationPause if it exits
- `AddQuitCallback` : insert callback inside OnApplicationQuit
- `RemoveQuitCallback` : remove callback inside OnApplicationQuit if it exits
- `AddFocusCallback` : insert callback inside OnApplicationFocus
- `RemoveFocusCallback` : remove callback inside OnApplicationFocus if it exits

- `StartCoroutine` : start coroutine by GlobalComponent
- `StopCoroutine` : stop coroutine by GlobalComponent
- `ToMainThread` : Converts the specified action to one that runs on the main thread. The converted action will be invoked upon the next Unity Update event.
- `RunOnMainThread` : Schedules the specifies action to be run on the main thread (game thread). The action will be invoked upon the next Unity Update event.


### Delay
                         
- `Delay` : delay call action, you can insert onUpdate during delay

Example: call `MoveRight` method after 2 second
```csharp
     App.Delay(2, MoveRight);
``` 
- `CancelDelay` : cancel delay process if it still incompleted
Example: call `MoveRight` method after 2 second
```csharp
     var handle = App.Delay(2, MoveRight);
     
     App.CancelDelay(handle);
``` 

- `PauseDelay` : pause delay process
Example: call `MoveRight` method after 2 second
```csharp
     var handle = App.Delay(2, MoveRight);
     
     App.PauseDelay(handle);
``` 

- `ResumeDelay` : resume pause delay process
Example: call `MoveRight` method after 2 second
```csharp
     var handle = App.Delay(2, MoveRight);
     
     App.PauseDelay(handle);
     App.ResumeDelay(handle);
``` 

If you want to pause all , cancel all or resume full delay you can use `CancelAllDelay`, `PauseAllDelay`, `ResumeAllDelay`
