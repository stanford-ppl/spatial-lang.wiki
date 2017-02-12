
Edited at Sun Feb 12 13:48:23 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



<--------failed_execution_nonexistent_validation.4_TPCHQ6[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_TPCHQ6.png)  
<--------failed_execution_nonexistent_validation.3_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_OuterProduct.png)  
<--------failed_execution_nonexistent_validation.2_MatMult_outer[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MatMult_outer.png)  
<--------failed_execution_nonexistent_validation.1_MatMult_inner[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MatMult_inner.png)  
<--------failed_execution_nonexistent_validation.0_DotProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_DotProduct.png)  


# UNIT:



<--------failed_execution_nonexistent_validation.9_SimpleReduce[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleReduce.png)  
<--------failed_execution_nonexistent_validation.8_FifoLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoadStore.png)  
<--------failed_execution_nonexistent_validation.7_ParFifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ParFifoLoad.png)  
<--------failed_execution_nonexistent_validation.6_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleTileLoadStore.png)  
<--------failed_execution_nonexistent_validation.5_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleSequential.png)  
<--------failed_execution_nonexistent_validation.4_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoad.png)  
<--------failed_execution_nonexistent_validation.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest2D.png)  
<--------failed_execution_nonexistent_validation.2_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest1D.png)  
<--------failed_execution_nonexistent_validation.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_Niter.png)  
<--------failed_execution_nonexistent_validation.19_FifoPushPop[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoPushPop.png)  
<--------failed_execution_nonexistent_validation.18_ChangingCtrMax[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ChangingCtrMax.png)  
<--------failed_execution_nonexistent_validation.17_SequentialWrites[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SequentialWrites.png)  
<--------failed_execution_nonexistent_validation.16_BubbledWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_BubbledWriteTest.png)  
<--------failed_execution_nonexistent_validation.15_MultiplexedWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MultiplexedWriteTest.png)  
<--------failed_execution_nonexistent_validation.14_BlockReduce2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_BlockReduce2D.png)  
<--------failed_execution_nonexistent_validation.13_UnalignedLd[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_UnalignedLd.png)  
<--------failed_execution_nonexistent_validation.12_BlockReduce1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_BlockReduce1D.png)  
<--------failed_execution_nonexistent_validation.11_Memcpy2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_Memcpy2D.png)  
<--------failed_execution_nonexistent_validation.10_SimpleFold[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleFold.png)  
<--------failed_execution_nonexistent_validation.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_InOutArg.png)  


# SPARSE:



<--------failed_execution_nonexistent_validation.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ScatterGather.png)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Branch_master_Backend_scala_Regression_History.csv) 


# COMMENTS:



# Commits


Spatial commit: 
```
commit 652745f918701673a73e02212e6387c3d5124658
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 11:51:22 2017 -0800

    change default burst size and fix some appsssss

M	apps/src/DotProduct.scala
M	apps/src/MatMult_inner.scala
M	apps/src/MatMult_outer.scala
M	apps/src/OuterProduct.scala
M	apps/src/UnitTests.scala
M	src/spatial/codegen/targets/DefaultTarget.scala
```

Argon commit: 
```
commit 567b7ffc0fe2f10f4c11875ea49b02ff9d1c9713
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 11:05:50 2017 -0800

    fix bug in array apply

M	src/argon/codegen/cppgen/CppGenArray.scala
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



Creation Time- 2017-02-12_11-54-13 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- max-2 | Branch- master | Spatial- 65274 | Argon- 567b7 | Virtualized- d9263
