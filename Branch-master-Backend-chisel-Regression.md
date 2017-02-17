
Edited at Fri Feb 17 15:56:14 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



**pass.6_GDA**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_GDA.csv)  
**pass.5_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_TPCHQ6.csv)  
**pass.4_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_inner.csv)  
**pass.3_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_DotProduct.csv)  
**pass.2_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_OuterProduct.csv)  
**pass.1_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_outer.csv)  
<--------------------failed_app_spatial_compile.0_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlackScholes.csv)  


# UNIT:



**pass.9_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleReduce.csv)  
**pass.8_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoadStore.csv)  
**pass.7_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ParFifoLoad.csv)  
**pass.6_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleTileLoadStore.csv)  
**pass.5_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleSequential.csv)  
**pass.4_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoad.csv)  
**pass.3_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest2D.csv)  
**pass.2_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest1D.csv)  
**pass.1_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Niter.csv)  
**pass.19_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoPushPop.csv)  
**pass.18_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ChangingCtrMax.csv)  
**pass.17_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SequentialWrites.csv)  
**pass.16_BubbledWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BubbledWriteTest.csv)  
**pass.15_MultiplexedWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MultiplexedWriteTest.csv)  
**pass.14_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce2D.csv)  
**pass.13_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_UnalignedLd.csv)  
**pass.12_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce1D.csv)  
**pass.11_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Memcpy2D.csv)  
**pass.10_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleFold.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_InOutArg.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ScatterGather.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_chisel.csv) 


# COMMENTS:

 (MatMult_outer)  Set the first bound to something greater than 4 once accumulator reset-ification exists in IR

# Commits


Spatial commit
```
commit 772d9dbd08615b0e9b3aeb127004e96c30c52a81
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 17 15:33:54 2017 -0800

    clean readme

M	README.md
```

Argon commit
```
commit 2f505a604095e2496f26346b01fc3224e2a93281
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 16 18:33:40 2017 -0800

    Fix fixpt const typo

M	src/argon/ops/FixPt.scala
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



Creation Time- 2017-02-17_15-40-21 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- master | Spatial- 772d9 | Argon- 2f505 | Virtualized- bdbad
