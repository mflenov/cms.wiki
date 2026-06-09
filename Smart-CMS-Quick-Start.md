Welcome to the cms wiki!
I believe CMS (Content Management System) should not be just a database or file storage. I can be smart enough to make some simple content filtering for you so you don’t need to write if statements in the view files. 
Have you seen code like the one bellow in the cshtml files?

@if Model.Member.IsLoggedIn {

      &lt;h1>Welcome back&lt;/h1>

}
else {

       &lt;h1>Hello&lt;/h1>

}

What if the marketing team wants you to make something configurable based on such parameters – you don’t need to write extra code; CMS can make such decisions for you. 
Quite often we need to show different titles depending on what date is today. This logic can and should be in CMS, because CMS can be smart enough to help us.
Open CMS:
https://localhost:6001/fcmsmanager/home
Go to Config->Filters and add the next filters: 

![](http://www.profwebdev.com/fcms/filters.jpg?v=1)

-	IsLoggedIn – Boolean – the content will appear on the screen only if the user is logged in. 
-	IsActive – Boolean – if the content is active. 
-	DateRange – DateRange – the date range, the content should be available. 
That the filters we are going to use to pull content from the system. On the screenshots, you might see one more filter – Card, but we are not going to use it yet. 

![](http://www.profwebdev.com/fcms/repositories.jpg?v=1)

Click on Content Definition and define the content you want to see on this page. The sample project has 3 pieces of content. We are going to work with the Title for now:

![](http://www.profwebdev.com/fcms/contentdef.jpg?v=1)

The configuration step complete. Now we can actually create content we can pull from the code. 
Go back to the repository home page and this time click on the Home Page link rather than Content Definition. You should see the content we just defined: 

![](http://www.profwebdev.com/fcms/repository.jpg?v=1)

Open titles. Now you can define various titles you can to show based on the filters we defined in the tool. I created 3 content items:

![](http://www.profwebdev.com/fcms/content.jpg?v=1)

Now we can pull the content based on the filter you provide. Open _ViewIMports.cshtml and add FCms Extensions:

@using FCms.Extensions

FCms Extensions namespace has some usefull methods to pull the content. The simplest one is GetContentAsString has two parameters:
- Repository name
- Content Item name
- Filters

The next sample pulls Title value from Home Page repository for:
- loggedin user is true
- the current date is in the DateRange  

@Html.GetContentAsString("Home Page", "Title", 
   new { IsLoggedIn = true, DateRange = DateTime.Now }
)

Now we don't have any business logic in the cshtml file, just a simple @Html.GetContentAsString call. Your marketing team can configure new rules and different variations and you don't need to change any code. Sometimes less code means less money for developers but I would rather work on something more interesting than some content filtering in the CSHML file. You don't need to write filtering rules over and over again, you can use FCMS smart logic we implemented for you. 

