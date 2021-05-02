:warning::warning::warning:
# This sdk documentation is deprecated and will not be updated. Check out our new docs at https://sdk.buildfire.com/docs/how-to-test-your-plugin-locally/
:warning::warning::warning:

1. Create **an account** at [http://dev.buildfire.com](http://dev.buildfire.com)

2. Set up the [Buildfire CLI](https://github.com/BuildFire/sdk-cli). Detailed instructions can be found [on this medium article](https://medium.com/@attilabuturla/creating-plugins-with-the-buildfire-cli-7592522ed277)

3. Make sure when using the plugin tester, you **run your local environment as static web server and _not_ from your file system** by using `buildfire run`.
Most IDE's should work (WebStorm, Eclipse, Brackets, Visual Studio, ...etc)

  * **If you don't run it from a local server, your plugin won't run.**