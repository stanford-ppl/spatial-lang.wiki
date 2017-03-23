
Edited at Thu Mar 23 12:35:08 PDT 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



**pass.9_DeviceMemcpy**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_DeviceMemcpy.csv)  
**pass.8_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleSequential.csv)  
**pass.7_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoad.csv)  
**pass.6_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest2D.csv)  
**pass.5_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest1D.csv)  
**pass.4_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Niter.csv)  
**pass.3_FileSplitter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FileSplitter.csv)  
**pass.2_BubbledWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BubbledWriteTest.csv)  
**pass.24_FixPtMem**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FixPtMem.csv)  
**pass.23_FixPtInOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FixPtInOutArg.csv)  
**pass.22_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoPushPop.csv)  
**pass.21_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ChangingCtrMax.csv)  
**pass.20_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SequentialWrites.csv)  
**pass.1_MultiplexedWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MultiplexedWriteTest.csv)  
**pass.19_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce2D.csv)  
**pass.18_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_UnalignedLd.csv)  
**pass.17_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce1D.csv)  
**pass.16_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Memcpy2D.csv)  
**pass.15_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleFold.csv)  
**pass.14_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleReduce.csv)  
**pass.13_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoadStore.csv)  
**pass.12_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ParFifoLoad.csv)  
**pass.11_SingleFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SingleFifoLoad.csv)  
**pass.10_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleTileLoadStore.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_InOutArg.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ScatterGather.csv)  
<------------------------failed_app_not_written.1_SMV[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SMV.csv)  


# DENSE:



**pass.6_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_OuterProduct.csv)  
**pass.4_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_outer.csv)  
**pass.3_GDA**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_GDA.csv)  
**pass.2_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_inner.csv)  
**pass.1_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_DotProduct.csv)  
**pass.0_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_TPCHQ6.csv)  
<----failed_execution_validation.7_Kmeans[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Kmeans.csv)  
<----failed_execution_validation.5_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlackScholes.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_chisel.csv) 


# Pass Comments:

 (BlackScholes)  Remember to change the exp, square, and log hacks, which was a hack so we can used fix point numbers

# Commits


Spatial commit
```
commit 9db6e2893387a8b9773ae1ab271ee20b93a19035
Merge: 053084f 086e849
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 23 11:28:25 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 086e8492dcc1108c8c5d397d797212b19381d01f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Mar 22 17:59:24 2017 -0700

    fix fixpt load stores

M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala

commit d28c47b2cb9848366eb1ff9c07fcc4d9692d2a46
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Mar 22 17:14:54 2017 -0700

    fix controller gen for outer/inner level business

M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 5757227d75579b3967fb7ef50c02bac8b30c3439
Merge: 89bae16 0f2a3bb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Mar 22 11:01:54 2017 -0700

    Merge remote-tracking branch 'origin/compile' into fpga

commit 0f2a3bbebcc514b6895493fb96168bfb162b6825
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Mar 21 23:58:07 2017 -0700

    Fixed a few issues with tests

M	src/spatial/api/Controllers.scala
M	src/spatial/api/DRAMs.scala
M	src/spatial/codegen/scalagen/ScalaGenDRAM.scala
M	src/spatial/codegen/scalagen/ScalaGenUnrolled.scala
M	test/spatial/tests/SpatialTests.scala

commit d24b8ec5d048b22fb040f66e546bc4d396168ab0
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Mar 21 20:33:31 2017 -0700

    Fix bug with generated Array operations not using Number as iterators

M	src/spatial/Spatial.scala
A	src/spatial/codegen/scalagen/ScalaGenSpatialArrayExt.scala

commit 89bae1658554a4d610a22316c9f0bfe29eed3460
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 21 20:13:40 2017 -0700

    add mem fixpt

M	apps/src/UnitTests.scala

commit a4238fb92b0ec5a915f9f747d935605aae935d7d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Mar 21 20:10:16 2017 -0700

    Added preliminary version of state machines - still needs some debugging and frontend changes, but this is roughly how it will look. Fixed bug with users/readers of map result in outer reduce

M	apps/src/Convolution_CGRA.scala
M	apps/src/Convolution_FPGA.scala
M	src/spatial/Spatial.scala
M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/NodeUtils.scala
M	src/spatial/analysis/PipeLevelAnalyzer.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/api/Controllers.scala
M	src/spatial/api/SRAMs.scala
M	src/spatial/api/SpatialExceptions.scala
A	src/spatial/api/StateMachines.scala
A	src/spatial/api/Switches.scala
M	src/spatial/api/UnrolledOps.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/pirgen/PIRCommonExp.scala
A	src/spatial/codegen/scalagen/ScalaGenStateMachine.scala
A	src/spatial/transform/SwitchFlattener.scala
A	src/spatial/transform/SwitchTransformer.scala
M	src/spatial/transform/UnitPipeTransformer.scala
M	src/spatial/transform/UnrollingTransformer.scala
A	test/spatial/tests/FSMTests.scala

commit 2252b29aaadde3312069d08516ddb154df9fa396
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 21 19:51:06 2017 -0700

    parallelize kmeans loading, remove branch in chiselgenunrolled, line 121, to see if this breaks anything because this is now the correct thing to do for kmeans

M	apps/src/Kmeans.scala
M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/cppgen/CppGenFIFO.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala
M	src/spatial/codegen/cppgen/CppGenReg.scala
M	src/spatial/codegen/cppgen/resources/fringeSW/DUTTester.h

commit 133098d1eda5a3c673f5ede63c8d1bc807b10837
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 20 19:15:39 2017 -0700

    fix gda

M	apps/src/GDA.scala

commit a940b5f27cb52a551b59e609815d282bc57d0157
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 20 18:27:14 2017 -0700

    fix scalar fixpt math

M	apps/src/MatMult_outer.scala
M	apps/src/UnitTests.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala

commit 09e4ae288f6f611ff109ef6067508fdedb47b12e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 20 16:43:51 2017 -0700

    fix gdaaaaaa

M	apps/src/BlackScholes.scala
M	apps/src/GDA.scala
M	apps/src/Kmeans.scala
M	apps/src/UnitTests.scala
M	src/spatial/codegen/chiselgen/ChiselGenStructs.scala
```

Argon commit
```
commit 34ca350b09b79cfecae699522cb89655d973a1fe
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Mar 22 17:59:08 2017 -0700

    add innerouter exception

M	src/argon/core/Exceptions.scala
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



Creation Time- 2017-03-23_11-28-29 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- portland | Branch- master | Spatial- 9db6e | Argon- 34ca3 | Virtualized- bdbad
