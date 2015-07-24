## Plugins
* [Video tutorial here](https://youtu.be/ex3bpoQ5ySY) , _first read_ [How to setup your development environment](https://github.com/BuildFire/sdk/wiki/How-to-setup-your-development-environment)


### What is a Plugin?
Plugins are components that are added to a BuildFire app (http://buildfire.com) to add additional functionality to the platform.

Plugins are written in HTML and JavaScript with a few restrictions:
* Plugin files must be written within the __required folder structure__, so that the system can identify and import it correctly
* Plugin HTML files must be styled with __bootstrap__ (http://getbootstrap.com) so that your pages will be styled with theme that the app owner has chosen
* Plugin HTML files must import __buildfire.js in the header__ of the document in order to access the platform, context and device

### Plugin Structure
![file system](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/structure.png?q=9)

Plugins consists of three major components:
* the Config (plugin.json)
* the Control
  * Context
  * Design
  * Settings
* the Widget
* The Resources 
  * Note :This folder only for default widget icon and default widget image , You can replaces those two files if you need to override the default widget Image and default icon Image , Don't add any other files in this folder.


#### the Config (plugin.json)
The configuration of each plugin is placed in a file on the root of the plugin called __plugin.json__. This JSON file consists of all the settings the plugin requires

#### the Control (folder)
The Control is the part of the code that is added to the App Control Panel to help configure your plugin
the control has 3 sections/__sub folder__ *each of which have their own index.html start page*:
* content
* design
* settings

#### the Widget (folder)
The Widget is the part that is rendered on the device. It consumes the configuration made from the control and displays the output.


![Control Panel](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/Control+Panel.png?v=1)



# Watch [How to create a plugin tutorial](https://youtu.be/ex3bpoQ5ySY)