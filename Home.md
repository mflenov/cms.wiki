Welcome to the cms wiki!
I believe CMS (Content Management System) should not be just a database or file storage. I can be smart enough to make some simple content filtering for you so you don’t need to write if statements in the view files. 
Have you seen code like the one bellow in the cshtml files?

@if Model.Member.IsLoggedIn {
  <h1>Welcome back</h1>
}
else {
  <h1>Hello</h1>
}

What if the marketing team wants you to make something configurable based on such parameters – you don’t need to write extra code; CMS can make such decisions for you. 
Quite often we need to show different titles depending on what date is today. This logic can and should be in CMS, because CMS can be smart enough to help us.
Open CMS:
https://localhost:6001/fcmsmanager/home
Go to Config->Filters and add the next filters: 
 
-	IsLoggedIn - Boolean
-	DateRange – DateRange
![](http://www.profwebdev.com/fcms/filters.jpg)
