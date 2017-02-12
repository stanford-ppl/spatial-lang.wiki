
Edited at Sun Feb 12 01:10:07 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



<--------failed_execution_nonexistent_validation.4_TPCHQ6[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_TPCHQ6.png)  
<--------failed_execution_nonexistent_validation.3_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_OuterProduct.png)  
<--------failed_execution_nonexistent_validation.2_MatMult_outer[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MatMult_outer.png)  
<--------failed_execution_nonexistent_validation.1_MatMult_inner[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MatMult_inner.png)  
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
commit 493102de7e6774e60e5beeb1ba4802fe7b20427b
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 00:27:15 2017 -0800

    fix block reduce apps

M	apps/src/MatMult_inner.scala
M	apps/src/MatMult_outer.scala
M	apps/src/UnitTests.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
```

Argon commit: 
```
commit 5a929fae50e422c22b910fc8e14331560950daed
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sat Feb 11 11:25:20 2017 -0800

    fix flatmap bups and casting bugs

M	src/argon/codegen/cppgen/CppGenArrayExt.scala
M	src/argon/codegen/cppgen/CppGenFixPt.scala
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



Creation Time- 2017-02-12_00-27-19 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- max-2 | Branch- fpga | Spatial- 49310 | Argon- 5a929 | Virtualized- d9263
