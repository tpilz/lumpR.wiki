# What is lumpR and what can it do for me?
The Landscape Unit Mapping Program for R (lumpR) is a data preprocessing tool to facilitate the application of the semi-distributed numerical hydrological models such as WASA-SED (Güntner, 2002). [WASA-SED](https://github.com/TillF/WASA-SED) requires the subdivision of the modelled catchment into subcatchments and landscape units (LUs). lumpR was tailored to be used with WASA-SED, but may be used with other semi-distributed models of similar spatial concept (Francke et al., 2008), such as CATFLOW or Hillflow. 

lumpR automates the delineation of the subbasins and LUs, subdivides the latter into terrain components (TCs) and derives the related information by generating files, which are then imported into a database. From this database, the input file for WASA-SED can be generated. Input files for other models have to be extracted and processed with own scripts or manually from the parameter database. However, if you wish to use your model along with lumpR, feel free to contact us and ask for support or the generation of an additional function producing the needed information tailored to your model.

# What can NOT be done with lumpR?
lumpR delineates LUs in the given catchment according to the available spatial information and the user-specified weighting factors or number of classes. The properties and the type of the input data and the respective weighting factors / number of classes strongly influence the output result of lumpR, which in turn is likely to affect the results of the successive modelling. It is the user's responsibility to choose appropriate input data and weighting factors / number of classes accordingly and check the delineation results for plausibility.

lumpR generates the majority of the required geo-data input files required for WASA-SED. However, additional data sources, e.g. for soil and vegetation parameters, reservor properties, need to be added with other tools or manually. lumpR does not deal with meteo-data input.

# How is lumpR used?
The use of lumpR can be subdivided into

01. installation (R along with lumpR and dependencies, GRASS-GIS, a database engine). See [respective Wiki chapter](https://github.com/tpilz/lumpR/wiki/01-Software-requirements-and-Installation-of-package).
02. preparation of GIS-data, import to an initialised GRASS location
03. application of lumpR core functions (subbasin delineation, landscape discretization and generalization)
04. import of lumpR-results to a database
05. database checking and cleaning
06. generation of model input files from database

The respective steps are explained in the chapters accessible on the right. Steps 2-6 are also illustrated in the example workflow file distributed with the package.

# References
Francke, T., Güntner, A., Mamede, G., Müller, E. N., and Bronstert, A. (2008): Automated catena-based discretization of landscapes for the derivation of hydrological modelling units, Int. J. Geogr. Inf. Sci., 22, 111-132, [doi:10.1080/13658810701300873](http://www.tandfonline.com/doi/abs/10.1080/13658810701300873)

Güntner, A.:  Large-scale hydrological modelling in the semi-arid north east of Brazil, PhD-thesis, University of Potsdam, Potsdam, Germany, 2002.[Link](http://opus.kobv.de/ubp/volltexte/2003/62/)

Pilz, T., Francke, T., and Bronstert, A. (2017): lumpR 2.0.0: an R package facilitating landscape discretisation for hillslope-based hydrological models, Geosci. Model Dev., 10, 3001-3023, [doi: 10.5194/gmd-10-3001-2017](https://www.geosci-model-dev.net/10/3001/2017/gmd-10-3001-2017.html)

