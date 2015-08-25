* Plugin.JSON: This file is meant to configure the related preferences for your plugin .

## Config File Elements: 

* author (**Required**) : the Developer/Author name for the plugin.
   * Example : 
   ` "author":"Harry Potter" ` 

* pluginName : the name for your plugin.
 * Example : 
   ` "pluginName":"Event Calendar" `
   * Required
* pluginDescription : a short and meaningful description for your plugin .
  * Example : 
   ` "pluginDescription":"This is a simple Event Calendar plugin" `
   * Required
* supportEmail : Your support Email for your plugin which will be used by App Owners for reporting bugs or suggestions .
  * Example : 
   ` "supportEmail":"support@buildfire.com" `
   * Required
* control : this Element will be used to enable/disable the plugin major components which is   Control,Design,Settings
  * Required
  * Example : 
  ```
    "control":{
    "content":{
      "enabled":true
    }
    , "design":{
      "enabled":true
    }
    , "settings":{
      "enabled":false
    }
  }
```

* features: The supported features for your plugin .
  * Example : 
   ` "features" : [{"name" : "GPS"} ,{"name" : "Bluetooth"}] `

* languages: The supported languages for your plugin
  * Example : 
   ` "languages" : ["en" , "fr"] `
  * Note : You must use the abbreviation for the language .

## Here is a full example for plugin.json file : 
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
