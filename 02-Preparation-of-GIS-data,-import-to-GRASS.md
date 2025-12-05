# General Information
The lumpR core functions expect all geo-data (i.e. DEM, landuse, soil, ...) to be available in the free [GRASS GIS](http://grass.osgeo.org/).  Please install GRASS. On Linux, please (also) get grass-dev: ``sudo apt install grass grass-dev``. Start GRASS and install the extensions ``r.stream.order`` and ``r.stream.distance``.

Regarding data, at least, a digital elevation model (DEM) is mandatory for lumpR.
Arbitrary additional spatial information may be included in the algorithm, such as
* quantitative data (e.g. LAI, erodibility, number of cattle per hectare...)
* qualitative data (soil classes, geological subregions, ...)

If you prefer, you can process all your geo-data in any other GIS and only import the results to GRASS before starting lumpR. Alternatively, there are some steps (e.g. subbasin delineation, creation of SVC-map) that can be performed using the command in the template file ``` LUMP_main.R ``` or the GRASS command collection ``` data_import.sh ``` (to be used from the GRASS command line). The example scripts can be found within the package's source in sub-directory 'examples/'.

# Creating a GRASS location
GRASS stores its data in a so called _GIS Data Base_, which is essentially the directory where it puts all its data. This directory may hold several _locations_, which in turn can hold multiple _mapsets_.
You can create a GRASS-location manually when you start GRASS. Alternatively, using the second command from ``` data_import.sh ``` from any existing Location helps you to create a Location from an existing GIS-file.

# Importing data
Import all geo-data that you want to include in the landscape discretization. You can use the GUI or the commands from  ``` data_import.sh ```. Vector files need to converted to raster.
Remember the names that you use for the layers, they need to be specified in ``` LANDSCAPE_ATTRIBUTES ``` in ``` LUMP_main.R ```
The region of interest must be covered completely by each map, no NODATA-values are allowed.

After the import, there is no more need to use GRASS directly, as it will be accessed by the scripts in the background. However, results are exported back to GRASS, so you can use it any time to modify of visualize the steps.

