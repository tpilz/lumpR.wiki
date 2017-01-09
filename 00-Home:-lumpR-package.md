# What is lumpR and what can it do for me?
The Landscape Unit Mapping Program for R (lumpR) is a data preprocessing tool to facilitate the application of the semi-distributed numerical hydrological models such as WASA (Güntner, 2002). WASA requires the subdivision of the modelled catchment into subcatchments and landscape units (LUs). lumpR was tailored to be used with WASA, but may be used with other semi-distributed models of similar spatial concept (Francke et al., 2008). lumpR automates the delineation of the subbasins and LUs, subdivides the latter into terrain components (TCs) and derives the related information by generating files which are then imported into a database. From this database, the input file for WASA can be generated. Input files for other models have to be extracted and processed manually from the parameter database. However, if you wish to use your model along with lumpR feel free to contact us and ask for support or the generation of an additional function producing the needed information tailored to your model.

# What can NOT be done with lumpR?
lumpR delineates LUs in the given catchment according to the available spatial information and the user-specified weighting factors or number of classes. The properties and the type of the input data and the respective weighting factors / number of classes strongly influence the output result of lumpR, which in turn is likely to affect the results of the successive modelling. It is the user's responsibility to choose appropriate input data and weighting factors / number of classes accordingly and check the delineation results for plausibility.

# How is lumpR used?
The use of lumpR can be subdivided into

01. installation (R along with lumpR and dependencies, GRASS, a database engine)
02. preparation of GIS-data, import to an initialised GRASS location
03. application of lumpR core functions (subbasin delineation, landscape discretization and generalization)
04. import of lumpR-results to a database
05. database checking and cleaning
06. generation of model input files from database

The respective steps are explained in the chapters accessible on the right.