Welcome to the MyMoneyMyFriend wiki!
# Files and Folders
## global.json
Fields:
- projects: Tells ASP.NET Where to look for my code. Default is `src` and `test`.
- sdk: Version of tools is the one VS uses 
 
## project.json
This file manages our server side dependencies, framework like MVC framework. The server side dependencies are listed under `References` node.
Stores configuration information. It is the heart of .Net application. 

#### Fields:
* Dependency section: 
  * Libraries and framework that is managed by Nuget package manager.  
  * Top level dependencies and nuget packages are listed here
  * The packages can be viewed under references too.  
* Framework section:
  * Describes which .Net framework does my application uses. 
  * Possible framworks: net46, net46, netcoreapp1.0

## package.json
Manages our frond end dependencies. The moment this file is saved, `Dependencies` node will pop up in solution explore. After Visual Studio restoration, it recognizes that we are using Npm.

#### Fields:
* devDependencies: 
  * This is development time dependency. 
  * This is used during the build.
  * This is where you would place tools that you would to concatenate java script files together. 
* Dependencies:
  * Bootsrap is installed here
  * By default npm saves everything under a folder called `node_modules`
  * `node_modules` is hidden folder. This is not really part of the project. It's not something you check in into the source control. You only need to check in `package.json`

## /wwwroot/
This is the web root. It is the root of the website; where the static files like images JS, etc should be here. 

## startup.cs
This replaces global.asax in ASP.Net core. A lot of configuration and startup code are loaded from this file.  Asp.net will look for `StartUp` class by convention. In side of this class, application is configured or the configuration sources are configured.  

## web.config
In previous version of ASP.NET this file was used for application configuration. However, ASP.NET does not use web.config for configuration. 
Purpose of this file is to give instructions IIS on what to do when it receives an http request. Essentially it will tell IIS to hand of everything to http handler called ASP core. 

## /views/
This will contain the `cshtml` files for each controller. For exmaple, the `Home` folder contains the `cshtml` files for the `home` controller.

### Shared 
Views inside of this folder might be used by multiple controllers inside of an application. 

## /ViewModels/
The are the models that are used in the Razor views (i.e. cshtmls)

## /Services/
This contains the interface and services that are used. These services have to be registered in the `StartUp.cs`

## /bin/
This folder contains the build output. This folder is hidden.

## /node_modules/
The folder is hidden too. The dependencies that are listed in `package.json` are stored in this file. For example, Bootstap is installed here. 

## /Middleware/
This is a folder where costume middleware or costume extensions methods for IApplicationBuilder. For example `UseNodeModules`
