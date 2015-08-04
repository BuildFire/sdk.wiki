# `buildfire.js`
`buildfire.js` is an **open source framework** provided to plugin developers to allow their plugin to have **access and integrate with the BuildFire platform.**

Both the **control and widget** sections of a plugin **need to import `buildfire.js`**

`buildfire.js` can be found in the root folder of your **sdk** in the scripts folder: 

#### `[root]/scripts/buildfire.js`

***

When referencing `buildfire.js`, make sure you do so with a **relative path** because your plugin will be moved around in many environments and your root will constantly change; however, **your relative path to `buildfire.js` should remain the same.**

*example*

* from your widget 

####`<script type="text/javascript" src="../../../scripts/buildfire.js"></script>`

* from your control

####`<script type="text/javascript" src="../../../scripts/buildfire.js"></script>`

***

##Out of the box
Just by referencing the file, you will be exposed to the **`buildfire` singleton object**. Just like JQuery exposes `$` or Angular exposes `angular`, BuildFire exposes `buildfire`

Automatically **additional CSS files are added** to your document. [Bootstrap](http://getbootstrap.com) and environment specific CSS are added into your *control* and *widget* pages. (see [BuildFire-Style-Guide](https://github.com/BuildFire/sdk/wiki/BuildFire-Style-Guide) for additional CSS helpers)

## `buildfire.js` Methods
### `buildfire.navigateTo (pluginId, instanceId, title)`
Use this method to **navigate away to a different plugin**. This is used commonly in **Launcher or Folder type plugins.** (see Plugin Navigation LINK)

### `buildfire.navigateHome ()`
Closes out the current plugin and **navigates to the Home Plugin.**


***

### `buildfire.appearance.setHeaderVisibility(value)`

Use this to hide and show the Header in the Control Panel - Control section. Use this in your control content, 
![Header](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/header.png)

*areguments*
* `value` (bool) 'true'/'false'
*example*
`buildfire.appearance.setHeaderVisibility(false);`

***


### `buildfire.openWindow: function(url,target,callback)`

Use this to open a web page in the app browser or in the system browser 

*areguments*
* `url` (string) contains the url of the web page you'd like to open
* `target` (string) Optional value that indicates how to open the web page
    * `_blank` [Default] open web page in app browser 
    * `_system` open web page in system browser
* `callback` a function that gets called when the window closes
*example*
`buildfire.openWindow('http://google.com','_system');`

***


## `buildfire.js` Properties
### `buildfire.analytics` see [How to use Analytics](https://github.com/BuildFire/sdk/wiki/How-to-capture-Analytics-for-your-plugin)
### `buildfire.datastore` see [How to use Datastore](https://github.com/BuildFire/sdk/wiki/How-to-use-Datastore)
### `buildfire.imageLib` see [How to use Image Library](https://github.com/BuildFire/sdk/wiki/How-to-use-ImageLib)