# General Information
To support different [_Database Management Systems (DBMS)_](http://en.wikipedia.org/wiki/Database) including _MS Access_ we decided to use the [_Open Database Connectivity (ODBC)_](http://en.wikipedia.org/wiki/Open_Database_Connectivity) as interface to support different DMBS and ensure platform independence. An interface to R ([RODBC](http://cran.r-project.org/web/packages/RODBC/index.html)) exists, it is standard under Windows, and available for non MS Windows platforms via [unixODBC](http://www.unixodbc.org).


# Setup and Usage
In the following the installation and usage of ODBC together with different DBMS will be briefly explained. These steps war necessary to use the parameter database management functions that are included in LUMP.

## Windows 7
The following instructions were tested on Windows 7 64 bit.

### ODBC
To manage ODBC sources under Windows go to:
_START > Control Panel > Administrative Tools > Data Sources (ODBC)_