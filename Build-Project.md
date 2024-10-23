# Windows configuration and build
/configure.bat - this file installs all required dependencies including databases
/fullbuild.bat - full build

# Manual setup
To be able to build the project you need:

1. .NET SDK (https://dotnet.microsoft.com/download)

2. TypeScript

3. install NodeJS (https://nodejs.org/en/)

`npm install typescript --dev-save`


## Building SPA (Angular) project
Install Angular cli:

`npm install -g @angular/cli`

Building backend:

`cd cms/FCmsAdmin/`

`dotnet build`

Starting backend: 

`dotnet run`

Building frontend:

`cd cms/FCmsAdmin/ui`

`npm install`

`ng build`

Starting frontend: 

`ng serve`

## DB configuration

PostgreSQL docker command:
docker run --name fcmspgdb -e POSTGRES_PASSWORD=password -d postgres

