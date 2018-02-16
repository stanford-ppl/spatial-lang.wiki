
Time elapsed: 0 minutes, 18 seconds


Results
-------



### Unit


### Dense


### Sparse


### Fixme



***



## [Performance Results](https://docs.google.com/spreadsheets/d/18lj4_mBza_908JU0K2II8d6jPhV57KktGaI27h_R1-s) 


# Pass Comments:


# Commits


Spatial commit
```
commit 52b7969985ff9f53e9a9627a9f5aed4f72f3d286
Merge: 3134bf9 5821c25
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 15 19:09:14 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit 5821c25fb1ef08253ea0f80e4038d3ddcfa3c622
Merge: 46252da 1857d14
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 15 18:58:42 2018 -0800

    merge

commit 1857d149c4adb217caa189b60ed2df86bf1a2d54
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 15 18:57:28 2018 -0800

    undo bug #241 hack because it was gunking up unaligned stores in the pathological case. Add retimereg with reset to handle streamDoneCatching properly. Maybe fixed all stream issues on boards

M	apps
M	spatial/core/resources/chiselgen/template-level/templates/RetimeShiftRegister.scala
M	spatial/core/resources/chiselgen/template-level/templates/Utils.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	spatial/core/src/spatial/lang/DRAMTransfersInternal.scala

commit c3250c54935daca0c879b4f3cfee3b4b21e54a1c
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Thu Feb 15 17:03:29 2018 -0800

    london down, migrating to tucson and commiting cmdstream load fifo full debugging

M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeBundles.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/lang/DRAMTransfersInternal.scala

commit cd30c9ca6fdcaee2908159f47b933583fe6c35b5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Feb 14 17:12:06 2018 -0800

    let regression run locally by chekcing REGRESSION_ENV in scripts/regression_run.sh

M	spatial/core/resources/chiselgen/app-level/scripts/regression_run.sh

commit 46252daed5b08b4574532e4c04b226c1450820ac
Author: Matthew Vilim <mvilim@stanford.edu>
Date:   Wed Feb 14 15:47:48 2018 -0800

    fix scatter/gather break after changes for unaligned stores
    
    make Fringe retiming optional

M	spatial/core/resources/chiselgen/template-level/fringeHW/FIFOArbiter.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeBundles.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/GatherBuffer.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGToAXI4Bridge.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MuxN.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/ScatterBuffer.scala
M	spatial/core/resources/chiselgen/template-level/templates/Utils.scala
```

Argon commit
```
commit 6d3d2e24f37f6a2ac8ebd0cdb978c6aa2688e366
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 12 17:21:47 2018 -0800

    fix dumb mistake with 64 bit axi bus in zcu

M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala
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
commit ea74fa64fa7f9abf0b761fd9a85dd5630f9fb204
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 15 16:59:01 2018 -0800

    minor changes

M	src/CHStone.scala
M	src/Products.scala
M	src/Regression.scala
```

# Test summary



Creation Time- 2018-02-15_19-10-02 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- pre-master | Spatial- 52b79 | Argon- 6d3d2 | Virtualized- 1a5ad | Spatial-apps- ea74f
