# Description
Action Items is an object that represent an action to take. Could be a link to open in a browser, could be a telephone number to call or sms, could be an address to navigate to. The details of the objects shouldnt concern you all you need to do is save it in your datastore and when its time to execute an item just call 

### `buildfire.actionItems.showDialog (actionItem <optional> , options <optional> , callback)`
This function will be used in the control. This will popup a dialog for the App Owner to create an Action Item.

*arguments*
* `options`
    * `showIcons` {bool}: Specifies if you want to show the “icons” tab (Default: false)

* `actionItem` this is an optional parameter that allows you to pass a previously saved actionItem that the user would like to edit

* `callback` function that will be called when the action item dialog is completed

* Here is an example for an action item object which returned after filling the dialog : 

```
"title: "build fire",
"url": "https://www.facebook.com/buildfireapps",
action: "linkToWeb",
openIn: "browser",
actionName: "Link to Web Content"
```

![](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/actionItemDialog.png)

### `buildfire.actionItems.execute(actionItem,callback)`

This is to be used on the widget side. it will take a previously saved actionItem and execute it. If its a link it will open a browser, if its a tel it will call a phone number ...etc

*arguments*
* `actionItem` previously saved action item you'd like to execute.

* `callback` is a function that is called when the execution is complete.


