
Edited at Mon Mar 20 04:18:36 PDT 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



**pass.9_DeviceMemcpy**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_DeviceMemcpy.csv)  
**pass.8_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleSequential.csv)  
**pass.7_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoad.csv)  
**pass.6_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest2D.csv)  
**pass.5_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest1D.csv)  
**pass.4_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Niter.csv)  
**pass.3_FileSplitter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FileSplitter.csv)  
**pass.2_BubbledWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BubbledWriteTest.csv)  
**pass.22_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoPushPop.csv)  
**pass.21_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ChangingCtrMax.csv)  
**pass.20_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SequentialWrites.csv)  
**pass.1_MultiplexedWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MultiplexedWriteTest.csv)  
**pass.19_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce2D.csv)  
**pass.18_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_UnalignedLd.csv)  
**pass.17_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce1D.csv)  
**pass.16_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Memcpy2D.csv)  
**pass.15_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleFold.csv)  
**pass.14_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleReduce.csv)  
**pass.13_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoadStore.csv)  
**pass.12_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ParFifoLoad.csv)  
**pass.11_SingleFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SingleFifoLoad.csv)  
**pass.10_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleTileLoadStore.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_InOutArg.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ScatterGather.csv)  
<------------------------failed_app_not_written.1_SMV[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SMV.csv)  


# DENSE:



**pass.6_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_OuterProduct.csv)  
**pass.4_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_outer.csv)  
**pass.2_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_inner.csv)  
**pass.1_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_DotProduct.csv)  
**pass.0_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_TPCHQ6.csv)  
<----failed_execution_validation.7_Kmeans[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Kmeans.csv)  
<----------------failed_compile_cpp_crash.3_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_GDA.csv)  
<----------------failed_compile_backend_crash.5_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlackScholes.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_chisel.csv) 


# Pass Comments:

 (should we calloc memories in c++?)

# Commits


