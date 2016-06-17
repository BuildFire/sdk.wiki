### `buildfire.notifications.localNotification`

This is a built in API that allows your widget to schedule local notifications. (Note: pending release.)

#### Methods
*  `requestPermissions(callback)`: use this method to request permissions to notifications from the device.
   * `callback (err, data)`: callback function called when permissions are accepted or rejected. Data is true if the permissions are granted or false if they are not.

* `schedule(options, callback)`: use to schedule a notification
  * options: object
    * title: string
    * text: string
    * at: Date, representing the time to send the notification.
    * data: object (optional), data that you want to persist for when the notification is clicked or triggered.
    * returnToPluginInstanceId string (optional)
 * `callback(err, data)`: callback function after the notification scheduling is completed. Data contains an id property, which is the id of the newly scheduled notification.

* `cancel(notificationId, callback)`: use to cancel a scheduled notification.
  * notificationId: The id of the notification that you wish to cancel.
  * `callback(err, data)`: callback function when the notification is canceled. Data contains an id property, which is the id of the newly scheduled notification.

#### Handlers
* `onClick(callback)`: calls the  callback function whenever a local notification is clicked.
    * callback(data): `data` is an object. It originates from the options.data property which is passed in the schedule call.
