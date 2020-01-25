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

![](http://www.profwebdev.com/fcms/filters.jpg)

-	IsLoggedIn – Boolean – the content will appear on the screen only if the user is logged in. 
-	IsActive – Boolean – if the content is active. 
-	DateRange – DateRange – the date range, the content should be available. 
That the filters we are going to use to pull content from the system. On the screenshots, you might see one more filter – Card, but we are not going to use it yet. 

