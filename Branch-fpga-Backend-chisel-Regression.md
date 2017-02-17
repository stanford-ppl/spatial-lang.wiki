
Edited at Fri Feb 17 11:16:50 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



**pass.6_GDA**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_GDA.csv)  
**pass.5_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_TPCHQ6.csv)  
**pass.4_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_inner.csv)  
**pass.3_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_DotProduct.csv)  
**pass.2_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_OuterProduct.csv)  
**pass.1_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MatMult_outer.csv)  
<--------------------failed_app_spatial_compile.0_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlackScholes.csv)  


# UNIT:



**pass.9_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleReduce.csv)  
**pass.8_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoadStore.csv)  
**pass.7_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ParFifoLoad.csv)  
**pass.6_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleTileLoadStore.csv)  
**pass.5_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleSequential.csv)  
**pass.4_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoLoad.csv)  
**pass.3_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest2D.csv)  
**pass.2_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MemTest1D.csv)  
**pass.1_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Niter.csv)  
**pass.19_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_FifoPushPop.csv)  
**pass.18_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ChangingCtrMax.csv)  
**pass.17_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SequentialWrites.csv)  
**pass.16_BubbledWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BubbledWriteTest.csv)  
**pass.15_MultiplexedWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_MultiplexedWriteTest.csv)  
**pass.14_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce2D.csv)  
**pass.13_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_UnalignedLd.csv)  
**pass.12_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_BlockReduce1D.csv)  
**pass.11_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_Memcpy2D.csv)  
**pass.10_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_SimpleFold.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_InOutArg.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fpga_chisel_ScatterGather.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_chisel.csv) 


# COMMENTS:

 (MatMult_outer)  Set the first bound to something greater than 4 once accumulator reset-ification exists in IR

# Commits


