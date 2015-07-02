# General Information
The LUMP core functions expect all geo-data (i.e. DEM, landuse, soil, ...) to be available in the free [GRASS GIS](http://grass.osgeo.org/). Please install GRASS, if you don't have it already.

If you prefer, you can process all your geo-data in any other GIS and only import the results to GRASS before starting LUMP. Alternatively, there are some steps (e.g. subbasin delineation, creation of SVC-map) that can be performed using the command in the template file ``` LUMP_main.R ``` or the GRASS command collection ``` data_import.sh ```.

To support different [_Database Management Systems (DBMS)_](http://en.wikipedia.org/wiki/Database) including _MS Access_ we decided to use the [_Open Database Connectivity (ODBC)_](http://en.wikipedia.org/wiki/Open_Database_Connectivity) as interface to support different DMBS and ensure platform independence. An interface to R ([RODBC](http://cran.r-project.org/web/packages/RODBC/index.html)) exists, it is standard under Windows, and available for non MS Windows platforms via [unixODBC](http://www.unixodbc.org).


# Setup and Usage
In the following the installation and usage of ODBC together with different DBMS will be briefly explained. These steps war necessary to use the parameter database management functions that are included in LUMP. Choose one of the supported DBMS.

## Windows 7
The following instructions were tested on Windows 7 64 bit.

### ODBC
To manage ODBC sources under Windows go to:

_START > Control Panel > Administrative Tools > Data Sources (ODBC)_

Under _Drivers_ you can find the ODBC drivers for different DBMS. When you install a new driver for a DBMS (see instructions below) it should appear in this list.

To open a new database source go to _User-DSN_ and create a new source using the driver of the respective DBMS.

### MariaDB
MariaDB is an enhanced replacement for MySQL. Read this article [>LINK<](http://www.computerworld.com.au/article/457551/dead_database_walking_mysql_creator_why_future_belongs_mariadb/) to encourage you using MariaDB rather than MySQL.

It can be downloaded [HERE](https://downloads.mariadb.org/mariadb/10.0.17/). The respective ODBC driver can be found [HERE](https://downloads.mariadb.org/connector-odbc/).

After download and installation you should create a new user rather than using _root_:

_START > programs > MariaDB > MySQL Client_

Create a new user: ```CREATE USER user IDENTIFIED BY 'password' ```

Create a new database: ```CREATE DATABASE db_name```

Now register the data source at ODBC (see above) and you can use it in R via the RODBC interface and LUMP.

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


### MS Access
In contrast to the afore mentioned DBMS MS Access is commercial and cost some amount of money. If you or your institute really want to spend the money you might think you will get professional and well elaborated software. However, the ODBC driver for MS Access does not work properly under 64 bit architecture. Use the ODBC 32 bit version which can be found at: ``` C:\Windows\SysWOW64\odbcad32.exe ```.
Now you should find the MS Access driver in the drivers list und should be able to create a data source and an empty database. To connect to the database via R, again you have to use a 32 bit version of R.