Spatial commit
```
commit 053084f1bf53782889f47383db7048ffc6e72cb8
Merge: bb79d4e 5eea201
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 20 01:27:16 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 5eea2014be1cbecd15b8faaf27b2887d24fd3f80
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 20 01:26:50 2017 -0700

    fix struct apply

M	src/spatial/api/DRAMTransfers.scala
M	src/spatial/codegen/chiselgen/ChiselGenStructs.scala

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

commit d098720c626b280b76ef3e941012a157f5520224
Merge: 530c492 7ecfd80
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Mar 19 16:16:05 2017 -0700

    Merge remote-tracking branch 'origin/compile' into fpga

commit 7ecfd80daf62dd6a47c6038b117523f72ecca95a
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Fri Mar 17 04:54:49 2017 -0700

    Working sobel filter (simpler version for FPGA)

M	apps/src/Convolution_FPGA.scala
A	apps/src/RGBConvert.scala
M	src/spatial/api/RegisterFile.scala
M	src/spatial/codegen/scalagen/ScalaGenRegFile.scala
M	src/spatial/codegen/scalagen/resources/Data.scala
M	src/spatial/codegen/scalagen/resources/LineBuffer.scala

commit 492a722c8c2cc141a81bd73b7a11d3e4dd0e040c
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Fri Mar 17 03:37:47 2017 -0700

    fix added enable to sram loads

M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 5b9a5b6339986503d6c37ab82067e63f19b95261
Merge: 8a634ae 83c181b
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Fri Mar 17 03:33:58 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into compile

commit 8a634ae53cebd0f586654c3e16e01c89da53f84d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Fri Mar 17 03:33:41 2017 -0700

    Convolution fix WIP. Added LineBufferLoad, fixed register file shift, added Matrix host type. Added enables to SRAM, LineBuffer, and regFile loads. Fixed bug with start/end calculation in unaligned DRAM load/store

M	apps/src/Convolution_CGRA.scala
M	apps/src/Convolution_FPGA.scala
M	src/spatial/Spatial.scala
M	src/spatial/analysis/MemoryAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/api/Counters.scala
M	src/spatial/api/DRAMTransfers.scala
M	src/spatial/api/DRAMs.scala
M	src/spatial/api/HostTransfer.scala
M	src/spatial/api/LineBuffers.scala
A	src/spatial/api/Matrix.scala
M	src/spatial/api/Ranges.scala
M	src/spatial/api/RegisterFile.scala
M	src/spatial/api/SRAMs.scala
M	src/spatial/api/StagedUtils.scala
M	src/spatial/api/UnrolledOps.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/cppgen/CppGenUnrolled.scala
M	src/spatial/codegen/pirgen/PIRScheduler.scala
M	src/spatial/codegen/scalagen/ScalaGenDRAM.scala
M	src/spatial/codegen/scalagen/ScalaGenHostTransfer.scala
M	src/spatial/codegen/scalagen/ScalaGenLineBuffer.scala
M	src/spatial/codegen/scalagen/ScalaGenRegFile.scala
M	src/spatial/codegen/scalagen/ScalaGenSRAM.scala
M	src/spatial/codegen/scalagen/ScalaGenUnrolled.scala
M	src/spatial/codegen/scalagen/resources/Data.scala
M	src/spatial/codegen/simgen/SimGenSRAM.scala
M	src/spatial/codegen/simgen/SimGenUnrolled.scala
M	src/spatial/transform/UnrollingTransformer.scala

commit 2a6398ea81cb9d00e1bca456a9fcac1eaa721433
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Mar 16 19:42:34 2017 -0700

    Scala generation for line buffer, register file. Added invalid data simulation in Scala plus array bounds exception checking - should make optional later. Convolution is nearly working, except for a mistake somewhere with line buffer addressing.

M	apps/src/Convolution_FPGA.scala
M	src/spatial/Spatial.scala
M	src/spatial/api/DRAMTransfers.scala
M	src/spatial/api/LineBuffers.scala
M	src/spatial/api/RegisterFile.scala
A	src/spatial/codegen/scalagen/ScalaGenBits.scala
M	src/spatial/codegen/scalagen/ScalaGenDRAM.scala
M	src/spatial/codegen/scalagen/ScalaGenFIFO.scala
A	src/spatial/codegen/scalagen/ScalaGenLineBuffer.scala
A	src/spatial/codegen/scalagen/ScalaGenMemories.scala
A	src/spatial/codegen/scalagen/ScalaGenRegFile.scala
M	src/spatial/codegen/scalagen/ScalaGenSRAM.scala
A	src/spatial/codegen/scalagen/ScalaGenSpatialBool.scala
A	src/spatial/codegen/scalagen/ScalaGenSpatialFixPt.scala
A	src/spatial/codegen/scalagen/ScalaGenSpatialFltPt.scala
A	src/spatial/codegen/scalagen/ScalaGenSpatialStruct.scala
M	src/spatial/codegen/scalagen/ScalaGenStream.scala
M	src/spatial/codegen/scalagen/ScalaGenUnrolled.scala
M	src/spatial/codegen/scalagen/ScalaGenVector.scala
M	src/spatial/codegen/scalagen/resources/Counter.scala
A	src/spatial/codegen/scalagen/resources/Data.scala
A	src/spatial/codegen/scalagen/resources/LineBuffer.scala

commit 4b78ce92bfe8063aa31680de97d4a51161f80346
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Mar 15 02:31:29 2017 -0700

    Fix issue with escaping symbol calculation in Unit pipe transformer

M	src/spatial/transform/UnitPipeTransformer.scala

commit 5513c17f6d4d64b5ccc2b45e6caeb80eb420c78d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Mar 14 23:57:30 2017 -0700

    Add hack for Vectors to be able to have evidence of Bits - may need to fix this later, as the hack effectively means Vector frontend types don't usually have implicit evidence of Staged. Fixed mistake in setting dispatch/ports during reg read CSE

M	apps/src/Convolution_FPGA.scala
M	src/spatial/Spatial.scala
M	src/spatial/analysis/BankingMetadata.scala
M	src/spatial/analysis/DimensionAnalyzer.scala
M	src/spatial/analysis/MemoryAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/NodeUtils.scala
M	src/spatial/analysis/SpatialAccessAnalyzer.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/api/DRAMTransfers.scala
M	src/spatial/api/LineBuffers.scala
M	src/spatial/api/UnrolledOps.scala
M	src/spatial/api/Vectors.scala
M	src/spatial/transform/RegReadCSE.scala

commit a147dad744198f58d09f1a39bbaf2ebd64cdd23b
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Mar 14 00:58:38 2017 -0700

    FPGA convolution app

A	apps/src/Convolution_FPGA.scala

commit e841ccb9be31e2a33a60ff138ae46f5efd973ebc
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Mar 14 00:58:18 2017 -0700

    Added infrastructure for convolution + apps for CGRA and FPGA. Convolution apps not yet compiling, no codegen rules for linebuffer or regfile

A	apps/src/Convolution_CGRA.scala
M	src/spatial/Spatial.scala
M	src/spatial/analysis/MemoryAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/api/DRAMTransfers.scala
M	src/spatial/api/DRAMs.scala
M	src/spatial/api/LineBuffers.scala
M	src/spatial/api/Ranges.scala
M	src/spatial/api/RegisterFile.scala
M	src/spatial/api/SRAMs.scala
D	src/spatial/api/ShiftRegisters.scala
M	src/spatial/api/Vectors.scala

commit 6a8d348b593ec2272919d49b70047bdab3ee58b9
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Mar 13 02:33:32 2017 -0700

    Fix issue where some dependents weren't being caught in Unit Pipe inserter. Should fix #9

M	src/spatial/transform/UnitPipeTransformer.scala

commit 613b7efc228d2a538b1b674e928fca32c06d820e
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Mar 13 02:13:25 2017 -0700

    Fix BlackScholes (use Float instead of Q16.16 for now)

M	apps/src/BlackScholes.scala
M	src/spatial/Spatial.scala
M	src/spatial/transform/UnitPipeTransformer.scala

commit a3afb173a4b0b976f382a0170397a2454b033758
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Mar 13 01:40:20 2017 -0700

    Fix issue with register read CSE creating unused duplicates

M	src/spatial/analysis/BankingMetadata.scala
M	src/spatial/transform/RegReadCSE.scala

commit 8a92a2a2e12df4b8e57b1721503d6bebfc89c472
Merge: 33664c1 9709406
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Mar 13 01:00:32 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into compile

commit 33664c12e61bc4d71ee8804711911f1c9088c44b
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Mar 9 19:24:56 2017 -0800

    Dimension analysis - made error message clearer for DRAM

M	src/spatial/analysis/DimensionAnalyzer.scala
M	src/spatial/api/SpatialExceptions.scala
M	test/spatial/tests/SpatialTests.scala
```

Argon commit
```
commit bd95867cbfaa16cdcb9219c347aa96c0215ad5aa
Merge: 82a837d 9a3910e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 20 01:26:58 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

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



Creation Time- 2017-03-20_01-27-28 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- portland | Branch- master | Spatial- 05308 | Argon- bd958 | Virtualized- bdbad
