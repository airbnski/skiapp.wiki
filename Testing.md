# Testing

## Backend Tests
We conducted extensive unit and integration tests on our application using JUnit framework.

## Frontend Tests
We decided to use industry standard use case testing rather than complex tools such as Selenium because our application is simple enough to get full test converage within a few minutes of a user interaction.

## CI/CD
`test`

We have a test pipeline on our CI/CD server which is triggered whenever a feature branch is created to ensure no build errors will be accidentally pushed interrupting developers, or to master with a release branch. This runs automated build tests using gradle for the Java portion and npm for the React portion. Our CI/CD server sets test statuses on the github commit, reporting whether the tests succeeded or not. 

`build`

On merge of a feature branch into develop, the build pipeline is triggered. This pipeline builds the individual micro services i.e. the java jars and a static react SPA. These are then containerised using the Dockerfiles and published to our Dockerhub repository. Our CI/CD server sets build statuses on the github commit, reporting whether the build succeeded or not. 

`deploy`
Or merge of a release branch into master, the deploy pipeline is triggered. Our master repository is set up with branch rules which only allow merging if the test & build status checks are successful. The deploy pipeline fetches latest version of docker images from Dockerhub and uses the docker-compose command on our production virtual machine to serve the micro services.

[Github Branch Protection](https://drive.google.com/file/d/1YD6fABu9-yGPQK_01bJIpQ9hNrtIjvU6/view?usp=sharing)

[CI/CD Server dashboard](https://drive.google.com/file/d/1rlh-HecO3cCrLnh534OgYtYCCJXhrCPr/view?usp=sharing)