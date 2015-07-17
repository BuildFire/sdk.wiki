# Datastore
Datastore is a **framework provided in buildfire.js** that allow the plugin developer to save and retrieve simple and complex data. The framework **facilitates CRUD operations** common to all data operations as well as searching, sorting and paging complex data.

This service also takes care of _all server side infrastructure to unburden the developer and app owner for developing the server side components and the costs of running a server_. This service is provided **out of the box at no additional change**.

The datastore service also handles complex synchronizations between the control and widget. For example, it will **notify the widget when the control has made changes** to the data. It also handles **caching** of data and other performance enhancements.

The use of the **datastore is completely optional**. The developer may choose to communicate with his own custom api. The only **caveat** to keep in mind is when a plugin is in draft mode of live mode (see publish). You can work around this with publish web hooks (see publish web hooks)

##How to use Datastore
Every plugin page must import `buildfire.js` framework. This exposes the `buildfire` object. Within the `buildfire` object there is a property called `datastore` accesses via **`buildfire.datastore`**


