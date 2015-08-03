##How to use Notifications

#Description
Buildfire Notifications is used to serve the notifications in the app.This article goes through the steps for using Notifications in your plugin.

#To use notifications, you need to use buildfire:
	var options={};
	buildfire.notifications.alert(options, callback);

#Methods:	
    buildfire.notifications.alert(options, callback);
Options:
message: Dialog message. (String)
title: Dialog title. (String) (Optional, defaults to Alert)
buttonName: Button name. (String) (Optional, defaults to OK)


    buildfire.notifications.confirm(options, callback);
Options:
message: Dialog message. (String)
title: Dialog title. (String) (Optional, defaults to Confirm)
buttonLabels: Array of strings specifying button labels. (Array) (Optional, defaults to [OK,Cancel])


    buildfire.notifications.prompt(options, callback);
Options:
message: Dialog message. (String)
title: Dialog title (String) (Optional, defaults to Prompt)
buttonLabels: Array of strings specifying button labels (Array) (Optional, defaults to ["OK","Cancel"])
defaultText: Default textbox input value (String) (Optional, Default: empty string)


    buildfire.notifications.beep(options, callback);
Options:
times: The number of times to repeat the beep. (Number)


    buildfire.notifications.vibrate(options, callback);
Options:
milliseconds: Milliseconds to vibrate the device, where 1000 milliseconds equals 1 second. (Number).
