
Edited at Wed Mar  1 16:08:09 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



**pass.9_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_FifoLoadStore.csv)  
**pass.8_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_ParFifoLoad.csv)  
**pass.7_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_SimpleTileLoadStore.csv)  
**pass.6_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_SimpleSequential.csv)  
**pass.5_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_FifoLoad.csv)  
**pass.4_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_MemTest2D.csv)  
**pass.3_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_MemTest1D.csv)  
**pass.2_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_Niter.csv)  
**pass.20_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_FifoPushPop.csv)  
**pass.1_FileSplitter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_FileSplitter.csv)  
**pass.19_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_ChangingCtrMax.csv)  
**pass.18_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_SequentialWrites.csv)  
**pass.17_BubbledWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_BubbledWriteTest.csv)  
**pass.16_MultiplexedWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_MultiplexedWriteTest.csv)  
**pass.15_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_BlockReduce2D.csv)  
**pass.14_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_UnalignedLd.csv)  
**pass.13_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_BlockReduce1D.csv)  
**pass.12_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_Memcpy2D.csv)  
**pass.11_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_SimpleFold.csv)  
**pass.10_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_SimpleReduce.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_InOutArg.csv)  


# SPARSE:



**pass.0_ScatterGather**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_ScatterGather.csv)  
<------------------------failed_app_not_written.1_SMV[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_SMV.csv)  


# DENSE:



**pass.6_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_OuterProduct.csv)  
**pass.4_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_MatMult_outer.csv)  
**pass.2_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_MatMult_inner.csv)  
**pass.1_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_DotProduct.csv)  
**pass.0_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_TPCHQ6.csv)  
<--------failed_execution_nonexistent_validation.7_Kmeans[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_Kmeans.csv)  
<--------failed_execution_nonexistent_validation.3_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_GDA.csv)  
<--------------------failed_app_spatial_compile.5_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_BlackScholes.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_scala.csv) 


# COMMENTS:

 (MatMult_outer)  Set the first bound to something greater than 4 once accumulator reset-ification exists in IR

# Commits


Spatial commit
```
commit 45bf8257239e489eee297cd535524c178f91a881
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 1 15:40:21 2017 -0800

    working on fringe changes

A	bin/clean_backlog.sh
M	bin/run_backlog.sh
M	src/spatial/Spatial.scala
M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/analysis/StreamAnalyzer.scala
M	src/spatial/codegen/chiselgen/ChiselGenAlteraVideo.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/ChiselGenStream.scala
A	src/spatial/codegen/chiselgen/resources/app-level/verilator.mk
A	src/spatial/codegen/chiselgen/resources/template-level/Top.scala
A	src/spatial/codegen/chiselgen/resources/template-level/TopTest.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Accel.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CommonMain.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Counter.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CounterChainCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CounterCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Depulser.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FF.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOArbiter.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Fringe.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/GCD.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/IdealMemory.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MemoryStreamer.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MuxN.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Pulser.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/RegFile.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/SRAM.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/UpDownCtr.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala
```

Argon commit
```
commit bc8a207793b6e241d5c2559de4aebe2be1d89d5a
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 27 20:27:50 2017 -0800

    quote bug

M	src/argon/codegen/cppgen/CppGenHashMap.scala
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



Creation Time- 2017-03-01_15-40-23 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- max-2 | Branch- fpga | Spatial- 45bf8 | Argon- bc8a2 | Virtualized- bdbad
