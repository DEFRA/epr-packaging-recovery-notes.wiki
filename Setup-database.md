* Ensure database is in Windows and SQL Server Authentication mode
* Run the following SQL to add the user:

`USE master;`

`CREATE LOGIN w@ste_user WITH PASSWORD = 'PRN1909!DefraProject';`
 
`USE Waste;`

`CREATE USER w@ste_user FOR LOGIN w@ste_user;`

`-- Grant SELECT (read) permission`
`GRANT SELECT TO w@ste_user;`
 
`-- Grant INSERT, UPDATE, and DELETE (write) permissions`
`GRANT INSERT TO w@ste_user;`
`GRANT UPDATE TO w@ste_user;`
`GRANT DELETE TO w@ste_user;`
* Find your local Hosts file (C:\Windows\System32\drivers\etc\hosts) and open it for edit
* And your local IP address and for the host enter: _defra_waste_db_server_