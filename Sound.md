Create sound asset via menu :
> `Create` > `Pancake` > `Audio` > `Sound Asset`

![image](https://user-images.githubusercontent.com/44673303/212232616-b9c39dc1-67e0-4354-b783-7bb7eced235b.png)

You can customize the parameters as shown below

![image](https://user-images.githubusercontent.com/44673303/212232796-82790370-7d03-4198-a280-b505afeaca2d.png)


Create sound preset via menu : 
> `Create` > `Pancake` > `Audio` > `Sound Preset`

![image](https://user-images.githubusercontent.com/44673303/212233518-a548c289-5cd8-4318-9923-1098d3f22cf7.png)

![image](https://user-images.githubusercontent.com/44673303/212233619-2e0262c3-1a66-42ae-be13-4761aa79bdf8.png)


Each `PoolPreset` element both have two properties, `Prefab` and `Sounds`

| Parameters | Info |
| ------ | ------ |
| `Prefab` | sound prefab to spawn |
| `Sounds` | list sound asset |

Then you can then use `SoundEntry` to initialize the sound preset. Add component `SoundEntry` on any GameObject in scene and assign the sound preset you want to setup

![image](https://user-images.githubusercontent.com/44673303/212233857-b94c088b-26cb-4c62-b30e-401baf54fca3.png)


# Usages

After you generate in sound preset you can call method via class Audio to Play sound.

Like this

```csharp
Audio.PlayWin();

var handle = Audio.PlayButtonclick();
handle.Pause();
handle.Resume();
handle.Stop();
```

```csharp
Audio.PauseAll();
Audio.ResumeAll();
Audio.StopAll();
```

