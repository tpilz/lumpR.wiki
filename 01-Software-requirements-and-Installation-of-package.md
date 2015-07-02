# Software requirements
The LUMP-package requires the free software R  [R Installation and Administration](http://cran.r-project.org), making it largely platform independent. It interacts with the free [GRASS GIS](http://grass.osgeo.org/). Subsequent steps use different options for database (see link Database on the right).

# Installation of package LUMP
To include the LUMP library to your R installation you can use one of the following procedures.

In general you should consider the R manual pages: [R Installation and Administration](http://cran.r-project.org/doc/manuals/r-devel/R-admin.html)

## Linux
The following procedures were tested under Linux opensuse and R version 3.1.2.  

#### From within R
In R execute the following:

```R
# install devtools if you haven't done yet  
install.packages("devtools")  
# load library devtools  
library(devtools)  
# install directly from github (master branch by default)  
install_github("tpilz/LUMP")
```
**OR**  
Download a release archive file \<release_name\>.tar.gz. In R execute the following:
```R
install.packages("/path/to/file/<release_name>.tar.gz")
```

#### From Shell
Download a release archive file \<release_name\>.tar.gz. Open a shell, go to the download directory containing the release file and install the package:
```shell
cd path/to/release
R CMD INSTALL <release_name>.tar.gz
```

#### As a developer
If you want to contribute to LUMP I recomment the following:  
Install git if you don't have it yet. Open a shell, create a new directory, and clone the project into that directory:
```shell
mkdir <lump_directory>
cd <lump_directory>
git init
git clone https://github.com/tpilz/LUMP.git
```
Create an archive file with `tar -czf <file_name>.tar.gz <lump_directory>` and install the package (see above).

To make changes to the package I recommend using the powerful R GUI [RStudio](http://www.rstudio.com/) which can also be connected to git to keep track of changes (see e.g. [this article](https://support.rstudio.com/hc/en-us/articles/200532077-Version-Control-with-Git-and-SVN)).

To contribute changes create a pull request at github GUI or via command line (see git / github docs).


## Windows
The following procedures were tested under Windows 7 and R version 3.1.2.

#### From within R
Install the R package [Rtools](http://cran.r-project.org/bin/windows/Rtools/). Then in R execute the following:

```R
# install devtools if you haven't done yet  
install.packages("devtools")  
# load library devtools  
library(devtools)  
# install directly from github (master branch by default)  
install_github("tpilz/LUMP")
```