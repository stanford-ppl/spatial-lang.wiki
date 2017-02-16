
Edited at Wed Feb 15 22:56:32 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



**pass.5_GDA**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_GDA.csv)  
**pass.4_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_TPCHQ6.csv)  
**pass.3_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_inner.csv)  
**pass.2_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_DotProduct.csv)  
**pass.0_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_outer.csv)  
<----failed_execution_validation.1_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_OuterProduct.csv)  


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
commit 6f0770dc1f2301233f113abd673a499ddb73ae43
Merge: edaa59a 100a1ba
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 22:34:52 2017 -0800

    Merge remote-tracking branch 'origin/fpga'

commit 100a1ba51929e57902d423c55c44db7e0af5452d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 22:34:37 2017 -0800

    make doc better

M	README.md

commit 05a0cfd4922e6ca8a0571110dfab4ebae229d54a
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 20:04:16 2017 -0800

    type system

M	apps/src/BlackScholes.scala
M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/resources/template-level/templates/FF.scala

commit 733371da1f1aa106a828715ee89205018e3976b0
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 18:47:09 2017 -0800

    fixed points seem to work now

M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Types.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Types.scala

commit 9c9507da48747d2c4e186bfe8ff6b42d7883d128
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 17:39:35 2017 -0800

    finally fixed

M	bin/regression_functions.sh

commit d1914f38ad9d08a4a8db6abbbe216990fbd335c7
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 17:30:01 2017 -0800

    ...

M	bin/receive.sh
M	bin/regression_functions.sh

commit b2e4ff26a74317f491c2f71bc4fe9db89a7f5292
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 16:21:57 2017 -0800

    ........

M	bin/regression_functions.sh

commit 307539a992b3a32f19e4b8ce2b2b96cc6c3fdc6e
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 16:11:44 2017 -0800

    change to bash

M	bin/regression_functions.sh

commit 7ee1f881eeb92a6531944d3262727ffa70eb7894
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 15:16:21 2017 -0800

    .....

M	bin/regression_functions.sh

commit a7c2be4faa54d229077060f230c04aee31ffd826
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 14:48:55 2017 -0800

    ...

M	bin/regression_functions.sh

commit ab7ea719815bb8ba0e636b027d52d64459abc8c9
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 14:26:18 2017 -0800

    bs

M	bin/regression_functions.sh

commit 2c006b97d67c46ed485435fd9b621c8cb916fa27
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 14:18:23 2017 -0800

    ....

M	bin/regression_functions.sh

commit f3bfb15cf4053fdcd74b48134dd383521333f87d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 14:17:17 2017 -0800

    this makes no sense

M	bin/regression_functions.sh

commit d2179418311369b3737eb57b2bfd224b0efc94a1
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 13:52:01 2017 -0800

    uncommented something that I should not have

M	bin/regression_functions.sh

commit aeee38b238cd52670c35ee675446ac6e906079bb
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 13:51:06 2017 -0800

    again

M	bin/regression_functions.sh

commit 8672aced2373b7322073dbded561a01ae6431217
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 12:51:21 2017 -0800

    regression making me mad

M	bin/regression_functions.sh

commit 791029c11a8c84a161370916afe1c236f84db8a1
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 11:10:02 2017 -0800

    trying to use chisel fixedpoint but it sucks a lot

M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Types.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Launcher.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Types.scala

commit 1ba8e838f970d07eb9e52db33519a71129a0302e
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 01:15:45 2017 -0800

    again, fixed

M	bin/regression_functions.sh

commit 8f08f7283526bcb24d4487187b36e10d793de0e3
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 15 00:39:50 2017 -0800

    try to fix a reg thing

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



Creation Time- 2017-02-15_22-35-09 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- master | Spatial- 6f077 | Argon- a07f0 | Virtualized- bdbad
