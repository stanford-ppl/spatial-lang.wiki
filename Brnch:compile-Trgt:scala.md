
Time elapsed: 14 minutes, 14 seconds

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
Scala.Unit.DiagBanking: Indeterminate  
↳&nbsp;&nbsp;Cause: Application did not report validation result.  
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
Scala.Unit.LaneMaskPar: **Pass**  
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
Scala.Unit.PageBoundaryTest: **Pass**  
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

Scala.Dense.AES: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Scala.Dense.BasicBLAS: **Pass**  
Scala.Dense.BTC: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-compile.2018-01-23_12-11-16.scala.all/spatial-lang/logs/Scala/Dense/BTC/make.log  
Scala.Dense.Convolution_FPGA: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Used untransformed symbol x2492 during mirroring!  
↳&nbsp;&nbsp;&nbsp;&nbsp;Used untransformed symbol x2492 during mirroring!  
Scala.Dense.Convolutions: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: key not found: (0,0)  
↳&nbsp;&nbsp;&nbsp;&nbsp;key not found: (0,0)  
Scala.Dense.Differentiator: **Pass**  
Scala.Dense.DotProduct: **Pass**  
Scala.Dense.EdgeDetector: **Pass**  
Scala.Dense.FFT_Strided: **Pass**  
Scala.Dense.FFT_Transpose: Indeterminate  
↳&nbsp;&nbsp;Cause: Application did not report validation result.  
Scala.Dense.GDA: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Scala.Dense.GEMM_Blocked: **Pass**  
Scala.Dense.GEMM_NCubed: **Pass**  
Scala.Dense.Gibbs_Ising2D: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Could not bank all x1426 reads with writes  
↳&nbsp;&nbsp;&nbsp;&nbsp;Could not bank all x1426 reads with writes  
Scala.Dense.JPEG_Decompress: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Scala.Dense.JPEG_Markers: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Used untransformed symbol x12338 during mirroring!  
↳&nbsp;&nbsp;&nbsp;&nbsp;Used untransformed symbol x12338 during mirroring!  
Scala.Dense.Kmeans: **Pass**  
Scala.Dense.KMP: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Scala.Dense.MatMult_inner: **Pass**  
Scala.Dense.MatMult_outer: **Pass**  
Scala.Dense.MD_Grid: Indeterminate  
↳&nbsp;&nbsp;Cause: Application did not report validation result.  
Scala.Dense.MD_KNN: **Pass**  
Scala.Dense.NW: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Scala.Dense.OuterProduct: **Pass**  
Scala.Dense.SGD_minibatch: **Pass**  
Scala.Dense.SGD: **Pass**  
Scala.Dense.SHA1: **Pass**  
Scala.Dense.SimpleRowStridedConv: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 1  
↳&nbsp;&nbsp;&nbsp;&nbsp;1  
Scala.Dense.Sobel: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Used untransformed symbol x3608 during mirroring!  
↳&nbsp;&nbsp;&nbsp;&nbsp;Used untransformed symbol x3608 during mirroring!  
Scala.Dense.Sort_Merge: **Pass**  
Scala.Dense.Sort_Radix: **Pass**  
Scala.Dense.Stencil2D: Indeterminate  
↳&nbsp;&nbsp;Cause: Application did not report validation result.  
Scala.Dense.Stencil3D: Indeterminate  
↳&nbsp;&nbsp;Cause: Application did not report validation result.  
Scala.Dense.SW: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Scala.Dense.SYRK_col: **Pass**  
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
Scala.Sparse.SPMV_CRS: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Scala.Sparse.SPMV_ELL: **Pass**  

### Fixme

Scala.Fixme.Backprop: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Scala.Fixme.SPMV_DumbPack: **Pass**  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/18swzCk2i7u1pqA5RaeLaEE62nEZI7JhM0Y2D3WnUiBQ) 


# Pass Comments:


# Commits


Spatial commit
```
commit f6eaa72990e5ce78ca006b6cac7be1105de313e7
Author: Matthew <mattfel@stanford.edu>
Date:   Tue Jan 23 12:11:11 2018 -0800

    running regression

M	apps
```

Argon commit
```
commit 2279a440f69bdbbd7b3f63e02fb3882e91d2083b
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Sun Jan 21 23:47:32 2018 -0800

    Allow random accesses as offsets, as long as they're loop invariant to all indices in the pattern

M	core/src/argon/analysis/AccessPatternAnalyzer.scala
M	core/src/argon/transform/Transformer.scala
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
commit 3a8f80969a2a2adb8e9de0d1099cd9f64492c7ea
Author: Matthew <mattfel@stanford.edu>
Date:   Tue Jan 23 12:11:04 2018 -0800

    runinng compile

M	src/Regression.scala
```

# Test summary



Creation Time- 2018-01-23_12-11-16 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- tucson | Destination- london | Branch- compile | Spatial- f6eaa | Argon- 2279a | Virtualized- 1a5ad | Spatial-apps- 3a8f8
