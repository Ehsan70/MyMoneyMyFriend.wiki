Entity Framework Migration is a 2 step process. Note that the commands `Add-Migration` and `Update-Database` can be run from `Package Manager Console` if the `Microsoft.EntityFramework.Tools` is added to the `Tools` section of the `project.json`.

# Adding Migration code to project
Migration code is a C# code that is executed to create a database and create database schema inside of the database. Entity framework can generate migration code for me, by looking at the database and see if it exists, look at the entities and figure out what schema changes are required to make the application work. 
So as entities are added or changes are make to existing entities, migration will make sure that the database schema is in sync with C# code.   

Console command to create Migration is `Add-Migration` which is ran from `Package Manager Console`. This command will add classes to my project which contain the C# code that Entity Framework will execute to create a database schema. Entity Framework looks at the `DbContext` object and sees that it has `DbSet<Restaurant>` so it knows that has to create a table. To create that table, Entity Framework will look at the definition of Restaurant class. 
```
Add-Migration "InitialCreation" // This will only name this migration.
```
Note: Sometimes you need to specify the exact DbContext you want to have migration for. 

Bellow is a sample C# code that is created by the command: 
```

namespace MyMoneyMyFriend.Migrations
{
    public partial class InitialCreate : Migration
    {
        protected override void Up(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.CreateTable(
                name: "Restaurants",
                columns: table => new
                {
                    Id = table.Column<int>(nullable: false)
                        .Annotation("SqlServer:ValueGenerationStrategy", SqlServerValueGenerationStrategy.IdentityColumn),
                    Cuisine = table.Column<int>(nullable: false),
                    Name = table.Column<string>(maxLength: 80, nullable: false)
                },
                constraints: table =>
                {
                    table.PrimaryKey("PK_Restaurants", x => x.Id);
                });
        }

        protected override void Down(MigrationBuilder migrationBuilder)
        {
            migrationBuilder.DropTable(
                name: "Restaurants");
        }
    }
}
```

# Updating the database
Database has to explicitly be updated by `Update-Database`. This can be done once migration code is in my project and my project is in buildable state.

`Update-Database` will look at the migrations that are in the project, and then the database that the `connectionString` points to. Checks to see if there are any Migrations that exist but haven't been applied to the database. If this is the case, it will update the database so that your project is in sync with database. 
If another developer has changed the code that requires a migration, you can pull the latest code and run `Upgrade-Database` so that your database is in sync too.


## Created Tables
The table for entities and a table for the tracking which migrations have been applied to the database.  



