## Overview
in the SDK we need to provide functions to **register**, **retrieve**, and **unregister** deeplinks to support actions between plugins

When one of the plugins in the deeplink section is clicked, an **options** parameter is sent to the `getAllDeeplinks` function to get all the deeplinks related to this specific plugin by it's id.


***

## Description
In the plugin, the developer can register many deeplinks in the **appData** to make it **exposed** to other plugins, and when one of the plugins is clicked in the deeplinks section in the **CP**, the **options** parameter contains it's **Instance Id** is passed to the `getAllDeeplinks` function

* We will use **appData** as a storage to make the data shareable between all plugins

* These values will be saved in the appData using the tag **$$deeplinks**


***

## Approach
### The first function is to register a deeplink into the appData
* This function will receive two parameters:
1. **Options** : This object will hold the id, name , and queryString of the deeplink
1. **callback** : the function that will be executed when the insertion is finished

* The values that will be saved in the deeplink data object are:
1. **name** :  the name of the deeplink
1. **queryString** :  the queryString that will be sent when this deeplink is used
1. **pluginInstanceId** :  the current plugin instanceId
1. **pluginTypeId** : the id that describes the type of the current plugin
1. **Id** : this Id is inserted by the user to make a unique identifier for each deeplink

* The indexing data will be like : 
1. **string1** : The instanceId of the current plugin is saved here
1. **text** : We might use this in the CP side searching
1. **array1** : This array will hold the ID the developer inserts in, to make the accessing to a specific deeplink easier

* In this function, we will first look if there is an existing deeplink to update it, otherwise we insert a new one

This function will be like:


```
registerDeeplink(options, callback) {
    const {pluginId, instanceId} = buildfire.getContext();
    const recordId = options.id.toLowerCase() + instanceId;
    const searchOptions = {
          filter : {
                   "_buildfire.index.string1" : instanceId,
                   "_buildfire.index.array1.string1" : options.id
          }
    };
   const deeplinkData = {
         id : recordId,
         name : options.name,
         queryString : options.queryString,
         pluginInstanceId : instanceId,
         pluginTypeId : pluginId,
         _buildfire : {
                      index : {
                              string1 : instanceId,
                              text : options.name,
                              array1 : [{string1 : options.id}]
                      }
        }
   };

   buildfire.appData.search(searchOptions, "$$deeplinks", (err, result) => {
       if(err) console.log(err);
       if(result.length > 0) {
           const foundDeeplink = result[0];
           buildfire.appData.update(foundDeeplink.id, "$$deeplinks", deeplinkData, callback);
       } else {
           buildfire.appData.insert(deeplinkData, "$$deeplinks", false, callback);
       }
   });

};
```
### The second function is to get all the deeplinks from the appData according to the pluginInstanceId

* This function will receive two parameters:
1. **options** : This object will hold the data that will be used to search
1. **callback** : The function that will be executed when the search process is done

* This function will search to a specific deeplinkg by a combination of:
1. **the "$$deeplinks" tag**
1. **filtering by the pluginInstanceId**

This function will be like:
```
getAllDeeplinks(options, callback) {
   const {instanceId} = buildfire.getContext();
   const searchOptions = {
         pageSize : options.pageSize,
         filter : {
                  "_buildfire.index.string1" : instanceId
         }
   }
   buildfire.appData.search(searchOptions, "$$deeplinks", callback);
};

```

### The last function is to delete or unregister a deeplink from the appData
* This function will receive two parameters:
1. **deeplinkId** : The ID of the deeplink record
1. **callback** : the function that will be executed after the deletion is done

* This function will be like:
```
unregisterDeeplink(deeplinkId, callback) {
  buildfire.appData.delete(deeplinkId, "$$deeplinks", callback); 
};

```

## Database
   appData

## API's
   buildfire.getContext()

## buildfire.js Changes

```
++++ registerDeeplink : function(options, callback) {
          var context = buildfire.getContext();
          var pluginId = context.pluginId;
          var instanceId = context.instanceId;
          var deeplinkId = (options.id || new Date().toISOString()).toLowerCase();
          var deeplinkName = options.name || "";
          var recordId = deeplinkId + instanceId;
          var searchOptions = {
              filter : {
                  "_buildfire.index.string1" : instanceId,
                  "_buildfire.index.array1.string1" : deeplinkId
              }
          };
          var deeplinkData = {
              id : recordId,
              name : deeplinkName,
              queryString : options.queryString || "",
              pluginInstanceId : instanceId,
              pluginTypeId : pluginId,
              _buildfire : {
                  index : {
                      string1 : instanceId,
                      text :deeplinkName,
                      array1 : [{string1 : deeplinkId}]
                  }
              }
          };
          
          buildfire.appData.search(searchOptions, "$$deeplinks", (err, result) => {
              if(err) console.log(err);
              if(result && result.length > 0) {
                  const foundDeeplink = result[0];
                  buildfire.appData.update(foundDeeplink.id, "$$deeplinks", callback);
              } else {
                  buildfire.appData.insert(deeplinkData, "$$deeplinks", false, callback);
              }
          });
      }
------------------------------------------------------------------------------------------------------------------------------

+++++ getAllDeeplinks : function(options, callback) {
          var instanceId = buildfire.getContext().instanceId;
          var searchOptions = {
              pageSize : options.pageSize,
              filter: {
                  "_buildfire.index.string1" : instanceId
              }
          }
          buildfire.appData.search(searchOptions,"$$deeplinks", callback);
      }

------------------------------------------------------------------------------------------------------------------------------

++++ unregisterDeeplink(recordId, callback) {
          buildfire.appData.delete(recordId,"$$deeplink", callback);
     }

```
