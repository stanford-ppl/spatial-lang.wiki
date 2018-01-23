
Time elapsed: 25 minutes, 15 seconds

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
Chisel.Unit.DiagBanking: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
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
Chisel.Unit.LaneMaskPar: **Pass**  
Chisel.Unit.LUTTest: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: argon.GenerationFailedException: Don't know how to generate node BankedLUTLoad(x1058,Vector(List(Const(1)), List(Const(0)), List(Const(2))),Vector(Const(1), Const(0), Const(2)),List(Const(true), Const(true), Const(true)))  
↳&nbsp;&nbsp;&nbsp;&nbsp;Don't know how to generate node BankedLUTLoad(x1058,Vector(List(Const(1)), List(Const(0)), List(Const(2))),Vector(Const(1), Const(0), Const(2)),List(Const(true), Const(true), Const(true)))  
Chisel.Unit.MaskedWrite: **Pass**  
Chisel.Unit.Memcpy2D: **Pass**  
Chisel.Unit.MemTest1D: **Pass**  
Chisel.Unit.MemTest2D: **Pass**  
Chisel.Unit.MixedIOTest: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-compile.2018-01-23_12-11-16.chisel.all/spatial-lang/logs/Chisel/Unit/MixedIOTest/make.log  
Chisel.Unit.MultiplexedWriteTest: **Pass**  
Chisel.Unit.MultiWriteBuffer: **Pass**  
Chisel.Unit.Niter: **Pass**  
Chisel.Unit.OHM: **Pass**  
Chisel.Unit.PageBoundaryTest: **Pass**  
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

Chisel.Dense.AES: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Chisel.Dense.BasicBLAS: **Pass**  
Chisel.Dense.BTC: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: argon.GenerationFailedException: Don't know how to generate node BankedLUTLoad(x25308,Vector(List(Const(0))),Vector(x25803),List(x25799))  
↳&nbsp;&nbsp;&nbsp;&nbsp;Don't know how to generate node BankedLUTLoad(x25308,Vector(List(Const(0))),Vector(x25803),List(x25799))  
Chisel.Dense.Convolution_FPGA: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Used untransformed symbol x2492 during mirroring!  
↳&nbsp;&nbsp;&nbsp;&nbsp;Used untransformed symbol x2492 during mirroring!  
Chisel.Dense.Convolutions: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: key not found: (0,0)  
↳&nbsp;&nbsp;&nbsp;&nbsp;key not found: (0,0)  
Chisel.Dense.Differentiator: **Pass**  
Chisel.Dense.DotProduct: **Pass**  
Chisel.Dense.EdgeDetector: **Pass**  
Chisel.Dense.FFT_Strided: **Pass**  
Chisel.Dense.FFT_Transpose: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: argon.GenerationFailedException: Don't know how to generate node BankedLUTLoad(x55561,Vector(List(x55587)),Vector(x55598),List(Const(true)))  
↳&nbsp;&nbsp;&nbsp;&nbsp;Don't know how to generate node BankedLUTLoad(x55561,Vector(List(x55587)),Vector(x55598),List(Const(true)))  
Chisel.Dense.GDA: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Chisel.Dense.GEMM_Blocked: **Pass**  
Chisel.Dense.GEMM_NCubed: **Pass**  
Chisel.Dense.Gibbs_Ising2D: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Could not bank all x1426 reads with writes  
↳&nbsp;&nbsp;&nbsp;&nbsp;Could not bank all x1426 reads with writes  
Chisel.Dense.JPEG_Decompress: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-compile.2018-01-23_12-11-16.chisel.all/spatial-lang/logs/Chisel/Dense/JPEG_Decompress/make.log  
Chisel.Dense.JPEG_Markers: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Used untransformed symbol x12338 during mirroring!  
↳&nbsp;&nbsp;&nbsp;&nbsp;Used untransformed symbol x12338 during mirroring!  
Chisel.Dense.Kmeans: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.KMP: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Chisel.Dense.MatMult_inner: **Pass**  
Chisel.Dense.MatMult_outer: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Memory accum_1 (x11858) had no readers?  
↳&nbsp;&nbsp;&nbsp;&nbsp;Memory accum_1 (x11858) had no readers?  
Chisel.Dense.MD_Grid: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.MD_KNN: **Pass**  
Chisel.Dense.NW: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Chisel.Dense.OuterProduct: **Pass**  
Chisel.Dense.SGD_minibatch: **Pass**  
Chisel.Dense.SGD: **Pass**  
Chisel.Dense.SHA1: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.RuntimeException: Could not quote or remap (0,Set(0)) (class scala.Tuple2)  
↳&nbsp;&nbsp;&nbsp;&nbsp;Could not quote or remap (0,Set(0)) (class scala.Tuple2)  
Chisel.Dense.SimpleRowStridedConv: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Unimplemented - BankedLineBufferRotateEnq  
↳&nbsp;&nbsp;&nbsp;&nbsp;Unimplemented - BankedLineBufferRotateEnq  
Chisel.Dense.Sobel: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Used untransformed symbol x3608 during mirroring!  
↳&nbsp;&nbsp;&nbsp;&nbsp;Used untransformed symbol x3608 during mirroring!  
Chisel.Dense.Sort_Merge: **Pass**  
Chisel.Dense.Sort_Radix: **Pass**  
Chisel.Dense.Stencil2D: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Unimplemented - BankedLineBufferEnq  
↳&nbsp;&nbsp;&nbsp;&nbsp;Unimplemented - BankedLineBufferEnq  
Chisel.Dense.Stencil3D: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Unimplemented - BankedLineBufferEnq  
↳&nbsp;&nbsp;&nbsp;&nbsp;Unimplemented - BankedLineBufferEnq  
Chisel.Dense.SW: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Chisel.Dense.SYRK_col: **Pass**  
Chisel.Dense.TPCHQ6: **Pass**  
Chisel.Dense.TRSM: **Pass**  
Chisel.Dense.Viterbi: **Pass**  

### Sparse

Chisel.Sparse.BFS_Bulk: **Pass**  
Chisel.Sparse.BFS_Queue: **Pass**  
Chisel.Sparse.GatherStore: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:196: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  
Chisel.Sparse.PageRank_Bulk: **Pass**  
Chisel.Sparse.PageRank: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:196: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  
Chisel.Sparse.ScatterGather: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-compile.2018-01-23_12-11-16.chisel.all/spatial-lang/logs/Chisel/Sparse/ScatterGather/make.log  
Chisel.Sparse.SPMV_CRS: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Chisel.Sparse.SPMV_ELL: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:196: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  

### Fixme

Chisel.Fixme.Backprop: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.IndexOutOfBoundsException: 5  
↳&nbsp;&nbsp;&nbsp;&nbsp;5  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:196: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  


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



Creation Time- 2018-01-23_12-11-16 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- tucson | Destination- london | Branch- compile | Spatial- f6eaa | Argon- 2279a | Virtualized- 1a5ad | Spatial-apps- 3a8f8
