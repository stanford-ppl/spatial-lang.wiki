
Edited at Wed Feb 15 17:30:07 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



<----------------------------failed_app_initialized.5_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_GDA.csv)  
<----------------------------failed_app_initialized.4_TPCHQ6[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_TPCHQ6.csv)  
<----------------------------failed_app_initialized.3_MatMult_inner[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_inner.csv)  
<----------------------------failed_app_initialized.2_DotProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_DotProduct.csv)  
<----------------------------failed_app_initialized.1_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_OuterProduct.csv)  
<----------------------------failed_app_initialized.0_MatMult_outer[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_outer.csv)  


# UNIT:



Unknown result: failed_execution_hanging.0_InOutArg  
<----------------------------failed_app_initialized.9_SimpleReduce[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleReduce.csv)  
<----------------------------failed_app_initialized.8_FifoLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoadStore.csv)  
<----------------------------failed_app_initialized.7_ParFifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ParFifoLoad.csv)  
<----------------------------failed_app_initialized.6_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleTileLoadStore.csv)  
<----------------------------failed_app_initialized.5_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleSequential.csv)  
<----------------------------failed_app_initialized.4_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoad.csv)  
<----------------------------failed_app_initialized.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest2D.csv)  
<----------------------------failed_app_initialized.2_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest1D.csv)  
<----------------------------failed_app_initialized.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Niter.csv)  
<----------------------------failed_app_initialized.19_FifoPushPop[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoPushPop.csv)  
<----------------------------failed_app_initialized.18_ChangingCtrMax[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ChangingCtrMax.csv)  
<----------------------------failed_app_initialized.17_SequentialWrites[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SequentialWrites.csv)  
<----------------------------failed_app_initialized.16_BubbledWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BubbledWriteTest.csv)  
<----------------------------failed_app_initialized.15_MultiplexedWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MultiplexedWriteTest.csv)  
<----------------------------failed_app_initialized.14_BlockReduce2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce2D.csv)  
<----------------------------failed_app_initialized.13_UnalignedLd[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_UnalignedLd.csv)  
<----------------------------failed_app_initialized.12_BlockReduce1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce1D.csv)  
<----------------------------failed_app_initialized.11_Memcpy2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Memcpy2D.csv)  
<----------------------------failed_app_initialized.10_SimpleFold[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleFold.csv)  
<----------------------------failed_app_initialized.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_InOutArg.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ScatterGather.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_chisel.csv) 


# COMMENTS:



# Commits


Spatial commit
```
commit d1914f38ad9d08a4a8db6abbbe216990fbd335c7
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 17:30:01 2017 -0800

    ...

M	bin/receive.sh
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



Creation Time- 2017-02-15_17-30-06 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- fpga | Spatial- d1914 | Argon- a07f0 | Virtualized- bdbad
