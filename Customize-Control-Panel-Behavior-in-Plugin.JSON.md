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

* `disableDelete ` : once the plugin has been added to an app, it can't be deleted.

   _example_ : 

   ` "disableDelete": true `

* `singleton ` : once the plugin has been added to an app, and instance can't be added.

   _example_ : 

   ` "singleton": true `
