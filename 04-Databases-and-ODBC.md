# General Information
lumpR uses a database for for enhancing flexibility and portability. It supports different [_Database Management Systems (DBMS)_](http://en.wikipedia.org/wiki/Database) . 
To connect to the DBMS, lumpR employs [_Open Database Connectivity (ODBC)_](http://en.wikipedia.org/wiki/Open_Database_Connectivity) as common interface .  It is standard under Windows, and available for non-Windows platforms via [unixODBC](http://www.unixodbc.org ). With that, R can communicate to the respective database using the package [RODBC](http://cran.r-project.org/web/packages/RODBC/index.html) .


# Setup and Usage
lumpR requires 

a) a working [DBMS](#dbms); 

b) the ODC-drivers and connection to it. 

Optionally, you may want to have a 

c) front end / GUI for manual modifications of the DB.

Choose one of the supported DBMS. Others MAY also work, but have not been tested. Unfortunately, there is no silver bullet: All options have their pros and cons:

||support on Linux|support on Windows|extent of software|resulting DB in single, portable file?|remarks|
|---|---|---|---|---|---|
|MariaDB /MySQL|+|+|large|no|some issues with ODBC driver|
|SQLite|+|+|small|yes||
|MS Access|-|++|small on Windows|yes|proprietary;|


Note for Windows users: Make sure you use consistent architecture (32 OR 64 bit versions) for the entire software chain: DBMS, ODBC-driver, odbc-connection service, R. 
Older systems often had issues with 64-bit versions (2017), 32-bit is recommended. As of 2024, 64-bit versions seem to be ok.

<a id="dbms"></a>
## a) DBMS

### MariaDB
MariaDB is an enhanced replacement for MySQL. Read this article [>LINK<](http://www.computerworld.com.au/article/457551/dead_database_walking_mysql_creator_why_future_belongs_mariadb/) to encourage you using MariaDB rather than MySQL.

It can be downloaded [HERE](https://mariadb.com/downloads/community/). The respective ODBC driver (a.k.a. "connector") can be found [HERE](https://mariadb.com/downloads/connectors/connectors-data-access/odbc-connector). Both need to be installed.


After download and installation you should create a new user rather than using _root_. This can be done with HeidiSQL or from console:

* _START > programs > MariaDB > MySQL Client_ (Windows)
* Create a new user: ```CREATE USER your_user_name IDENTIFIED BY 'your_password'; ```
* Create a new database: ```CREATE DATABASE your_db_name;```
* Select the new database: ```USE your_db_name;```
* Grant permissions: ```GRANT ALTER, CREATE, CREATE TABLESPACE, CREATE TEMPORARY TABLES, CREATE VIEW, DELETE, DROP, INDEX, INSERT, UPDATE, SHOW VIEW, SHOW DATABASES, PROCESS, SELECT  ON your_db_name TO 'your_user_name'@'%';```
```FLUSH PRIVILEGES; ```
* Log-off: ```QUIT; ```

Now register the data source at ODBC (see below).

_HINT: A nice GUI for Mysql/MariaDB is HeidiSQL ([LINK](http://www.heidisql.com)). It is usually installed automatically along with MariaDB_


### SQLite
Download the command-line shell programm for Windows ([LINK](http://www.sqlite.org/download.html)) and the ODBC driver ([LINK](http://www.ch-werner.de/sqliteodbc/)).

Create an empty database:
* copy downloaded sqlite3.exe into a directory of your choice
* go to _START_, search for _cmd_ and open the command-line
* switch to directory with sqlite3.exe: ``` cd <directory> ```
* create database test.db, type: ``` sqlite3 test.db ```
* you can now apply SQL statements (create tables etc.) and save it by typing: ``` .schema ```
* the database test.db can now be find in the directory
* to exit command-line sqlite type: ``` .quit ```

_HINT: A nice GUI for SQLite is SQLitebrowser ([LINK](http://sqlitebrowser.org))._


### MS Access
In contrast to the aforementioned DBMS, MS Access is commercial. However, the database and ODBC-driver are included in standard Windows (no further installations required). The front-end (MS Access application, see below) is part of the Office Suite, is not free, but optional for lumpR.
 
<a id="odbc"></a>
## b) ODBC connection

The following instructions were tested on Windows 10 64 bit.
To manage ODBC sources under Windows go to:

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

frontends supporting ODBC can be used on any of the DBMS:
* MS Access: commercial; most convenient copy-and-paste options for bulk editing and when MS Access files are used
* LibreOffice Base: free; similar to MS Access, but poorer copy-paste-options; apparently restricted SQL-command set

DBMS-specific frontends:
* SQLitebrowser: No convenient data editing options. Can only open db-files generates with parameter "-ascii", which, in turn, are not compatible with the ODBC-driver.  
* HeidiSQL: supports MySQL/MariaDB, Microsoft SQL and PostGre. Simple table editing options only.