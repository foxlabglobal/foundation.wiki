Enable Advertising module via menu `Tools` > `Pancake` > `Wizard`

![Screenshot_3](https://user-images.githubusercontent.com/44673303/210248071-46739f6c-a180-4950-af07-6cf80998a6d9.jpg)

# Settings


![1](https://user-images.githubusercontent.com/44673303/161428593-fce3bccd-e05c-435f-b482-7f3a3a68b2ef.png)

### _BASIC_

1. Auto Init :
    1. `true` if you want Adverstising to automatically initialize setting at `Start()`
    2. `false` you need to call `Advertising.Initialize()` manually where you want
    3. `Advertising.Initialize()` is required to use other Adverstising APIs

2. [GDPR](https://developers.google.com/admob/unity/eu-consent) : General Data Protection Regulation
    - Under the Google EU User Consent Policy, you must make certain disclosures to your users in the European Economic Area (EEA) and obtain their consent to use cookies or other
      local storage, where legally required, and to use personal data (such as AdID) to serve ads. This policy reflects the requirements of the EU ePrivacy Directive and the
      General Data Protection Regulation (GDPR)

    1. `true` the consent popup will be displayed automatically as soon as `GoogleMobileAds Initialize` is successful if you use Admob for show ad, or `MaxSdk.InitializeSdk()`
       initalize completed when you use `max` for show ad
    2. `false` nothing happened
    3. you can call manual consent form by
    ```c#
        if (!GDPRHelper.CheckStatusGDPR())
        {
            Advertising.ShowConsentFrom();
        }
    ```

- Note:
    - You can also call manually by calling through `Advertising.ShowConsentForm()`
    - On android it will show consent form popup,
    - On ios it will show ATT popup

3. Multi Dex:
    - enable multi dex to fix build gradle error

4. Current Network:
    - the ad network currently used to display ads

6. Privacy & Policy : displayed to edit when GDPR enabled
    - the link to the website containing your privacy policy information

### _AUTO AD-LOADING_

1. Auto Ad-Loading Mode
    1. All : auto load `interstitial ad`, `rewarded ad`, `rewarded interstitial ad`, `app open ad`
2. Ad Checking Interval
    1. ad availability check time. ex: `Ad Checking Interval = 8` checking load ad after each 8 second
3. Ad Loading Interval
    1. time between 2 ad loads. ex: `Ad Loading Interval = 15` the next call to load the ad must be 15 seconds after the previous one

### _ADMOB_

![2](https://user-images.githubusercontent.com/44673303/157592895-32e01024-3de7-41f4-8823-9a9b996371f2.png)

1. BannerAd:
    1. when size banner is SmartBanner you can choose option use Apdaptive Banner

### _MAX_

![3](https://user-images.githubusercontent.com/44673303/157606179-7ea14705-175f-4297-bc96-d4516bee50cf.png)

1. Age Restrictd User

    - To ensure COPPA, GDPR, and Google Play policy compliance, you should indicate when a user is a child. If you know that the user is in an age-restricted category (i.e., under
      the age of 16), set the age-restricted user flag to true

    - If you know that the user is not in an age-restricted category (i.e., age 16 or older), set the age-restricted user flag to false

### _Adverstising_

```c#
Advertising.ShowBannerAd()
Advertising.HideBannerAd()
Advertising.DestroyBannerAd()
Advertising.GetAdaptiveBannerHeight()


Advertising.LoadInsterstitialAd()
Advertising.IsInterstitialAdReady()
Advertising.ShowInterstitialAd()


Advertising.LoadRewardedAd()
Advertising.IsRewardedAdReady()
Advertising.ShowRewardedAd()


Advertising.LoadRewardedInterstitialAd()
Advertising.IsRewardedInterstitialAdReady()
Advertising.ShowRewardedInterstitialAd()


Advertising.LoadAppOpenAd()
Advertising.IsAppOpenAdReady()
Advertising.ShowAppOpenAd()


Advertising.ShowConsentFrom()

```

- you can attach your custom event callback via `Adverstising`

```c#
//Banner
event Action BannerlAdDisplayedEvent;
event Action BannerlAdClosedEvent

//Intestitial
event Action InterstitialAdCompletedEvent;
event Action InterstitialAdDisplayedEvent;

//Rewarded
event Action RewardedAdCompletedEvent;
event Action RewardedAdSkippedEvent;  
event Action RewardedAdDisplayedEvent;
event Action RewardedAdClosedEvent;   

//Rewarded Interstitial
event Action RewardedInterstitialAdCompletedEvent;
event Action RewardedInterstitialAdSkippedEvent;  
event Action RewardedInterstitialAdDisplayedEvent;
event Action RewardedInterstitialAdClosedEvent;   

//Open Ad
event Action AppOpenAdCompletedEvent;   
event Action AppOpenAdDisplayedEvent;   
```

### Update current use network

- by default admob will be used to show ad, you can use the following syntax

```c#
Advertising.SetCurrentNetwork("name network");

ex: Advertising.SetCurrentNetwork("applovin");
or: Advertising.SetCurrentNetwork(EAdNetwork.AppLovin);
```

1. "admob"
2. "applovin"
3. "ironsource"


```csharp
    public void UseAdmob()
    {
        Advertising.SetCurrentNetwork(EAdNetwork.Admob);
    }

    public void UseApplovin()
    {
        Advertising.SetCurrentNetwork(EAdNetwork.Applovin);
    }
```


## Chain method for `interestitial` and `reward`

```csharp
Advertising.ShowRewardedAd()
  .OnCompleted(() => Debug.Log("[REWARED] COMPLETE"))
  .OnSkipped(() => Debug.Log("[REWARED] SKIP"))
  .OnClosed(() => Debug.Log("[REWARED] CLOSE"))
  .OnDisplayed(() => Debug.Log("[REWARDED] DISPLAY"));
```

```csharp
Advertising.ShowInterstitialAd()
  .OnCompleted(() => Debug.Log("[INTER] COMPLETE"))
  .OnDisplayed(() => Debug.Log("[INTER] DISPLAYED"));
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
