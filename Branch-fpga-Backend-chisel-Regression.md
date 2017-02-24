
Edited at Thu Feb 23 19:05:56 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



<--------------------failed_app_spatial_compile.9_FifoLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoadStore.csv)  
<--------------------failed_app_spatial_compile.8_ParFifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ParFifoLoad.csv)  
<--------------------failed_app_spatial_compile.7_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleTileLoadStore.csv)  
<--------------------failed_app_spatial_compile.6_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleSequential.csv)  
<--------------------failed_app_spatial_compile.5_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoad.csv)  
<--------------------failed_app_spatial_compile.4_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest2D.csv)  
<--------------------failed_app_spatial_compile.3_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest1D.csv)  
<--------------------failed_app_spatial_compile.2_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Niter.csv)  
<--------------------failed_app_spatial_compile.20_FifoPushPop[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoPushPop.csv)  
<--------------------failed_app_spatial_compile.1_FileSplitter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FileSplitter.csv)  
<--------------------failed_app_spatial_compile.19_ChangingCtrMax[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ChangingCtrMax.csv)  
<--------------------failed_app_spatial_compile.18_SequentialWrites[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SequentialWrites.csv)  
<--------------------failed_app_spatial_compile.17_BubbledWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BubbledWriteTest.csv)  
<--------------------failed_app_spatial_compile.16_MultiplexedWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MultiplexedWriteTest.csv)  
<--------------------failed_app_spatial_compile.15_BlockReduce2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce2D.csv)  
<--------------------failed_app_spatial_compile.14_UnalignedLd[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_UnalignedLd.csv)  
<--------------------failed_app_spatial_compile.13_BlockReduce1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce1D.csv)  
<--------------------failed_app_spatial_compile.12_Memcpy2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Memcpy2D.csv)  
<--------------------failed_app_spatial_compile.11_SimpleFold[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleFold.csv)  
<--------------------failed_app_spatial_compile.10_SimpleReduce[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleReduce.csv)  
<--------------------failed_app_spatial_compile.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_InOutArg.csv)  


# SPARSE:



<--------------------failed_app_spatial_compile.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ScatterGather.csv)  


# DENSE:



<--------------------failed_app_spatial_compile.6_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_OuterProduct.csv)  
<--------------------failed_app_spatial_compile.5_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlackScholes.csv)  
<--------------------failed_app_spatial_compile.4_MatMult_outer[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_outer.csv)  
<--------------------failed_app_spatial_compile.3_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_GDA.csv)  
<--------------------failed_app_spatial_compile.2_MatMult_inner[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_inner.csv)  
<--------------------failed_app_spatial_compile.1_DotProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_DotProduct.csv)  
<--------------------failed_app_spatial_compile.0_TPCHQ6[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_TPCHQ6.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_chisel.csv) 


# COMMENTS:



# Commits


Spatial commit
```
commit 4add8f654d7a865ef9cfbea2f060bfef5a0b92a1
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 18:39:55 2017 -0800

    make tree gen happen before codegen. Fix unrolled bug

M	bin/receive.sh
M	src/spatial/Spatial.scala
M	src/spatial/analysis/TreeGenSpatial.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
```

Argon commit
```
commit 4db029b8900db04a07a838f69d806e9eb20f95d5
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 10:26:48 2017 -0800

    fix little bug

M	src/argon/codegen/chiselgen/ChiselFileGen.scala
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



Creation Time- 2017-02-23_18-39-57 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- fpga | Spatial- 4add8 | Argon- 4db02 | Virtualized- bdbad
