# `buildfire.navigation.navigation`
Use this property to navigate to other plugins, home or even an external web page

### `buildfire.navigation.navigateTo (pluginId, instanceId, title)`
Use this method to **navigate away to a different plugin**. This is used commonly in **Launcher or Folder type plugins.** 

* arguments *
* `pluginId` the id of the plugin type you'd like to navigate to
* `instanceId` the instance of the plugin you'd like to navigate to
* `titel` the title that should show up in the title bar once the plugin is loaded

***
### `buildfire.navigation.navigateHome ()`
Closes out the current plugin and **navigates to the Home Plugin.**


***


### `buildfire.navigation.openWindow: function(url,target,callback)`

Use this to open a web page in the app browser or in the system browser 

*arguments*
* `url` (string) contains the url of the web page you'd like to open
* `target` (string) Optional value that indicates how to open the web page
    * `_blank` [Default] open web page in app browser 
    * `_system` open web page in system browser
* `callback` a function that gets called when the window closes

*example*
`buildfire.navigation.openWindow('http://google.com','_system');`

***