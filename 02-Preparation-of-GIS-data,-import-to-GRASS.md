# General Information
The lumpR core functions expect all geo-data (i.e. DEM, landuse, soil, ...) to be available in the free [GRASS GIS](http://grass.osgeo.org/).  Please install GRASS (see [Installation instructions](https://github.com/tpilz/lumpR/wiki/01-Software-requirements-and-Installation-of-package) ). 

Regarding data, at least, a digital elevation model (DEM) is mandatory for lumpR.
Arbitrary additional spatial information may be included in the algorithm, such as
* quantitative data (e.g. LAI, erodibility, number of cattle per hectare...)
* qualitative data (soil classes, geological subregions, ...)

If you prefer, you can process all your geo-data in any other GIS and only import the results to GRASS before starting lumpR (see GRASS command collection in ``` data_import.sh ``` (to be used from the GRASS command line). Alternatively, many steps (e.g. subbasin delineation, creation of SVC-map) can be performed using lumpR-functionality as illustrated in the example workflow file distributed with the package. The example scripts can be found within the package's source in sub-directory 'examples/'.

# Creating a GRASS location
GRASS stores its data in a so called _GIS Data Base_, which is essentially the directory where it puts all its data. This directory may hold several _locations_, which in turn can hold multiple _mapsets_.
You can create a GRASS-location manually when you start GRASS. Alternatively, using the first block of commands from ``` data_import.sh ``` from any existing Location helps you to create a Location from an existing GIS-file (e.g. the DEM of your catchment).

# Importing data
Import all geo-data that you want to include in the landscape discretization. You can use the GUI or the commands from  ``` data_import.sh ```. Some vector files need to converted to raster.
Remember the names that you use for the layers, they need to be specified in the settings section of the template script. 
The region of interest must be covered completely by each map, no NODATA-values are allowed. Fill any with appropriate interpolation, if needed (e.g. GRASS command ``` r.grow ```).

After the import, there is no more need to use GRASS directly, as it will be accessed by the scripts in the background. However, results are exported back to GRASS, it is recommended visualize and modify the performed steps, if needed.

# Preparing soil data
The package [SoilDataPrep](https://github.com/TillF/SoilDataPrep/tree/master) is designed to help you with the generation of soil data, especially in conjunction with lumpR. 
