# Overview
This is a built in API that allows your control or widget to integrate with **Stripe Checkout**.

This service requires you to include `buildfire/services/stripe/stripe.js` with your plugin

**From the Control**
`<script src="../../../../scripts/buildfire/services/stripe/stripe.js"></script>`

**From the Widget**
`<script src="../../../scripts/buildfire/services/stripe/stripe.js"></script>`

#### Running Example 
https://github.com/BuildFire/simpleBuildFireJSExamples/tree/master/exampleStripeCheckout

## Stripe Checkout
With stripe checkout you can start accepting payments for your products and create subscription for your services, with buildfire stripe service we made it super easy and simple for you to integrate with it.
The new version of stripe checkout is a smart payment page hosted by **Stripe** that creates payments or subscriptions.

#### Enable checkout in your dashboard
To begin using Checkout, log into the Stripe Dashboard and navigate to the Checkout settings. From here you can enable the client integration and customize the look and feel of your checkout page. please check [stripe docs](https://stripe.com/docs/payments/checkout/client#enable) for more details.

> Make sure to add *`buildfire.com`* and *`pluginserver.buildfire.com`* to the **Domains** section in [Checkout settings page](https://dashboard.stripe.com/account/checkout/settings) before you go *LIVE*.

#### API Keys
This service requires **`Buildfire API Public Key`** and **`Stripe Publishable key`** [Buildfire API Keys](https://github.com/BuildFire/sdk/wiki/API-Keys).

## Methods

### `charge(options,callback)`
Add dynamic product catalog and pricing and charge the customer.
* **`options`**: Object:
  * **`items`**: Array<Object> - a list of items
    * **`name*`**: string - The name for the line item
    * **`description`**: string - The description for the line item
    * **`amount*`**: integer - The amount to be collected per unit of the line item
    * **`currency = 'usd'`**: string - Three-letter ISO currency code, in lowercase. Must be a supported, for more details [check stripe doc](https://stripe.com/docs/currencies)
    * **`quantity = 1`**: integer - The quantity of the line item being purchased
  * **`submitType`**: string - Describes the type of transaction being performed by Checkout in order to customize relevant text on the page, such as the submit button. Supported values are "auto, book, donate, or pay"

* **`callback(err, result)`**: Function
  * **`err`**: Object
  * **`result`**: Object, The result of the completed stripe checkout session

### Example
```
buildfire.services.stripe.charge({
    items: [{
        name: "Test Stripe Product",
        description: "This product has been generated from Buildfire SDK",
        amount: "1000" //equals 10 USD
    }]
}, function (err, result) {
    if (result) {
        console.log("Success Payment");
    }
});
```

### Response Object
```
Response for success charge
{
    "id": "checkout_session_id",
    "object": "checkout.session",
    "billing_address_collection": null,
    "cancel_url": "http://app.buildfire/payments/cancel",
    "success_url": "http://app.buildfire/payments/success"
    "client_reference_id": "unqiue_key_provided_by_buildfire",
    "customer": "customer_id",
    "customer_email": "customer_email_if_provided",
    "display_items": [
        {
            "amount": 1000,
            "currency": "usd",
            "custom": {
                "description": null,
                "images": null,
                "name": "Test Product"
            },
            "quantity": 1,
            "type": "custom"
        }
    ],
    "livemode": false,
    "locale": null,
    "payment_intent": "payment_intent_id",
    "payment_method_types": [
        "card"
    ],
    "submit_type": null,
    "subscription": null,
}
```

### `subscribe`
Subscribe to specific stripe plan defined in your stripe dashboard.
* **`options`**: Object:
  * **`items`**: Array<Object> - a list of items
    * **`planId*`**: string - Plan ID for this item
    * **`quantity = 1`**: integer - Quantity for this item
  * **`trialPeriodDays`**: integer - The number of trial period days before the customer is charged for the first time. Has to be at least 1

* **`callback(err, result)`**: Function
  * **`err`**: Object
  * **`result`**: Object, The result of the completed stripe checkout session

### Example
```
buildfire.services.stripe.subscribe({
    items: [{
        planId: "YOUR_PLAN_ID"
    }],
    trialPeriodDays: 2 // 2 days trial
}, function (err, result) {
    if (result) {
        console.log("Success Subscription");
    }
});
```

## Response Object

```
Response for success subscription
{
        "id": "checkout_session_id",
        "object": "checkout.session",
        "billing_address_collection": null,
        "cancel_url": "http://app.buildfire/payments/cancel",
    	"success_url": "http://app.buildfire/payments/success"
        "client_reference_id": "app_id_123_123",
        "customer": "customer_id",
        "customer_email": "customer_email_if_provided",
        "display_items": [
            {
                "amount": 1300,
                "currency": "gbp",
                "plan": {
                    "id": "plan_id",
                    "object": "plan",
                    "active": true,
                    "aggregate_usage": null,
                    "amount": 1300,
                    "billing_scheme": "per_unit",
                    "created": 1564005954,
                    "currency": "gbp",
                    "interval": "month",
                    "interval_count": 1,
                    "livemode": false,
                    "metadata": {},
                    "nickname": "Monthly",
                    "product": "product_id",
                    "tiers": null,
                    "tiers_mode": null,
                    "transform_usage": null,
                    "trial_period_days": null,
                    "usage_type": "licensed"
                },
                "quantity": 1,
                "type": "plan"
            }
        ],
        "livemode": false,
        "locale": null,
        "payment_intent": null,
        "payment_method_types": [
            "card"
        ],
        "submit_type": null,
        "subscription": "subscription_id"
}
```

### `purchase`
Purchase stripe products defined in your stripe dashboard.
* **`options`**: Object:
  * **`items`**: Array<Object> - a list of items
    * **`sku*`**: string - The ID of the SKU that the customer would like to purchase
    * **`quantity = 1`**: integer - The quantity of the line item being purchased
  * **`submitType`**: string - Describes the type of transaction being performed by Checkout in order to customize relevant text on the page, such as the submit button. Supported values are "auto, book, donate, or pay"

* **`callback(err, result)`**: Function
  * **`err`**: Object
  * **`result`**: Object, The result of the completed stripe checkout session

### Example
```
buildfire.services.stripe.purchase({
    items: [{
        sku: "PRODUCT_SKU_ID",
        quantity: 2
    }]
}, function (err, result) {
   if (result) {
        console.log("Success Purchase");
    }
});
```

### Response Object
```
Response for success purchase
{
    "id": "checkout_session_id",
    "object": "checkout.session",
    "billing_address_collection": null,
    "cancel_url": "http://app.buildfire/payments/cancel",
    "success_url": "http://app.buildfire/payments/success"
    "client_reference_id": "unqiue_key_provided_by_buildfire",
    "customer": "customer_id",
    "customer_email": "customer_email_if_provided",
    "display_items": [
        {
            "amount": 1000,
            "currency": "usd",
            "custom": {
                "description": null,
                "images": null,
                "name": "Test Product"
            },
            "quantity": 1,
            "type": "custom"
        }
    ],
    "livemode": false,
    "locale": null,
    "payment_intent": "payment_intent_id",
    "payment_method_types": [
        "card"
    ],
    "submit_type": null,
    "subscription": null,
}
```