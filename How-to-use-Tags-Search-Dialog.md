:warning::warning::warning:
# This sdk documentation is deprecated and will not be updated. Check out our new docs at https://sdk.buildfire.com/docs/tags-search-dialog/
:warning::warning::warning:

# Description
Tags search dialog accessible via the plugin SDK from the control side of the plugin which allows plugin developers to show tags search dialog through the control side to allow the app owner to select tags and then do some operation on these tags.

### **`buildfire.auth.showTagsSearchDialog({},(error, tags)=>{ });`**

This builtin dialog helps you, to show a dialog in order to be used to select tags.
> You can use this in the **Control Side** only.

### arguments
* `options` : object
      * This property will give the plugin developers the functionality for allowing changing tags' search dialog options (to be extended later).

* `callback(errors, result)`: function will be invoked after the control panel user selects the tags.

    * `result`: (Array of objects)


                [
                    {
                      "id": "123123123",
                      "tagName": "admin"
                    },
                    {
                      "id": "123123124",
                      "tagName": "vip"
                    }
                  ]

Example:

```
var callback=function(error, result){
//Check for errors, the result will have array of tags
};

buildfire.auth.showTagsSearchDialog({},callback);

```
