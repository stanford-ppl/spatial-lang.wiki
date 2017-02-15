
Edited at Tue Feb 14 20:39:40 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



**pass.5_GDA**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_GDA.csv)  
**pass.4_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_TPCHQ6.csv)  
**pass.3_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_inner.csv)  
**pass.2_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_DotProduct.csv)  
**pass.1_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_OuterProduct.csv)  
**pass.0_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_outer.csv)  


# UNIT:



**pass.9_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleReduce.csv)  
**pass.8_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoadStore.csv)  
**pass.7_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ParFifoLoad.csv)  
**pass.6_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleTileLoadStore.csv)  
**pass.5_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleSequential.csv)  
**pass.4_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoad.csv)  
**pass.3_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest2D.csv)  
**pass.2_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest1D.csv)  
**pass.1_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Niter.csv)  
**pass.19_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoPushPop.csv)  
**pass.18_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ChangingCtrMax.csv)  
**pass.17_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SequentialWrites.csv)  
**pass.16_BubbledWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BubbledWriteTest.csv)  
**pass.15_MultiplexedWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MultiplexedWriteTest.csv)  
**pass.14_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce2D.csv)  
**pass.13_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_UnalignedLd.csv)  
**pass.12_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce1D.csv)  
**pass.11_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Memcpy2D.csv)  
**pass.10_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleFold.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_InOutArg.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ScatterGather.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_chisel.csv) 


# COMMENTS:

 (MatMult_outer)  Set the first bound to something greater than 4 once accumulator reset-ification exists in IR

# Commits


Spatial commit
```
commit edaa59af4c132940e43399380be505162f094332
Merge: e89c04d 0014222
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 14 20:16:59 2017 -0800

    Merge remote-tracking branch 'origin/fpga'

commit 001422268d674f6d8110b742d27e144fa2e497bd
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 14 20:16:40 2017 -0800

    readme change

M	README.md

commit 09949f8ce74f838abf00759fca16ced4fd3815e3
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 14 19:43:13 2017 -0800

    fix unit tests

M	README.md
M	apps/src/UnitTests.scala

commit d643e3f687a36c3fbf488785e7daf98567303361
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 14 16:29:16 2017 -0800

    fix reg test tracking stuff.  Work on fixedpoint stuff

M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Types.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Launcher.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Types.scala

commit bc51802f31826783121829087a56e2cd5907a00d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 14 12:13:55 2017 -0800

    fix regression stale packket bug and update readme

M	README.md
M	bin/regression_functions.sh

commit 3679a9d3d8f4b551890d89f4b5d2d4e47200e627
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 14 11:58:38 2017 -0800

    add documentation in readme. Add regression delta arrow in pretty history. add compile time tracking for each app. Merge in david things

M	README.md
M	bin/receive.sh
M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Types.scala
M	src/spatial/codegen/scalagen/ScalaGenSRAM.scala

commit 4e69ab08904f9dbb5d434b7d6e837cb1bccccce4
Merge: 9a32a22 6b3e78f
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 14 09:31:49 2017 -0800

    Merge remote-tracking branch 'origin/compile' into fpga
    
    e is necessary,

commit 6b3e78f3da64292500b3671e531ac3ebb48aeef4
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 14 03:03:57 2017 -0800

    Update to 2.12.1

M	bin/spatial
M	project/Build.scala

commit c4781e71c840b4257d5cbce6e6070c0662d9c182
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 13 23:55:24 2017 -0800

    Added enable signals to unrolled loops and UnitPipe, ParallelPipe. Debugged issues with fold/reduce isFirst signal, added Fold and MemFold API.

M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/PipeLevelAnalyzer.scala
M	src/spatial/analysis/TreeGenSpatial.scala
M	src/spatial/api/Controllers.scala
M	src/spatial/api/Registers.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/scalagen/ScalaGenController.scala
M	src/spatial/codegen/scalagen/ScalaGenDRAM.scala
M	src/spatial/transform/UnrollingTransformer.scala
M	test/spatial/tests/UnitTests.scala
A	test/spatial/tests/UnitTests2.scala

commit 9a32a22c5ce4a7c4553b98475fc9b75bf49231b3
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 13 23:24:16 2017 -0800

    type work

M	src/spatial/codegen/chiselgen/resources/template-level/templates/Types.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Types.scala

commit 0448289e7d87edc58fc6fd58470d15397957babe
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 13 20:27:54 2017 -0800

    Working on fixing failing scalagen unit tests (Not sure if they've always been failing or something new is causing them to fail now that chksum is actually being checked)

M	apps/src/UnitTests.scala
M	src/spatial/analysis/TreeGenSpatial.scala
M	src/spatial/api/UnrolledOps.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/cppgen/CppGenUnrolled.scala
M	src/spatial/codegen/scalagen/ScalaGenUnrolled.scala
M	src/spatial/transform/UnrollingTransformer.scala
M	test/spatial/tests/UnitTests.scala

commit 81f280ec7a5bff205e928b7181d17a8440fd2261
Merge: 95139e4 0c8660f
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 13 18:27:54 2017 -0800

    Resolve 'conflict' with chisel gen controller

commit 95139e4938434efe5d1a43afb7bb82ecf670b21d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 13 18:24:39 2017 -0800

    Added more correct optional fold and identity values for MemReduce and Reduce in addition to expanded unrolling rules

M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/TreeGenSpatial.scala
M	src/spatial/api/Controllers.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/scalagen/ScalaGenController.scala
M	src/spatial/transform/UnrollingTransformer.scala

commit 0c8660f966a5092ee831e6fc8ea1bfbdc8434f9b
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 13 17:47:47 2017 -0800

    working on multiple file gen

M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Types.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Utils.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Types.scala
```

Argon commit
```
commit a07f05623029d9577db67d410955ddbfdc3cb8ad
Merge: 6ac0eea f9221ca
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 14 09:32:01 2017 -0800

    Merge remote-tracking branch 'origin/compile' into fpga

commit f9221ca4e2c0e2f2d4a4dc781cbcbf5b9d25bd15
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 14 03:03:32 2017 -0800

    Update to 2.12.1

M	build.sbt
M	src/argon/codegen/scalagen/ScalaGenStructs.scala
M	test/argon/test/LambdaTest.scala

commit 5b3aae212f88e0f30e230c3bc3440cee05839656
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 13 23:56:03 2017 -0800

    No staged evidence needed in Transformer apply

M	src/argon/transform/Transformer.scala

commit de1c2c917619e2fac92cdaabb3a48c24ded9be3e
Merge: 1e6ce94 a168066
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 13 18:26:09 2017 -0800

    non-conflict conflict fix

commit 1e6ce9412effb7cc006e9d9412c726f6f07b7a7d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 13 18:24:59 2017 -0800

    No aliasing for MapIndices

M	src/argon/ops/ArraysExt.scala
```

Virtualized commit
```
commit bdbad40497eeba309964562216fb2028a8c266b5
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 14 03:04:15 2017 -0800

    Update to 2.12.1

M	build.sbt
M	test/org/virtualized/test/RecordsTest.scala
M	test/org/virtualized/test/VirtualizeTest.scala
```

# Test summary



Creation Time- 2017-02-14_20-17-04 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- master | Spatial- edaa5 | Argon- a07f0 | Virtualized- bdbad
