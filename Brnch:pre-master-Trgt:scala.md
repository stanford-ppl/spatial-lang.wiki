
Time elapsed: 19 minutes, 58 seconds

Flags: --sim

Results
-------



### Unit

Scala.Unit.ArbitraryLambda: **Pass**  
Scala.Unit.BasicCondFSM: **Pass**  
Scala.Unit.BasicFSM: **Pass**  
Scala.Unit.BlockReduce1D: **Pass**  
Scala.Unit.BlockReduce2D: **Pass**  
Scala.Unit.Breakpoint: **Pass**  
Scala.Unit.BubbledWriteTest: **Pass**  
Scala.Unit.ChangingCtrMax: **Pass**  
Scala.Unit.CompactingFifo: **Pass**  
Scala.Unit.CtrlEnable: **Pass**  
Scala.Unit.DeviceMemcpy: **Pass**  
Scala.Unit.DiagBanking: **Pass**  
Scala.Unit.DotProductFSM: **Pass**  
Scala.Unit.FifoLoadSRAMStore: **Pass**  
Scala.Unit.FifoLoadStore: **Pass**  
Scala.Unit.FifoPushPop: **Pass**  
Scala.Unit.FifoStackFSM: **Pass**  
Scala.Unit.FixPtInOutArg: **Pass**  
Scala.Unit.FixPtMem: **Pass**  
Scala.Unit.FloatBasics: **Pass**  
Scala.Unit.HugeTileLoadStore: **Pass**  
Scala.Unit.IndirectLoad: **Pass**  
Scala.Unit.InOutArg: **Pass**  
Scala.Unit.LaneMaskPar: **Pass**  
Scala.Unit.LittleTypeTest: **Pass**  
Scala.Unit.LUTTest: **Pass**  
Scala.Unit.MaskedWrite: **Pass**  
Scala.Unit.Memcpy2D: **Pass**  
Scala.Unit.MemTest1D: **Pass**  
Scala.Unit.MemTest2D: **Pass**  
Scala.Unit.MixedIOTest: **Pass**  
Scala.Unit.MultiWriteBuffer: **Pass**  
Scala.Unit.Niter: **Pass**  
Scala.Unit.OHM: **Pass**  
Scala.Unit.PageBoundaryTest: **Pass**  
Scala.Unit.ParFifoLoad: **Pass**  
Scala.Unit.PartialTileLoadStore: **Pass**  
Scala.Unit.RetimedFifoBranch: **Pass**  
Scala.Unit.SequentialWrites: **Pass**  
Scala.Unit.SimpleFold: **Pass**  
Scala.Unit.SimpleMemReduce: **Pass**  
Scala.Unit.SimpleReduce: **Pass**  
Scala.Unit.SimpleSequential: **Pass**  
Scala.Unit.SimpleTileLoadStore: **Pass**  
Scala.Unit.SmallTensorLoad: **Pass**  
Scala.Unit.SpecialMath: **Pass**  
Scala.Unit.SSV1D: **Pass**  
Scala.Unit.SSV2D: **Pass**  
Scala.Unit.StackLoadStore: **Pass**  
Scala.Unit.StridedLoad: **Pass**  
Scala.Unit.Tensor3D: **Pass**  
Scala.Unit.Tensor4D: **Pass**  
Scala.Unit.Tensor5D: **Pass**  
Scala.Unit.UnalignedFifoLoad: **Pass**  
Scala.Unit.UnalignedLd: **Pass**  
Scala.Unit.UnalignedTileLoadStore: **Pass**  
Scala.Unit.UniqueParallelLoad: **Pass**  

### Dense

Scala.Dense.AES: **Pass**  
Scala.Dense.BlockReduce1D: **Pass**  
Scala.Dense.BTC: **Pass**  
Scala.Dense.Convolution_FPGA: **Pass**  
Scala.Dense.Differentiator: **Pass**  
Scala.Dense.DotProduct: **Pass**  
Scala.Dense.EdgeDetector: **Pass**  
Scala.Dense.FFT_Strided: **Pass**  
Scala.Dense.FFT_Transpose: **Pass**  
Scala.Dense.FixPtMem: **Pass**  
Scala.Dense.FloatBasics: **Pass**  
Scala.Dense.GDA: **Pass**  
Scala.Dense.GEMM_Blocked: **Pass**  
Scala.Dense.GEMM_NCubed: **Pass**  
Scala.Dense.Gibbs_Ising2D: **Pass**  
Scala.Dense.JPEG_Decompress: **Pass**  
Scala.Dense.JPEG_Markers: **Pass**  
Scala.Dense.Kmeans: **Pass**  
Scala.Dense.KMP: **Pass**  
Scala.Dense.LP_SGD: **Pass**  
Scala.Dense.LP_SVRG: **Pass**  
Scala.Dense.MatMult_inner: **Pass**  
Scala.Dense.MatMult_outer: **Pass**  
Scala.Dense.MD_Grid: **Pass**  
Scala.Dense.MD_KNN: **Pass**  
Scala.Dense.MultiplexedWriteTest: **Pass**  
Scala.Dense.Niter: **Pass**  
Scala.Dense.NW: **Pass**  
Scala.Dense.OuterProduct: **Pass**  
Scala.Dense.SGD_minibatch: **Pass**  
Scala.Dense.SGD: **Pass**  
Scala.Dense.SHA1: **Pass**  
Scala.Dense.SimpleRowStridedConv: **Pass**  
Scala.Dense.SingleLayerConv_IRCO: **Pass**  
Scala.Dense.SingleLayerConv_OIRC: **Pass**  
Scala.Dense.SingleLayerConv_RCIO: **Pass**  
Scala.Dense.Sobel: **Pass**  
Scala.Dense.Sort_Merge: **Pass**  
Scala.Dense.Sort_Radix: **Pass**  
Scala.Dense.Stencil2D: **Pass**  
Scala.Dense.Stencil3D: **Pass**  
Scala.Dense.SVRG: **Pass**  
Scala.Dense.SW: **Pass**  
Scala.Dense.SYRK_col: **Pass**  
Scala.Dense.Tensor3D: **Pass**  
Scala.Dense.Tensor4D: **Pass**  
Scala.Dense.Tensor5D: **Pass**  
Scala.Dense.TPCHQ6: **Pass**  
Scala.Dense.TRSM: **Pass**  
Scala.Dense.Viterbi: **Pass**  

