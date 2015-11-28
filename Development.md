Below we will describe the main functions in the project in order to help developers or contributors to enhance the project or make changes as needed:
 
## Function initMap :
* This functions will initiate _Google Map _and will assigned some settings to it like: zoom, the center point of the map, and the map type.
* The function will call **_addMarkers_** function in order to add markers to the map.

## Function addMarkers:
 Will use _GeoCoder _provided for google maps

* The Google Maps API provides a geocoder class for geocoding from user input.
When you first load the API, you will be allocated an initial quota of Geocoding requests. Once you have used this quota, additional requests will be rate-limited on a per-second basis.
 
* The code:
`geocoder.geocode({'address': CityName})  ` 
will convert 'addresses' into geographic coordinates which will be used to locate the city on the map  and return information associated to each it such as: Longitude, Latitude, Name

* The Marker will be initialized with some options such as: position, title,Icon, animation..etc.

* In order to get the weather information of each city, the below function was used:
`$.getJSON(url + apiKey + "/" + lat + "," + lng + "?units=si", function(data) {`
This function will return the Date, Max Temperature and Min temperature.

* The _apiKey _is provided from forecast API, check this site to know hot to get one:
[https://api.forecast.io/forecast/](https://api.forecast.io/forecast/)

* The Url is set to : https://api.forecast.io/forecast/


## Class Main.Java:
* This class is written in Java and will call the Source file Googlemap.html which contains the above functions
* The main purpose of the class is to initialize Java Application window and run the code of googlemap file
for example: set the java application window:

`stage.setTitle("Forecast Application");`
        `stage.setWidth(818);`
        `stage.setHeight(645);`
        
* Call the resource file googlemap.html:

`final URL map = getClass().getResource("googlemap.html");`
        `webEngine.load(map.toExternalForm());`

* The main function:

`public static void main(String[] args) {`
        `launch(args);`
        
    `}`