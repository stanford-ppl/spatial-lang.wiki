
Edited at Thu Mar  2 11:55:42 PST 2017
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
commit 1646673ff63ee6da536a6257063242111d2fcd4d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Mar 2 11:07:30 2017 -0800

    remove some warns

M	src/spatial/codegen/chiselgen/resources/app-level/run.sh
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/IdealMemory.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MemoryStreamer.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Pulser.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/SRAM.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/UpDownCtr.scala
```

Argon commit
```
commit 1355db45752dcbedafb18a0b51711fdb380d316b
Merge: 6b44a45 b394341
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Mar 2 10:57:53 2017 -0800

    arginout working

commit b3943414c008f6045fb1cde7feb01ab40a07719c
Author: raghu <raghup17@gmail.com>
Date:   Wed Feb 22 16:52:30 2017 -0800

    Re-add run.sh as regression tests

M	src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 837a772f6fbb7646de3cad1df1ef6cf3591d3542
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 21:20:45 2017 -0800

    Update Top_run, try to still keep it static. Update statically copied
    files.

M	src/argon/codegen/cppgen/CppCodegen.scala
M	src/argon/codegen/cppgen/CppFileGen.scala

commit 8409483c7b6bad25246d003dc602f25c5162e46f
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 20:45:45 2017 -0800

    Remove GeneratedPoker, clean up and  update files statically copied over

M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/chiselgen/ChiselFileGen.scala

commit 8a4baba31ca9ffed1ad503bb3727698fb9dfb65d
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 19:35:52 2017 -0800

    Ignore tags from version control

M	.gitignore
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



Creation Time- 2017-03-02_11-07-32 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- max-2 | Branch- fpga | Spatial- 16466 | Argon- 1355d | Virtualized- bdbad
