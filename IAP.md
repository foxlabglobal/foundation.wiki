Easy IAP in Unity

<p style="text-align: center;"><img src="https://cdn.jsdelivr.net/npm/yenmoc-assets@1.0.43/img/iap-setting.png" width="600"  alt=""/></p>

## Settings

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

You need create your custom class handle event purchase like the code below. Then attach it to an object in your initialization scene. IAPManager is initialized automatically so don't worry about null error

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