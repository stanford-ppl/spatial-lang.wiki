
Edited at Thu Feb 16 15:42:29 PST 2017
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
<----failed_execution_validation.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest2D.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ScatterGather.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_chisel.csv) 


# COMMENTS:

 (MatMult_outer)  Set the first bound to something greater than 4 once accumulator reset-ification exists in IR

# Commits


Spatial commit
```
commit f02e71fa3ffbb07472f2671ef728ee2d8b5b5b88
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 16 15:33:26 2017 -0800

    add blackscholes

M	apps/src/BlackScholes.scala
M	bin/regression_functions.sh
```

Argon commit
```
commit a07f05623029d9577db67d410955ddbfdc3cb8ad
Merge: 6ac0eea f9221ca
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 14 09:32:01 2017 -0800

    Merge remote-tracking branch 'origin/compile' into fpga

commit f9221ca4e2c0e2f2d4a4dc781cbcbf5b9d25bd15
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 14 03:03:32 2017 -0800

    Update to 2.12.1

M	build.sbt
M	src/argon/codegen/scalagen/ScalaGenStructs.scala
M	test/argon/test/LambdaTest.scala

commit 5b3aae212f88e0f30e230c3bc3440cee05839656
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 13 23:56:03 2017 -0800

    No staged evidence needed in Transformer apply

M	src/argon/transform/Transformer.scala

commit de1c2c917619e2fac92cdaabb3a48c24ded9be3e
Merge: 1e6ce94 a168066
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 13 18:26:09 2017 -0800

    non-conflict conflict fix

commit 1e6ce9412effb7cc006e9d9412c726f6f07b7a7d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 13 18:24:59 2017 -0800

    No aliasing for MapIndices

M	src/argon/ops/ArraysExt.scala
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



Creation Time- 2017-02-16_15-33-29 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- master | Spatial- f02e7 | Argon- a07f0 | Virtualized- bdbad
