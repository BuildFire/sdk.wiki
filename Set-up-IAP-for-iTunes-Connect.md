## Configuring IAP in iTunes Connect

Note: The first submission of IAP, requires a new version to be submitted to Apple. Subsequent submissions of IAPs do not require a new app submission.
### Set up Agreements, Tax and Banking. 
This is very important. If you do not have a paid apps contract with Apple, you cannot use IAP. In iTunes Connect select the Agreements, Tax and Banking icon:

![](	 https://s3-us-west-2.amazonaws.com/pluginserver.prod/docResources/IAP/iOS/agreements-tax-bankinbg.png)     ￼
    
You need to request the Paid Applications contract. Then you need to fill out your contact, banking and tax information. If any of these are not completed, IAP will not work. 
    When you are completed, your contracts should look like this (Note, contract number has been redacted)
    ￼
![](https://s3-us-west-2.amazonaws.com/pluginserver.prod/docResources/IAP/iOS/agreements-setup.png)

For more information on setting up contracts, please read [this article](https:// developer.apple.com/library/content/documentation/LanguagesUtilities/Conceptual/ iTunesConnect_Guide/Chapters/ManagingContractsandBanking.html).
If you need help with your tax info, please contact an certified accountant.

### Set up products in iTunes Connect.
     
* Once you have your agreements, set up in iTunes, you need to create products for your app.

![](https://s3-us-west-2.amazonaws.com/pluginserver.prod/docResources/IAP/iOS/my-apps.png)
* Under the app that you want to add purchases to, select "Features" and select "In- App Purchases"

![](https://s3-us-west-2.amazonaws.com/pluginserver.prod/docResources/IAP/iOS/IAP+Menu.png)
* Add an In App Purchase by selecting the + button

![](https://s3-us-west-2.amazonaws.com/pluginserver.prod/docResources/IAP/iOS/add-products.png)
* Select Non-Consumable Product. Note: Only Non-Consumable products are supported currently.
* Complete the form for your product. All information needs to be completed before your IAP will be valid. The most important field on this form is Product ID. This is a unique identifier which your app will use when completing transactions. It will also be needed when you enter these products into BuildFire. Also make sure that your product is "cleared for sale." If you have completed all fields, your list of purchases should look like this:
![](https://s3-us-west-2.amazonaws.com/pluginserver.prod/docResources/IAP/iOS/added-product.png)

For further information, please see [this link](https://developer.apple.com/library/content/documentation/LanguagesUtilities/Conceptual/ iTunesConnectInAppPurchase_Guide/Chapters/Introduction.html): 