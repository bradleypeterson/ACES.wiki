### Step 0: Install SQL Server Image
`docker pull mcr.microsoft.com/mssql/server:2019-latest`  
This command pulls the latest version of SQL Server.

### Step 1: Create Container
`docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=Super_Password" -p 21143:1433 -v aces-vol2:/var/opt/mssql -d mcr.microsoft.com/mssql/server:2019-latest`  
The above command creates a container to host our instance of SQL Server. It sets the password [Super_Password] of your choice, and sets a port [21143:1433] of your choice. It creates a data volume [aces-vol2] with the name of your choice. 

### Step 2: Bash into our SQL Server Instance
`docker exec -it 7e5 /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P Super_Password` 
This gets us into our instance of SQL Server so we can write SQL. [7e5] can be replaced by the container ID or name and [Super_Password] should be replaced with the password you chose in step 1. 


### Step 3: Create and Populate Database
`select name from sys.Databases; go`  
`create database ACES_DB; go`  
`create table Course (Id INT, CourseName NVARCHAR(MAX)); go`  
`insert into Course values(1, 'Data Structures and Algorithms'); go`  
The above simply adds a database, table, and row.

***


### Tips and Tricks:
* To exit from SQL Server bash, `Ctrl + C`
* How to see volumes associated with a container: `docker inspect -f "{{ .Mounts }}" <container_id>`
* Select all tables in the currently “use” database: `select TABLE_NAME from INFORMATION_SCHEMA.TABLES`


***


### References:
* Full tutorial: https://blog.sqlauthority.com/2019/04/20/sql-server-docker-volume-and-persistent-storage/
* How to add a volume to an existing container: https://stackoverflow.com/questions/28302178/how-can-i-add-a-volume-to-an-existing-docker-container
* About Volumes: https://docs.docker.com/storage/volumes/
* About working with SQL Sever CLI: https://www.sqlshack.com/working-sql-server-command-line-sqlcmd/
* Official MS SQL Server Images: https://hub.docker.com/_/microsoft-mssql-server


### Additional Study:
* How to share data volumes between containers: https://phoenixnap.com/kb/how-to-share-data-between-docker-containers
* Tutorial using docker compose: https://www.youtube.com/watch?v=RAE-VcZ3u2A&list=WL&index=12&t=184s