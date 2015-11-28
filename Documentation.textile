We welcome contributors to the Forecast documentation with open arms - just as we welcome contributors to the Forecast codebase!

#Contributing to the wiki

To make edits to the wiki, fork the repo (git://github.com/manalOS/Forecast.wiki.git), make edits and then submit a pull request. 
All the wiki documentation is stored in Markdown format. Good tools for editing markdown include Markdownpad on Windows, or Mou for Mac. We also like Sublime Text.


Below we will describe the main functions in the project in order to help developers or contributors to enhance the project or make changes as needed:
 
## Function initMap :
* This functions will initiate _Google Map _and will assigned some settings to it like: zoom, the center point of the map, and the map type.
* The function will call **_addMarkers_** function in order to add markers to the map.

## Function addMarkers:
* Will use _GeoCoder _provided for google maps `geocoder.geocode({'address': CityName})  `in order to locate the city on the map  and return information associated to each it such as: Longitude, Latitude, Name
* The Marker will be initialized with some options such as: position, title,Icon, animation..etc.
* In order to get the weather information of each city, the below function was used:
`$.getJSON(url + apiKey + "/" + lat + "," + lng + "?units=si", function(data) {`
This function will return the Date, Max Temperature and Min temperature.
* * The apiKey is provided from google API, check this site [https://developers.google.com/maps/documentation/javascript/](https://developers.google.com/maps/documentation/javascript/)