### Sparse

Scala.Sparse.BFS_Bulk: **Pass**  
Scala.Sparse.BFS_Queue: **Pass**  
Scala.Sparse.GatherStore: **Pass**  
Scala.Sparse.PageRank_Bulk: **Pass**  
Scala.Sparse.PageRank: **Pass**  
Scala.Sparse.ScatterGather: **Pass**  
Scala.Sparse.SPMV_CRS: **Pass**  
Scala.Sparse.SPMV_ELL: **Pass**  

### Fixme

Scala.Fixme.Backprop: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Scala.Fixme.HALP_handoff: **Pass**  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/18lj4_mBza_908JU0K2II8d6jPhV57KktGaI27h_R1-s) 


# Pass Comments:


# Commits


Spatial commit
```
commit 472e1230c0f4b541440d91f64c534f381517fa26
Merge: c1c287e 4985141
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 15 22:47:00 2018 -0700

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit 4985141a2404deab1efa0196068205dfdb57d99b
Merge: dff9618 84e3d32
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 15 22:46:23 2018 -0700

    Merge remote-tracking branch 'origin/develop' into retime

commit 84e3d32b90d36f8146180cd5c80687c90b5f36e9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 15 22:45:46 2018 -0700

    lots of new fixes.  Training apps scrubbed, Instrumentation guide added, minor bug with reset routing to magcore fixed, saturation rounding bug fixed where decimal portion was signextended to number of bits in fraction portion, fringecontextzcu missing getargin fixed, treegen fixed for apps with accel wrapped in for loop, gdocs fix where tid + text returned when prepping sheet

M	apps
A	spatial/core/resources/chiselgen/app-level/scripts/guide.html
M	spatial/core/resources/chiselgen/app-level/scripts/instrument.sh
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/chiselgen/template-level/templates/Types.scala
M	spatial/core/resources/cppgen/fringeZCU/FringeContextZCU.h
M	spatial/core/resources/files_list
M	spatial/core/src/spatial/analysis/TreeGenSpatial.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	utilities/gdocs.py

commit 3ed04253dfcbed2c634cb173fdde1806f9ffa2e7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 12 17:53:14 2018 -0700

    add halp to regression

M	apps

commit 514484d9879ca4c76f179c6f727b06469b6d9e7a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 12 17:52:39 2018 -0700

    update bulidsbt in scala-virt

M	scala-virtualized
```

Argon commit
```
commit 4e3540049017fc9a5908e0428e4610ac6016b936
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 6 14:47:33 2018 -0800

    refactored virtualized

M	core/src/argon/ArgonApp.scala
M	core/src/argon/core/Defs.scala
M	core/src/argon/core/cake/ArgonCake.scala
M	core/src/argon/core/cake/LayerSymbols.scala
M	core/src/argon/lang/Functions.scala
M	core/src/argon/lang/direct/ArgonApi.scala
M	core/src/argon/lang/direct/EqualMacros.scala
M	core/src/argon/lang/direct/IfThenElseExp.scala
M	core/src/argon/lang/direct/MetaAnyApi.scala
M	core/src/argon/lang/direct/typeclasses/OrderExp.scala
M	core/src/argon/nodes/Array.scala
M	core/src/argon/util/Report.scala
M	core/test/argon/test/ArrayTests.scala
M	core/test/argon/test/AtomicWriteTests.scala
M	core/test/argon/test/CSETests.scala
M	core/test/argon/test/FunctionTests.scala
M	core/test/argon/test/HashMapTests.scala
M	core/test/argon/test/IfThenElseTest.scala
M	core/test/argon/test/LambdaTest.scala
M	core/test/argon/test/MirroringTest.scala
M	core/test/argon/test/SimpleTests.scala
M	core/test/argon/test/StructTests.scala
M	core/test/argon/test/TextVirtualization.scala
M	core/test/argon/test/VariableTests.scala
M	forge/src/forge/api.scala
```

Virtualized commit
```
commit 05f6c52d98f892ee732cf8c43cd6c336dabc9bf4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 12 17:51:44 2018 -0700

    update build.sbt

M	build.sbt
```

Spatial-Apps commit
```
commit 5d8e4694f643822107da6616b3c618f4572f7510
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 15 22:41:56 2018 -0700

    tighten up training

M	src/Inference.scala
M	src/Regression.scala
M	src/Training.scala
```

# Test summary



Creation Time- 2018-03-15_22-47-06 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- pre-master | Spatial- 472e1 | Argon- 4e354 | Virtualized- 05f6c | Spatial-apps- 5d8e4
