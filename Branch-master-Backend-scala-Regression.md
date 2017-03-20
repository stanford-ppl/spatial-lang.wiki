
Edited at Sun Mar 19 17:59:06 PDT 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



**pass.9_DeviceMemcpy**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_DeviceMemcpy.csv)  
**pass.8_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_SimpleSequential.csv)  
**pass.7_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_FifoLoad.csv)  
**pass.6_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_MemTest2D.csv)  
**pass.5_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_MemTest1D.csv)  
**pass.4_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_Niter.csv)  
**pass.3_FileSplitter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_FileSplitter.csv)  
**pass.2_BubbledWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_BubbledWriteTest.csv)  
**pass.22_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_FifoPushPop.csv)  
**pass.21_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_ChangingCtrMax.csv)  
**pass.20_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_SequentialWrites.csv)  
**pass.1_MultiplexedWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_MultiplexedWriteTest.csv)  
**pass.19_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_BlockReduce2D.csv)  
**pass.18_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_UnalignedLd.csv)  
**pass.17_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_BlockReduce1D.csv)  
**pass.16_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_Memcpy2D.csv)  
**pass.15_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_SimpleFold.csv)  
**pass.14_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_SimpleReduce.csv)  
**pass.13_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_FifoLoadStore.csv)  
**pass.12_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_ParFifoLoad.csv)  
**pass.11_SingleFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_SingleFifoLoad.csv)  
**pass.10_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_SimpleTileLoadStore.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_InOutArg.csv)  


# SPARSE:



**pass.0_ScatterGather**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_ScatterGather.csv)  
<------------------------failed_app_not_written.1_SMV[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_SMV.csv)  


# DENSE:



**pass.6_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_OuterProduct.csv)  
**pass.4_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_MatMult_outer.csv)  
**pass.2_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_MatMult_inner.csv)  
**pass.1_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_DotProduct.csv)  
**pass.0_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_TPCHQ6.csv)  
<--------failed_execution_nonexistent_validation.7_Kmeans[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_Kmeans.csv)  
<--------failed_execution_nonexistent_validation.3_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_GDA.csv)  
<--------------------failed_app_spatial_compile.5_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_scala_BlackScholes.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_scala.csv) 


# Pass Comments:

 (should we calloc memories in c++?)

# Commits


Spatial commit
```
commit bb79d4ef97d5cf4feb72b802bec3e91a53e68f7d
Merge: 45e6eb7 530c492
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Mar 19 16:12:32 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 530c4927d29bfff56224e5b66a88dc1c63e64960
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Mar 19 16:12:06 2017 -0700

    make multifile default build. increase regtest time further.  reorder unit tests. Make matmult tile sizes smaller

M	apps/src/MatMult_inner.scala
M	apps/src/UnitTests.scala
M	bin/regression_functions.sh
M	bin/spatial
```

Argon commit
```
commit 82a837d570f50da0c65997836bcd8f5abf3de4fe
Merge: 0bdf0e1 20b3874
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Mar 19 16:12:22 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 20b3874c0c810c684628f90bb048f333f0e30531
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Mar 19 16:11:34 2017 -0700

    fix matmult trickery

M	src/argon/codegen/cppgen/CppGenArray.scala
M	src/argon/codegen/cppgen/CppGenText.scala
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



Creation Time- 2017-03-19_16-12-40 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- max-2 | Branch- master | Spatial- bb79d | Argon- 82a83 | Virtualized- bdbad
