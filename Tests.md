# Unit tests

I’m a huge fun of unit and integration tests. Every time I merge something to the git hub repo the unit tests are executed. 
All integration tests should be in the Integration category: 

`[Trait("Category", "Integration")]`

`public class DbSearchDataTest`

Integration tests use local database and at this point cannot be executed on the git server. 
Every time I merge something I run non integration tests on the git server: 

`dotnet test --no-build --verbosity normal --filter Category!=Integration`

In order to run integration tests locally you need to create an empty fcms database: 

`CREATE DATABASE fcms`

I try to create unit and integration test for every new feature I develop. 

# UI test
I want to use Cypress to run the UI tests. I started working on the UI tests, but this work is still in progress. 
UI tests are located in the FCmsAdminUITests folder. To run the test, you need to install Cypress:

`cd FCmsAdminUITests`

`npm i`

Open the cypress test window: 

`npx cypress open`
