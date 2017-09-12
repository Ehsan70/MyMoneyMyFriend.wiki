When you create a new project, visual studio will add some properties to project to configure this project to run in development environment. There are three main catergories of properties  

# Application


# Build


# Debug properties 
1. Tells Visual Studio to launch my application using IIS Express. 
2. Setting some Environment variables: 
   - ASPNETCORE_ENVIRONMENT:
     - This environment variable is set to Development. This is used to determine the value of the flag IsDevelopment() in IHostingEnvironment.
     - So if its value is Development the IsDevelopment()  flag will be true. 
     - In short, this is used to customize your pipeline based on your environment. 

