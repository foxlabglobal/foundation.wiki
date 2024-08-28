![Screenshot_12](https://github.com/pancake-llc/heart/assets/44673303/051d4672-931d-4234-9b99-fdfae0bd0a2b)


To manage audio, you first need to go through `AudioManager`. This component should be mounted in the Persistent Scene according to the scene-flow.

![image](https://github.com/user-attachments/assets/51b7caad-9753-4d28-b8fa-2d2822191889)

- The properties of AudioManger are:

    + Player Prefab : Prefab of AudioPlayer, Each sound that needs to be played will be performed by an AudioPlayer.
![image](https://github.com/user-attachments/assets/825efebc-d5a4-4769-9d0c-1eb0022a7ed7)
    + Audio Asset: ScriptableObject contains all Audio Data


#### Usages

To use this we will first need to create an AudioData via menu `Create` > `Pancake` > `AudioData`

![image](https://github.com/user-attachments/assets/480a16ad-ea4f-4821-81c8-f9d8b0b05cf7)

You can also use `Ctrl + D` to duplicate an existing audio data but this time its Id will not be automatically regenerated so you need to regenerate it by right clicking on it.

![image](https://github.com/user-attachments/assets/454227fb-8b68-4efc-bd34-6ca32ee5431f)

- There are two main types of Type: `SFX` and `Music`.
- You can play multiple sounds at the same time through the same `AudioData` by adding elements to `Groups`, each group will have a list of clips, the clip to be played will be selected based on `Sequence Mode`.
- Each group will have a `Cooldown To Play` option to avoid playing too many similar sounds at once

- Next we will declare an `AudioId` property

```csharp
[SerializeField, AudioPickup] private AudioId bgm;
```

- Now we can select `AudioData` through Inspector, If you don't see `AudioData` in the drop-down window, it means that `AudioData` has not been added to `AudioAsset`, you can add it using the `AddToAudioAsset` button in that `AudioData` or the `LoadAll` button to add all available `AudioData` in `AudioAsset`

![image](https://github.com/user-attachments/assets/d785ad29-451a-4ddb-a57a-324ed8ec3bb3)

```csharp
bgm.Play();
bgm.Play().QuietOthers(0.5f, 0.2f, 1f);
bgm.Stop();
bgm.Pause();
bgm.Resume();


AudioStatic.StopAll();
AudioStatic.StopAllByType(EAudioType.Sfx);
```
