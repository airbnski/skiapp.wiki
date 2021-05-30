# Decisions / Motivations
Below are the topics we discussed within our team to implement our application following as closely to the learned guidelines we recieved from lecture as possible.

## Structure of Repositories
We knew it was important to break up the application into microservices, however this does not necessary imply that each microservice must be put into its own code repository. We discussed each of our experiences with microservice architecture and debated the pros and cons of a single repository made up of multiple directories vs. multiple repositories holding each microservice.

**Multiple Repositories:**
*   Pros
    *   This would visially separate the services to ensure they were not dependent on one another
    *   This would enable separate deployment pipelines for each service so that a change in another service has no risk of breaking an already deployed service
*   Cons
    *   There is a lot of setup and configuration
    *   The branching and pushing could get confusing in the several different repositories
    *   It would be difficult to setup and run all services for every testing or development session

**Single Repository:**
*   Pros
    *   This approach would cut down on the configuration time significantly
    *   Since we are only a small team of 4, we do not need any sort of ownership of the services since we all plan to touch all parts of the code base.
*   Cons
    *   It could be challenging to deploy separately
    *   The majority of us do not have experience with this directory structure

Ultimately, we decided to implement the Single Repository structure for the reasons listed in pros and to avoid the cons of a multiple repository setup.

## GET Request Approach
While defining our REST API specifications we originally proposed having GET requests to retrieve the resort information and passing any filtering options in the request body. After doing some research we found that the best practice for this is to include the filter options as a query parameter or somehow included in the request url. For example: GET ../resort/latitude/longitude/radius is the structure of the request for retrieving all resorts within a certain radius of a given latitude and longitude.

## Ski Map Image vs Ski Map URL
We knew from the start that we wanted to implement the ability for a user to see the corresponding ski map to each ski resort for a visual sense of the slopes available. When we discovered that our dataset had these maps stored as urls, we discussed whether it made more sense for us to fetch the maps and store them locally to then be embedded into our webpage's display, or whether we wanted to provide the url to the most up-to-date ski map given in our dataset. Due to the static nature of having the maps downloaded in a way that they can not be updated unless scheduled to do so, which would add another layer of complexity, we decided to simply include the link to the recent ski map that would open in a new tab in order to not disrupt the user's experience on our webpage.

## Fetching Slope Distances
Originally, we wanted to use the ski resorts and slopes API by OpenSkiMaps.org to obtain the slope information. This API enables you to send a location or ID and get details for that resort containing the desired information. However, this call was very slow and had a limited number of calls from a free user account. Therefore, we needed to try something else.

Next, we tried cloning the API since it is open source and available to do so. However, Switzerland alone was 65GB and we didn't have that amount of space, even on the cloud. 

Finally, we decided to fetch just the geoJSON data, that contained about 1600 JSON objects. We cleaned the data using excel to get only Switzerland results. That JSON file is hosted on our server. When we run the application, we read that file and store it temporarily into a map. Whenever a request comes from the client we reference that map which makes it instantaneous.