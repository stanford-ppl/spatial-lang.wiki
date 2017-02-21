
Edited at Mon Feb 20 17:12:49 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



<------------failed_execution_backend_crash.6_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_GDA.csv)  
<------------failed_execution_backend_crash.5_TPCHQ6[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_TPCHQ6.csv)  
<------------failed_execution_backend_crash.4_MatMult_inner[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_inner.csv)  
<------------failed_execution_backend_crash.3_DotProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_DotProduct.csv)  
<------------failed_execution_backend_crash.2_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_OuterProduct.csv)  
<------------failed_execution_backend_crash.1_MatMult_outer[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_outer.csv)  
<------------failed_execution_backend_crash.0_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlackScholes.csv)  


# UNIT:



<------------failed_execution_backend_crash.9_SimpleReduce[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleReduce.csv)  
<------------failed_execution_backend_crash.8_FifoLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoadStore.csv)  
<------------failed_execution_backend_crash.7_ParFifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ParFifoLoad.csv)  
<------------failed_execution_backend_crash.6_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleTileLoadStore.csv)  
<------------failed_execution_backend_crash.5_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleSequential.csv)  
<------------failed_execution_backend_crash.4_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoad.csv)  
<------------failed_execution_backend_crash.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest2D.csv)  
<------------failed_execution_backend_crash.2_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest1D.csv)  
<------------failed_execution_backend_crash.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Niter.csv)  
<------------failed_execution_backend_crash.19_FifoPushPop[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoPushPop.csv)  
<------------failed_execution_backend_crash.18_ChangingCtrMax[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ChangingCtrMax.csv)  
<------------failed_execution_backend_crash.17_SequentialWrites[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SequentialWrites.csv)  
<------------failed_execution_backend_crash.16_BubbledWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BubbledWriteTest.csv)  
<------------failed_execution_backend_crash.15_MultiplexedWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MultiplexedWriteTest.csv)  
<------------failed_execution_backend_crash.14_BlockReduce2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce2D.csv)  
<------------failed_execution_backend_crash.13_UnalignedLd[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_UnalignedLd.csv)  
<------------failed_execution_backend_crash.12_BlockReduce1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce1D.csv)  
<------------failed_execution_backend_crash.11_Memcpy2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Memcpy2D.csv)  
<------------failed_execution_backend_crash.10_SimpleFold[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleFold.csv)  
<------------failed_execution_backend_crash.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_InOutArg.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ScatterGather.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_chisel.csv) 


# COMMENTS:

 (BlackScholes)  Remember to change the exp, square, and log hacks, which was a hack so we can used fix point numbers

# Commits


Spatial commit
```
commit a5c6fb187ac3cf35116dc7b0f47ae4758e9449c1
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 20 17:03:55 2017 -0800

    streampipe compiles now

M	.travis.yml
M	bin/receive.sh
M	src/spatial/Spatial.scala
M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/analysis/StreamAnalyzer.scala
M	src/spatial/api/BurstTransfers.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Innerpipe.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Metapipe.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Parallel.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Sequential.scala
```

Argon commit
```
commit af8004ad41cc8c37cdcdc71b689de5b1ec45f429
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 20 00:11:14 2017 -0800

    fix fixpt bug

M	src/argon/codegen/cppgen/CppGenFixPt.scala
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



Creation Time- 2017-02-20_17-03-57 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- fpga | Spatial- a5c6f | Argon- af800 | Virtualized- bdbad
