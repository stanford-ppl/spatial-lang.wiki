
Edited at Thu Feb  9 14:03:15 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



<--------failed_execution_nonexistent_validation.1_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_OuterProduct.png)  
<--------failed_execution_nonexistent_validation.0_DotProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_DotProduct.png)  


# UNIT:



<--------failed_execution_nonexistent_validation.9_SimpleReduce[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleReduce.png)  
<--------failed_execution_nonexistent_validation.8_FifoLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_FifoLoadStore.png)  
<--------failed_execution_nonexistent_validation.7_ParFifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_ParFifoLoad.png)  
<--------failed_execution_nonexistent_validation.6_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleTileLoadStore.png)  
<--------failed_execution_nonexistent_validation.5_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleSequential.png)  
<--------failed_execution_nonexistent_validation.4_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_FifoLoad.png)  
<--------failed_execution_nonexistent_validation.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MemTest2D.png)  
<--------failed_execution_nonexistent_validation.2_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MemTest1D.png)  
<--------failed_execution_nonexistent_validation.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_Niter.png)  
<--------failed_execution_nonexistent_validation.19_FifoPushPop[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_FifoPushPop.png)  
<--------failed_execution_nonexistent_validation.18_ChangingCtrMax[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_ChangingCtrMax.png)  
<--------failed_execution_nonexistent_validation.17_SequentialWrites[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SequentialWrites.png)  
<--------failed_execution_nonexistent_validation.16_BubbledWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_BubbledWriteTest.png)  
<--------failed_execution_nonexistent_validation.15_MultiplexedWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MultiplexedWriteTest.png)  
<--------failed_execution_nonexistent_validation.14_BlockReduce2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_BlockReduce2D.png)  
<--------failed_execution_nonexistent_validation.13_UnalignedLd[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_UnalignedLd.png)  
<--------failed_execution_nonexistent_validation.12_BlockReduce1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_BlockReduce1D.png)  
<--------failed_execution_nonexistent_validation.11_Memcpy2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_Memcpy2D.png)  
<--------failed_execution_nonexistent_validation.10_SimpleFold[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleFold.png)  
<--------failed_execution_nonexistent_validation.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_InOutArg.png)  


# SPARSE:



<--------failed_execution_nonexistent_validation.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_ScatterGather.png)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Branch_fpga_Backend_scala_Regression_History.csv) 


# COMMENTS:



# Commits


Spatial commit: 
```
commit 5e100fae60e78bf43825d8cd24e31e1870733d45
Merge: 958e603 b03ee6c
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 9 13:21:43 2017 -0800

    some flatmap work and a merge

commit b03ee6cd31bd88b657d12dedf87c4fa55dc4a2a7
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 9 02:51:21 2017 -0800

    fix conflicts

M	apps/src/Kmeans.scala
M	apps/src/UnitTests.scala

commit 07ab1ddcc476cf6d7994930c31fca803b3720f22
Merge: d9fe205 134538e
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 9 02:38:33 2017 -0800

    Merge branch 'master' of github.com:stanford-ppl/spatial-lang

commit d9fe2051b8e661c03e6157ffa2c0e8d341a339e4
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 9 02:37:39 2017 -0800

    Removed Ops, split up type classes

M	apps/src/DotProduct.scala
M	apps/src/GDA.scala
M	apps/src/Kmeans.scala
M	apps/src/LogReg.scala
M	apps/src/MatMult_inner.scala
M	apps/src/MatMult_outer.scala
M	apps/src/OuterProduct.scala
M	apps/src/PageRank.scala
M	apps/src/TPCHQ6.scala
M	apps/src/UnitTests.scala
M	src/spatial/Spatial.scala
M	src/spatial/analysis/BankingMetadata.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/analysis/TreeGenSpatial.scala
M	src/spatial/api/BurstTransfers.scala
M	src/spatial/api/Controllers.scala
M	src/spatial/api/Counters.scala
M	src/spatial/api/DRAMs.scala
M	src/spatial/api/FIFOs.scala
M	src/spatial/api/HostTransfer.scala
M	src/spatial/api/Math.scala
M	src/spatial/api/Memories.scala
M	src/spatial/api/Parameters.scala
M	src/spatial/api/Ranges.scala
M	src/spatial/api/Registers.scala
M	src/spatial/api/SRAMs.scala
M	src/spatial/api/StagedUtils.scala
M	src/spatial/api/UnrolledOps.scala
M	src/spatial/api/Vectors.scala
M	src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenVector.scala
M	src/spatial/codegen/cppgen/CppGenFIFO.scala
M	src/spatial/codegen/cppgen/CppGenSRAM.scala
M	src/spatial/codegen/cppgen/CppGenVector.scala
M	src/spatial/codegen/scalagen/ScalaGenFIFO.scala
M	src/spatial/codegen/scalagen/ScalaGenReg.scala
M	src/spatial/codegen/scalagen/ScalaGenSRAM.scala
M	src/spatial/codegen/scalagen/ScalaGenVector.scala
M	src/spatial/transform/RewriteTransformer.scala
M	src/spatial/transform/UnitPipeTransformer.scala
M	src/spatial/transform/UnrollingTransformer.scala
M	test/spatial/tests/UnitTests.scala

commit 134538ecb2e916f9eba471e77d95643c6e879cad
Merge: 752f0c3 fe1ac3b
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Feb 8 17:56:23 2017 -0800

    Merge branch 'master' of https://github.com/stanford-ppl/spatial-lang

commit 752f0c333644d7abaa799b317ecaaadde04ba487
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Feb 8 17:56:16 2017 -0800

    add scaladoc option in build.scala to generate dot diagram for inheritance hierarchy

M	.gitignore
M	project/Build.scala
```

Argon commit: 
```
commit fdad2a249e3ed16bae7872400b007d1628e2e36d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 9 13:21:58 2017 -0800

    some flatmap work

M	src/argon/codegen/cppgen/CppGenArray.scala
M	src/argon/codegen/cppgen/CppGenArrayExt.scala
M	src/argon/codegen/cppgen/CppGenMixedNumeric.scala
```

Virtualized commit: 
```
commit d92637b16d3889be76a5358c091846493c6ef82d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 1 23:18:58 2017 -0800

    Old versions of sbt don't like lack of linebreaks between lines in build.sbt

M	build.sbt
```

# Test summary



Creation Time- 2017-02-09_13-22-05 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- max-2 | Branch- fpga | Spatial- 5e100 | Argon- fdad2 | Virtualized- d9263
