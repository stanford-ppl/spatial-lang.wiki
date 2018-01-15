
Time elapsed: 7 minutes, 52 seconds

Flags: --multifile=5 --synth

Results
-------



### Unit


### Dense


### Sparse


### Fixme



***



# Pass Comments:


# Commits


Spatial commit
```
commit f26333ca27cdbd0d68898a1f70bae7f2fb6c453e
Author: Matthew <mattfel@stanford.edu>
Date:   Sun Jan 14 19:50:31 2018 -0800

    sram and stream codegen added. scala and chisel seem to match each other at least

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	spatial/core/src/spatial/metadata/SpatialMetadata.scala
M	spatial/core/src/spatial/transform/unrolling/ControllerUnrolling.scala
M	utilities/regression_functions.sh
```

Argon commit
```
commit 5d5b2b735339d62c225e605f04e29af6e8f058c1
Author: Matthew <mattfel@stanford.edu>
Date:   Sun Jan 14 09:39:16 2018 -0800

    make type casting error more useful

M	core/src/argon/lang/FixPt.scala
```

Virtualized commit
```
commit 1a5adc8e9cd171f1a8c3f1f66dddbc04d89aa51f
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Fri Jul 21 17:15:08 2017 -0700

    fix mistake in Structs

M	src/org/virtualized/Structs.scala
```

Spatial-Apps commit
```
commit a570480b3482fa7c1f8a067b770a48b5b9e4e440
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 12 10:15:37 2018 -0800

    add files

A	data/crypto/sha_txt.csv
A	data/mpeg/mpeg2_inRdBfr.csv
A	data/mpeg/mpeg2_out_ld_Rdptr.csv
```

# Test summary



Creation Time- 2018-01-14_19-50-37 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- tucson | Destination- tucson | Branch- compile | Spatial- f2633 | Argon- 5d5b2 | Virtualized- 1a5ad | Spatial-apps- a5704
