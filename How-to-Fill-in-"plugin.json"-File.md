# Plugin.JSON
 
This file is meant to configure the related preferences for your plugin.

***

## How to fill in `plugin.json`

### Config File Elements: 

* `author` (**required**) : the developer/author's name for the plugin.

    _example_ : 

   ` "author":"Harry Potter" ` 

* `pluginName` (**required**) : the name for the plugin.

   _example_ : 

   ` "pluginName":"Event Calendar" `

* `pluginDescription` (**required**) : a short and meaningful description for your plugin .

   _example_ : 

   ` "pluginDescription":"This is a simple Event Calendar plugin" `

* `supportEmail` (**required**) : the support email for the plugin which will be used by App Owners for reporting bugs or suggestions.

   _example_ : 

   ` "supportEmail":"support@buildfire.com" `

* `control` (**required**) : this element will be used to enable/disable the plugin major components (**Control, Design, Settings**) and allows defining additional **Custom Tabs** to show on the control.

   _example_ : 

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
        /* optional */
        , "customTabs": [
            { "title": "BuildFire.com", "url": "http://www.buildfire.com" },
            { "title": "Custom Control", "url": "/customTab/index.html" }
        ]
      }
```
    * `customTabs` (**not required**) : tabs defined here will be appended to the control tabs and will have the specified URL loaded into the tab when opened. If the URL is a relative URL then it must map to a local file under **Control** folder.
* `widget` (**not required**) : this element will be used to show/hide the emulator on the BuildFire control panel and make your plugin controller full width when your plugin gets loaded on the control panel .
   

   _example_ : 

  ```
     "widget":{
      "enabled": false or true / default : true
    }
  ```


* `features`: the supported features for your plugin.

   _example_ : 

   ` "features" : [{"name" : "GPS"} ,{"name" : "Bluetooth"}] `

* `languages`: the supported languages for your plugin

   _example_ : 

   ` "languages" : ["en" , "fr"] `
  * _Note_ : you **must use** the abbreviation for the language.

* `enableOfflineSupport`: this element will be used to specify whether the plugin on the mobile device side supports working offline (without an internet connection) or does the plugin not support this feature. An example is if your plugin pulls content from third party server, it will work on offline mode.

   _example_ : 

   ` "enableOfflineSupport" : true `
  * _Note_ : Datastore operations are supported in both online and offline mode.


## Here is a full example for plugin.json file : 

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
	  "languages" : ["en" , "fr"],
	  "enableOfflineSupport": true
	}

## Customize Control Panel Behavior in Plugin.JSON
 
You can customize the behavior of your control panel using these optional plugin.json values. Note: These features are not yet in production, but are coming soon.

### Control Elements: 

* `removeHeader` : hides the head of the plugin control, when set to true

    _example_ : 

   ` "removeHeader": true ` 

* `height` : sets the height of the control area, in pixels

   _example_ : 

   ` "height": 600 `

### Root Elements: 

* `disableDelete ` : if set to true, once the plugin has been added to an app, it can't be deleted.

   _example_ : 

   ` "disableDelete": true `

* `singleton ` :  if set to true, once the plugin has been added to an app, another instance can't be added.

   _example_ : 

   ` "singleton": true `

### Menu Elements: 

This features allows you to add a link to your plugin instance(s) from the left hand navigation of the control panel. The menu item can be a top level link, or can be a submenu item under "Plugins". You can specify the text used for the menu item, and the order to display the menu item. 

The sort is ordered from lowest to highest. For example, and item with a sort of 1, will appear before an item with a sort of 2. The out of the box menu items have a sort of 0. Therefore if you wish your menu item to come before the out of the box menu items, you need to specify a negative number.

Each plugin can have one menu item. A single app can multiple custom menu items; one for each plugin that specifies a custom menu item. The sort order between menu items is respected.

_example_ : 

  ```
    "menu":{
        "root": "Plugins" //Submenu item under Plugins
        , "item": "My Plugin"
        , "sort": -1 //Appear as the first item in the submenu
      }
``` 
_example_ : 

  ```
    "menu":{
        "root": "" //Top level menu item
        , "item": "My Plugin"
        , "sort": 1 //Appear on the bottom
      }
``` 