
<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 0.877 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β29
* Sun May 30 2021 06:23:39 GMT-0700 (PDT)
* Source doc: Meetings Notes
----->



# ASE Team Meeting Notes


## 28/05/2021: Checkpoint

Actions:



*   Erlin
    *   Weather api
    *   Documentation
*   Shobu
    *   Calculate slope distances with OpenStreetMaps (Output lifts vs gondola’s etc)
    *   Tests
    *   Dockerize everything
    *   Documentation
*   Taylor
    *   Interactive map
    *   Connect to api
    *   Search functionality
    *   Home page
    *   Single resort page
    *   Documentation


## 20/04/2021: Checkpoint

Update:



*   Shobu - Nothing
*   Ivana - Nothing
*   Erlin - client service for skimap.org, resort api exposed, resort api service 
*   Taylor - Started working on home page and router

Next:



*   Shobu - ...
*   Ivana - ...
*   Erlin - client service for openapi, extend resort service with slope info
*   Taylor - Finish home page, Connect to APIs, Make map interactive


## 11/04/2021: Checkpoint

Update:



*   Shobu - Jenkins added, Github created, build pipeline
*   Ivana - Java backend created with gradle/springboot
*   Erlin - APIs researched, need to test throughput of images and latency of APIs
*   Taylor - Figma map design, google maps api, rest interface

Next:



*   Copy documentation links into readme


## 29/03/2021: Checkpoint

Update:



*   Shobu - Jenkins added, Github created, build pipeline
*   Ivana - Java backend created with gradle/springboot
*   Erlin - APIs researched, need to test throughput of images and latency of APIs
*   Taylor - Figma map design, google maps api, rest interface

Next:



*   Repo Discussion
    *   Microservers in same repo
        *   there is a way to deploy them separately.
    *   Frontend & Backend in same repo
        *   UI can be embedded in backend or in separate container
        *   Possible with Shobu’s current pipeline
        *   How do we trigger the build process? Once for everything everytime a build is pulled into main?
        *   Can we build manually instead of automatic?
        *   Ivana’s company has build everytime a commit. But it is not deployed until merged to another branch.
        *   Currently using Java8
*   One group for build / one group for dev until midterm?
    *   Erlin/Taylor dev
    *   Ivana/Shubhankar build

Action:



*   Ivana - Create repo structure and java Hello World
*   Shobu - Work on build and Jenkins deployment
*   Erlin - Begin backend dev
*   Taylor - Continue frontend dev


## 07/03/2021:

**Defining our Scope:**

[Swiss Snow](https://snow.myswitzerland.com/snow_reports/funpark.piste/?noidx=1)- 



*   Pros
    *   ..
*   Cons
    *   Missing filtering in app
    *   Display is not always clear
    *   Photos look better in app than on website
    *   


## 03/03/2021:

**Final Project Ideas:**

Topic - Ski Slopes

Dataset - 

Description (Display and Interaction) - 



*   [Detailed Catalogue Proposal](https://docs.google.com/document/d/1An3fZU_Jlf1IyaaRZahmevtidOc2rFw5KLoukcV15iM/edit)

Topic - Renewable Energy Consumption

Dataset - 

Description (Display and Interaction) - 



*   Geolocation of power plants, distribution, etc.
*   Similar to [www.resourcewatch.org](www.resourcewatch.org) 
*   [https://developers.google.com/earth-engine/datasets](https://developers.google.com/earth-engine/datasets)
*   

Topic - Find the Perfect Quote

Dataset - 



*   Books
*   Movie scripts
*   TED Talk scripts

Description (Display and Interaction) - 



*   Similar to [https://www.goodreads.com/quotes](https://www.goodreads.com/quotes)
*   Collection of quotes that can be searched for same/similar words
*   Separated by theme (humor, love, philosophy, etc)
*   Ability to add quotes / datasets
*   Ability to favorite quotes

**ACTION:**



*   Design architecture ideas
*   Brainstorm cool name: AirBnSki
*   Feature ideas


## 01/03/2021:

**Final Project Ideas:**



*   Ski conditions
    *   Potential Dataset: [https://skimap.org/SkiAreas/index.xml](https://skimap.org/SkiAreas/index.xml)
    *   Display ski map and weather info?
*   Renewable energy consumption
    *   Comparing company A vs company B
*   "find your perfect quote"

Topic - 

Dataset - 

Description - Display and Interaction

**Toolset:**



*   Code Repo - GitHub
*   Project Management board - Trello
*   Issue Tracking - GitHub?
*   Backend language - Java, python data analysis?
*   Frontend language - React
*   Containerizing - Docker
*   Continuous Integration  - Jenkins, Travis CI, Coveralls
*   Deployment server - Heroku?

**Meeting Times:**



*   Biweekly?

**ACTION**:



*   Set up a GitHub repo
*   (Taylor) Set up Trello board
*   Search for data sources for top topics
*   Develop top ideas with mockup/description of what we can do
*   Research CI to set up repositories in that way


## 24/02/2021:

**Roles:**



*   Team Lead/Organizer: Taylor
*   Backend experts: Ivana and Erlin
*   Frontend experts: Taylor and Shubhankar

**Ideas:**



*   Pets (iknowwhereyourcatlives.com)
*   Shopping/food
*   Recipes/cooking/drinks
*   Trams/Public Transport
    *   Maybe with COVID spread
*   Ski conditions
*   Restaurants
    *   Going out of business due to pandemic
*   Scavenger hunt generated….but not dataset?
*   Trivia game
*   Takeout/online order stats
*   Greys Anatomy
*   Any movie script “Find your perfect quote”
    *   Ted talks script “Find your quote”
    *   Songs
    *   Shows
    *   poetry
*   Chocolate ratings 
*   Energy consumption (Renewable)
*   Face mask detection
*   Uber pickups vs public transport usage
*   Scooter rentals
*   Stack overflow
*   GitHub
*   Hand gesture recognition
*   Sudoku solver
*   Board games / Chess
*   Music
*   Learning (Udemy courses)
*   Sustainability
*   Gamestop Stock Shorting (tweets/reddit)