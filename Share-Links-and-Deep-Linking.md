# Overview

Provide a way to reference a plugin inside the application and navigate the user directly to that plugin with specific data that allow the plugin developers to change the plugin view or behavior depends on this data ( example:  showing a video).



### **`buildfire.shortLinks.generate`**

This function helps the developers to generate a shortened URL which points to the original URL which has been provided.

### arguments
* `options` (Object): This property will give the plugin developers the functionality to customize the generate link meta tags which will appear in case the link has been shared through different social message application (Facebook, Twitter..etc) and also to provide the needed data which will be sent back into the plugin.

    * `title` (string)
    * `keywords` (number) 
    * `imageUrl` (string)
    * `data` (object)
    * `extraMetaTags` (array of objects)
        * Please check the following link for extra meta tags : https://ogp.me/ 

* `callback(err , result )` required: function will be invoked after the link has been generated and return back the generated URL.

    * `result` (object): generated URL 