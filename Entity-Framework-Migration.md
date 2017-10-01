Entity Framework Migration is a 2 step process. Note that the commands `Add-Migration` and `Update-Database` can be run from `Package Manager Console` if the `Microsoft.EntityFramework.Tools` is added to the `Tools` section of the `project.json`.

# Adding Migration code to project
Migration code is a C# code that is executed to create a database and create database schema inside of the database. Entity framework can generate migration code for me, by looking at the database and see if it exists, look at the entities and figure out what schema changes are required to make the application work. 
So as entities are added or changes are make to existing entities, migration will make sure that the database schema is in sync with C# code.   

Console command to create Migration is `Add-Migration` which is ran from `Package Manager Console`.

# Updating the database
Database has to explicitly be updated by `Update-Database`. This can be done once migration code is in my project and my project is in buildable state.