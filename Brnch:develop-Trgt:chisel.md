
Time elapsed: 61 minutes, 24 seconds

Flags: --multifile=5 --synth

Results
-------



### Unit

Chisel.Unit.ArbitraryLambda: **Pass**  
Chisel.Unit.BasicCondFSM: **Pass**  
Chisel.Unit.BasicFSM: **Pass**  
Chisel.Unit.BlockReduce1D: **Pass**  
Chisel.Unit.BlockReduce2D: **Pass**  
Chisel.Unit.Breakpoint: **Pass**  
Chisel.Unit.BubbledWriteTest: **Pass**  
Chisel.Unit.ChangingCtrMax: **Pass**  
Chisel.Unit.CompactingFifo: **Pass**  
Chisel.Unit.CtrlEnable: **Pass**  
Chisel.Unit.DeviceMemcpy: **Pass**  
Chisel.Unit.DiagBanking: **Pass**  
Chisel.Unit.DotProductFSM: **Pass**  
Chisel.Unit.FifoLoadSRAMStore: **Pass**  
Chisel.Unit.FifoLoadStore: **Pass**  
Chisel.Unit.FifoPushPop: **Pass**  
Chisel.Unit.FifoStackFSM: **Pass**  
Chisel.Unit.FixPtInOutArg: **Pass**  
Chisel.Unit.FixPtMem: **Pass**  
Chisel.Unit.FloatBasics: **Pass**  
Chisel.Unit.IndirectLoad: **Pass**  
Chisel.Unit.InOutArg: **Pass**  
Chisel.Unit.LaneMaskPar: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x3199 (UnitTests.scala:2803:28) and x3202 (UnitTests.scala:2803:28).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x3199 (UnitTests.scala:2803:28) and x3202 (UnitTests.scala:2803:28).  
Chisel.Unit.LUTTest: **Pass**  
Chisel.Unit.MaskedWrite: **Pass**  
Chisel.Unit.Memcpy2D: **Pass**  
Chisel.Unit.MemTest1D: **Pass**  
Chisel.Unit.MemTest2D: **Pass**  
Chisel.Unit.MixedIOTest: **Pass**  
Chisel.Unit.MultiplexedWriteTest: **Pass**  
Chisel.Unit.MultiWriteBuffer: **Pass**  
Chisel.Unit.Niter: **Pass**  
Chisel.Unit.OHM: **Pass**  
Chisel.Unit.ParFifoLoad: **Pass**  
Chisel.Unit.RetimedFifoBranch: **Pass**  
Chisel.Unit.SequentialWrites: **Pass**  
Chisel.Unit.SimpleFold: **Pass**  
Chisel.Unit.SimpleMemReduce: **Pass**  
Chisel.Unit.SimpleReduce: **Pass**  
Chisel.Unit.SimpleSequential: **Pass**  
Chisel.Unit.SimpleTileLoadStore: **Pass**  
Chisel.Unit.SpecialMath: **Pass**  
Chisel.Unit.SSV1D: **Pass**  
Chisel.Unit.SSV2D: **Pass**  
Chisel.Unit.StackLoadStore: **Pass**  
Chisel.Unit.StridedLoad: **Pass**  
Chisel.Unit.Tensor3D: **Pass**  
Chisel.Unit.Tensor4D: **Pass**  
Chisel.Unit.Tensor5D: **Pass**  
Chisel.Unit.UnalignedFifoLoad: **Pass**  
Chisel.Unit.UnalignedLd: **Pass**  
Chisel.Unit.UniqueParallelLoad: **Pass**  

### Dense

