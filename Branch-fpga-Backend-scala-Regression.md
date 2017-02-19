
Edited at Sun Feb 19 15:12:01 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



**pass.6_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_TPCHQ6.csv)  
**pass.5_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_OuterProduct.csv)  
**pass.4_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_MatMult_outer.csv)  
**pass.3_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_MatMult_inner.csv)  
**pass.1_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_DotProduct.csv)  
<--------failed_execution_nonexistent_validation.2_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_GDA.csv)  
<--------------------failed_app_spatial_compile.0_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_BlackScholes.csv)  


# UNIT:



**pass.9_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_SimpleReduce.csv)  
**pass.8_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_FifoLoadStore.csv)  
**pass.7_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_ParFifoLoad.csv)  
**pass.6_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_SimpleTileLoadStore.csv)  
**pass.5_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_SimpleSequential.csv)  
**pass.4_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_FifoLoad.csv)  
**pass.3_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_MemTest2D.csv)  
**pass.2_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_MemTest1D.csv)  
**pass.1_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_Niter.csv)  
**pass.19_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_FifoPushPop.csv)  
**pass.18_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_ChangingCtrMax.csv)  
**pass.17_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_SequentialWrites.csv)  
**pass.16_BubbledWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_BubbledWriteTest.csv)  
**pass.15_MultiplexedWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_MultiplexedWriteTest.csv)  
**pass.14_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_BlockReduce2D.csv)  
**pass.13_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_UnalignedLd.csv)  
**pass.12_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_BlockReduce1D.csv)  
**pass.11_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_Memcpy2D.csv)  
**pass.10_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_SimpleFold.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_InOutArg.csv)  


# SPARSE:



**pass.0_ScatterGather**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_scala_ScatterGather.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_scala.csv) 


# COMMENTS:

 (MatMult_outer)  Set the first bound to something greater than 4 once accumulator reset-ification exists in IR

# Commits


Spatial commit
```
commit 8c4cda377d84857d20890b68a2b0118270f610bd
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 19 14:56:22 2017 -0800

    lots of type system work.  Add a test for stream pipes. Add some altera video stuff.  Blackscholes progress

M	apps/src/BlackScholes.scala
M	apps/src/UnitTests.scala
M	apps/src/Video.scala
M	src/spatial/Spatial.scala
M	src/spatial/analysis/BufferAnalyzer.scala
M	src/spatial/analysis/ControlSignalAnalyzer.scala
A	src/spatial/analysis/StreamAnalyzer.scala
M	src/spatial/api/AlteraVideo.scala
M	src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	src/spatial/codegen/chiselgen/ChiselGenMath.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
A	src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Types.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Utils.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Launcher.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Types.scala
A	src/spatial/codegen/cppgen/CppGenAlteraVideo.scala
A	src/spatial/codegen/cppgen/CppGenStream.scala
```

Argon commit
```
commit 70b3f9457163b76afd63e27cc56053399becfa9d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 19 14:55:33 2017 -0800

    add some exceptions and type system work

M	src/argon/codegen/Codegen.scala
M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/chiselgen/ChiselFileGen.scala
M	src/argon/codegen/chiselgen/ChiselGenFixPt.scala
M	src/argon/codegen/cppgen/CppGenFixPt.scala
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



Creation Time- 2017-02-19_14-56-48 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- max-2 | Branch- fpga | Spatial- 8c4cd | Argon- 70b3f | Virtualized- bdbad
