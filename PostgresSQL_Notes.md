# PostgreSQL
- One of the most popular relational database systems available
    - It's open source
    - No license fees
    - Robust functionality
    - Reliable
Download and install
    - Download the windows version from https://www.postgresql.org/download/windows/
        - The bundle will include
            - PostgreSQL server
            - pgAdmin- a client with a GUI to interact with the server and databases
            - Stackbuilder- a package manager for installing additional components if needed
    - Run the installer
        - Leave all the default presets
        - But when prompted for a password, ensure you provide a secure one and save it
            - You'll need this password later to setup connections the server from a client
        - This installs the server software onto your computer
            - The server will run in the background always
            - The server is the postgres instance that responds to requests
            - This server manages databases
                - Databases store data in an organized manner
                    - In the case of postgresql, a relational database management system, the data is stored in tables with rows and columns
                - When you installed postgresql, by default it will create the postgres database
                - But you can create more databases later
- But we need a way to connect to this server so that we can interact with the databases
    - This is called a sql client
        - We can use the bundled pgadmin application
        - We can install some other SQL client
        - Or we can use vs code
            - Would need to install the PostgreSQL extension for VSCode (by Microsoft)
- The VS Code route
    - In the extensions tab, search for and install the correct extension
        - PostgreSQL extension for VSCode (by Microsoft)
    - Once the extension is installed, the postgresql logo (elephant icon) should appear on the left nav bar
        - Click on it
        - Need to setup a new connection to our postgresql server
        - Select add a new connection
            - Enter the following info
                - Server name
                    - Which computer is the server on
                    - If it's remote, this would be an ip address
                    - But if it's a local install, then use localhost
                - Port name
                    - If asked provide 5432
                        - This is the default port setup during the postgresql install, assuming you kept the default
                    - For remote servers, it might still be 5432, but that depends on how the server was installed
                - Authentication type
                    - We need to tell the server that it's us accessing the server and we have the right permissions
                        - Permissions will be tied to the profile setup
                    - Select the password option
                - Username
                    - When the postgresql server was installed, it setup a default superuser profile
                        - This default username is postgres
                            - This is a superuser with all permissions and access
                            - Generally, you wouldn't use these credentials to access the server and databases unless you are an adminstrator
                    - Later you can create new credentials for yourself and others which would give less permissions and access to specific databases
                    - You would have to come back and setup a new connection for each however
                - Password
                    - For the superuser, it's the pw you provided during the postgresql install
                    - For other users, it's whatever is provided via the administrator
                - Database name
                    - Not mandatory
                    - But it sets the default database your sessions opens to when you connect with the saved connection
                    - The database has to be existing already
                    - If you leave it blank after a new server install, it'll still use postgres as the default
                        - Ex. When you create a sql script, and add a connection to it, by default you'll be working in the postgres database. You would have to change it manually.
                - Connection name
                    - What to call our server-client connection
                        - Local PostgreSQL is a good option for a personal project, but you can name it anything relatable for that specific connection
                        - You might even have more than one connection, if you're accessing a server via different credentials or if you're accessing a different server
                - Server group
                    - Leave it as Servers
                    - This just says which folder do we want to put our connection
                    - For a single home project, this is fine as is
                        - You'll generally only have one server to connect to
                    - But if you work with multiple servers or use many different credentials, than it might be good to organize the connections into things like local, work, cloud, etc.
    - Creating a sql script in vs-code
        - Open a folder where you want your sql scripts to be
            - It could be in any folder or project
        - Add a .sql file to this directory
        - That file is not connected to a database initially, so we need to link it to our connection
            - Click the connect option in the top right of the editor panel with that file open
            - From the command dropdown, select your connection
            - By default, you'll likely be working in the postgres database
                - To change that, select the change database option in the top right of the editor panel
                - From the command dropdown, select the correct database
        - You can view your connection details by hovering over the section in the status bar at the bottom for the connection
            - A green light here means you file is connected to the server
            - You'll see info for host, database, user, server version, etc.
        - Each time you close your script/ vs code, you may have to reconnect to the connection again
    - Now you can begin working in this script
        - Add queries to the editor
        - Run via the green arrow in the top right
        - You'll see the results of your queries in the postgres sql query results tab in the terminal popup
        - You can view the results of your queries on the database in the postgresql tab
            - Just make sure to refresh the dropdowns after queries
        - Note that once you run a query, it's good practice to either comment it out or delete it
            - Because when you run the script again, that statement will be run again, which for some statements will cause errors and for others will lead to unintended behaviors
        - Commenting means using the following syntax
            ```
            /* 
            some query
            */
            ```
    - PostgreSQL bar in vs-dcode layout
        - Connections at the top
            - Nested structure called the tree view/ object explorer
            - How it looks
                - Roles and tablespaces sit beside the database because they are shared by the whole server
                ```
                Servers                  ← server group (your folder for connections)
                └── Local PostgresSQL    ← connection (green dot = connected)
                    ├── Databases        ← your working databases
                    │   ├── postgres
                    │   └── practice
                    ├── System Databases ← built-ins, such as the templates
                    ├── Roles            ← user accounts and permissions
                    └── Tablespaces      ← storage locations on disk
                ```
            - Inside your database will be the following tree
                - The database is at the very top
                - A database is divided into schemas, which are like folders for keeping related objects together
                    - Usually these are
                        - System
                            - PostgreSQL's own schemas, which describe your database (what tables exist, their columns and so on) 
                            - Look, but leave them alone
                        - Public  
                            - The default schema, where your work will normally go
                - Within public, are the structures you should care about
                    - Tables
                        - Your actual data in rows and columns
                    - Views
                        - Saved queries you can read like a table
                        - Fetch current data each time
                    - Materialized views
                        - Like views, but the results are stored and only update when you refresh them
                    - Sequences
                        - Number counters
                            - A serial ID column would create one automatically
                ```
                practice                 <- The actual database
                └── Schemas              
                    └── public
                        └── Tables
                            └── (your table)
                                └── Columns, etc.
                ```
                - There are also a number of other more advanced folders
                    - Functions: reusable logic that returns a result.
                        - Procedures: reusable actions that you run with CALL
                        - Trigger Functions: logic that runs automatically when something happens, such as a row being updated. A trigger - connects it to a table
                        - Data Types: custom kinds of values, beyond built-ins like TEXT and INT
                        - Collations: rules for sorting and comparing text
                        - Extensions: add-ons that give the database extra features
            
