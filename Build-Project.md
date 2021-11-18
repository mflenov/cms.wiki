To be able to build the project you need:

1. .NET SDK (https://dotnet.microsoft.com/download)

2. TypeScript + jQuery support: 

3. install NodeJS (https://nodejs.org/en/)

`npm install typescript --dev-save`

## Building the MVC project

`npm i --save-dev @types/jquery`

Now you should be able to build the project with Visual Studio or command-line tools. To build the project using command-line tools run the next command:

`cd FCmsManager`

`dotnet build`

Run sample project:

`cd FCmsSample`

`dotnet run`


## Building SPA (Angular) project
Install Angular cli:

`npm install -g @angular/cli`

Building backend:

`cd cms/FCmsManagerAngular/`

`dotnet build`

Starting backend: 

`dotnet run`

Building frontend:

`cd cms/FCmsManagerAngular/ui`

`npm install`

`ng build`

Starting frontend: 

`ng serve`


