
Edited at Sat Feb 11 14:10:43 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



**pass.2_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_TPCHQ6.png)  
**pass.1_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_DotProduct.png)  
<--------failed_execution_nonexistent_validation.0_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_OuterProduct.png)  


# UNIT:



**pass.9_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleReduce.png)  
**pass.8_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_FifoLoadStore.png)  
**pass.7_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_ParFifoLoad.png)  
**pass.6_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleTileLoadStore.png)  
**pass.5_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleSequential.png)  
**pass.4_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_FifoLoad.png)  
**pass.3_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MemTest2D.png)  
**pass.2_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MemTest1D.png)  
**pass.1_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_Niter.png)  
**pass.19_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_FifoPushPop.png)  
**pass.18_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_ChangingCtrMax.png)  
**pass.13_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_UnalignedLd.png)  
**pass.10_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleFold.png)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_InOutArg.png)  
<--------failed_execution_nonexistent_validation.11_Memcpy2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_Memcpy2D.png)  
<--------------------failed_app_spatial_compile.17_SequentialWrites[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SequentialWrites.png)  
<--------------------failed_app_spatial_compile.16_BubbledWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_BubbledWriteTest.png)  
<--------------------failed_app_spatial_compile.15_MultiplexedWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MultiplexedWriteTest.png)  
<--------------------failed_app_spatial_compile.14_BlockReduce2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_BlockReduce2D.png)  
<--------------------failed_app_spatial_compile.12_BlockReduce1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_BlockReduce1D.png)  


# SPARSE:



<--------------------failed_app_spatial_compile.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_ScatterGather.png)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Branch_fpga_Backend_chisel_Regression_History.csv) 


# COMMENTS:

 (SimpleFold)  Here is an example for how to leave regression comments

# Commits


Spatial commit: 
```
commit 19fd5b2037417fc3b82ac1269b6c2d0cab3fc984
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sat Feb 11 12:35:15 2017 -0800

    fix unaligned ld test

M	apps/src/UnitTests.scala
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



Creation Time- 2017-02-11_12-35-18 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- fpga | Spatial- 19fd5 | Argon- 5a929 | Virtualized- d9263
