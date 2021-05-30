# Testing

## Backend Tests
We conducted extensive unit and integration tests on our application using JUnit framework.

## Frontend Tests
We decided to use industry standard use case testing rather than complex tools such as Selenium because our application is simple enough to get full test converage within a few minutes of a user interaction.

## CI/CD
We have a test pipeline whenever a feature branch is created to ensure no build errors will be accidently pushed to release interrupting developers, or to master with a release branch. This runs automated build tests using gradle for the Java portion and npm for the React portion.