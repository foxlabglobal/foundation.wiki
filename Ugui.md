### `UIButton`

You can create empty UIButton via menu `Right Click` > `Pancake` > `UIButton`

![image](https://github.com/pancake-llc/heart/assets/44673303/f8418ccb-9f52-43d2-bf14-7df3402be356)

![image](https://github.com/pancake-llc/heart/assets/44673303/26fd20ea-a2a1-4efa-a819-4b579e6eb3dd)


- TypeClick
  - `OnlySingleClick` : Only executed single click.
  - `OnlyDoubleClick` : Only executed double click
  - `LongClick` : (single click or long click), Execute button onClick event after a period of time. If onLongClick is already called then onClick will not be called again when you release your hand remove double click executed.
  - `Instant` : Normal click type (single click + double click). Single click will get executed before a double click (dual actions)
  - `Delayed` : If it's a double click, the single click will not executed use this if you want to make sure single click not execute before a double click the downside is that there is a delay when executing the single click (the delay is the double click register interval)
  - `Hold` : (single click or hold) Execute button onClick event as normal If hold is already called then onClick will not be called again when you release your hand remove double click executed


- Additional field depending on type click
   - `OnlySingleClick`
     - `Multiple Click` : If true, button can spam clicked and it not get disabled
   - `OnlyDoubleClick`, `Instant`, `Delayed`
     - `Duration` : time detected double click in seconds
   - `LongClick`
     - `Duration` : time detected long click in seconds
   - `Hold`
     - `Duration` : time detected hold in seconds

- `Ignore Time Scale`: Does time scale affect button motion?
- `Affect To Self` : Motion affects the button itself or another specified object
- `Is Play Sound` : Pass in an AudioStructure to play the sound when the button is pressed
- `Use Motion` : Is the button allowed to have an animation effect?

- `Motion Type`
  - `Immediate` : No movement, value is changed instantly
  - `Normal` : Motion is separated between Down and Up
  - `Uniform` : Continuous motion as soon as the mouse is pressed down and automatically ends the cycle, no movement when releasing the mouse
  - `Late` : Continuous motion as soon as the mouse is released and automatically ends the cycle, no motion when pressing down at first

- `Scale` : percentage divided by 100 of scale
- `Duration` : motion up time as well as motion down time in seconds
- `Ease` : Easing of motion

- `Unable Interact` : allow motion when button interacable is false


#### Usages

Similar to Unity's Button because UIButton inherits from Unity's Button

### Popup

![image](https://github.com/pancake-llc/heart/assets/44673303/9c1fa6ec-c20f-4124-80b4-b59ef83cc316)


The following shows how UIPopup works.

We will have two main classes `Popup` that will be placed in the Persistent scene as in the scene flow that takes care of the main function of the container holding all the prefabs of the popup that will be displayed in the game. The management mechanism below uses the stack to manage the order of the popups.
It has two main events `popupShowEvent` and `popupCloseEvent`.

![image](https://github.com/pancake-llc/heart/assets/44673303/c876a3ac-9001-4856-ade4-71afe1db1e80)

The other class is `UIPopup` which is an abstract class that contains a template so that specific Popups will inherit from this class.

Example: 

```csharp
using Pancake.UI;

public class PopupSetting : UIPopup
{
}
```

more specific

```csharp
using Coffee.UIEffects;
using Pancake.Apex;
using Pancake.UI;
using TMPro;
using UnityEngine;
using UnityEngine.UI;

namespace Pancake.SceneFlow
{
    public class PopupSetting : UIPopup
    {
        [SerializeField, Foldout("Setting", Style = "Group")] private TextMeshProUGUI textVersion;
        [SerializeField, Foldout("Setting", Style = "Group")] private Button buttonMusic;
        [SerializeField, Foldout("Setting", Style = "Group")] private Button buttonSound;
        [SerializeField, Foldout("Setting", Style = "Group")] private Button buttonVibrate;
        [SerializeField, Foldout("Setting", Style = "Group")] private Button buttonUpdate;
#if UNITY_IOS
        [SerializeField, Foldout("Setting", Style = "Group")] private Button buttonRestore;
        [SerializeField, Foldout("Setting", Style = "Group")] private Pancake.IAP.ScriptableEventIAPNoParam restorePurchaseEvent;
#endif

        private bool _initialized;


        private UIEffect _musicUIEffect;
        private UIEffect _soundUIEffect;
        private UIEffect _vibrateUIEffect;

        public override void Init()
        {
            if (!_initialized)
            {
                _initialized = true;
                buttonMusic.onClick.AddListener(OnButtonMusicPressed);
                buttonSound.onClick.AddListener(OnButtonSoundPressed);
                buttonVibrate.onClick.AddListener(OnButtonVibratePressed);
                buttonUpdate.onClick.AddListener(OnButtonUpdatePressed);
#if UNITY_IOS
                buttonRestore.onClick.AddListener(OnButtonRestorePressed);
#endif
                buttonMusic.TryGetComponent(out _musicUIEffect);
                buttonSound.TryGetComponent(out _soundUIEffect);
                buttonVibrate.TryGetComponent(out _vibrateUIEffect);
            }

            Refresh();
        }

        private void OnButtonMusicPressed()
        {
            var state = Data.Load<bool>(Constant.SETTING_MUSIC_STATE);
            state = !state;
            Data.Save(Constant.SETTING_MUSIC_STATE, state);
            RefreshMusicState(state);
        }

        private void OnButtonSoundPressed()
        {
            var state = Data.Load<bool>(Constant.SETTING_SOUND_STATE);
            state = !state;
            Data.Save(Constant.SETTING_SOUND_STATE, state);
            RefreshSoundState(state);
        }

        private void OnButtonVibratePressed()
        {
            var state = Data.Load<bool>(Constant.SETTING_VIBRATE_STATE);
            state = !state;
            Data.Save(Constant.SETTING_VIBRATE_STATE, state);
            RefreshVibrateState(state);
        }

        private void OnButtonUpdatePressed() { C.GotoStore(); }

#if UNITY_IOS
        private void OnButtonRestorePressed()
        {
            restorePurchaseEvent?.Raise();
        }
#endif

        public override void Refresh()
        {
            textVersion.text = $"Version {Application.version}";
            var musicState = Data.Load<bool>(Constant.SETTING_MUSIC_STATE);
            var soundState = Data.Load<bool>(Constant.SETTING_SOUND_STATE);
            var vibrateState = Data.Load<bool>(Constant.SETTING_VIBRATE_STATE);

            RefreshMusicState(musicState);
            RefreshSoundState(soundState);
            RefreshVibrateState(vibrateState);
        }

        private void RefreshVibrateState(bool vibrateState)
        {
            if (vibrateState)
            {
                buttonVibrate.interactable = true;
                _vibrateUIEffect.effectMode = EffectMode.None;
            }
            else
            {
                buttonVibrate.interactable = false;
                _vibrateUIEffect.effectMode = EffectMode.Grayscale;
            }
        }

        private void RefreshSoundState(bool soundState)
        {
            if (soundState)
            {
                buttonSound.interactable = true;
                _soundUIEffect.effectMode = EffectMode.None;
            }
            else
            {
                buttonSound.interactable = false;
                _soundUIEffect.effectMode = EffectMode.Grayscale;
            }
        }

        private void RefreshMusicState(bool musicState)
        {
            if (musicState)
            {
                buttonMusic.interactable = true;
                _musicUIEffect.effectMode = EffectMode.None;
            }
            else
            {
                buttonMusic.interactable = false;
                _musicUIEffect.effectMode = EffectMode.Grayscale;
            }
        }
    }
}
```

![image](https://github.com/pancake-llc/heart/assets/44673303/60bcb83e-3a48-4e33-a9e6-2d90090dc82f)


After dragging the PopupSetting prefab to the Popups list of class `Popup`

![image](https://github.com/pancake-llc/heart/assets/44673303/647b77d9-b7e0-4046-8293-767e0317de20)


Now we will show the popup settings as follows:

Declare the Transform canvasUI property where the popup will instantiate
Declare properties from `PopupShowEvent`
Declare a string property to get the name of the popup using the [NamePickup("Pancake.UI.UIPopup")] attribute to display a popup listing the classes that inherit from `UIPopup`

```csharp
[SerializeField] private Transform canvasUI;

[SerializeField] private PopupShowEvent popupShowEvent;
[SerializeField, NamePickup("Pancake.UI.UIPopup")] private string popupSetting;


// Show popup setting
private void ShowPopupSetting()
{
    popupShowEvent.Raise(popupSetting, canvasUI);
}
```
















