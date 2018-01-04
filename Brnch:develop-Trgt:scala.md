
Time elapsed: 11 minutes, 48 seconds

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
Scala.Unit.IndirectLoad: **Pass**  
Scala.Unit.InOutArg: **Pass**  
Scala.Unit.LaneMaskPar: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x3199 (UnitTests.scala:2803:28) and x3202 (UnitTests.scala:2803:28).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x3199 (UnitTests.scala:2803:28) and x3202 (UnitTests.scala:2803:28).  
Scala.Unit.LUTTest: **Pass**  
Scala.Unit.MaskedWrite: **Pass**  
Scala.Unit.Memcpy2D: **Pass**  
Scala.Unit.MemTest1D: **Pass**  
Scala.Unit.MemTest2D: **Pass**  
Scala.Unit.MixedIOTest: **Pass**  
Scala.Unit.MultiplexedWriteTest: **Pass**  
Scala.Unit.MultiWriteBuffer: **Pass**  
Scala.Unit.Niter: **Pass**  
Scala.Unit.OHM: **Pass**  
Scala.Unit.ParFifoLoad: **Pass**  
Scala.Unit.RetimedFifoBranch: **Pass**  
Scala.Unit.SequentialWrites: **Pass**  
Scala.Unit.SimpleFold: **Pass**  
Scala.Unit.SimpleMemReduce: **Pass**  
Scala.Unit.SimpleReduce: **Pass**  
Scala.Unit.SimpleSequential: **Pass**  
Scala.Unit.SimpleTileLoadStore: **Pass**  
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
Scala.Unit.UniqueParallelLoad: **Pass**  

### Dense

Scala.Dense.AES: **Pass**  
Scala.Dense.BasicBLAS: **Pass**  
Scala.Dense.BTC: **Pass**  
Scala.Dense.Convolution_FPGA: **Pass**  
Scala.Dense.Convolutions: **Pass**  
Scala.Dense.Differentiator: **Pass**  
Scala.Dense.DotProduct: **Pass**  
Scala.Dense.EdgeDetector: **Pass**  
Scala.Dense.FFT_Strided: **Pass**  
Scala.Dense.FFT_Transpose: **Pass**  
Scala.Dense.GDA: **Pass**  
Scala.Dense.GEMM_Blocked: **Pass**  
Scala.Dense.GEMM_NCubed: **Pass**  
Scala.Dense.Gibbs_Ising2D: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x5761 (Classics.scala:978:58) and x5835 (Classics.scala:978:58).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x5761 (Classics.scala:978:58) and x5835 (Classics.scala:978:58).  
Scala.Dense.JPEG_Decompress: **Pass**  
Scala.Dense.JPEG_Markers: **Pass**  
Scala.Dense.Kmeans: **Pass**  
Scala.Dense.KMP: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x6818 (MachSuite.scala:1360:81) and x6890 (MachSuite.scala:1360:81).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x6818 (MachSuite.scala:1360:81) and x6890 (MachSuite.scala:1360:81).  
Scala.Dense.MatMult_inner: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x7027 (MatMults.scala:153:43) and x7038 (MatMults.scala:153:43).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x7027 (MatMults.scala:153:43) and x7038 (MatMults.scala:153:43).  
Scala.Dense.MatMult_outer: **Pass**  
Scala.Dense.MD_Grid: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x15958 (MachSuite.scala:1247:14) and x16074 (MachSuite.scala:1247:14).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x15958 (MachSuite.scala:1247:14) and x16074 (MachSuite.scala:1247:14).  
Scala.Dense.MD_KNN: **Pass**  
Scala.Dense.NW: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x9255 (MachSuite.scala:884:60) and x9315 (MachSuite.scala:884:60).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x9255 (MachSuite.scala:884:60) and x9315 (MachSuite.scala:884:60).  
Scala.Dense.OuterProduct: **Pass**  
Scala.Dense.SGD: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x3861 (Classics.scala:1406:22) and x3901 (Classics.scala:1407:22).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x3861 (Classics.scala:1406:22) and x3901 (Classics.scala:1407:22).  
Scala.Dense.SGD_minibatch: **Pass**  
Scala.Dense.SHA1: **Pass**  
Scala.Dense.SimpleRowStridedConv: **Pass**  
Scala.Dense.Sobel: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x10151 (Classics.scala:2282:37) and x10661 (Classics.scala:2282:37).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x10151 (Classics.scala:2282:37) and x10661 (Classics.scala:2282:37).  
Scala.Dense.Sort_Merge: **Pass**  
Scala.Dense.Sort_Radix: **Pass**  
Scala.Dense.Stencil2D: **Pass**  
Scala.Dense.Stencil3D: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x6808 (MachSuite.scala:747:10) and x7065 (MachSuite.scala:747:10).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x6808 (MachSuite.scala:747:10) and x7065 (MachSuite.scala:747:10).  
Scala.Dense.SW: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x9692 (Classics.scala:2134:60) and x9766 (Classics.scala:2134:60).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x9692 (Classics.scala:2134:60) and x9766 (Classics.scala:2134:60).  
Scala.Dense.SYRK_col: **Pass**  
Scala.Dense.TPCHQ6: **Pass**  
Scala.Dense.TRSM: **Pass**  
Scala.Dense.Viterbi: **Pass**  

### Sparse

Scala.Sparse.BFS_Bulk: **Pass**  
Scala.Sparse.BFS_Queue: **Pass**  
Scala.Sparse.GatherStore: **Pass**  
Scala.Sparse.PageRank_Bulk: **Pass**  
Scala.Sparse.PageRank: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x10197 (Classics.scala:1256:41) and x10227 (Classics.scala:1256:41).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x10197 (Classics.scala:1256:41) and x10227 (Classics.scala:1256:41).  
Scala.Sparse.ScatterGather: **Pass**  
Scala.Sparse.SPMV_CRS: **Pass**  
Scala.Sparse.SPMV_ELL: **Pass**  

### Fixme

Scala.Fixme.Backprop: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x26548 (MachSuite.scala:2364:57) and x26554 (MachSuite.scala:2364:57).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x26548 (MachSuite.scala:2364:57) and x26554 (MachSuite.scala:2364:57).  
Scala.Fixme.SPMV_DumbPack: **Pass**  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/13GW9IDtg0EFLYEERnAVMq4cGM7EKg2NXF4VsQrUp0iw) 


# Pass Comments:


# Commits


Spatial commit
```
commit 98295da29dd91bf315cc900440eb5c0055f923d1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 15:46:48 2018 -0800

    use depsOf instead of antiDepsOf

M	argon
M	spatial/core/src/spatial/analysis/ControllerSanityCheck.scala
```

Argon commit
```
commit 1aa7430c6218e833d3e135f7045be1a140c9c87b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 15:46:20 2018 -0800

    remove antiDepsOf because there is already depsOf

M	core/src/argon/core/Effects.scala
```

Virtualized commit
```
commit 1a5adc8e9cd171f1a8c3f1f66dddbc04d89aa51f
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Fri Jul 21 17:15:08 2017 -0700

    fix mistake in Structs

M	src/org/virtualized/Structs.scala
```

Spatial-Apps commit
```
commit 6f0c01045368722ccb7a04efe61faa4683862503
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 15:38:42 2018 -0800

    remove comment about #244

M	src/UnitTests.scala
```

# Test summary



Creation Time- 2018-01-03_15-47-15 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- develop | Spatial- 98295 | Argon- 1aa74 | Virtualized- 1a5ad | Spatial-apps- 6f0c0
