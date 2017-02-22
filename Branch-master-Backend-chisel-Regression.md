
Edited at Tue Feb 21 18:24:59 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



<------------failed_execution_backend_crash.6_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_GDA.csv)  
<------------failed_execution_backend_crash.5_TPCHQ6[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_TPCHQ6.csv)  
<------------failed_execution_backend_crash.4_MatMult_inner[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_inner.csv)  
<------------failed_execution_backend_crash.3_DotProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_DotProduct.csv)  
<------------failed_execution_backend_crash.2_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_OuterProduct.csv)  
<------------failed_execution_backend_crash.1_MatMult_outer[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_outer.csv)  
<------------failed_execution_backend_crash.0_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlackScholes.csv)  


# UNIT:



<------------failed_execution_backend_crash.9_SimpleReduce[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleReduce.csv)  
<------------failed_execution_backend_crash.8_FifoLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoadStore.csv)  
<------------failed_execution_backend_crash.7_ParFifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ParFifoLoad.csv)  
<------------failed_execution_backend_crash.6_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleTileLoadStore.csv)  
<------------failed_execution_backend_crash.5_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleSequential.csv)  
<------------failed_execution_backend_crash.4_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoad.csv)  
<------------failed_execution_backend_crash.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest2D.csv)  
<------------failed_execution_backend_crash.2_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest1D.csv)  
<------------failed_execution_backend_crash.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Niter.csv)  
<------------failed_execution_backend_crash.19_FifoPushPop[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoPushPop.csv)  
<------------failed_execution_backend_crash.18_ChangingCtrMax[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ChangingCtrMax.csv)  
<------------failed_execution_backend_crash.17_SequentialWrites[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SequentialWrites.csv)  
<------------failed_execution_backend_crash.16_BubbledWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BubbledWriteTest.csv)  
<------------failed_execution_backend_crash.15_MultiplexedWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MultiplexedWriteTest.csv)  
<------------failed_execution_backend_crash.14_BlockReduce2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce2D.csv)  
<------------failed_execution_backend_crash.13_UnalignedLd[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_UnalignedLd.csv)  
<------------failed_execution_backend_crash.12_BlockReduce1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce1D.csv)  
<------------failed_execution_backend_crash.11_Memcpy2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Memcpy2D.csv)  
<------------failed_execution_backend_crash.10_SimpleFold[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleFold.csv)  
<------------failed_execution_backend_crash.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_InOutArg.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ScatterGather.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_chisel.csv) 


# COMMENTS:

 (BlackScholes)  Remember to change the exp, square, and log hacks, which was a hack so we can used fix point numbers

# Commits


Spatial commit
```
commit e9e233f37f7a2d14ba5f512b6a0fa88509434ed8
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 21 18:02:28 2017 -0800

    fix build exclude, make video api work

M	apps/src/Video.scala
M	src/spatial/api/AlteraVideo.scala
M	src/spatial/codegen/chiselgen/ChiselGenAlteraVideo.scala
M	src/spatial/codegen/chiselgen/resources/app-level/build.sbt
```

Argon commit
```
commit eceeb168e36732c5e2b08271b24bbcdfa4580667
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 21 18:01:48 2017 -0800

    add mkdirs for dependencies that need new directories

M	src/argon/codegen/FileDependencies.scala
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



Creation Time- 2017-02-21_18-03-42 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- master | Spatial- e9e23 | Argon- eceeb | Virtualized- bdbad
