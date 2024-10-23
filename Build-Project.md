# Windows configuration and build

./Scripts/Windows/configure.bat - this file installs all required dependencies including databases

./Scripts/Windows/fullbuild.bat - full build

# Linux configuration and build

chmod +x ./Scripts/Linux/configure.sh

sudo ./Scripts/Linux/configure.sh

chmod +x ./Scripts/Linux/fullbuild.sh

./Scripts/Linux/fullbuild.sh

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

