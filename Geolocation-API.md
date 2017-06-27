## Geolocation Library
* Written in Native JS for all round support
* No dependency on external libraries like JQuery, underscore or lodash
* Simple Plug and Play without the hassle of understanding HTML5 API

### Installation:
* 

### Instructions:
* Call the library from your code
* Create a success callback function (mandatory)
```
var success = function(values) {
    console.log('Latitude',values.latitude);
    console.log('Longitude',values.longitude);
    console.log('Altitude',values.altitude);
    console.log('Accuracy',values.accuracy);
}
```

* Create an error callback function (optional)
```
var error = function(err) {
   console.log('Error due to: ', err);
}
```
* Call the function
```
x_getCurrentLocation(window,success,error)
```
* window: is the window object of the browser (mandatory)
* success: Success callback function which gives an object of geolocation values (mandatory)
* error: Error callback function which gives a text string of error message due to which geolocation was not fetched (optional)
