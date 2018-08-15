# Buildfire Firebase Integration

**buildfire.services.firebase**

This is a built in API that allows your control or widget to integrate with **Firebase - Google**.

This service requires you to include `buildfire/services/firebase/firebase.js` with your plugin

**From the Control**
`<script src="../../../../scripts/buildfire/services/firebase/firebase.js"></script>`

**From the Widget**
`<script src="../../../scripts/buildfire/services/firebase/firebase.js"></script>`



Running Example: https://github.com/BuildFire/simpleBuildFireJSExamples/tree/master/exampleFirebaseIntegrationplugin

##  Prerequisites

Before start working with this service, first you need to generate your own integration token from integration page found in [BuildFire Developer Portal](http://dev.buildfire.com).

In the integration page you will need to add your private firebase certificate. You can download your certificate from **[Firebase Console](https://console.firebase.google.com")** ➡️**Project settings** ➡️**Service Accounts (TAB)**, then click on **GENREATE NEW PRIVATE KEY** to download the certificate **JSON** file.
Then you will have to assign whatever plugins you need to allow them to integration to your firebase database, then take the generated integration token to use it in your plugin.

#### NOTE:
Reminder you still need to include your own firebase sdk

`<script src="https://www.gstatic.com/firebasejs/XXX.XXXX.XXX/firebase.js"></script> `


### Methods

**`createCustomToken(options, callback)`** : used for FireBase custom login. This will integrate on the server-side to create an authenticated custom token on firebase. It will also port over a buildfire user record to your database.

* `options`: object
	* `integrationToken`: string
	* `forceLogin`: boolean (optional), will force cached users to login again to firebase

* `callback(err, data)`: callback function after create custom token is completed. Data contains a token property, which is the custom token gererated by firebase.

### Example
```
buildfire.services.firebase.createCustomToken(
   {integrationToken: "Your Integration token"},
   function (e, r) { 
    if(r) console.log(r.token); 
   }
);
```

> After calling the custom token you will have the buildfire user added to your firebase under buildfire database that you provided in the integration page.