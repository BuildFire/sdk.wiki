# Video tutorial Here
[Video Tutorial Here](https://youtu.be/QwCGWrpGUG4)

***

# Steps
1. To get started, **sign up** for the developer program at [http://developer.buildfire.com](http://developer.buildfire.com)
2. Click on the **resources section** on the site to **download the SDK** or click [here for the zip](https://github.com/BuildFire/sdk/archive/master.zip)
3. **Unzip the SDK** in your development folder on your dev machine
4. Once you have done so, **go back to the developer portal**. You should have been issued an **App ID** that can be used to test your plugin. _Look in the top right corner of your portal_
5. **Open the SDK folder** then navigate to `scripts/appContext.js` and change the App ID in `window.appContext.currentApp`

Now you can begin developing your plugin in **plugins/myPlugin**.

***

##Keep in mind
* If you choose to change the folder name, make sure to change it in the `scripts/appContext.js` file as well.
* Make sure you run your local environment as a web application environment and not as static files from the file system.

**Click here for to learn how to** [create your first plugin](https://github.com/BuildFire/sdk/wiki/How-to-create-a-Plugin)