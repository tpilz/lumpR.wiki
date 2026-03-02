# General Information
lumpR uses a database for for enhancing flexibility and portability. It supports different [_Database Management Systems (DBMS)_](http://en.wikipedia.org/wiki/Database) . 
To connect to the DBMS, lumpR employs [_Open Database Connectivity (ODBC)_](http://en.wikipedia.org/wiki/Open_Database_Connectivity) as common interface .  It is standard under Windows, and available for non-Windows platforms via [unixODBC](http://www.unixodbc.org ). With that, R can communicate to the respective database using the package [RODBC](http://cran.r-project.org/web/packages/RODBC/index.html) .


# Setup and Usage
lumpR requires 

a) a working [DBMS](#dbms); 

b) a connection to the DBMS, e.g. via the [ODBC-driver](#odbc). 

Optionally, you may want to have a 

c) [front end / GUI](#frontend) for manual modifications of the DB.

Choose one of the supported DBMS. Others MAY also work, but have not been tested. Unfortunately, there is no silver bullet: All options have their pros and cons:

||support on Linux|support on Windows|extent of software|resulting DB in single, portable file?|remarks|
|---|---|---|---|---|---|
|MariaDB /MySQL|+|+|large|no|some issues with ODBC driver|
|SQLite|+|+|small|yes||
|MS Access|-|++|small on Windows|yes|proprietary|


Note for Windows users: Make sure you use consistent architecture (32 OR 64 bit versions) for the entire software chain: DBMS, ODBC-driver, odbc-connection service, R. 
Older systems often had issues with 64-bit versions (2017), 32-bit is recommended. As of 2024, 64-bit versions seem to be ok.

<a id="dbms"></a>
## a) DBMS

### MariaDB
MariaDB is an enhanced replacement for MySQL. Read [this article](http://www.computerworld.com.au/article/457551/dead_database_walking_mysql_creator_why_future_belongs_mariadb/) to encourage you using MariaDB rather than MySQL.

It can be downloaded from [this website](https://mariadb.com/downloads/community/) or via your software manager. The respective ODBC driver (a.k.a. "connector") can be found [here](https://mariadb.com/downloads/connectors/connectors-data-access/odbc-connector). Both need to be installed.


After download and installation you should create a new user rather than using _root_. This can be done with any f the [front ends](#frontend) or from console:

* _START > programs > MariaDB > MySQL Client_ (Windows) or ```mysql``` from console
* Create a new user: ```CREATE USER your_user_name IDENTIFIED BY 'your_password'; ```
* Create a new database: ```CREATE DATABASE your_db_name;```
* Select the new database: ```USE your_db_name;```
* Grant permissions: ```GRANT ALTER, CREATE, CREATE TABLESPACE, CREATE TEMPORARY TABLES, CREATE VIEW, DELETE, DROP, INDEX, INSERT, UPDATE, SHOW VIEW, SHOW DATABASES, PROCESS, SELECT  ON your_db_name TO 'your_user_name'@'%';```
```FLUSH PRIVILEGES; ```
* Log-off: ```QUIT; ```

Now register the data source at ODBC (see below).

_HINT: A nice GUI for Mysql/MariaDB is HeidiSQL ([LINK](http://www.heidisql.com)). It is usually installed automatically along with MariaDB_


### SQLite
Lightweight DBMS, commonly preinstalled on Linux systems (type ``sqlite3`` in console for checking). The ODBC-connection needs to be configured, though ([see below](#odbc)).

For Windows, download the command-line programm ([LINK](http://www.sqlite.org/download.html)) and the ODBC driver ([LINK](http://www.ch-werner.de/sqliteodbc/)). 

_HINT: A nice cross-platform GUI for SQLite is [SQLitebrowser ](http://sqlitebrowser.org) ._


### MS Access
In contrast to the aforementioned DBMS, MS Access is commercial. However, the database and ODBC-driver are included in standard Windows (no further installations required). The front-end (MS Access application, see below) is part of the Office Suite is a powerful [frontend](#frontend). However, it is not free, and only optional for lumpR. Libre Office base is a free alternative with comparable features.
 
<a id="odbc"></a>
## b) ODBC connection
Make sure you installed the ODBC-drivers (a.k.a. "connectors") corresponding to your chosen DBMS and platform.

Configuring ODBC-drivers under Linux:  
1. Install the necessary libraries:  
```sudo apt update  
sudo apt install libmyodbc odbc-mariadb unixodbc  
```
2. Find the exact driver name:
```cat /etc/odbcinst.ini```

```
[MariaDB Unicode]
Driver=libmaodbc.so
Description=MariaDB Connector/ODBC(Unicode)
Threading=0
UsageCount=1
```
Here the driver name is ```M̀ariaDB Unicode``` Use this name for registering your database in ```/etc/odbc.ini```

3.. The database now has to be registered in ```/etc/odbc.ini``` 
```
sudo nano /etc/odbc.ini  
```
Add the info of the database in this file.
```
[your_databasename]
Driver = MariaDB Unicode
Server = localhost
Port = 3306
Database = your_databasename
User = dbeaver_user
Password = your_password
```
4. You can test if the connection works:
```isql -v your_databasename```
5. If step 4.) worked, than you should be able to connect your database in R. E.g.
```
library(DBI)
library(lumpR)

dbname = "your_databasename"

con <- dbConnect(odbc(), "your_databasename")  # DSN name
```

For more info see e.g. these [Instructions](https://wiki.ubuntuusers.de/ODBC-Datenquellen_einrichten/)

To manage ODBC sources under Windows go to (tested on Windows 10 64 bit):

_START > Control Panel > Administrative Tools > Data Sources (ODBC)_

Note: The (standard) 64-bit version reportedly often causes trouble.  Match the architecture of you DBMS and ODBC-driver. If required, use the 32-bit version of the ODBC connector from: ``` C:\Windows\SysWOW64\odbcad32.exe ```. In such a case you also need to run a 32-bit version of R.

Under _Drivers_ you can find the ODBC drivers for different DBMS. When you install a new driver ("connector") for a DBMS it should appear in this list.

If you are logged-in as the administrator, go to _System-DSN_, otherwise _User-DSN_.
Create a new source using the driver of the respective DBMS. The respective name then need to be specified as _dbname_ in the respective _lumpR_-commands. If you create a _System-DSN_ you also need to run R as administrator.

- open Windows settings, ODBC connectors (32 OR 64 bit)
	- click "add", choose e.g. "MariaDB ODBC"
	- assign odbc-connector name
	- set server name to "localhost", password according to choice above
	- click "Test DSN" to test
	- choose created database in dropdown according to given database name
	- continue through dialogs until end
	
<a id="frontend"></a>
## c) Frontend / GUI
Frontends are not required for lumpR, but greatly facilitate the inspection of the results and adjusting the parameters that lumpR could not determine. 
Some frontends supporting ODBC can be used on any of the mentioned DBMS, e.g. using their ODBC-drivers:
* [DBeaver](https://dbeaver.io/download/): Swiss-army knife DB-management tool. You first have to setup a user name and password as described above. We use "dbeaver_user" here as example.
Connecting a database to DBeaver on Linux:   
1. Create an empty database:
```sudo mysql```
```CREATE DATABASE IF NOT EXISTS your_databasename;
GRANT ALL PRIVILEGES ON your_databasename.* TO 'dbeaver_user'@'localhost';
FLUSH PRIVILEGES;
EXIT
```
2. Import the .sql file to the created, empty datase in DBeaver:
```mysql -u dbeaver_user -p -h localhost -P 3306 your_databasename < /path/to/BN.sql ```

3. Open DBeaver, Database > New database connection > MariaDB > Server HOst = localhost, Port=3306, Database=your_databasename, user=dbeaver_user, Password=your_password > Finish. You should now be able to browse and modify the database in DBeaver.

* MS Access: commercial; most convenient copy-and-paste options for bulk editing and when MS Access files are used
* LibreOffice Base: free; similar to MS Access, but poorer copy-paste-options; apparently somewhat restricted SQL-command set

DBMS-specific frontends:
* SQLitebrowser: No convenient data editing options. Can only open db-files generates with parameter "-ascii", which, in turn, are not compatible with the ODBC-driver.  
* HeidiSQL: supports MySQL/MariaDB, Microsoft SQL and PostGre. Simple table editing options only.