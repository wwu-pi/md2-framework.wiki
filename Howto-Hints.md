# How-To Hints

## Application Server
- Admin console http://localhost:4848/
- Backend REST endpoints http://localhost:8080/<projectname>.backend/service/<entity-name>
- don't forget to run "database-start" in asadmin tool (<glassfish-install-folder>/glassfish/bin) before startup

## Database
### Connect to Derby database from Eclipse for manual data lookup
- Open Perspective "Database development"
- Rightlick "Database Connections" in left panel and create new connection
- Choose Derby 10.2, the driver is located in <glassfish-install-folder>/javadb/libs/derbyclient.jar
- Point (without create=true) to jdbc:derby://localhost:1527/<projectname>.backend
- Default User = Password = "APP"
- If Ping succeeds you can connect and find the tables in <projectname> | Schemas | APP | Tables