Chisel.Dense.AES: **Pass**  
Chisel.Dense.BasicBLAS: **Pass**  
Chisel.Dense.BTC: **Pass**  
Chisel.Dense.Convolution_FPGA: **Pass**  
Chisel.Dense.Convolutions: **Pass**  
Chisel.Dense.Differentiator: **Pass**  
Chisel.Dense.DotProduct: **Pass**  
Chisel.Dense.EdgeDetector: **Pass**  
Chisel.Dense.FFT_Strided: **Pass**  
Chisel.Dense.FFT_Transpose: **Pass**  
Chisel.Dense.GDA: **Pass**  
Chisel.Dense.GEMM_Blocked: **Pass**  
Chisel.Dense.GEMM_NCubed: **Pass**  
Chisel.Dense.Gibbs_Ising2D: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x5761 (Classics.scala:978:58) and x5835 (Classics.scala:978:58).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x5761 (Classics.scala:978:58) and x5835 (Classics.scala:978:58).  
Chisel.Dense.JPEG_Decompress: **Pass**  
Chisel.Dense.JPEG_Markers: **Pass**  
Chisel.Dense.Kmeans: **Pass**  
Chisel.Dense.KMP: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x6818 (MachSuite.scala:1360:81) and x6890 (MachSuite.scala:1360:81).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x6818 (MachSuite.scala:1360:81) and x6890 (MachSuite.scala:1360:81).  
Chisel.Dense.MatMult_inner: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x7027 (MatMults.scala:153:43) and x7038 (MatMults.scala:153:43).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x7027 (MatMults.scala:153:43) and x7038 (MatMults.scala:153:43).  
Chisel.Dense.MatMult_outer: **Pass**  
Chisel.Dense.MD_Grid: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x15958 (MachSuite.scala:1247:14) and x16074 (MachSuite.scala:1247:14).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x15958 (MachSuite.scala:1247:14) and x16074 (MachSuite.scala:1247:14).  
Chisel.Dense.MD_KNN: **Pass**  
Chisel.Dense.NW: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x9255 (MachSuite.scala:884:60) and x9315 (MachSuite.scala:884:60).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x9255 (MachSuite.scala:884:60) and x9315 (MachSuite.scala:884:60).  
Chisel.Dense.OuterProduct: **Pass**  
Chisel.Dense.SGD: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x3861 (Classics.scala:1406:22) and x3901 (Classics.scala:1407:22).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x3861 (Classics.scala:1406:22) and x3901 (Classics.scala:1407:22).  
Chisel.Dense.SGD_minibatch: **Pass**  
Chisel.Dense.SHA1: **Pass**  
Chisel.Dense.SimpleRowStridedConv: **Pass**  
Chisel.Dense.Sobel: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x10151 (Classics.scala:2282:37) and x10661 (Classics.scala:2282:37).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x10151 (Classics.scala:2282:37) and x10661 (Classics.scala:2282:37).  
Chisel.Dense.Sort_Merge: **Pass**  
Chisel.Dense.Sort_Radix: **Pass**  
Chisel.Dense.Stencil2D: **Pass**  
Chisel.Dense.Stencil3D: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x6808 (MachSuite.scala:747:10) and x7065 (MachSuite.scala:747:10).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x6808 (MachSuite.scala:747:10) and x7065 (MachSuite.scala:747:10).  
Chisel.Dense.SW: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x9692 (Classics.scala:2134:60) and x9766 (Classics.scala:2134:60).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x9692 (Classics.scala:2134:60) and x9766 (Classics.scala:2134:60).  
Chisel.Dense.SYRK_col: **Pass**  
Chisel.Dense.TPCHQ6: **Pass**  
Chisel.Dense.TRSM: **Pass**  
Chisel.Dense.Viterbi: **Pass**  

### Sparse

Chisel.Sparse.BFS_Bulk: **Pass**  
Chisel.Sparse.BFS_Queue: **Pass**  
Chisel.Sparse.GatherStore: **Pass**  
Chisel.Sparse.PageRank_Bulk: **Pass**  
Chisel.Sparse.PageRank: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x10197 (Classics.scala:1256:41) and x10227 (Classics.scala:1256:41).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x10197 (Classics.scala:1256:41) and x10227 (Classics.scala:1256:41).  
Chisel.Sparse.ScatterGather: **Pass**  
Chisel.Sparse.SPMV_CRS: **Pass**  
Chisel.Sparse.SPMV_ELL: **Pass**  

### Fixme

Chisel.Fixme.Backprop: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Trying to schedule nodes with dependencies in parallel with each other: x26548 (MachSuite.scala:2364:57) and x26554 (MachSuite.scala:2364:57).  
↳&nbsp;&nbsp;&nbsp;&nbsp;Trying to schedule nodes with dependencies in parallel with each other: x26548 (MachSuite.scala:2364:57) and x26554 (MachSuite.scala:2364:57).  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 2000 seconds  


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



Creation Time- 2018-01-03_15-47-15 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- develop | Spatial- 98295 | Argon- 1aa74 | Virtualized- 1a5ad | Spatial-apps- 6f0c0
