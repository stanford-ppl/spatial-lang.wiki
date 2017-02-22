
Edited at Tue Feb 21 21:24:58 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



**pass.9_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_SimpleReduce.csv)  
**pass.8_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_FifoLoadStore.csv)  
**pass.7_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_ParFifoLoad.csv)  
**pass.6_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_SimpleTileLoadStore.csv)  
**pass.5_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_SimpleSequential.csv)  
**pass.4_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_FifoLoad.csv)  
**pass.3_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_MemTest2D.csv)  
**pass.2_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_MemTest1D.csv)  
**pass.1_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_Niter.csv)  
**pass.19_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_FifoPushPop.csv)  
**pass.18_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_ChangingCtrMax.csv)  
**pass.17_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_SequentialWrites.csv)  
**pass.16_BubbledWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_BubbledWriteTest.csv)  
**pass.15_MultiplexedWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_MultiplexedWriteTest.csv)  
**pass.14_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_BlockReduce2D.csv)  
**pass.13_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_UnalignedLd.csv)  
**pass.12_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_BlockReduce1D.csv)  
**pass.11_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_Memcpy2D.csv)  
**pass.10_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_SimpleFold.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_InOutArg.csv)  


# SPARSE:



**pass.0_ScatterGather**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_ScatterGather.csv)  


# DENSE:



**pass.6_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_OuterProduct.csv)  
**pass.4_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_MatMult_outer.csv)  
**pass.2_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_MatMult_inner.csv)  
**pass.1_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_DotProduct.csv)  
**pass.0_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_TPCHQ6.csv)  
<--------failed_execution_nonexistent_validation.3_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_GDA.csv)  
<--------------------failed_app_spatial_compile.5_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_fringe_scala_BlackScholes.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fringe_Backend_scala.csv) 


# COMMENTS:

 (MatMult_outer)  Set the first bound to something greater than 4 once accumulator reset-ification exists in IR

# Commits


Spatial commit
```
commit 666dd08e23dd0c136001a34b16df733963b6d85b
Merge: 141cd37 e25428c
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 20:44:46 2017 -0800

    Merge branch 'fpga' into fringe

commit e25428c227362370f3b59b338f69f82fb83b80cc
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 21 18:14:02 2017 -0800

    fix fix bug

M	src/spatial/codegen/chiselgen/resources/app-level/build.sbt

commit 1e9110ee45f40e5940f2603702cb5c2ef9038b03
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 21 18:09:23 2017 -0800

    fix silly bug

M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/resources/app-level/build.sbt

commit e9e233f37f7a2d14ba5f512b6a0fa88509434ed8
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 21 18:02:28 2017 -0800

    fix build exclude, make video api work

M	apps/src/Video.scala
M	src/spatial/api/AlteraVideo.scala
M	src/spatial/codegen/chiselgen/ChiselGenAlteraVideo.scala
M	src/spatial/codegen/chiselgen/resources/app-level/build.sbt

commit 919b2b0930fa5e2cf8daec5829c5237a691ae67b
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 21 13:44:11 2017 -0800

    add floating decoder node

M	src/spatial/api/AlteraVideo.scala

commit faea8e17dc14fd336d2e1fedd7c5d75a7ddcfff2
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 20 19:42:21 2017 -0800

    add decode api

M	apps/src/Video.scala
M	src/spatial/api/AlteraVideo.scala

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

commit 6c36f82cf632f28b9c13ac87cb5ba2849a58488a
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 20 00:11:31 2017 -0800

    fixed some cpp gen

M	apps/src/BlackScholes.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Utils.scala
M	src/spatial/codegen/cppgen/CppGenMath.scala

commit b066b56150db3d25b8ed5929c68801d36532e930
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 19 22:12:38 2017 -0800

    fix unecessary casts to fixed point

M	src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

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

commit 1509d7062907cbfee2d0f1e1d4ef52b7910e1474
Merge: 05d93d3 1e40c5a
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sat Feb 18 17:17:05 2017 -0800

    Merge remote-tracking branch 'origin/master' into fpga

commit 05d93d31311af2a95e2c9aed6a7e6651d49d68b2
Merge: 3240c92 42b6ba5
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sat Feb 18 17:17:01 2017 -0800

    Merge

commit 42b6ba5ca1388ca4849ba4e247ebbb08c3f5e876
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Fri Feb 17 19:24:13 2017 -0800

    Updates to docs, analysis of streamIn/streamOut

M	apps/src/Video.scala
A	docs/source/accel/controllers.rst
A	docs/source/accel/controllers/fold.rst
A	docs/source/accel/controllers/foreach.rst
A	docs/source/accel/controllers/memreduce.rst
A	docs/source/accel/controllers/parallel.rst
A	docs/source/accel/controllers/reduce.rst
D	docs/source/accel/parallel.rst
D	docs/source/accel/pipe.rst
D	docs/source/accel/sequential.rst
D	docs/source/accel/stream.rst
A	docs/source/accel/tags.rst
M	docs/source/hardware.rst
M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/MemoryAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/api/Controllers.scala
M	src/spatial/api/Streams.scala

commit 3240c923152f086e4e0bb9feb682028a1572b53b
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 17 19:08:05 2017 -0800

    add video stuff

M	apps/src/Video.scala
M	src/spatial/Spatial.scala
M	src/spatial/api/AlteraVideo.scala
A	src/spatial/codegen/chiselgen/ChiselGenAlteraVideo.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Counter.scala

commit a6383c0c0b7d2a6e0b66f8904b96cd91e19ed7c7
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Fri Feb 17 18:04:54 2017 -0800

    Fixed unrolling of Forever counter. Small fix with scala counter/forever template

M	apps/src/Video.scala
M	src/spatial/Spatial.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/api/Counters.scala
M	src/spatial/codegen/scalagen/ScalaGenCounter.scala
M	src/spatial/codegen/scalagen/resources/Counter.scala
D	src/spatial/codegen/scalagen/resources/Forever.scala
M	src/spatial/transform/UnrollingTransformer.scala

commit 22be22161663b6eddb28876f3f5e0cb53a7ec584
Merge: 11af4d7 15bb779
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 17 17:32:17 2017 -0800

    Merge branch 'fpga' of github.com:stanford-ppl/spatial-lang into fpga

commit 11af4d7355c28dfec4eb8b61d7bdfaf8dc2ab5c8
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 17 17:32:06 2017 -0800

    forever counter stuff

M	apps/src/Video.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Counter.scala
M	src/spatial/codegen/scalagen/ScalaGenCounter.scala
A	src/spatial/codegen/scalagen/resources/Forever.scala

commit 15bb77910797f75e15815fa68491279175e783a0
Author: mattfel1 <feldman.matthew1@gmail.com>
Date:   Fri Feb 17 15:46:33 2017 -0800

    Update README.md

M	README.md
```

Argon commit
```
commit 8409483c7b6bad25246d003dc602f25c5162e46f
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 20:45:45 2017 -0800

    Remove GeneratedPoker, clean up and  update files statically copied over

M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/chiselgen/ChiselFileGen.scala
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



Creation Time- 2017-02-21_20-50-52 | Status- debug | Type- scala | tests- all | User- raghu | Origin- holodeck | Destination- max-2 | Branch- fringe | Spatial- 666dd | Argon- 84094 | Virtualized- bdbad
