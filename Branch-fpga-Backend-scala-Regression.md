
Edited at Thu Feb  9 11:27:52 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



<--------failed_execution_nonexistent_validation.0_DotProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_DotProduct.png)  
<--------------------failed_app_spatial_compile.1_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_OuterProduct.png)  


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
commit b4c5b7a367d038029801231ba64450fcc6b78291
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 9 10:46:52 2017 -0800

    fix reg testing tags and clean up failure reporting a little. Fix bin/spatial multifile flag

M	apps/src/DotProduct.scala
M	apps/src/OuterProduct.scala
M	bin/regression_functions.sh
M	bin/spatial
```

Argon commit: 
```
commit 78304d86ddaa4b2fd1fb7761dc10b246b111ddda
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 8 20:26:10 2017 -0800

    fix map generation in cpp

M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/cppgen/CppGenArrayExt.scala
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



Creation Time- 2017-02-09_10-46-54 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- max-2 | Branch- fpga | Spatial- b4c5b | Argon- 78304 | Virtualized- d9263
