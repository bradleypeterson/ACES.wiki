### Step 0: Create a Directory to Hold the Backup File
`docker exec -it <container_name> mkdir /var/opt/mssql/backup`


### Step 1: Copy the Backup File to the Directory
`docker cp "C:\Program Files\Microsoft SQL Server\MSSQL14.SQLEXPRESS\MSSQL\Backup\ACES_DB.bak" <container_name>:/var/opt/mssql/backup`

### Step 2: (Powershell) List Logical File Names
`docker exec -it <container_name> /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "<your_password>" -Q "RESTORE FILELISTONLY FROM DISK = '/var/opt/mssql/backup/ACES_DB.bak'"`  
This command lists the logical file names used in the next step

### Step 3: (Powershell) Restore the Database
`docker exec -it <container_name> /opt/mssql-tools/bin/sqlcmd -S localhost -U SA -P "<your_password>" -Q "RESTORE DATABASE ACES_DB FROM DISK='/var/opt/mssql/backup/ACES_DB.bak' WITH MOVE 'ACES_TEST' TO '/var/opt/mssql/data/ACES_TEST.mdf', MOVE 'ACES_TEST_log' TO '/var/opt/mssql/data/ACES_TEST_log.ldf'"`   
Now you're good to go!

### References:
https://docs.microsoft.com/en-us/sql/linux/tutorial-restore-backup-in-sql-server-container?view=sql-server-ver15
