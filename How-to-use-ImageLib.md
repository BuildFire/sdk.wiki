# Description
Image library is used **to store and manipulate images on the BuildFire image server.** This article goes through the steps for using Image Lib in your plugin.

### `buildfire.imageLib.showDialog(options, callback);`
This builtin dialog helps the user upload, reuse and manage his images. To open image Lib, you need to use buildfire.

*arguments*
* `options`
    * `showIcons` {bool}: Specifies if you want to show the “icons” tab (Default: true)
    * `showFiles` {bool}: Specifies if you want to show the “my files” tab (Default: true)
    * `multiSelect` {bool}: allows the user to choose multiple icons and multiple files (Default: true)

* `callback` it’s a callback function for the selected icons and files.
	the result will be in this format

	`{selectedFiles:[url1,url2,...], selectedIcons:[icon1, icon2,...]`}


*example*
```
	var options = { };
	var callback=function(error,result){
		//do your magic...
	};

	buildfire.imageLib.showDialog(options, callback);
```

*sample*

 `sdk/plugins/examplePlugin/control/content/index.html`

***

**Image 1:** Shows a button called **“Open Image Lib,”** this button will call the following code to show the image Library:
```
       buildfire.imageLib.showDialog({showIcons: false, multiSelection: false}, 
		function (error, result) {
                	if (result && result.selectedFiles && result.selectedFiles.length > 0) {
                    	$scope.data.content.bgURL = result.selectedFiles[0];
                    	$scope.$apply();
                }
            });
```





**Image 1**

![](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/imageLibExamplePlugin.png)

***
	
**Image 2:** Once **“Open ImageLib”** is clicked, a pop up page will open to your **“Media Gallery.”** Here the user can _select_ ( when you click on file it has a blue box around image or icon chosen), _add_ (by clicking “import new files”) and _delete files_ (once your cursor is above the file you can choose to delete). Once the app owner is done selecting a file, he will then click **“insert selection.”** Insert selection will then call the **“callback function”** and **insert the file as seen in Image 1** shown in the textbox above. 
 
**Image 2**

![](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/imageLibPopup.png)


***

### `buildfire.imageLib.resizeImage(url, options);`
Because users may upload large high resolution images to the image server, it may be necessary to resize the image before downloading it to the client to increase performance of your plugin. This method allows you to pass it the url of the image with options to resize it do download a smaller, properly sized image.

*arguments*
* `url` this is a url of any standard image given from the image lib or any other accessible source
* `options`
    * `width` int or 'full',optional, specifies the width to resize the image to. If 'full' will calculate 100% of device
    * `height` int or 'full',optional, specifies the height to resize the image to. If 'full' will calculate 100% of device
    * `disablePixelRation` bool,optional default `false`, disables the multiplier of the screens pixel ration to account for things like retina display

*result*

returns a new url referencing the new resized image source

*example*
```
var newUrl = buildfire.imageLib.resizeImage('https://www.google.com/images/srpr/logo11w.png', {width:400});
```

```
var newUrl = buildfire.imageLib.resizeImage('https://www.google.com/images/srpr/logo11w.png', {width:400,height:500});
```

```
var newUrl = buildfire.imageLib.resizeImage('https://www.google.com/images/srpr/logo11w.png', {height:500});
```


***

### `buildfire.imageLib.cropImage(url, options);`
Because users may upload large high resolution images to the image server, it may be necessary to crop the image before downloading it to the client to increase performance of your plugin. This method allows you to pass it the url of the image with options to crop it do download a smaller, properly sized image.

*arguments*
* `url` this is a url of any standard image given from the image lib or any other accessible source
* `options`
    * `width` int, specifies the width to crop the image to
    * `height` int,specifies the height to crop the image to
    * `disablePixelRation` bool,optional default `false`, disables the multiplier of the screens pixel ration to account for things like retina display

*result*

returns a new url referencing the new cropped image source

*example*
```
var newUrl = buildfire.imageLib.cropImage('https://www.google.com/images/srpr/logo11w.png', {width:400,height:400});
```

### Note:
Because the framework may adjust the width and height of the image based on pixel density it is always a good idea to constrain your image size with CSS and do not rely on the image size fitting perfectly