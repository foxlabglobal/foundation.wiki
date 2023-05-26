Enable Advertising module via menu `Tools` > `Pancake` > `Wizard` > `Advertisement`

![image](https://github.com/pancake-llc/heart/assets/44673303/f0253de3-f7f8-46c1-93bd-a705f41f9a4f)


# Settings


![image](https://github.com/pancake-llc/heart/assets/44673303/c339cc87-672a-4608-afd5-c2e02ca0eb07)

### _BASIC_

1. Ad Checking Interval
    1. ad availability check time. ex: `Ad Checking Interval = 8` checking load ad after each 8 second

2. Ad Loading Interval
    1. time between 2 ad loads. ex: `Ad Loading Interval = 15` the next call to load the ad must be 15 seconds after the previous one

3. Current Network:
    - the ad neitwork currently used to display ads

### _ADMOB_
![image](https://github.com/pancake-llc/heart/assets/44673303/8d0fa93a-0880-4439-8618-d377c6c043bf)

Install admob sdk via button `Install_AdmobSdk` waiting for install package completed.
When completed you click button `AddAdmobSymbol` to activation affect of admob plugin

![image](https://github.com/pancake-llc/heart/assets/44673303/bebecdc0-d5c2-461d-9fc2-59cbdbdb585a)

### _APPLOVIN_

![image](https://github.com/pancake-llc/heart/assets/44673303/effa89ce-c279-4573-910e-1479ff502252)

1. Age Restrictd User

    - To ensure COPPA, GDPR, and Google Play policy compliance, you should indicate when a user is a child. If you know that the user is in an age-restricted category (i.e., under
      the age of 16), set the age-restricted user flag to true

    - If you know that the user is not in an age-restricted category (i.e., age 16 or older), set the age-restricted user flag to false

### _USAGE_

![image](https://github.com/pancake-llc/heart/assets/44673303/0bbbe5d2-7e25-4973-bffe-2b9388a584d9)


Decrale ad unit variable in context you want to display ad and call method show of them

```c#
public AdUnitVariable rewarded;

...

rewarded.Show();
```


### Update current use network

- by default applovin will be used to show ad, you can use the following syntax to change network use to show ad

```c#
[SerializeField] private ScriptableEventString changeNetworkEvent;

changeNetworkEvent.Raise("admob");
```


## Chain method

```csharp
      banner.Show()
            .OnDisplayed(() => { Debug.Log("[ADVERTISING]: banner displayed"); })
            .OnClosed(() => { Debug.Log("[ADVERTISING]: banner closed"); })
            .OnLoaded(() => { Debug.Log("[ADVERTISING]: banner loaded"); })
            .OnFaildedToLoad(() => { Debug.Log("[ADVERTISING]: banner failded to load"); })
            .OnFaildedToDisplay(() => { Debug.Log("[ADVERTISING]: banner failded to display"); });
```

```csharp
    rewarded.Show()
            .OnDisplayed(() => { Debug.Log("[ADVERTISING]: rewarded displayed"); })
            .OnClosed(() => { Debug.Log("[ADVERTISING]: rewarded closed"); })
            .OnLoaded(() => { Debug.Log("[ADVERTISING]: rewarded loaded"); })
            .OnFaildedToLoad(() => { Debug.Log("[ADVERTISING]: rewarded failded to load"); })
            .OnFaildedToDisplay(() => { Debug.Log("[ADVERTISING]: rewarded failded to display"); })
            .OnCompleted(() => { Debug.Log("[ADVERTISING]: rewarded completed"); })
            .OnSkipped(() => { Debug.Log("[ADVERTISING]: rewarded skipped"); });
```

There is a problem with applovin according to their docs
- Interstitial
> Fired when an interstitial ad is displayed (may not be received by Unity until the interstitial ad closes).
> Admob still work correctly


- Rewarded
> For Applovin :  Fired when a rewarded ad is displayed (may not be received by Unity until the rewarded ad closes).
> Admob still work correctly

This results in Interstitial and Rewarded OnDisplayed callbacks being called at ad closed instead of when the ad is displayed as desired.

#### Notes

1. [Setting scripting symbols for Editor script compilation](https://docs.unity3d.com/Manual/CustomScriptingSymbols.html)

```text
If you need to define scripting symbols via scripts in the Editor so that your Editor scripts are affected by the change, you must use PlayerSettings.SetScriptingDefineSymbolsForGroup. However, there are some important details to note about how this operates.

Important: this method does not take immediate effect. Calling this method from script does not immediately apply and recompile your scripts. For your directives to take effect based on a change in scripting symbols, you must allow control to be returned to the Editor, where it then asynchronously reloads the scripts and recompiles them based on your new symbols and the directives which act on them.

So, for example, if you use this method in an Editor script, then immediately call BuildPipeline.BuildPlayer on the following line in the same script, at that point Unity is still running your Editor scripts with the old set of scripting symbols, because they have not yet been recompiled with the new symbols. This means if you have Editor scripts which run as part of your BuildPlayer execution, they run with the old scripting symbols and your player might not build as you expected.
```
