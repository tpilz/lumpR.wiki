## Segmentation fault of GRASS function v.out.ogr (affects spgrass6::readVECT)

### Problem:
In my case GRASS version 6.4.5 produced a segmentation fault when running function _v.out.ogr_ (executed from within R when running, e.g., function _readVECT()_ which is employed by several LUMP functions).

### Solution:
Update to GRASS version 6.4.6.