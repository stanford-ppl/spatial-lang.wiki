
Edited at Thu Mar 16 22:15:31 PDT 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



**pass.9_SingleFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SingleFifoLoad.csv)  
**pass.8_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleTileLoadStore.csv)  
**pass.7_DeviceMemcpy**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_DeviceMemcpy.csv)  
**pass.6_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleSequential.csv)  
**pass.5_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoad.csv)  
**pass.4_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest2D.csv)  
**pass.3_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest1D.csv)  
**pass.2_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Niter.csv)  
**pass.22_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoPushPop.csv)  
**pass.21_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ChangingCtrMax.csv)  
**pass.1_FileSplitter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FileSplitter.csv)  
**pass.14_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Memcpy2D.csv)  
**pass.13_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleFold.csv)  
**pass.12_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleReduce.csv)  
**pass.11_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoadStore.csv)  
**pass.10_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ParFifoLoad.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_InOutArg.csv)  
<--------------------failed_app_spatial_compile.16_UnalignedLd[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_UnalignedLd.csv)  
<----------------------------failed_app_initialized.20_SequentialWrites[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SequentialWrites.csv)  
<----------------------------failed_app_initialized.19_BubbledWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BubbledWriteTest.csv)  
<----------------------------failed_app_initialized.18_MultiplexedWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MultiplexedWriteTest.csv)  
<----------------------------failed_app_initialized.17_BlockReduce2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce2D.csv)  
<----------------------------failed_app_initialized.15_BlockReduce1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce1D.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ScatterGather.csv)  
<------------------------failed_app_not_written.1_SMV[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SMV.csv)  


# DENSE:



**pass.6_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_OuterProduct.csv)  
**pass.4_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_outer.csv)  
**pass.2_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_inner.csv)  
**pass.1_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_DotProduct.csv)  
**pass.0_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_TPCHQ6.csv)  
<----------------failed_compile_cpp_crash.7_Kmeans[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Kmeans.csv)  
<----------------failed_compile_cpp_crash.3_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_GDA.csv)  
<----------------failed_compile_backend_crash.5_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlackScholes.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_chisel.csv) 


# Pass Comments:

 (MatMult_outer)  Set the first bound to something greater than 4 once accumulator reset-ification exists in IR

# Commits


Spatial commit
```
commit 80a213787ba578e6adb1a64c03cbe4fc29455292
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Thu Mar 16 20:29:46 2017 -0700

    change matmults to be more regression friendly. add regression time. Deprecate a long-awaited thing in gencontroller

M	apps/src/MatMult_inner.scala
M	apps/src/MatMult_outer.scala
M	apps/src/UnitTests.scala
M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
```

Argon commit
```
commit 7d7721dc5d6262619911c0d670ef0ec1215963e9
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Thu Mar 16 20:10:43 2017 -0700

    fix cpp vectors

M	src/argon/codegen/cppgen/CppGenArray.scala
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



Creation Time- 2017-03-16_20-29-48 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-XPS-13-9360 | Destination- portland | Branch- fpga | Spatial- 80a21 | Argon- 7d772 | Virtualized- bdbad
