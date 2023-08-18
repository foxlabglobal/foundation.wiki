![Screenshot_12](https://github.com/pancake-llc/heart/assets/44673303/051d4672-931d-4234-9b99-fdfae0bd0a2b)


To manage audio, you first need to go through `AudioManager`. This component should be mounted in the Persistent Scene according to the scene-flow.

The properties of AudioManger are:

- Pool : pool of sound emitter, you need to create a pool for sound emitter and refer to EmitterFactory

Here are the steps to create a pool for sound emitter

Step 1: You need to create a Prefab and attach the SoundEmitter component to it.

![Screenshot_13](https://github.com/pancake-llc/heart/assets/44673303/36c7220d-e95a-4ae9-b640-dd555e006499)

Step 2: You need to create Emitter Factory by menu Create > Pancake > Sound > Emitter Factory

![image](https://github.com/pancake-llc/heart/assets/44673303/d1d0d68e-417a-4fc1-be18-2cbedd671b5b)

Then drag the prefab sound emitter created to the factory

![image](https://github.com/pancake-llc/heart/assets/44673303/215ec14d-89e5-4790-8f86-5193d833fea8)

Step 3: You need to create Emitter Pool through menu Create > Pancake > Sound > Emitter Pool

![Screenshot_14](https://github.com/pancake-llc/heart/assets/44673303/412261f4-004b-44e1-9b9c-dedaa11fc118)

Then drag the emitter factory created in step 2

![Screenshot_15](https://github.com/pancake-llc/heart/assets/44673303/6c78e905-5c88-434a-aeb9-8e9c20ba0ebf)

You can now drag it into the AudioManager's pool property.

- Initial Size : Prewarm size of the pool

- Event Play Sfx : Scriptable Event Audio used to play sound effects.
- Event Stop Sfx : Scriptable Event Audio Handle used to stop sound effects.
- Event Pause Sfx : Scriptable Event Audio Handle used to pause sound effect.
- Event Resume Sfx : Scriptable Event Audio Handle used to resume sound effects.
- Event Finish Sfx : Scriptable Event Audio Handle used to finish the sound effect.
- Event Stop All Sfx : Scriptable Event No Param used to stop all sound effects.


- Event Play Music : Scriptable Event Audio used to play back ground music.
- Event Stop Music : Scriptable Event Audio Handle used to stop background music.
- Event Pause Music : Scriptable Event Audio Handle used to pause back ground music.
- Event Resume Music : Scriptable Event Audio Handle used to resume back ground music.

- Music Volume: Use to change the volume of background music
- Sfx Volume: Use to change the sound effect volume


![Screenshot_16](https://github.com/pancake-llc/heart/assets/44673303/2e29446e-d155-43b2-829a-5d05ce24c206)



To perform audio play we will do the following

Declare an Audio and use EventPlaySfx to perform play

```csharp
using Pancake.Scriptable;
using Pancake.Sound;
using UnityEngine;

public class Demo : MonoBehaviour
{
    public Audio demonPunchAudio;
    public ScriptableEventAudio sfxPlayEvent;
    public ScriptableEventAudioHandle sfxStopEvent;
    public ScriptableEventAudioHandle sfxPauseEvent;
    public ScriptableEventAudioHandle sfxResumeEvent;
    public ScriptableEventNoParam sfxStopAllEvent;
    public FloatVariable sfxVolume;

    private AudioHandle _handle;

    public void Play() { _handle = sfxPlayEvent.Raise(demonPunchAudio); }

    public void Pause() { sfxPauseEvent.Raise(_handle); }

    public void Resume() { sfxResumeEvent.Raise(_handle); }

    public void Stop() { sfxStopEvent.Raise(_handle); }
    public void StopAll() { sfxStopAllEvent.Raise(); }
    
    public void Mute() { sfxVolume.Value = 0; }
    
    public void Unmute() { sfxVolume.Value = 1; }
}
```