# Using References
You could also right click of `References` folder in the project window and `Add References` there.  

# Using Package Manager Console
You could use the `Package Manager Console` to install nuget packages. It is accessible by searching the quick lunch or navigating to `View > Other Windows >Package Manager Console`. This is command line, so you could write other commands too. To install a package use the `install-package` command. Bellow is some example:
```
install-package Microsoft.entityFrameworkCore.SqlServer
install-package Microsoft.entityFrameworkCore.tools -pre  # if you include *-pre* flag it will include the pre-release versions too 
```
Note that if you include *-pre* flag it will include the pre-release versions too. It worth mentioning that, at the end of the day this command will modify the `project.json` file. 

# By editing project.json file
You could add the name of the packages with the versions you want in `dependencies` section and when the file is saved, Visual Studio will install that package. 
Here is sample of `package.json` file:
```
{
  "dependencies": {
    "Microsoft.NETCore.App": {
      "version": "1.0.1",
      "type": "platform"
    },
    "Microsoft.AspNetCore.Diagnostics": "1.0.0",
    "Microsoft.Extensions.Configuration": "1.0.0",
    "Microsoft.AspNetCore.Server.IISIntegration": "1.0.0",
    "Microsoft.AspNetCore.Server.Kestrel": "1.0.1",
    "Microsoft.Extensions.Logging.Console": "1.0.0",
    "Microsoft.Extensions.Configuration.FileExtensions": "1.0.0",
    "Microsoft.Extensions.Configuration.Json": "1.0.0",
    "Microsoft.AspNetCore.StaticFiles": "1.0.0",
    "Microsoft.AspNetCore.Mvc": "1.0.0",
    "Microsoft.EntityFrameworkCore.SqlServer": "2.0.0",
    "Microsoft.EntityFrameworkCore.Tools": "2.0.0"
  },

  "tools": {
    "Microsoft.AspNetCore.Server.IISIntegration.Tools": "1.0.0-preview2-final"
  },

  "frameworks": {
    "netcoreapp1.0": {
      "imports": [
        "dotnet5.6",
        "portable-net45+win8"
      ]
    }
  },

  "buildOptions": {
    "emitEntryPoint": true,
    "preserveCompilationContext": true
  },

  "runtimeOptions": {
    "configProperties": {
      "System.GC.Server": true
    }
  },

  "publishOptions": {
    "include": [
      "wwwroot",
      "web.config"
    ]
  },

  "scripts": {
    "postpublish": [ "dotnet publish-iis --publish-folder %publish:OutputPath% --framework %publish:FullTargetFramework%" ]
  }
}
```


## tools section 
Tools are dependencies that your application doesn't necessary need at runtime, but it's something that is required to build, configure or package the application.




