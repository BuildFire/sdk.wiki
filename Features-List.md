# Features
 
There are some features should be added to your plugin.json features list to allow your plugin to do certain things and communicate with the device.

***


* `Bluetooth`: this feature will allow your plugin to communicate with the device Bluetooth functionality 

    _example_ : 

   ` "features" : [{"name" : "Bluetooth"}] ` 

* `iBeacon `: this feature will allow your app to listen in to iBeacon ranges and wake up 

    _example_ : 

   ` "features" : [{"name" : "iBeacon"}] ` 

* `BackgroundAudio`: this feature will allow the Background Audio to be working.

    _example_ : 

   ` "features" : [{"name" : "BackgroundAudio"}] `


* `Geo`: this feature will allow the Geo functionality to be working.

    _example_ : 

   ` "features" : [{"name" : "Geo"}]  `

* `BackgroundMode`: this feature will allow the app to function while the background or if the phone is locked.

    _example_ : 

   ` "features" : [{"name" : "Geo"}]  `



* `Calendar` : this feature will allow the Calendar functionality to be working.

    _example_ : 

   ` "features" : [{"name" : "Calendar"}] `

* `Local Notification`: this feature will allow the app to send local notifications.

    _example_ : 

   ` "features" : [{"name": "localNotification"}] `

* `Sharing`: this feature will allow your plugin to use sharing functionality.

    _example_ : 

   ` "features" : [{"name" : "sharing"}] `

## Here is an example of plugin.json with more than one feature needed
```
{
  "author":"Harry Poter"
  ,"pluginName":"Event Calendar "
  ,"pluginDescription":"This is a simple Event Calendar"
  ,"supportEmail":"support@buildfire.com"
  ,"control":{
    "content":{
      "enabled":true
    }
    , "design":{
      "enabled":true
    }
    , "settings":{
      "enabled":false
    }
  },
  "features" : [{"name" : "GPS"} ,{"name" : "Bluetooth"}],
  "languages" : ["en" , "fr"]
}
```