# Project Organization / Planning


![Screenshot of Trello Board](https://drive.google.com/drive/u/0/folders/1oEZHjYEf-WDva_KP52PWAgoXClmULdsY "image_tooltip")


* 3 week intervals

Sprint 1:



*   Setup infrastructure
*   Integrated Map
*   Connect to ski datasource
*   Include website and skimap links
*   Establish deployment process

Sprint 2:



*   Develop Microservices (Weather, Resort, Common)
*   Connect frontend to backend
*   Add map interaction with resort list

Sprint 3:



*   Add filter/sort functionality on search
*   Resort details pages
*   Containerize with Docker

**Team Roles:**

*   Erlin: Backend Lead
*   Taylor: Frontend Lead
*   Shubhankar: Deployment Lead
*   Ivana: Support


### GitHub Versioning
For our GitHub versioning we had a master branch and a develop branch consistently throughout our project. We followed the instructions in the lecture to create a branch for each feature implementation and after testing the functionality it could be merged to the develop branch. Once we reached a stable point on the develop branch for the new feature we would create a release branch to thoroughly test the integrated functionality. If any changes were necessary we made them directly on the release branch. Finally, we merged the release branch with the master branch (and the develop branch if changes were made).
Please see the attached graph for a demonstration of our branching practices.
[GitHub Branch Network](https://drive.google.com/file/d/1xd5kxqP5kKHb2Duj0iQtGiwf2tHOk1lp/view?usp=sharing)
