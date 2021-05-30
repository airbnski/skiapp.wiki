# AirBNSki WiKi
Welcome to the AirBNSki Wiki.

Our app can be accessed at http://airbnski.ch.

Here you will find all the documentation, resources and decisions taken by our team during development of the application.

## Data Sources & External APIs
AirBNSki makes use of multiple different APIs and datasources to combine & provide our own unique functionality. Here is an overview of the data sources we make use of:

### Ski Resorts & Slopes
To get information of all ski resorts in Switzerland, along with information of pistes and coordinates for map, we make use of the GeoJSON data provided by OpenSkiMap.org. Instead of fetching the whole dataset with REST API, which is very time-expensive, we cloned the GeoJSON dataset and host on the server with our application. This allows us to create a virtual map in our application which can serve requests quickly.

https://openskimap.org/?about

https://github.com/russellporter/openskimap.org
- Google Maps API
...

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

