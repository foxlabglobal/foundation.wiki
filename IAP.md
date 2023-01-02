Easy IAP in Unity

Enable IAP module via menu `Tools` > `Pancake` > `Wizard`

![Screenshot_3](https://user-images.githubusercontent.com/44673303/210248071-46739f6c-a180-4950-af07-6cf80998a6d9.jpg)


## Settings

<p style="text-align: center;"><img src="https://cdn.jsdelivr.net/npm/yenmoc-assets@1.0.43/img/iap-setting.png" width="600"  alt=""/></p>

1. Auto Init : Always true, when game starting IAPManager auto initialize

2. Skus : List of product id
    - Id : Default id use when override mark false
    - Android Id : Product id use for android platfom when override mark true
    - iOS Id : Product id use for ios platfom when override mark true
    - Product Type:
        - Consumable : (pay everytime)
          A consumable In-App Purchase must be purchased every time the user downloads it. One-time services, such as fish food in a fishing app, are usually implemented as
          consumables.
        - Non-Consumable : (one time payment)
          Non-consumable In-App Purchases only need to be purchased once by users. Services that do not expire or decrease with use are usually implemented as non-consumables, such
          as new race tracks for a game app.
        - Subscriptions : (will deduct money from your credit card on a cycle complete)
          Subscriptions allow the user to purchase updating and dynamic content for a set duration of time. Subscriptions renew automatically unless the user opts out, such as
          magazine subscriptions.

3. Button Generate Script:

Generate script contains all method purchase for all skus definition in IAPSettings.asset. Then you can call method inside ProductImpl class to make specific item purchase

## Purchase

To make item purchase you can call through class named `Product`

```c#
Product.PurchaseRemoveads(); // ex call purchase remove ads item
```

## Handle Purchase Event

There are two ways to control purchase processing success or failure

- The first way

You need create your custom class handle event purchase like the code below. Then attach it to an object in your scene has popup shop. IAPManager is initialized automatically so don't worry about null error

```c#
using Pancake.IAP;
using UnityEngine;

public class IAPListener : MonoBehaviour
{
    private void Awake() { Init(); }

    private static void Init()
    {
        IAPManager.OnPurchaseSucceedEvent += OnMyPurchaseSucceed;
        IAPManager.OnPurchaseFailedEvent += OnMyPurchaseFailed;
    }

    private static void OnMyPurchaseFailed(string productId)
    {
        switch (productId)
        {
            case "com.larnten.removeads":
                Debug.Log("Remove Ad Failed!");
                break;
            // TO_DO
        }
    }

    private static void OnMyPurchaseSucceed(string productId)
    {
        switch (productId)
        {
            case "com.larnten.removeads":
                Debug.Log("Remove Ad Completed!");
                break;
            // TO_DO
        }
    }
}
```

- Second way

You can use chain method to handle callback purchase success

```c#
        private static void OnButtonRemoveAdsClicked()
        {
            Product.PurchaseRemoveads()
                .OnCompleted(() =>
                {
                    Debug.Log("Remove Ad Completed!");
                    // TO_DO
                });
        }
```

## Restore Purchase

Restore purchase only applies to Non-Consumable items

Restore Purchase is a mandatory feature on iOS to be able to be released to the store.

On Android when you successfully purchased RemoveAds. Then you uninstall your game and reinstall it. If you click buy remove ads again, google play system will report that you already own this item and can't buy it again, now the user has removed ads but the game still displays ads (incorrect). We will need to handle restore purchase of the user's purchased items so that the user avoids this situation.

On Android restore purchase will be called automatically when you reinstall the game. On ios you will need to create a restore purchase button for the user to click

When the restore is successful, it will automatically call the successful purchase callback of each item for further processing for the user

If you implement the callback by `first way` above you still need to create an extra listener same the `second way` to handle the restore purchase and attach this in launcher scene


## Receipt validation

Receipt validation is performed using known encryption keys. For your application, this is an encrypted Google Play public key, and/or Apple's certificates.

If a user can replace these, they can defeat your receipt validation checks, so it is important to make it difficult for a user to easily find and modify these keys.

Unity IAP provides a tool that can help you obfuscate your encryption keys within your Application. This confuses or jumbles the keys so that it is much harder for a user to acces them. In the Unity menu bar, go to `Services` > `In-App Purchasing` > `IAP Receipt Validation Obfuscator`.

<p style="text-align: center;"><img src="https://user-images.githubusercontent.com/44673303/209360408-1c3dd81b-3181-47e2-a7c0-680025c9da64.jpg" width="600"  alt=""/></p>
<p style="text-align: center;"><img src="https://user-images.githubusercontent.com/44673303/209360419-102edefa-95d5-4005-8aa4-a0a3561486c9.jpg" width="600"  alt=""/></p>

This window encodes Apple's root certificate, [StoreKit Test certificate](https://developer.apple.com/documentation/Xcode/setting-up-storekit-testing-in-xcode) (which are bundled with Unity IAP) and your Google Play public key (copied by you from the application's [Google Play Developer Console's Services & APIs](https://developer.android.com/google/play/licensing/setting-up.html) page) into different C# classes: AppleTangle, AppleStoreKitTestTangle, and GooglePlayTangle. These are added to your project for use in the next section.


After clicking the `Obfuscate Google Play License Key` button it will give us 3 files : `GoogleplayTangle`, `AppleTangle` and `AppleStoreKitTestTangle` 

![Screenshot_4](https://user-images.githubusercontent.com/44673303/209361044-f7c58aae-e045-498e-884d-27e1a81120c9.jpg)