Spatial commit
```
commit cfb1f45bd11a407ce480cabd3ed32e9df65313a9
Merge: 9d9ca16 2593878
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 17 11:07:32 2017 -0800

    merge

commit 259387866ad810453355de00b3b65053211b47a0
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 16 22:09:22 2017 -0800

    Added initial implementation of pins, streams, and 'forever' (*) counter

M	apps/src/Video.scala
M	src/spatial/Spatial.scala
M	src/spatial/SpatialConfig.scala
M	src/spatial/analysis/DRAMAddrAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/api/BurstTransfers.scala
M	src/spatial/api/Controllers.scala
M	src/spatial/api/Counters.scala
A	src/spatial/api/Pins.scala
A	src/spatial/api/Streams.scala
D	src/spatial/codegen/targets/DefaultTarget.scala
D	src/spatial/codegen/targets/FPGATarget.scala
D	src/spatial/codegen/targets/FakeTarget.scala
A	src/spatial/targets/DE1.scala
A	src/spatial/targets/DefaultTarget.scala
A	src/spatial/targets/FPGATarget.scala
A	src/spatial/targets/FakeTarget.scala

commit d3f2724aa8ab633f710ac6002fa06f135d9198e2
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 16 18:51:38 2017 -0800

    SRAM size change to BigDecimal const

M	src/spatial/api/SRAMs.scala

commit 3a2b4c38d900f20499bc71353cc097a89cf96dfd
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 16 18:49:14 2017 -0800

    Fix bound check on fixpt

M	src/spatial/analysis/SpatialMetadata.scala

commit 879ecc2c34b7ff3b6b21976269af5c30a03069e5
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 16 18:46:01 2017 -0800

    fix bigInt in math

M	src/spatial/api/Math.scala

commit f7c690fb2d18f0ac068d47830df0c3a5d5e84860
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 16 18:43:22 2017 -0800

    Exclude resources

M	project/Build.scala
M	src/spatial/transform/ConstantFolding.scala

commit 44b90d82958365b9e4ca04e9ff6038453f8e6f5d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 16 18:30:35 2017 -0800

    Don't do fold/reduce mux for PIR gen

M	src/spatial/transform/UnrollingTransformer.scala

commit 99d60542fed2ea16cbcd65276884c751aebc36b7
Merge: a32975c c260362
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 16 17:00:14 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into compile

commit a32975c3af75c91b8c6dda9aa5044cf1bb9fe304
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 16 16:59:25 2017 -0800

    documentation WIP. Change fixpt constants to be represented by BigDecimal

M	docs/source/common.rst
A	docs/source/common/datastructs.rst
M	docs/source/common/math.rst
M	docs/source/common/tup2.rst
M	docs/source/typeclasses/num.rst
M	docs/source/typeclasses/order.rst
M	src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	src/spatial/codegen/pirgen/PIRCommonExp.scala
M	src/spatial/dse/ParameterRestrictions.scala

commit 9312762e4761c23ace7bd6abebdca72c8d60803e
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 15 20:24:31 2017 -0800

    docs WIP

M	docs/source/typeclasses/arith.rst
M	docs/source/typeclasses/bits.rst
M	docs/source/typeclasses/mem.rst

commit f6c36ad95cbba05ad63270bbe893997c7ad00b8e
Merge: 9f51b8e fd3a462
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 15 20:03:29 2017 -0800

    Merge remote-tracking branch 'origin/pir' into compile

commit fd3a462361fd5d13397b1dea7d2da99027262545
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Feb 15 20:02:55 2017 -0800

    update codegen for controller api with en

M	src/spatial/codegen/pirgen/PIRAllocation.scala
M	src/spatial/codegen/pirgen/PIRGenController.scala

commit 1f75431b8f7cb49619b83bba18c4568de7f5d049
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Feb 15 19:52:40 2017 -0800

    remote duplicated isVector in NodeClasses

M	src/spatial/analysis/NodeClasses.scala

commit 9f51b8e25d445ff539efa87248e163e3b85efef0
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 15 19:51:01 2017 -0800

    Added PIR Gen hacks back into unrolling transformer

M	src/spatial/transform/UnrollingTransformer.scala

commit da7043d03b06c1c41f7f5abe41b947cd100d080c
Merge: a1dbd84 55c0f4f
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Feb 15 19:50:49 2017 -0800

    fix conflict on nodeclass and outerproduct

commit 55c0f4f9bf6d788c39a5176626562592fef87175
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 15 19:47:40 2017 -0800

    Fix outer product

M	apps/src/OuterProduct.scala

commit 94aabce44c58e66f178a730bda2b786d46b23176
Merge: c8ea98f 0d95309
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 15 19:46:56 2017 -0800

    Resolved 'conflicts' (git is dumb)

commit c8ea98f4f782228a77aa5d62d63fb8c326873c68
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 15 19:44:59 2017 -0800

    Pachinko WIP

M	docs/source/typeclasses/arith.rst
M	src/spatial/transform/UnrollingTransformer.scala

commit a1dbd8439a7534826b5808c757070b5fca7d7b37
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Feb 15 19:42:55 2017 -0800

    fixing pirgen

M	src/spatial/Spatial.scala
M	src/spatial/codegen/pirgen/PIRAllocation.scala
M	src/spatial/codegen/pirgen/PIRCommonExp.scala
M	src/spatial/codegen/pirgen/PIRRetiming.scala
M	src/spatial/codegen/pirgen/PIRScheduler.scala
M	src/spatial/codegen/pirgen/PIRTraversal.scala

commit 58409fad8bf51d4e90e328ba1ba45eeb3f029f44
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 15 19:39:09 2017 -0800

    Fix bug with Bound unapply

M	src/spatial/analysis/SpatialMetadata.scala

commit c791ca8c552780236bb2a8948ec940f16924a91e
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 15 18:16:36 2017 -0800

    Continue work on documentation

D	docs/source/accel/bound.rst
A	docs/source/accel/memories.rst
M	docs/source/accel/memories/counter.rst
D	docs/source/accel/nosynth.rst
M	docs/source/common.rst
A	docs/source/common/bound.rst
M	docs/source/common/fixpt.rst
M	docs/source/common/fltpt.rst
M	docs/source/common/math.rst
M	docs/source/common/range.rst
A	docs/source/cpu/debug.rst
A	docs/source/cpu/transfer.rst
M	docs/source/hardware.rst
D	docs/source/memories.rst
M	docs/source/software.rst

commit d25bbf6219cd1bb20540f0d7be14e711ee22bddb
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 15 04:28:07 2017 -0800

    Prettifying documentation in progress

M	.gitignore
A	docs/source/_static/colors.css
A	docs/source/accel/bound.rst
A	docs/source/accel/memories/counter.rst
A	docs/source/accel/memories/counterchain.rst
A	docs/source/accel/memories/dram.rst
A	docs/source/accel/memories/fifo.rst
A	docs/source/accel/memories/reg.rst
A	docs/source/accel/memories/sparsetile.rst
A	docs/source/accel/memories/sram.rst
A	docs/source/accel/memories/tile.rst
A	docs/source/accel/memories/vector.rst
A	docs/source/accel/muxes.rst
A	docs/source/accel/nosynth.rst
A	docs/source/accel/parallel.rst
A	docs/source/accel/params.rst
A	docs/source/accel/pipe.rst
A	docs/source/accel/sequential.rst
A	docs/source/accel/stream.rst
A	docs/source/common.rst
A	docs/source/common/boolean.rst
A	docs/source/common/fixpt.rst
A	docs/source/common/fltpt.rst
A	docs/source/common/math.rst
A	docs/source/common/range.rst
A	docs/source/common/tup2.rst
A	docs/source/common/tup3.rst
A	docs/source/common/tup4.rst
A	docs/source/common/tup5.rst
A	docs/source/common/tup6.rst
A	docs/source/common/tup7.rst
A	docs/source/common/tup8.rst
A	docs/source/common/tup9.rst
A	docs/source/conf.py
A	docs/source/cpu/array.rst
A	docs/source/cpu/string.rst
A	docs/source/hardware.rst
A	docs/source/index.rst
A	docs/source/memories.rst
A	docs/source/primitives.rst
A	docs/source/software.rst
A	docs/source/typeclasses.rst
A	docs/source/typeclasses/arith.rst
A	docs/source/typeclasses/bits.rst
A	docs/source/typeclasses/mem.rst
A	docs/source/typeclasses/num.rst
A	docs/source/typeclasses/order.rst

commit b7d9d02702f3c3acdb849a2124420e8dd1d6ff2b
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Mon Feb 13 16:03:12 2017 -0800

    moving PIRGen into PIRGenController

M	src/spatial/SpatialConfig.scala
M	src/spatial/codegen/pirgen/PIRAllocation.scala
M	src/spatial/codegen/pirgen/PIRCommonExp.scala
M	src/spatial/codegen/pirgen/PIRGenController.scala
M	src/spatial/codegen/pirgen/PIRTraversal.scala

commit d38c9a33a6f7ffab6b0adf2a782a359d94b7e2fa
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Sat Feb 11 23:17:06 2017 -0800

    fix merge conflict in OuterProduct

M	apps/src/OuterProduct.scala

commit 4cb38dcf56f5849e8474d25e91e712528c583f64
Merge: 0d95309 f81c57d
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Sat Feb 11 00:14:18 2017 -0800

    fix conflict in NodeClasses

commit 0d95309029207dc0c0861b876bbf653aebe554de
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Sat Feb 11 00:05:00 2017 -0800

    finishing port PIRGen from old spatial

M	src/spatial/SpatialConfig.scala
A	src/spatial/codegen/pirgen/PIRDSE.scala
A	src/spatial/codegen/pirgen/PIRHacks.scala
A	src/spatial/codegen/pirgen/PIROptimizer.scala
A	src/spatial/codegen/pirgen/PIRRetiming.scala
A	src/spatial/codegen/pirgen/PIRSplitter.scala
A	src/spatial/codegen/pirgen/PIRSplitting.scala

commit 3b0e3202e38545bd43345dcc8a17430d2bc4c1b2
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Feb 10 23:04:47 2017 -0800

    Porting PIRAllocation.scala

M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/codegen/pirgen/PIR.scala
A	src/spatial/codegen/pirgen/PIRAllocation.scala
D	src/spatial/codegen/pirgen/PIRAllocation.scala1
M	src/spatial/codegen/pirgen/PIRCommonExp.scala
M	src/spatial/codegen/pirgen/PIRScheduler.scala
M	src/spatial/codegen/pirgen/PIRTraversal.scala

commit c0a5855bf7ba0dce5535e7346abd318b86d08a2a
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Feb 10 16:59:24 2017 -0800

    porting PIRScheduler.scala and PIRTraversal.scala

M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/codegen/pirgen/PIR.scala
M	src/spatial/codegen/pirgen/PIRAllocation.scala1
M	src/spatial/codegen/pirgen/PIRCommon.scala
M	src/spatial/codegen/pirgen/PIRCommonExp.scala
A	src/spatial/codegen/pirgen/PIRScheduler.scala
A	src/spatial/codegen/pirgen/PIRTraversal.scala
D	src/spatial/codegen/pirgen/PIRTraversal.scala1

commit 66f4aca4764309bb95ae27e0e28357d96c261fc2
Merge: bab67e5 82d5e08
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Feb 10 15:36:27 2017 -0800

    fix conflict for outerproduct

commit bab67e5ca44aee2cacd82bd7606470af7b3d783e
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Thu Feb 9 20:32:14 2017 -0800

    porting PIR.scala  PIRCommon.scala PIRCommonExp.scala

M	src/spatial/codegen/pirgen/PIR.scala
M	src/spatial/codegen/pirgen/PIRCommon.scala
M	src/spatial/codegen/pirgen/PIRCommonExp.scala

commit 4302dc3e518af9223efbdf1aa8625c3c547acb22
Merge: 0284613 10dd5a0
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Thu Feb 9 20:09:15 2017 -0800

    fix conflict

commit 028461327e0bcb843c3325f7adf5717d935160d2
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Thu Feb 9 20:08:25 2017 -0800

    add pir gen

M	.gitignore
M	src/spatial/Spatial.scala
M	src/spatial/SpatialConfig.scala
M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/api/BurstTransfers.scala
M	src/spatial/api/Counters.scala
M	src/spatial/api/Ranges.scala
A	src/spatial/codegen/pirgen/PIR.scala
A	src/spatial/codegen/pirgen/PIRAllocation.scala1
A	src/spatial/codegen/pirgen/PIRCommon.scala
A	src/spatial/codegen/pirgen/PIRCommonExp.scala
A	src/spatial/codegen/pirgen/PIRGenController.scala
A	src/spatial/codegen/pirgen/PIRTraversal.scala1
M	src/spatial/transform/RegisterCleanup.scala
M	src/spatial/transform/TransferSpecialization.scala
M	test/spatial/tests/SpatialTests.scala

commit ed54aaf36155b7f90812e222afc0a1a95e9d1da7
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Thu Feb 9 20:00:12 2017 -0800

    merge conflict

M	apps/src/OuterProduct.scala
M	src/spatial/analysis/NodeClasses.scala

commit 6ed17ed31e3e6e0eff331647266a78a1bb830609
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Thu Feb 9 19:57:33 2017 -0800

    add isunitPipe in node classes

M	src/spatial/analysis/NodeClasses.scala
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



Creation Time- 2017-02-17_11-07-43 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- fpga | Spatial- cfb1f | Argon- 2f505 | Virtualized- bdbad
