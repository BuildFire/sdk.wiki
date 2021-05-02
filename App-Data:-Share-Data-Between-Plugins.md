:warning::warning::warning:
# This sdk documentation is deprecated and will not be updated. Check out our new docs at https://sdk.buildfire.com/docs/app-data
:warning::warning::warning:

# App Data
appData is a **framework provided in buildfire.js** that allows the app user and app owner to save and retrieve simple and complex data. The framework **facilitates CRUD operations** common to all data operations as well as searching, sorting and paging complex data.

App Data differs from Public Data, User Data, and Datastore in that it allows plugins within the same app to share data in a clean, consistent, and reliable way.

This service also takes care of _all server-side infrastructure to unburden the developer and app owner for developing the server side components and the costs of running a server_. This service is provided **out of the box at no additional charge**.

The appData service also handles **caching** of data and other performance enhancements.

The use of **appData is completely optional**. The developer may choose to communicate with their own custom api.

#### Important: App Data has the same interface as Public Data; however, **App Data always requires a tag**

> To work with **Geospatial** data check [GeoData Wiki](https://github.com/BuildFire/sdk/wiki/How-to-use-GeoData-in-UserData-and-PublicData)

> To support high-performance search and sort query check [Data Indexed Fields Wiki](https://github.com/BuildFire/sdk/wiki/User-Data-and-Public-Data-Indexed-Fields)

## How to use appData
Every plugin page must import the `buildfire.js` framework. This exposes the `buildfire` object. Within the `buildfire` object there is a property called `appData` accesses via **`buildfire.appData`**

***

### `buildfire.appData.get (tag <required>, callback)`
this method calls the appData to retrieve plugin data objects in JSON format, *and if there are many objects with the same id, only one record randomly will be returned*

*arguments*
* `tag`: is a required string that you use to differentiate _content_ JSON objects from _design_ objects or _master_ vs _detail_ objects... etc
* `callback`: is a function that is called when the data is retrieved from the appData. 
`function(err,data){}`

*example*
```
buildfire.appData.get('main_record', function(err, data) {
    if (err) {
        alert('there was a problem retrieving your data');
    } else {
        alert('got your data ' + JSON.stringify(data));
    }
});
```
***
### `buildfire.appData.getById (id, tag <required>, callback)`
this method calls the appData to retrieve plugin data objects in JSON format

*arguments*
* `id`: is used to specify a particular object to get
* `tag`: is a required string that you use to differentiate _content_ JSON objects from _design_ objects or _master_ vs _detail_ objects... etc
* `callback`: is a function that is called when the data is retrieved from the appData. 
`function(err,data){}`

*example*
```
buildfire.appData.getById('55bfa813032868a0115c5f98', 'main_record', function(err, data) {
    if (err) {
        alert('there was a problem retrieving your data');
    } else {
        alert('got your data ' + JSON.stringify(data));
    }
});
```
***
### `buildfire.appData.save (obj, tag <required>, callback)`
this method calls the appData to update **all** plugin data objects that have that tag. *if no object is found it will create one, and does not check for duplicates*

*arguments*
* `obj`: is the JSON object you'd like saved. Can be a complex JSON object as long as its not recursive. Must be under the maximum size limitation of a single object (see Maximum Object Size limit)
* `tag`: is a required string that you use to differentiate _content_ JSON objects from _design_ objects or _master_ vs _detail_ objects... etc
* `callback`: is a function that is called with the status of your save. 
`function(err,status){}`

*example*
```
buildfire.appData.save({name:"Daniel Hindi", tel:"555-555-5555"}, 'contactInfo', function(err, data) {
    if (err) {
        alert('there was a problem saving your data');
    } else {
        alert('your data has saved successfully');
    }
});
```
***
### `buildfire.appData.insert (obj, tag <required>, checkDuplicate , callback)`
this method calls the appData to **insert** a data object. *if an object already exists with this tag and checkDuplicate is false it will create another record otherwise a duplicate entry error will return*. Use this method to save multiple records.

*arguments*
* `obj`: is the JSON object you'd like saved. Can be a complex JSON object as long as its not recursive. Must be under the maximum size limitation of a single object (see Maximum Object Size limit)
* `tag`: is a required string that you use to differentiate _content_ JSON objects from _design_ objects or _master_ vs _detail_ objects... etc
* `checkDuplicate`: is a Boolean flag, if true it will prevent insert duplicate records if false it will allow duplicate 
* `callback`: is a function that is called with the status of your save. 
`function(err,status){}`

*example*
```
function addContactRecord(contact) {
    buildfire.appData.insert(contact, 'contactInfo', false, function(err,data) {
        if (err) {
            alert('there was a problem saving your data');
        } else {
            alert(contact.name + ' saved successfully');
        }
    });
};

 addContactRecord ( {name:"John Doe", tel:"555-111-1111"} );
 addContactRecord ( {name:"Jane Doe", tel:"555-222-2222"} );
```

***
### `buildfire.appData.bulkInsert (obj, tag <required>, callback)`
this method calls the appData to **bulkInsert** a data object. *if objects already exist with this tag it will create another record*. Use this method to save multiple records with a single API call.

*arguments*
* `obj`: is the JSON array you'd like saved. 
* `tag`: is a required string that you use to differentiate _content_ JSON objects from _design_ objects or _master_ vs _detail_ objects... etc
* `callback`: is a function that is called with the status of your save. 
`function(err,status){}`

*example*
```
//contacts is an array of objects
function addContactRecord(contacts){
    buildfire.appData.bulkInsert(contacts, 'contactInfo', function(err,data) {
        if (err) {
            alert('there was a problem saving your data');
        } else {
            alert('saved successfully');
        }
    });
};

 addContactRecord ( [{name:"John Doe", tel:"555-111-1111"},{name:"John Doe", tel:"555-222-2222"}] );
```

***
### `buildfire.appData.update(id, obj, tag <required>, callback)`
this method calls the appData to **update** the data object that matches that tag and object Id. *if an object doesn't exist this operation will fail*. Use this method to update a single record.

*arguments*
* `id`: is the id number issued to your object that you are attempting to update. Should be retrieved initially from the `get` call  
* `obj`: can be one of two options 
    1. The JSON object you'd like saved. Can be a complex JSON object as long as its not recursive. Must be under the maximum size limitation of a single object (see Maximum Object Size limit). Obj must contain the original `Id` of the object.
    2. A command object meant to pass [update operators](https://github.com/BuildFire/sdk/wiki/Data-Modifying-Operators) to the appData to influence certain properties only
* `tag`: is a required string that you use to differentiate _content_ JSON objects from _design_ objects or _master_ vs _detail_ objects... etc
* `callback`: is a function that is called with the status of your save. 
`function(err,status){}`

*example*
```
buildfire.appData.search({name:'Jane Doe'}, 'contactInfo', function(err,records) {  // see search below
    if (err) {
        alert('there was a problem retrieving your data');
    } else if ( records.length == 0) {
	alert('no records found');
    } else {
	var rec = records[0];
	rec.data.tel='555-333-3333';
	buildfire.appData.update(rec.id,rec,'contactInfo',function(err, status) {
	    if (err) {
                alert('there was a problem saving your data');
	    } else {
		alert( rec.name + ' updated tel');
	    }
	});
    }
});

```

***
### `buildfire.appData.searchAndUpdate(search, obj, tag <required>, callback)`
this method calls the appData to **search and update** the data object that matches that tag and search query. Use this method to update multiple records or to update the spacific element on each record.

*arguments*
* `search`: is a JSON object that contains the filter.
* `obj`: can be one of two options 
    1. The JSON object you'd like saved. Can be a complex JSON object as long as its not recursive. Must be under the maximum size limitation of a single object (see Maximum Object Size limit).
    2. A command object meant to pass [update operators](https://github.com/BuildFire/sdk/wiki/Data-Modifying-Operators) to the appData to influence certain properties only
* `tag`: is a required string that you use to differentiate _content_ JSON objects from _design_ objects or _master_ vs _detail_ objects... etc
* `callback`: is a function that is called with the status of your save. 
`function(err,status){}`

*example*
The below example shows you how to update multiple that matched the tag and search query
```
function addContactRecord(contacts) {
    buildfire.appData.bulkInsert(contacts, 'contactInfo', function(err,data) {
        if (err) {
            alert('there was a problem saving your data');
        } else {
            alert('saved successfully');
        }
    });
};

addContactRecord ( [{name:"John Doe", tel:"555-111-1111", active:false},{name:"John Doe", tel:"555-222-2222", active:true}] );


//update all objects that has value active=false to active=true
buildfire.appData.searchAndUpdate({"active":false}, {$set:{"active":true}}, 'contactInfo', function(err,data) {
    console.log(data);
});

```

*example*
The below example explains how to update and set values in side array of the data object
```
function addContactRecord(contacts){
    buildfire.appData.bulkInsert(contacts, 'contactInfo', function(err,data){
        if (err) {
            alert('there was a problem saving your data');
        } else {
	    alert('saved successfully');
	}
    });
};

addContactRecord ( [{name:"John Doe", tel:"555-111-1111", addresses:[{city:"San Diego"}]},{name:"Mike Rotch", tel:"555-222-2222"}] );


//update all object has name="John Doe" and has city="San Diego" and add state "CA"
buildfire.appData.searchAndUpdate({"name":"John Doe", "addresses.city": "San Diego"}, { $set: { "addresses.$.state": "CA"}} ,'contactInfo',function(err,data){
    console.log(data);
});

```

***
### `buildfire.appData.delete(id, tag <required>, callback)`
this method calls the appData to **delete** the data object that matches that tag and object Id. *if an object doesn't exists this operation will fail*.

*arguments*
* `id` : is the id number issued to your object that you are attempting to delete. Should be retrieved initially from the `get` call
* `tag`: is a required string that you use to differentiate _content_ JSON objects from _design_ objects or _master_ vs _detail_ objects... etc
* `callback`: is a function that is called with the status of your save. 
`function(err,status){}`

*example*
```
buildfire.appData.search({name:'Jane Doe'}, 'contactInfo', function(err, records){  // see search below
    if (err) {
        alert('there was a problem retrieving your data')
    } else if (records.length == 0) {
	alert('no records found');
    } else {
	var rec = records[0];
	buildfire.appData.delete(rec.id, 'contactInfo', function(err, status) {
	    if (err) {
	        alert('there was a problem deleteing your data');
	    } else {
		alert('record deleted');
	    }
	});
    }	
});
```

***
### `buildfire.appData.search(options, tag <required>, callback)`
this method calls the appData to **search** through objects that match the *tag and options criteria*. Use this method to search through many records to pull a matching subset. This method allows complex filtering as well as sorting and pagination

*arguments*
* `options`: is a JSON object that contains the filter, sort column, pagination parameters and gets total records count.
* `tag`: is a required string that you use to differentiate _content_ JSON objects from _design_ objects or _master_ vs _detail_ objects... etc
* `callback`: is a function that is called when the status of your save. 
`function(err,records){}`


***
#### Search `Options`


* `filter`: Optionally takes a JSON object. The format is inspired by MongoDB. While many features overlap they are not a direct match. You must add ***$json.*** as a prefix for any property you want to filter. [read more about search operators here](https://github.com/BuildFire/sdk/wiki/Search-Operators) 
* `sort`: is a JSON object and its optional and should contain an object with properties you'd like to sort on with `1` for ascending and `-1` for descending
* `fields`: is a JSON Array and its optional and should contain the fields name that you'd like to return it back , if this option not provided the saved data with all its fields will return.

* `recordCount`: is a boolean indicator, if true the result will return the total number of records according to the same filter and the return object will contain a property `totalRecord` and an array of the filtered result. 


 ***and for pagination, you can either use:***

* `page`: is a number that determines the page to retrieve.
* `pageSize`: is a number of record per page , the max value is ***50***.

 ***Or use:***
* `skip` : is a number of records that you need to skip, should be set as an integer in JSON.
* `limit`: is a number of record for this call, the max value is ***50*** , should be set as an integer in JSON.

> **Important**:
>  _**You can use [Public data indexed fields](https://github.com/BuildFire/sdk/wiki/User-Data-and-Public-Data-Indexed-Fields) to enhance search query performance.**_

***


*example 1*
```
var searchOptions={
"filter":{"$or":[{"$json.rank": { "$gt": "600", $lt:"900" }},{"$json.name":"Jane Doe"}]},
"sort":{"rank":1 , "lastName":-1 },
"fields":["rank","lastName"],
"page":"0",
"pageSize":"10"
};

buildfire.appData.search( searchOptions , 'contactInfo',function(err,records){
    if (err) {
        alert('there was a problem retrieving your data');
    } else {
	alert('found ' + records.length + ' record(s)');
	alert(JSON.strigify(records.length));	
    }
});
```

*example 2*
```
var searchOptions={
"filter":{"$or":[{"$json.rank": { "$gt": "600", $lt:"900" }},{"$json.name":"Jane Doe"}]},
"sort":{"rank":1 , "lastName":-1 },
"fields":["rank","lastName"],
"skip":20,
"limit":10
};

buildfire.appData.search(searchOptions , 'contactInfo', function(err,records) {
    if (err) {
        alert('there was a problem retrieving your data');
    } else {
        alert('found ' + records.length + ' record(s)');
	alert(JSON.strigify(records.length));	
    }
});
```


*example 3*
```
var searchOptions={
"filter":{"$or":[{"$json.rank": { "$gt": "600", $lt:"900" }},{"$json.name":"Jane Doe"}]},
"sort":{"rank":1 , "lastName":-1 },
"fields":["rank","lastName"],
"skip":20,
"limit":10,
"recordCount":true
};

buildfire.appData.search(searchOptions , 'contactInfo', function(err,data){
    if (err) {
        alert('there was a problem retrieving your data');
    } else {
	alert('total records ' + data.totalRecord + ' record(s)');
        alert('current records ' + data.result.length + ' record(s)');
    }
});
```



### `buildfire.appData.onUpdate(callback,[allowMultipleHandlers])`
this method allows you to pass a callback function that is called whenever the control updates data in the appData. Use this method in the *widget* to be notified that the *control* made a change so you can reflect that change directly in the *widget*

*arguments*
* `callback`: is a function that is called with the status of your save. 
`function(event){}`
* `allowMultipleHandlers`: optional bool param that tells the method to override all other handlers. Default `false`


*return*
* returns an object that allows you to clear the listener.
    * `clear` a function that allows you to stop listening to the event

*example*
```
var e = buildfire.appData.onUpdate(function(event){    
    alert('data has been updated ' + JSON.strigify(event.obj) );	
});

// when you want to stop listening
e.clear();

```
 
### `buildfire.appData.onRefresh(callback,[allowMultipleHandlers])`
this method allows you to pass a callback function that is called whenever the app user "pulls down" to refresh the widget. Use this method in the *widget* to refresh current data and state of the widget

*arguments*
* `callback`: is a function that is called with the status of your save. 
`function(event){}`
* `allowMultipleHandlers`: optional bool param that tells the method to override all other handlers. Default `false`

*example*
```
buildfire.appData.onRefresh(function(){    
    buildfire.appData.get(function(err,data){
        ...
    });
});
```

### `buildfire.appData.disableRefresh()`
this method allows you to disable the feature "pulls down" to refresh on the widget.

*arguments*
none

*example*
```
buildfire.appData.disableRefresh();
```