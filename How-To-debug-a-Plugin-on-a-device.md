#How To debug a Plugin on a device

Finding bugs on devices can be daunting. With the different platforms, version and devices finding an illusive bug can give you gray hair.

The BuildFire SDK gives you a very simple way to expose your console logs on the device. 

##Logging
The good news is, you dont need to do anything different than what you already do when logging events to the console with `console.log`, `console.debug`, `console.warn` and `console.error`
The BuildFire SDK will collect these logs and expose them when ready

##Displaying the logs
Load an instance of your plugin in app then tap/click the Title 5 times
![Click the title 5 times](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/TitleClick.png)

Then the logs will appear.

