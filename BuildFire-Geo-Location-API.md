This section of `buildfire.js` helps you request and watch the location of the device. while HTML5 allows you to request the users location it will ask for additional permissions and lack additional features provided in the BuildFire framework.

##`buildfire.geo.getCurrentPosition `
### `buildfire.geo.getCurrentPosition(options,callback)`
this function allows you get the devices current location
#### Arguments
- `options` 
    * enableHighAccuracy: Provides a hint that the application needs the best possible results. By default, the device attempts to retrieve a Position using network-based methods. Setting this property to true tells the framework to use more accurate methods, such as satellite positioning. (Boolean)

    * timeout: The maximum length of time (milliseconds) that is allowed to pass from the call to navigator.geolocation.getCurrentPosition or geolocation.watchPosition until the corresponding geolocationSuccess callback executes. If the geolocationSuccess callback is not invoked within this time, the geolocationError callback is passed a PositionError.TIMEOUT error code. (Note that when used in conjunction with geolocation.watchPosition, the geolocationError callback could be called on an interval every timeout milliseconds!) (Number)

    * maximumAge: Accept a cached position whose age is no greater than the specified time in milliseconds. (Number)
        
- `callback (error, position)` is a function that is called when the geo location has beed retrieved 
    * `error` an object with error information, null if no error
    * `position` uses HTML5 compliant structure
        * `coords` object that contains the coordinates 
            * `latitude`	The latitude as a decimal number
            * `longitude`	The longitude as a decimal number
            * `accuracy`	The accuracy of position
            * `altitude`	The altitude in meters above the mean sea level
            * `altitudeAccuracy`	The altitude accuracy of position
            * `heading`	The heading as degrees clockwise from North
            * `speed`	The speed in meters per second
        * `timestamp`	The date/time of the response



#### Example
```
 buildfire.geo.getCurrentPosition(
                null,
                function (err,position) {
                    if (err)
                        alert(err);
                    else
                        alert('Latitude: '          + position.coords.latitude          + '\n' +
                                  'Longitude: '         + position.coords.longitude         + '\n' +
                                  'Altitude: '          + position.coords.altitude          + '\n' +
                                  'Accuracy: '          + position.coords.accuracy          + '\n' +
                                  'Altitude Accuracy: ' + position.coords.altitudeAccuracy  + '\n' +
                                  'Heading: '           + position.coords.heading           + '\n' +
                                  'Speed: '             + position.coords.speed             + '\n' +
                                  'Timestamp: '         + position.timestamp                + '\n');                }
        );
```