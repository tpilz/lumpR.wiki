# What is LUMP and what can it do for me?
The Landscape Unit Mapping Program (LUMP) is a data preprocessing tool to facilitate the application of the semi-distributed numerical hydrological models such as WASA (Güntner, 2002). WASA requires the subdivision of the modelled catchment into subcatchments and landscape units (LUs). LUMP was tailored to be used with WASA, but may be used with other semi-distributed models of similar spatial concept (Francke et al., 2008). LUMP automates the delineation of the LUs, subdivides them into terrain components (TCs) and derives the related information by generating files which are then imported into a database. From this database, the input file fro WASA can be generated.

# What can NOT be done with LUMP?
LUMP delineates LUs in the given catchment according to the available spatial information and the user-specified weighting factors or number of classes. The properties and the type of the input data and the respective weighting factors / number of classes strongly influence the output result of LUMP, which in turn is likely to affect the results of the successive modelling. It is the user's responsibility to choose appropriate input data and weighting factors / number of classes accordingly and check the delineation results for plausibility.

# How is LUMP used?
The use of LUMP can be subdivided into

01. installation
02. preparation of GIS-data, import to GRASS
03. application of LUMP core functions (landscape discretization and generalization)
04. import of LUMP-results to database
05. database checking and cleaning
06. generation of WASA input files from database

The respective steps are explained in the chapters accessible on the right.