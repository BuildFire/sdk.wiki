* Plugin.JSON: This file is meant to configure the related preferences for your plugin .

## Config File Elements: 

* author : the Developer/Author name for the plugin.
   * Example : 
   ` "author":"Harry Potter" `
* pluginName : the name for your plugin.
 * Example : 
   ` "pluginName":"Event Calendar" `
* pluginDescription : a short and meaningful description for your plugin
  * Example : 
   ` "pluginDescription":"This is a simple Event Calendar plugin" `
* supportEmail : support Email for your plugin
  * Example : 
   ` "supportEmail":"support@buildfire.com" `
* control : this Element will be used to enable/disable the plugin major components which is   Control,Design,Settings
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

* features: The supported features for your plugin
  * Example : 
   ` "features" : [{"name" : "GPS"} ,{"name" : "Bluetooth"}] `

* languages: The supported languages for your plugin
  * Example : 
   ` "languages" : ["en" , "fr"] `


