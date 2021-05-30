<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 0.59 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β29
* Sun May 30 2021 06:25:39 GMT-0700 (PDT)
* Source doc: Project Proposal
* Tables are currently converted to HTML tables.
----->



# Project Proposal

Team: Taylor McCants, Shubhankar Joshi, Ivana Franovic, Erlin Zylalaj

14 March 2021


## Overview

 \
Skiing and snowboarding are very popular sports in Switzerland, especially due to the Swiss Alps. There are many locations one could travel to and ski at, but among the many options, how does one make the best ski plans considering proximity, available slopes, cost, weather, etc? The current process includes talking with friends about which ski resorts are best to visit, or just using google maps to view ski places near you. Then one visits the website dedicated to that one ski resort to find the ski map and general costs for lift tickets. Finally, one opens their preferred weather app to search for the location of the resort to see which day would be ideal conditions for skiing.

 \
There is an opportunity here to create a catalog of ski resorts in Switzerland where one can search for a resort based on location with an interactive map, or by searching for familiar resorts with filters on important aspects. This catalog will include easy access to ski maps showing the slopes, local weather conditions, and average lift ticket costs.

In order to consider our application complete, we would like to implement the following features:



*   Acquire and view data about ski resorts
    *   Ski maps
    *   Weather
    *   Travel information
    *   Ski slope/lift information
    *   Photos
    *   Price
*   Search functionality including filters on ski resort information
*   Interactive map with ski resort locations shown


## 


## Software Architecture

The service model will be based on Domain Driven Design and will be characterized by the microservice architectural style. 

**Consumer:** User Interface

**Business Processes:** AirBnSKI App 



*   Search/filter resorts
*   Visualize resorts in map
*   Select and display resort specific information
*   Book resort

Business Processes will route execution via Enterprise Service Bus, which virtualizes and integrates services by defining a flexible connectivity infrastructure.

**Services:**

Atomic and composite



*   Get resorts by:
    *   Geolocation
    *   Properties
*   Get map 
*   Set geolocation list on map
*   Get resort information
*   Get weather information

**Service components:**



*   Map 
*   Resort
*   Slope
*   Weather

**APIs:**



*   Google Maps API with Terrain
    *   [https://developers.google.com/maps/documentation/javascript/maptypes](https://developers.google.com/maps/documentation/javascript/maptypes) 
*   Weather API
    *   [https://www.weather.gov/documentation/services-web-api](https://www.weather.gov/documentation/services-web-api) 
*   MeteoSwiss API
    *   [https://developer.srgssr.ch/apis/srgssr-weather](https://developer.srgssr.ch/apis/srgssr-weather) 
*   Ski Maps
    *   [https://skimap.org/pages/Developers](https://skimap.org/pages/Developers) 
*   Open Ski Maps
    *   [https://openskimap.org/#2/40/-100](https://openskimap.org/#2/40/-100) 
*   Open Street Map
    *   [https://www.openstreetmap.org/#map=15/46.8726/9.8188](https://www.openstreetmap.org/#map=15/46.8726/9.8188) 

**Architectural Decisions:**


<table>
  <tr>
   <td><strong>Category</strong>
   </td>
   <td><strong>Name</strong>
   </td>
   <td><strong>Comment</strong>
   </td>
  </tr>
  <tr>
   <td>Presentation Layer
   </td>
   <td>Single Page Application
   </td>
   <td>High performance. Portability. Reusability. 
   </td>
  </tr>
  <tr>
   <td>Design
   </td>
   <td>Stateless microservice architecture
   </td>
   <td>Easier horizontal scaling. Decoupling of development and deployment. Separation of concerns.
   </td>
  </tr>
  <tr>
   <td>Enterprise Service Bus
   </td>
   <td>Distributed streaming platform in event driven architecture 
   </td>
   <td>Fast, scalable, durable. High throughput, reliability and replication factor.
   </td>
  </tr>
  <tr>
   <td>Virtualization
   </td>
   <td>Containers and container orchestration system
   </td>
   <td>Autoscaling. Fast instantiation. Efficient use of resources. Automation of deployment. Decoupling of development and deployment. 
   </td>
  </tr>
</table>



## Technologies / Toolset

**GitHub:** This will be used as our code repository where we create our feature branches, commit changes, and conduct pull requests to merge branches before deployment. We will also likely use this for issue tracking by creating tickets as we find issues.

**Trello:** This will be our main project management kanban board. We have the usual columns (Backlog, Sprint Backlog, In Progress, For Review, Done) that will include our tasks and where we will do our sprint planning. 

**Figma:** This will be used to design application mockups and a prototype for interaction before implementing the design in code.

**React**: Our frontend will be created as an SPA written in React.

**Java**: This will be used for our backend code.

**Docker:** This will be used to containerize our application and create images for deployment. We will use Docker for spawning containers of our units of software.

**Jenkins**: This will be our continuous integration tool.
