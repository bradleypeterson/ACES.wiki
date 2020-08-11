# MVC In ACES
#### MVC Overview:
ACES is built in .Net Core MVC 5. MVC stands for *models*, *views*, and *controllers*. The *models* describe the database entities. The *view models* extend those models so they can be displayed with any info relative to the view. The *views* hold the HTML that the users see and the razor syntax that helps to generate that HTML.
**Tips:**
- Within controllers, methods return (display) a view are called *actions*.

#### MVC Tutorials:
- Microsoft: https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-3.1&tabs=visual-studio
- IAmTimCorey: https://www.youtube.com/watch?v=phyV-OQNeRM

#### Specific to ACES:
The AttemptLogin action in LoginController saves the user's ID as a cookie and then routes the user to a page showing the respective list of courses. 
- To save a cookie, do something like: `Response.Cookies.Append("MyKey", myStringVar);` 
- To use a cookie, do something like: `var myVar = int.Parse(Request.Cookies["MyKey"]);`
- One way to make an action call another action and pass it parameters is like so: `return RedirectToAction("Index", "Courses", new { instructorId = instructor.Id });` Though in this case, we don't need to pass a parameter, so it should instead be: `return RedirectToAction("Index", "Courses");`

Often there is a need to go back to the previous page. For this reason, there are many places where we store the ID from the previous page in the view model to pass it to the current page. Then in the current page, we make a link with some helper tags (there are many ways to do this without helper tags, but that's just the way I've gone with it in this program because scaffolding does it that way) to take us back. Here are some tips to understanding those helper tags:
- `asp-controller="MyController"` this sets the controller you wish to use
- `asp-action="MyActionName"` this specifies the action you wish to use
- `asp-route-MyParameterName="MyParameterValue"` this specifies the parameter that you want to pass to the action