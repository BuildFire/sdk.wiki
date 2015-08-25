* Plugin.JSON: This file is meant to configure the related preferences for your plugin .

## Config File Elements: 

* author (**Required**) : the Developer/Author name for the plugin.
   * Example : 
   ` "author":"Harry Potter" ` 

* pluginName (**Required**) : the name for the plugin.
 * Example : 
   ` "pluginName":"Event Calendar" `

* pluginDescription (**Required**) : a short and meaningful description for your plugin .
  * Example : 
   ` "pluginDescription":"This is a simple Event Calendar plugin" `

* supportEmail (**Required**) : The support Email for the plugin which will be used by App Owners for reporting bugs or suggestions .
  * Example : 
   ` "supportEmail":"support@buildfire.com" `

* control (**Required**) : this Element will be used to enable/disable the plugin major components which is   Control,Design,Settings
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
