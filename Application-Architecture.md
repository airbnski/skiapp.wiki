# Technology Stack
**Front End**: Our frontend is created as a SPA written in React JS.

**Back End**: Our backend micro services are written in Java with Spring framework. 

# Build Infrastructure
Our build server is hosted on the Google Cloud Platform. We make use of Jenkins pipelines connected to our Github repositories to test, build, containerise our applications and publish them to Dockerhub.

[Build Infrastructure](https://drive.google.com/file/d/1p1M_PPoy85CX1s9kWMCv_YD6hE6Xv57W/view?usp=sharing)

# Production Infrastructure
Our production infrastructure is hosted on the Google Cloud Platform. Once the build server pushes the container images to Dockerhub, a deploy Jenkins pipeline spins up the new images on the production virtual machine running docker with the docker-compose command. This makes sure that the production virtual machine is always running and serving requests, even if development builds fail.

[Production Infrastructure](https://drive.google.com/file/d/1SliBRm9kq56v4DXxP7Th8Xt76H6-H5hM/view?usp=sharing)
 

# Technologies Used
**GitHub:** This will be used as our code repository where we create our feature branches, commit changes, and conduct pull requests to merge branches before deployment. We will also likely use this for issue tracking by creating tickets as we find issues.

**Trello:** This will be our main project management kanban board. We have the usual columns (Backlog, Sprint Backlog, In Progress, For Review, Done) that will include our tasks and where we will do our sprint planning. 

**Figma:** This will be used to design application mockups and a prototype for interaction before implementing the design in code.

**Jenkins**: This will be our automation & continuous integration/deployment server. We make use of 3 pipeline stages: `Test` `Build` & `Deploy`



**Docker:** This will be used to containerize our application and create images for deployment. We will use Docker for spawning containers of our units of software, which will be published to Dockerhub.