# _ViewStart.cshtml

![](https://www.tutorialspoint.com/asp.net_core/images/viewstart_cshtml.jpg)

The _ViewStart file can be used to define common view code that you want to execute at the start of each View’s rendering.  For example, we could write code like below within our _ViewStart.cshtml file to programmatically set the Layout property for each View to be the SiteLayout.cshtml file by default:

![_ViewStart.cshtml](https://aspblogs.blob.core.windows.net/media/scottgu/Media/image_7AF38A0F.png)



# _ViewImport.cshtml

Like the ViewStart file, we can drop ViewImports.cshtml into a folder, and the ViewImports file can influence all the views in the folder hierarchy. The ViewImports file is a place where we can write code and place common directives to pull in namespaces that our views need. If there are namespaces that we commonly use in our views, we can have using directives appear once in our ViewImports file instead of having using directives in every view or typing out the full namespace of a class.


![](https://www.tutorialspoint.com/asp.net_core/images/view_imports.jpg)

