
# Overview
API accessible via the plugin SDK that allows plugin developers to upload file or many files to our servers without affecting the apps image lib (CP) or offline mode (when zipping up the images and downloading them).

# Prerequisites

This only works on the widget side of a plugin. On the widget page you need to include scripts/buildfire/services/publicFiles/publicFiles.js:

``` <script src="../../../scripts/buildfire/services/publicFiles/publicFiles.js"></script> ```


# Methods 

### **`buildfire.services.publicFiles.showDialog({allowMultipleFileUpload:true},(percentage =>{ },(error, files)=>{ });`**

This method will show up the browse dialog in order to be used by the app user to select the needed files.

### arguments
* `options` : object
   * `allowMultipleFileUpload`: boolean
      * This property will give the plugin developers the functionality for allowing the users to select multiple files or single file.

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