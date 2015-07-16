# How to Submit a Plugin
This article goes through the steps for submitting a plugin that you have created and getting it distributed widely.

## Steps :
  1 - You have to register to our Developer Portal (http://int2.myapp.buildfire.com:89). 

  2- When you login you will gain a Development App ID for testing your submitted plugins. 

  3- Go to the Plugin Manager.

  4- Click on upload plugin and it will take you to upload plugin page.

  5- Click on upload button and choose your plugin.zip file.

  6- Once uploaded, you will see your submitted plugin in your plugin manager.

#### Plugin Manager
![file system](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/PluginManager1.png)

#### Potential errors while submitting plugins :


1-Incorrect zip file structure 
* reason : you have to check your folder structure inside the zip file .

* example for the correct folder structure and files :

![file system](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/structure.png) 


2-Missing control folder
* reason : missing control folder inside the the zip file

3-Missing resource folder
* reason : missing resource folder inside the the zip file

4-Missing image.png in resources folder
* reason : missing image.png file inside the resources folder , please pay attention to the image format should be .png


5-Missing icon.png in resources folder
* reason : missing image.png file inside the resources folder , please pay attention to the image format should be .png

6-Missing plugin.json file
* reason : missing plugin.json file inside the main folder.

7-Invalid plugin.json file format
* reason : the content of plugin.json file is incorrect json format .

8-Missing widget folder
* reason : missing widget folder inside the main folder.
* missing the following code in plugin.json
`"widget":{`
`}`

9-missing control property in plugin.json
* reason : missing control property inside the plugin.json
* missing the following code in plugin.json
    `,"control":{`
    `"content":{`
    `"enabled":true`
    `}`
 `, "design":{`
   `"enabled":true`
 `}`
 `, "settings":{`
   `"enabled":false`
 `}`
`}`


10-missing content folder in control folder
* reason : missing content folder inside the control folder and the property for content folder is enabled in the plugin.json file .

* you can enable or disable the content from the following code in plugin.json.
`"control":{`
 `"content":{`
   `"enabled":true`
 `}`

11-missing design folder in control folder
* reason : missing design folder inside the control folder and the property for design folder is enabled in the plugin.json file .

* you can enable or disable the design from the following code in plugin.json.

`"control":{`
 `"design":{`
   `"enabled":true`
 `}`

12-missing settings folder in control folder
* reason : missing settings folder inside the control folder and the property for settings folder is enabled in the plugin.json file .

* you can enable or disable the settings from the following code in plugin.json.

`"control":{`
 `"settings":{`
   `"enabled":true`
 `}`


13-missing pluginName property in plugin.json
* reason : missing pluginName property in plugin.json .
* missing the following code in plugin.json 
`"pluginName":"Example Plugin"`

14-missing pluginDescription property in plugin.json
* reason : missing pluginDescription property in plugin.json
* missing the following code in plugin.json 
`"pluginDescription":"This is a simple test plugin"`


15-missing features array property in plugin.json
* reason : missing features property in plugin.json and it should be an array .
* missing the following code in plugin.json 
`"features" : [{"name" : "GPS"} ,{"name" : "Bluetooth"}]`


16-missing features languages property in plugin.json
* reason : missing languages property in plugin.json and it should be an array of objects .
* missing the following code in plugin.json 
`"languages" : ["en" , "fr"]`

#### Here is a full example for plugin.json file: 

`{`
 `"author":"author name"`
 `,"pluginName":"Example Plugin"`
 `,"pluginDescription":"This is a simple test plugin"`
 `,"supportEmail":"support@buildfire.com"`
 `,"control":{`
   `"content":{`
     `"enabled":true`
   `}`
   `, "design":{`
     `"enabled":true`
   `}`
   `, "settings":{`
     `"enabled":false`
   `}`
 `}`
 `,"widget":{`

 `},`
 `"features" : [{"name" : "GPS"} ,{"name" : "Bluetooth"}],`
 `"languages" : ["en" , "fr"]`
`}`