Easy IAP in Unity

<p style="text-align: center;"><img src="https://cdn.jsdelivr.net/npm/yenmoc-assets@1.0.43/img/iap-setting.png" width="600"  alt=""/></p>

### _SETTING_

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
    - Generate script contains all method purchase for all skus definition in IapSettings.asset
    - Then you can call method inside ProductImpl class to make specific item purchase

```c#
Product.PurchaseRemoveads(); // ex call purchase remove ads item
```

4. You need to attach your custom event callback (purchase success and purchase faild) manual by following way, IAPManager is initialized automatically so don't worry about null
   error

```c#

        public static void Init()
        {
            IAPManager.OnPurchaseSucceedEvent += YourHandlePurchaseSucceedEvent;
            IAPManager.OnPurchaseFailedEvent += YourHandlePurchaseFailedEvent;
        }

        private static void YourHandlePurchaseFailedEvent(string productId)
        {
            switch (productId)
            {
                case "com.larnten.removeads":
                    break;
                // TO_DO
            }
        }

        private static void YourHandlePurchaseSucceedEvent(string productId)
        {
            // TO_DO
        }

```

- or you can use chain method to handle callback purchase success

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