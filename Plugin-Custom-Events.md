## Description
Plugin events are useful to give the customer detailed analytics of the user's behavior in your plugin. You can do that by registering you plugin events in the control side of your plugin, and then you track those events on  the widget side.

### Register Event

**`buildfire.analytics.registerEvent(event, options, callback);`**

This function used to register an event for your plugin.

### **arguments**

* `event:` (Object)
	* `title:` Event name, customer will see this on the control side under analytics tab. (String)
	* `key:` Unique key for the registered event. (String)
	* `description:` Description of the plugin event. (String)

* `options:` (Object)
	* `silentNotification`: Determine wether you want to display a notification to the customer, with the new registered event. (Boolian, Default: false)

* `callback(err,result):` (Function)

### Unregister Event

**`buildfire.analytics.unregisterEvent(key,callback);`**

This function used to unregister an event for your plugin.

### **arguments**

* `key:` Your plugin event key. (String)

* `callback(err,result):` (Function)

**Example (Control Side):** 

```
 //register plugin events for analytics
 function registerEvent(title, key, description, silentNotification) {
     buildfire.analytics.registerEvent({
         title: title,
         key: key,
         description: description
     }, {silentNotification: silentNotification});
 }

 registerEvent('Contact Us', 'contact_us', 'Customers who clicked on Contact Us');
 registerEvent('Purchase', 'purchase', 'Customers who clicked on Purchase');
 registerEvent('Add To Cart', 'add_to_cart', 'Customers who clicked on Add To Cart');
 registerEvent('Help', 'help', 'Customers who clicked on Help');
```

**Example (Widget Side):** 

```
 buildfire.analytics.trackAction('contact_us');
 buildfire.analytics.trackAction('purchase');
 buildfire.analytics.trackAction('add_to_cart');
```