# GeoData

GeoData is a service to help developers to manipulate and handle geospatial data properly. Whenever you want to save geospatial data and do query operations (nearest location) on it, GeoData is the right way to do it.  Basically you will use all methods in [Public Data](https://github.com/BuildFire/sdk/wiki/Public-Data:-Save-data-from-the-widget) service or [User Data](https://github.com/BuildFire/sdk/wiki/User-Data:-Save-user-data-from-the-widget) service, but you will need to pay attention to pass the **Geospatial Data** in the right structure.

## Inserting Geolocation Data
This is the most important part, because the rest will follow like any other type of data. So when you insert the geospatial data you need to put it like the below JSON structure:

```
_buildfire :{ 
     geo: {
		type: <GeoJSON type>,
		coordinates: [<longitude>, <latitude> ] 
	  }
}

```
> Available GeoJSON types :
> * **Point**
> * **MultiPoint**
> * **LineString**
> * **MultiLineString**
> * **Polygon**
> * **MultiPolygon**
> * **GeometryCollection**

***

## Insert Example

```
function addNewLocation(location){
	buildfire.publicData.insert(location, 'places', false, function(err,data){
		if(err)
			console.log('there was a problem saving your data');
		else
			console.log('saved successfully');
	});
};

 var geoLocation = {
    _buildfire :{ 
      geo: {
		    type: "Point",
		    coordinates: [ -73.97, 40.77 ]
	     }
      }
  };
  
 addNewLocation(geoLocation);
```

***

## Search Example

The following query uses the **$near geospatial query operator** to return documents that are at least 1000 meters from and at most 5000 meters from the specified GeoJSON point, sorted in order from nearest to farthest:

```
var searchOptions={
  "filter":{
    "_buildfire.geo":{
      "$near":{
            "$geometry": { "type": "Point",  "coordinates":[ -73.9667,40.78 ] },
            "$minDistance": 1000,
            "$maxDistance": 5000
          }
      }
    }
 };

buildfire.publicData.search( searchOptions , 'places',function(err,records){
    if(err)
        alert('there was a problem retrieving your data');
    else {
      alert('found ' + records.length + ' record(s)');
      alert(JSON.strigify(records.length) );  
    }
});
```
> Available Geospatial query operators: 
> * **$near**: Returns geospatial objects in proximity to a point. Requires a geospatial index.
> * **$geoWithin**: Selects geometries within a bounding GeoJSON geometry.
> * **$geoIntersects**: Selects geometries that intersect with a GeoJSON geometry
> * **$nearSphere**: Returns geospatial objects in proximity to a point on a sphere. 