
Edited at Tue Feb 21 20:52:24 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



<--------failed_execution_nonexistent_validation.6_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_GDA.csv)  
<--------failed_execution_nonexistent_validation.5_TPCHQ6[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_TPCHQ6.csv)  
<--------failed_execution_nonexistent_validation.4_MatMult_inner[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_MatMult_inner.csv)  
<--------failed_execution_nonexistent_validation.3_DotProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_DotProduct.csv)  
<--------failed_execution_nonexistent_validation.2_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_OuterProduct.csv)  
<--------failed_execution_nonexistent_validation.1_MatMult_outer[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_MatMult_outer.csv)  
<--------------------failed_app_spatial_compile.0_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_BlackScholes.csv)  


# UNIT:



<--------failed_execution_nonexistent_validation.9_SimpleReduce[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_SimpleReduce.csv)  
<--------failed_execution_nonexistent_validation.8_FifoLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_FifoLoadStore.csv)  
<--------failed_execution_nonexistent_validation.7_ParFifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_ParFifoLoad.csv)  
<--------failed_execution_nonexistent_validation.6_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_SimpleTileLoadStore.csv)  
<--------failed_execution_nonexistent_validation.5_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_SimpleSequential.csv)  
<--------failed_execution_nonexistent_validation.4_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_FifoLoad.csv)  
<--------failed_execution_nonexistent_validation.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_MemTest2D.csv)  
<--------failed_execution_nonexistent_validation.2_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_MemTest1D.csv)  
<--------failed_execution_nonexistent_validation.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_Niter.csv)  
<--------failed_execution_nonexistent_validation.19_FifoPushPop[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_FifoPushPop.csv)  
<--------failed_execution_nonexistent_validation.18_ChangingCtrMax[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_ChangingCtrMax.csv)  
<--------failed_execution_nonexistent_validation.17_SequentialWrites[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_SequentialWrites.csv)  
<--------failed_execution_nonexistent_validation.16_BubbledWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_BubbledWriteTest.csv)  
<--------failed_execution_nonexistent_validation.15_MultiplexedWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_MultiplexedWriteTest.csv)  
<--------failed_execution_nonexistent_validation.14_BlockReduce2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_BlockReduce2D.csv)  
<--------failed_execution_nonexistent_validation.13_UnalignedLd[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_UnalignedLd.csv)  
<--------failed_execution_nonexistent_validation.12_BlockReduce1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_BlockReduce1D.csv)  
<--------failed_execution_nonexistent_validation.11_Memcpy2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_Memcpy2D.csv)  
<--------failed_execution_nonexistent_validation.10_SimpleFold[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_SimpleFold.csv)  
<--------failed_execution_nonexistent_validation.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_InOutArg.csv)  


# SPARSE:



<--------failed_execution_nonexistent_validation.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_chisel_ScatterGather.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fringe_Backend_chisel.csv) 


# COMMENTS:



# Commits


Spatial commit
```
commit 141cd37704ebc53642c25d3b368a1c8484d44c54
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 20:43:46 2017 -0800

    Cleaner Makefiles and build process

M	src/spatial/codegen/chiselgen/resources/app-level/Makefile
A	src/spatial/codegen/chiselgen/resources/app-level/verilator.mk
```

Argon commit
```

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



Creation Time- 2017-02-21_20-44-18 | Status- debug | Type- chisel | tests- all | User- raghu | Origin- holodeck | Destination- portland | Branch- fringe | Spatial- 141cd | Argon- 8a4ba | Virtualized- bdbad
