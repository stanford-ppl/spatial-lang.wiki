
Time elapsed: 3 minutes, 20 seconds


Results
-------



### Unit


### Dense


### Sparse


### Fixme



***



## [Performance Results](https://docs.google.com/spreadsheets/d/13GW9IDtg0EFLYEERnAVMq4cGM7EKg2NXF4VsQrUp0iw) 


# Pass Comments:


# Commits


Spatial commit
```
commit 2f9c05ad1bee5102a499f8ec99b03c9a03a153db
Merge: 6fab234 392f5df
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu May 3 11:22:42 2018 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit 392f5dfb9931905636925792c245482b376f2e58
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu May 3 11:22:24 2018 -0700

    fix new dw sram by reverting to old stuff temporarily, and fix struct transfers

M	apps
M	argon
M	spatial/core/resources/chiselgen/template-level/fringeVCS/DRAM.h
M	spatial/core/resources/chiselgen/template-level/fringeVCS/SRAMVerilogSim.v
M	spatial/core/src/spatial/codegen/cppgen/CppGenHostTransfer.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenSRAM.scala
```

Argon commit
```
commit 61dd9512b2c4193f4831525d3da73b64e24b3c53
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu May 3 11:21:45 2018 -0700

    add toRaw for structs

M	core/src/argon/codegen/cppgen/CppGenStruct.scala
```

Virtualized commit
```
commit 05f6c52d98f892ee732cf8c43cd6c336dabc9bf4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 12 17:51:44 2018 -0700

    update build.sbt

M	build.sbt
```

Spatial-Apps commit
```
commit fdb1a61c48c1b88cce774785bc66ac2794392d61
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Sun Oct 22 00:30:07 2017 -0700

    Create LICENSE

A	LICENSE
```

# Test summary



Creation Time- 2018-05-03_11-22-49 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- develop | Spatial- 2f9c0 | Argon- 61dd9 | Virtualized- 05f6c | Spatial-apps- f2d7e
