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



Error in execGRASS("r.univar", map = "accum_t", fs = "comma", flags = c("t"), : The command:
r.univar -t map=accum_t fs=comma
produced an error (1) during execution:
ERROR: Raster map <accum_t> not found