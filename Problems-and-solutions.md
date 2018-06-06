## "*.exe not found" when issueing GRASS commands through R

### Problem:
R issues "Error in system(cmd0, intern = TRUE) : 'r.mask.exe' not found" or similar.
This error is restricted to Windows systems and seems to occur when a GRASS function has been called before initializing the GRASS session. Then, it still remains even after performing the initialization.

### Solution:
restart R-session.

## Segmentation fault of GRASS function _v.out.ogr_ (affects _spgrass6::readVECT_)

### Problem:
In my case GRASS version 6.4.5 produced a segmentation fault when running function _v.out.ogr_ (executed from within R when running, e.g., function _readVECT()_ which is employed by several lumpR functions).

### Solution:
Update to GRASS version 6.4.6.


## R creates many temporary files which may cause problems within very large jobs (e.g. ensemble runs)

### Problem:
R function _spgrass6::execGRASS()_ creates temporary files (via _tempfile()_) to store, e.g., comand line outputs of GRASS functions for printing in R in the case of errors etc. After ending the R session these files are deleted automatically. However, in case of large jobs (e.g. within ensemble runs) this might consume too much memory on the hard disk.

### Solution:
If you runs into errors like _No space left on device ..._ you should adjust your scripts in a way that these temporary files are deleted when they are not needed anymore. The directory can be determined via _tempdir()_. Make sure not to accidentally delete files thar are still in use.

Example solution for Linux users at the end of a processing loop (deletes all temporary R files older than 60 minutes): `system(paste0("find ", tempdir(), " -type f -mmin +60 -delete"))`

## _lumpR::prof_class()_ produced many warnings: _Profile XXX has no elevation gain (runs flat)_

### Problem:
This warning is caused by hillslopes (EHAs) that are entirely flat and have no elevation gain. This may occur in large flat areas, e.g., as artefacts in the DEM produced by lakes.

### Solution:
You can accept these artefacts as lumpR will automatically ensure that there is a minimum slope necessary for many models such as WASA to produce meaningful simulations. If they are expected to have a large influence another possibility might be to exclude those flat areas completely from the simulations (i.e., by masking them from the beginning of your analyses).

## _lumpR::calc_subbas()_ throws an error like: _Raster map \<accum\_t\> not found_

### Problem:
Internal function call to _r.watershed_ does not work properly and files such as _accum\_t_ or _drain\_t_ are not produced and later on not found.

### Solution:
In my case this happened when the DEM was in a GRASS mapset not visible to the mapset used in the current R session (i.e., the mapset given to _initGRASS()_). A solution is to use GRASS input data only from the currently initialised mapset or the PERMANENT mapset.

## _lumpR::prof_class()_ throws an error like: _Error in value\[\[3L\]\](cond) : Error: cannot allocate vector of size 5.9 Gb_

### Problem:
Call exceeds available memory. The size of the results of _area2catena()_ (the catenas derived from the EHAs, i.e. rstats.txt) is too large.
So far, _prof_class_ has been sucessfully run on a standard Windows desktop ($ GB RAM) on > 28000 EHAs, with 5 layers and 960 classes in total. 

### Solution:
- use 64-bit version of R
- clear workspace (_rm(list=ls())_ or start new session)
- disable silhouette plot (_lumpR::prof_class(..., plot_silhouette=FALSE)_)
- disable all plots (_lumpR::prof_class(..., make_plots=FALSE)_)
- set _max_com_length_ to a smaller value
The size of rstats.txt can be reduced by any of the following steps (requires re-doing prior steps like _area2catena()_:
- reduce number of attributes (map layers) involved (e.g. by removing columns in rstats.txt). Anything that you do not use in classification or later analysis may be removed (e.g. vegetation and soil are often contained in SVC already) 
- reduce number of EHAs generated (increase eha_thresh)
- reduce number of classes of categorical layers, especially for soil, vegetation and, thus, SVC
   * aggregate classes
   * remove classes with minor fractions

Alternatively, rstats.txt could be split manually and prof_class() be run twice. Re-joining the results may require careful checks to avoid duplicate IDs in the resulting LUs.




