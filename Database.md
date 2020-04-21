## Database Overview
We used Weber State’s Titan SQL Server. Future groups will most likely have to recreate  the database. We used the Titan SQL Server because it was already set up, and it allowed all group members to access the same data. A student standing calculation needs to be implemented through a stored procedure or some other method.

## Database Connection
The database connection we used in spring semester was Weber State’s Titan SQL Server. Connection info for this server will most likely be changed in future semesters. We discussed using several types of databases, including a local MySQL database, a SQLite database, but we ended up using the Titan SQL Server because it was already set up, and it allowed all group members to access the same data.

## Alter or Create Database
To alter the database using Entity Framework:
1. Confirm that all connection info is correct in appsettings.json.
2. Change the models in the Models folder to represent what you want in the DB.
3. Go to the Package Manager console. 
4. Use the command: add-migration MigrationName
5. Your migration should show up in the migrations folder.
6. Use the command: update-database
7. Your changes should be committed to the actual database.

## View Database in Visual Studio
You can view the Titan SQL server by using the SQL Server Object Explorer window in Visual Studio. You’ll have to log in with the same information used to connect, but then you can view your database live along with all the data by right clicking on each table.

## Database Diagram
![Database Diagram](https://i.imgur.com/7bF2tMq.png)