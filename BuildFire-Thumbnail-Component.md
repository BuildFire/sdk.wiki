# `buildfire.components.images`
This component simplifies the development of the management controls when adding images. Typically used on the Control side of a plugin, it allows the app owner to add, edit, delete images.

This name space consists of one major class:
* `thumbnail` which is the class that instantiates an image component typically used on the control side to add, edit and delete images

## The thumbnail
typically used on the control side to add, edit and delete images.

![Editor](https://s3-us-west-2.amazonaws.com/pluginserver/docResources/ActionItems.png)

### Requirements
```
    <!-- Load helper.css to use our helper classes -->
    <link href="../../../../styles/helper.css" rel="stylesheet">
    <link href="../../../../styles/siteIcons.css" rel="stylesheet">


    <!-- JS -->
    <script src="../../../../scripts/buildfire.js"></script>
    <script src="../../../../scripts/buildfire/components/images/thumbnail.js"></script>
```

### Example
https://github.com/BuildFire/sdk/blob/master/plugins/exampleActionItems/control/content/index.html

### Constructor
`var background = new buildfire.components.images.thumbnail([selector],[imageUrl optional]);`
* `selector` typical css selection string to identify the containing element
* `imageUrl` loads any previously saved image. image is a valid URL of type string

### Methods
* `background.init`: a secondary method outside of the constructor to initialize the component
* `background.loadbackground(url)` use this method to load a new background
* `editor.clear`: use this method to remove the image

### Handlers
* `editor.onDelete(url)` an overridable handler that is called when the image is deleted
* `editor.onChange(newUrl)` an overridable handler that is called when an image is changed