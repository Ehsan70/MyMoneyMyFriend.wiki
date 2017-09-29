![Model View Controller](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/1200px-MVC-Process.svg.png)

Controller receives an HTTP request and it works to build a model. Controller then selects a view to render that model. View renders HTML and places that HTML into the response. 

Advantages of MVC pattern: 
Separation of concerns 
# Controller
Only responsible for taking a request and build a model 
# Model
 Carries the logic and the datta we need into the view 
View model is an object that is dedicated to carry all of the information that a view needs. The view doesn't have to work very hard, I has all the information available. Writte the HTML and jus poke pieces of data into a right spot. 
## Entity model
Entity is an object that I persist into a database.
It is stored/persists in a database. 
Focused on the database
Strictly looks and feels like your data model. For all intents and purposes it is only a class representation of your data model. 
It has no knowledge of your View or any elements within your View. That said, it should not contain any attribute decorators (ie; Required, Length, etc.) that you would use for your View.
## View Model (Data Transfer Model DTO)
Object that I use to carry information from my controller into a view.
We do not persist nor save the DTO 
We do often copy information into a viewmodel from an entity and reverse
Focused on the views 
Carries information into the view 
Serves as a data-binder between your View and your Model and in many cases, is also a wrapper for your Model. 
It would be rendered useless without the View, so it typically isn't reusable across multiple Views and Controllers like a standard Model is.
# View
Transforming the models  into HTML





Source: https://stackoverflow.com/questions/4061440/asp-net-mvc-model-vs-viewmodel 
