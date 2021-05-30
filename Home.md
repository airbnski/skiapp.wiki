# AirBNSki WiKi
Welcome to the AirBNSki Wiki.

Our app can be accessed at http://airbnski.ch.

Here you will find all the documentation, resources and decisions taken by our team during development of the application.

## Data Sources & External APIs
AirBNSki makes use of multiple different APIs and datasources to combine & provide our own unique functionality. Here is an overview of the data sources we make use of:

### Ski Resorts & Slopes
To get information of all ski resorts in Switzerland, along with information of pistes and coordinates for map, we make use of the GeoJSON data provided by OpenSkiMap.org. Instead of fetching the whole dataset with REST API, which is very time-expensive, we cloned the GeoJSON dataset and host on the server with our Resort micro service. This allows us to create a virtual map in our application which can serve REST requests from our front end efficiently.

https://openskimap.org/?about

https://github.com/russellporter/openskimap.org

### Weather API
To provide real time weather forecast of areas of different ski resorts, we use the OpenWeather Api. This Api is integrated into the Weather micro service.

http://openweathermap.org/

### Google Maps API
We make use of the Google Maps JavaScript & Google Maps Embed API to visualise the ski resorts on our front end.

https://developers.google.com/maps/documentation/javascript/overview

https://developers.google.com/maps/documentation/embed/get-started

### Position Stack API
We used this API to obtain latitude and longitude coordinates for any city name or address that a user may enter in the search box.

http://api.positionstack.com/v1

### Ski Resort Maps
We make use of the Skimap.org API to provide piste maps for ski resorts.

https://skimap.org/pages/Developers

## App Components
All of AirBNSKi's infrastructure is hosted on the Google Cloud Platform.

- React Front: http://airbnski.ch `Port:80`

- Resort Microservice: http://airbnski.ch:8082 `Port:8082`

- Weather Microservice: http://airbnski.ch:8081 `Port:8081`

## Important Links
- The AirBNSki App: http://airbnski.ch

- Dockerhub: https://hub.docker.com/u/airbnski

- Jenkins CI/CD Server: http://34.65.190.202:8080

- GitHub: https://github.com/airbnski

## The Team
- Shubhankar Joshi https://linkedin.com/in/jos

- Taylor McCants https://www.linkedin.com/in/taylormccants/

- Erlin Zylalaj

- Ivana Franovic

