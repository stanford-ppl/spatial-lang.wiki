
Time elapsed: 26 minutes, 23 seconds
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



<----------------failed_compile_backend_crash.0_DotProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_develop_chisel_DotProduct.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_develop_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit b37446566b79f878c79b108f1f66c14319506f2a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Apr 27 19:10:52 2017 -0700

    fix reg test parameters after isca tile and par changes

M	apps/src/MatMults.scala
M	apps/src/Products.scala
M	apps/src/SGD.scala
M	apps/src/UnitTests.scala
M	spatial/core/resources/chiselgen/template-level/fringeVCS/Streams.h
M	spatial/core/src/spatial/analysis/ModelingTraversal.scala
M	spatial/core/src/spatial/analysis/NodeClasses.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala
```

Argon commit
```
commit 31eb53f3635571f89920ad74b1270d404d0c105c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Apr 27 17:01:07 2017 -0700

    split global wires and modules into many files

M	core/src/argon/codegen/Codegen.scala
M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala
M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala
M	core/src/argon/codegen/chiselgen/ChiselGenFixPt.scala
```

Virtualized commit
```
commit 3cee89457ceabd451b0daa1ee990622842538668
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Sat Apr 22 17:46:47 2017 -0700

    Comment out struct debug print

M	src/org/virtualized/Structs.scala
```

# Test summary



Creation Time- 2017-04-27_19-11-53 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- portland | Branch- develop | Spatial- b3744 | Argon- 31eb5 | Virtualized- 3cee8
