
Edited at Mon Mar 20 00:56:08 PDT 2017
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
**pass.2_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_inner.csv)  
**pass.1_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_DotProduct.csv)  
**pass.0_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_TPCHQ6.csv)  
<----failed_execution_validation.7_Kmeans[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Kmeans.csv)  
<----------------failed_compile_cpp_crash.3_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_GDA.csv)  
<----------------failed_compile_backend_crash.5_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlackScholes.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_chisel.csv) 


# Pass Comments:

 (should we calloc memories in c++?)

# Commits


Spatial commit
```
commit 94c78c17a92037602967435151018f16972dc489
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Mar 19 23:55:43 2017 -0700

    fix unaligned load bugs and bit widths for fifo and srams

M	apps/src/UnitTests.scala
M	src/spatial/api/DRAMTransfers.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenStructs.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/FIFO.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/SRAM.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Utils.scala
```

Argon commit
```
commit 9a3910e4048007e93e6e63ce482fe2e94b9cf1d5
Merge: 20b3874 9fe4087
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Mar 19 16:15:58 2017 -0700

    Merge remote-tracking branch 'origin/compile' into fpga

commit 9fe40874ef4f9c8aa81efa3f1bec0d82c63efedc
Merge: 932fe36 7d7721d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Fri Mar 17 03:34:40 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into compile

commit 932fe3661b8352751b5ec14650a21e6625c88f03
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Mar 16 19:43:00 2017 -0700

    Removed dependency on GenFixPt and GenFltPt in GenMixedNumeric

M	src/argon/codegen/Codegen.scala
M	src/argon/codegen/scalagen/ScalaGenMixedNumeric.scala
M	src/argon/core/Exceptions.scala

commit f85a4002c74241282df21598ef3baeaabdd8005e
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Mar 14 23:58:39 2017 -0700

    Don't mirror metadata with ignore flag. Prefer pre-existing Effects and Dependencies during mirroring rather than mirrored metadata

M	src/argon/core/Effects.scala
M	src/argon/core/Metadata.scala
M	src/argon/transform/Transformer.scala
M	src/argon/typeclasses/CustomBitWidths.scala

commit bc3c8bc353af0b56e0c5daab3d53aecbe5794c7d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Mar 13 02:13:43 2017 -0700

    Fix FltConvert mirror

M	src/argon/ops/FltPt.scala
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



Creation Time- 2017-03-19_23-55-45 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- portland | Branch- fpga | Spatial- 94c78 | Argon- 9a391 | Virtualized- bdbad
