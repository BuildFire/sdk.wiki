# BuildFire Plugin SDK
This repository provides the framework needed to create a BuildFire Plugin.
Plugins are components that are added to a BuildFire app (http://buildfire.com) to add additional functionality to the platform. 
* __How to create a Plugin__: Plugins are written in HTML and JavaScript with a few restrictions. Click here to read more about [Plugins](https://github.com/BuildFire/pluginTemplate/wiki/Plugins)
* __How to use buildfire.js (the widget framework)__: (small description) click here to read more
* __How to save information (The Datastore)__: 
DataStore is used to store any data related to a plugin with JSON format and each record of data should be identified by the following keys that will allow duplicates (not unique):
app Id
plugin Id
instance Id
tag

   Keys to save and publish plugin Data
These keys should be used in order to save and publish the plugins data:
write Key: used in any save operations
publish Key: used in the publish operation
 * Simple APIs

   * Save API
The request for this api will be as below:
http POST: /plugin/save/:appId/:pluginId/:instanceId/:tag ,Post Body :{ writeKey:"" ,data:{} } 
The app Id, plugin Id, instance Id, tag and the write Key are a mandatory and the data object that is in the post body is what will be saved.
 The saved data will be set always in a “draft copy” and it will not go live until the call for the "Publish API." (The Publish API is mentioned below.)

    * Get API
The request for this api will be as below:
    `http GET: plugin/:appId/:pluginId/:instanceId/:tag/:mode`
If the mode is zero it will “return draft” and if the mode is one it will “return live,” but if there is no “draft copy,” a copy of the live content will return. If there is “no data saved” with the requested keys, a http 404 error will be return
The returned object will be as follows: { id: "unique Id" ,data:{}  }

     * Publish API
The request for this api will be as below: 
    `http POST: /publish/:publishKey`
The app Id and publish Key are a mandatory parameters. This api will filter all the widgets that have “draft copies” and make them “live.”



 * Complex APIs

     * Search API 
The request for this api will be as below:
`URL:http://localhost:88/plugin/search/App101/plugin33/instance2/tag1/0 Post Body: { "filter":{"$or":[{"__$Data.rank": { "$gt": "600", $lt:"900" }},{"__$Data.name":"aaaaa"}]}, "sort":{"field":"rank","desc":true}, page:0, pageSize:10 } `
The result will be an array of objects as follows:` [{ id: "unique Id" ,data:{}}]`
Example Request :  
`http POST: plugin/:appId/:pluginId/:instance:/tag/:mode { filter: mongodb like filter but you need to add "__$Data." as a prefix for any property you want to access ,sort: {"field":"someField","desc":true} ,page: 0 ,pagesize: number of pages limit to 50 }`

     * Insert API 
The request for this api will be as below:
`http POST: /plugin/:appId/:pluginId/:instanceId/:tag { writeKey:"" ,data:"" }`
 The appId ,pluginId , instanceId , tag and the writeKey are a mandatory parameters and the post body is what will be saved inside the plugin Data

      * Update API 
 The request for this api will be as below:
`http PUT: /plugin/:appId/:pluginId/:instanceId/:tag { writeKey:"" ,id:"unique Id" ,data:"" } `
The appId ,pluginId , instanceId , tag and the writeKey are a mandatory parameters and the post body is what will be saved inside the plugin Data
The update of the data will be always in “draft copy” and this API used to update a record, by app Id, plugin Id, instance Id and tag, should match too.
 
 * How to upload images
* [How to capture Analytics for your plugin](https://github.com/BuildFire/sdk/wiki/Developer-Analytics) 
* __How to test your Plugin locally__
* __How to test your Plugin remotely__
* __How to submit your Plugin__
* __How to test your Plugin an emulator__
* __How to issue a private license__
* __How to sell your plugin in the market place__