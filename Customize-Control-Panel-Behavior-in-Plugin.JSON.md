# Customize Control Panel Behavior in Plugin.JSON
 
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