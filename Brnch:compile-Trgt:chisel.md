
Time elapsed: 47 minutes, 5 seconds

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
Chisel.Unit.LaneMaskPar: **Pass**  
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

Chisel.Dense.AES: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.BasicBLAS: **Pass**  
Chisel.Dense.BTC: **Pass**  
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
Chisel.Dense.FFT_Transpose: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-compile.2018-02-01_11-51-44.chisel.all/spatial-lang/logs/Chisel/Dense/FFT_Transpose/make.log  
Chisel.Dense.GDA: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Memory sigmaTile_1 (x54451) had no readers?  
↳&nbsp;&nbsp;&nbsp;&nbsp;Memory sigmaTile_1 (x54451) had no readers?  
Chisel.Dense.GEMM_Blocked: **Pass**  
Chisel.Dense.GEMM_NCubed: **Pass**  
Chisel.Dense.Gibbs_Ising2D: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.JPEG_Decompress: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-compile.2018-02-01_11-51-44.chisel.all/spatial-lang/logs/Chisel/Dense/JPEG_Decompress/make.log  
Chisel.Dense.JPEG_Markers: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Used untransformed symbol x12338 during mirroring!  
↳&nbsp;&nbsp;&nbsp;&nbsp;Used untransformed symbol x12338 during mirroring!  
Chisel.Dense.Kmeans: **Pass**  
Chisel.Dense.KMP: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.MatMult_inner: **Pass**  
Chisel.Dense.MatMult_outer: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.Exception: Memory accum_1 (x11858) had no readers?  
↳&nbsp;&nbsp;&nbsp;&nbsp;Memory accum_1 (x11858) had no readers?  
Chisel.Dense.MD_Grid: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.MD_KNN: **Pass**  
Chisel.Dense.NW: **Pass**  
Chisel.Dense.OuterProduct: **Pass**  
Chisel.Dense.SGD_minibatch: **Pass**  
Chisel.Dense.SGD: **Pass**  
Chisel.Dense.SHA1: **Pass**  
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
Chisel.Dense.SW: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 2000 seconds  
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
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-compile.2018-02-01_11-51-44.chisel.all/spatial-lang/logs/Chisel/Sparse/ScatterGather/make.log  
Chisel.Sparse.SPMV_CRS: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:196: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  
Chisel.Sparse.SPMV_ELL: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:196: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  

### Fixme

Chisel.Fixme.Backprop: **Pass**  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:196: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/18swzCk2i7u1pqA5RaeLaEE62nEZI7JhM0Y2D3WnUiBQ) 


# Pass Comments:


# Commits


Spatial commit
```
commit f7a5952b42c034184a19ace6cd82ff77119ee9e1
Author: Matthew <mattfel@stanford.edu>
Date:   Thu Feb 1 11:51:39 2018 -0800

    fix linebuffer merge typos

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
```

Argon commit
```
commit 7ac8fd94bfeddeb84dd6ccbb684781acadd9318b
Merge: b64c539 dfdda6b
Author: Matthew <mattfel@stanford.edu>
Date:   Thu Feb 1 11:05:04 2018 -0800

    Merge remote-tracking branch 'origin/develop' into compile

commit dfdda6bd2d1e4a88e1ac26a52d1fc9ae3e9532c2
Merge: dd8ba76 578f2f6
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Sat Jan 27 12:57:32 2018 -0800

    Merge branch 'develop' of https://github.com/stanford-ppl/argon into arria10

commit 578f2f6d0981f31e40d3e29fd5b6f8c4b5473025
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Jan 23 19:55:41 2018 -0800

    Fix CSE across unrelated type casts

M	core/src/argon/core/cake/LayerStaging.scala
M	core/src/argon/lang/FixPt.scala
M	core/src/argon/lang/FltPt.scala
M	core/src/argon/nodes/FixPt.scala
M	core/src/argon/nodes/FltPt.scala

commit dd8ba760dd3df0330135feab4c9b9dc1d4f2a98b
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 22 21:48:07 2018 -0800

    pulled from argon

M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala

commit b9f22664690fe7492c188d2b7c99bbad14775c85
Merge: 27f3e3c f8911cb
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 22 21:47:15 2018 -0800

    Merge branch 'develop' of https://github.com/stanford-ppl/argon into arria10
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
commit b158eed378bb028a7ed0dbad439512de5b2636c6
Author: Matthew <mattfel@stanford.edu>
Date:   Thu Feb 1 11:09:05 2018 -0800

    latest regression branch

M	src/Regression.scala
```

# Test summary



Creation Time- 2018-02-01_11-51-44 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- tucson | Destination- london | Branch- compile | Spatial- f7a59 | Argon- 7ac8f | Virtualized- 1a5ad | Spatial-apps- b158e
