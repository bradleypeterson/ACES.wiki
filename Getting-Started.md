The first step for getting started on this project is to download this repository.

We primarily used Visual Studio 2019, which allows for easy manipulation of the required packages. When installing Visual Studio (or modifying your installation if already installed), make sure "ASP.NET and web development" and "Data storage and processing" are checked under your installation. 

After downloading the repository you will find many folders and sub-folders the most important of these folders is the client application folder. This contains the majority of the project. To get the client application to working the first thing you should do is download the the following required NuGet Packets. Note that the NuGet packets will most likely be updated and you might have to deal with compatibility issues. 

* Identity.EntityFrameworkCore v1.2.7
* Microsoft.AspNetCore.Identity.UI v3.1.3
* Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation v3.1.3
* Microsoft.CodeAnalysis.Analyzers v3.0.0
* Microsoft.Data.SqlClient v1.1.1
* Microsoft.EntityFrameworkCore.SqlServer v3.1.3
* Microsoft.EntityFrameworkCore.Tools v3.1.3
* Microsoft.VisualStudio.Web.CodeGeneration.Design v3.1.2
  
After downloading the page you will need to recreate the database. Go to the database section for all the details. To setup the database:
1. Update the appsettings.json file in the Client App to point to your server.
2. Add a migration and update the database.
2. Entity Framework will generate the database for you.
3. We have included the SQL statements needed to recreate the fake data in the ACES 2.0 database folder. The file with all data statements is dbo.ACESDATA.data.sql. To enter the data, go to the database in SQL Server Object Explorer in Visual Studio.
4. Right click your database, and click New Query. 
5. Copy and paste the SQL statements to execute and put the fake data in the database.

For all the other files and folders they will not require anything else to run. For a more in depth look at each folder and file please read our README.