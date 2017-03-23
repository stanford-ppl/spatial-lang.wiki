
Edited at Wed Mar 22 18:36:31 PDT 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



**pass.9_DeviceMemcpy**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_DeviceMemcpy.csv)  
**pass.8_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleSequential.csv)  
**pass.7_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoad.csv)  
**pass.6_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest2D.csv)  
**pass.5_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest1D.csv)  
**pass.4_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Niter.csv)  
**pass.3_FileSplitter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FileSplitter.csv)  
**pass.2_BubbledWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BubbledWriteTest.csv)  
**pass.24_FixPtMem**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FixPtMem.csv)  
**pass.23_FixPtInOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FixPtInOutArg.csv)  
**pass.22_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoPushPop.csv)  
**pass.21_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ChangingCtrMax.csv)  
**pass.20_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SequentialWrites.csv)  
**pass.1_MultiplexedWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MultiplexedWriteTest.csv)  
**pass.19_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce2D.csv)  
**pass.18_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_UnalignedLd.csv)  
**pass.17_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce1D.csv)  
**pass.16_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Memcpy2D.csv)  
**pass.15_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleFold.csv)  
**pass.14_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleReduce.csv)  
**pass.13_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoadStore.csv)  
**pass.12_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ParFifoLoad.csv)  
**pass.11_SingleFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SingleFifoLoad.csv)  
**pass.10_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleTileLoadStore.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_InOutArg.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ScatterGather.csv)  
<------------------------failed_app_not_written.1_SMV[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SMV.csv)  


# DENSE:



**pass.6_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_OuterProduct.csv)  
**pass.4_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_outer.csv)  
**pass.3_GDA**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_GDA.csv)  
**pass.2_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_inner.csv)  
**pass.1_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_DotProduct.csv)  
**pass.0_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_TPCHQ6.csv)  
<----failed_execution_validation.7_Kmeans[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Kmeans.csv)  
<----failed_execution_validation.5_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlackScholes.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_chisel.csv) 


# Pass Comments:

 (BlackScholes)  Remember to change the exp, square, and log hacks, which was a hack so we can used fix point numbers

# Commits


Spatial commit
```
commit 086e8492dcc1108c8c5d397d797212b19381d01f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Mar 22 17:59:24 2017 -0700

    fix fixpt load stores

M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala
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



Creation Time- 2017-03-22_17-59-26 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- portland | Branch- fpga | Spatial- 086e8 | Argon- 34ca3 | Virtualized- bdbad
