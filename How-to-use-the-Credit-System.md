
# Overview
API accessible via the plugin SDK that allows plugin developers to add and manage user credits. Credits can be managed and consumed via the API’s for in-app purchases.

# Prerequisites

On the widget page or control page you need to include scripts/buildfire/services/creditSystem/creditSystem.js:

``` <script src="../../../scripts/buildfire/services/creditSystem/creditSystem.js"></script> ```

# Methods 

### **`buildfire.services.creditSystem.addCredit({}, ((err, data) => { });`**

This method will show up the browse dialog in order to be used by the app user to select the needed files.

### arguments
* `options` : object
   * `access_token`: string, required
      * This property is required to authenticate a user.
   * `amount`: decimal, required
      * This property is the amount of credit you would like to add to a users account.
   * `provider`: string, required
      * This string indicates the provider that was used to process the transaction.
   * `stripe`: object, required
      * This property is the amount of credit you would like to add to a users account.
	     * `source_token`: string, required
      	       * This property is the token that the user authenticated to stripe with.

* `filter`: array of string
      * This property will give the plugin developers the functionality to filter the file types which allowed to be uploaded.

* `onProgress(error , file)` required : function will be invoked when uploading each file and it will return the percentage of completion for each file

 * `onComplete(error , files )` required : function will be invoked after each file has been uploaded and it will be called on each file completion.

* `callback(errors,files)` required : function will be invoked after all files have been uploaded.

    * `result`: object
        * errors array [{fileName , error } , {fileName , error }]
        * files array [{fileId , fileName , url , size , status } , {fileId , fileName , url , size , status  }]

 
Example:

```
var onProgress = function(result){
console.log("onProgress" + JSON.stringify(result));
} 

var onComplete = function(result){
console.log("onComplete" + JSON.stringify(result));
}

var callback = function(err,result){
console.log("callback" + JSON.stringify(result));
}

buildfire.services.publicFiles.showDialog({filter : ['text/plain'] , allowMultipleFilesUpload : true}, onProgress , onComplete ,callback);

```