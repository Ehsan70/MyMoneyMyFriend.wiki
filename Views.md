# _ViewStart.cshtml


![](https://www.tutorialspoint.com/asp.net_core/images/viewstart_cshtml.jpg)


The _ViewStart file can be used to define common view code that you want to execute at the start of each View’s rendering.  For example, we could write code like below within our _ViewStart.cshtml file to programmatically set the Layout property for each View to be the SiteLayout.cshtml file by default:


![](https://aspblogs.blob.core.windows.net/media/scottgu/Media/image_7AF38A0F.png)


# _ViewImport.cshtml

Like the ViewStart file, we can drop ViewImports.cshtml into a folder, and the ViewImports file can influence all the views in the folder hierarchy. The ViewImports file is a place where we can write code and place common directives to pull in namespaces that our views need. If there are namespaces that we commonly use in our views, we can have using directives appear once in our ViewImports file instead of having using directives in every view or typing out the full namespace of a class.


![](https://www.tutorialspoint.com/asp.net_core/images/view_imports.jpg)

# Partial Views:
A partial view that renders just a part of view.
Partial view is another razor file with `cshtml` extension.
Usage:
- when the view code is reused in application. 

With the use of html helper called `Html.Partial` a name of a view and optional model object is passed to partial view to work with. Note that partial view relies on model data from parent view, it cannot get a model independently. If a different model is needed for the partial view, you have to look `View Components`. 

# View Components: 

View Component can be rendered using `Component.InvokeAsync("Ads")` anywhere on the page.
View Components are separate objects so they can: 
- instantiated and performed their own data access
- build their own model objects 
- render their own partial views.

Unlike partial, view components doesn't rely on any parent view for any model data


