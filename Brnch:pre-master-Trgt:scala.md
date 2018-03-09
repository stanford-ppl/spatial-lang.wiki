
Time elapsed: 15 minutes, 48 seconds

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


***



## [Performance Results](https://docs.google.com/spreadsheets/d/18lj4_mBza_908JU0K2II8d6jPhV57KktGaI27h_R1-s) 


# Pass Comments:


# Commits


Spatial commit
```
commit f9419505abc3ee54de2e144f27ffc4fba694f4ab
Merge: 4dd4c64 d3bd13c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Mar 9 12:52:53 2018 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit d3bd13c3eaa7d9fa127c6e78223f144d759645c7
Merge: 2b3d1e6 f336ef5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Mar 9 12:52:16 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit f336ef583b11c064594436d31e79cf6e886b5b95
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Mar 9 12:51:33 2018 -0800

    fix typos in Utils

M	spatial/core/resources/chiselgen/template-level/templates/Utils.scala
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
commit 9bc7bcb1b434bd260c91b860af52a3e2ab2b00e5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 8 16:06:42 2018 -0800

    update fixes after refactor

M	build.sbt
M	src/edu/stanford/dawn/virtualized/EmbeddedControls.scala
M	src/edu/stanford/dawn/virtualized/LanguageVirtualization.scala
M	src/edu/stanford/dawn/virtualized/Records.scala
M	test/edu/stanford/dawn/test/RecordsTest.scala
M	test/edu/stanford/dawn/test/VirtualizeTest.scala
```

Spatial-Apps commit
```
commit 3531c0b35a749b732954a2797f9842f87c9df91a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Mar 9 12:26:02 2018 -0800

    update lp_svrg

M	src/Training.scala
```

# Test summary



Creation Time- 2018-03-09_12-52-58 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- pre-master | Spatial- f9419 | Argon- 4e354 | Virtualized- 9bc7b | Spatial-apps- 3531c
