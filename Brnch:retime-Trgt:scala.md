
Time elapsed: 14 minutes, 6 seconds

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
Scala.Unit.DotProductFSM: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-retime.2018-02-02_16-56-01.scala.all/spatial-lang/logs/Scala/Unit/DotProductFSM/run.log  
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
Scala.Dense.Gibbs_Ising2D: **Pass**  
Scala.Dense.JPEG_Decompress: **Pass**  
Scala.Dense.JPEG_Markers: **Pass**  
Scala.Dense.Kmeans: **Pass**  
Scala.Dense.KMP: **Pass**  
Scala.Dense.MatMult_inner: **Pass**  
Scala.Dense.MatMult_outer: **Pass**  
Scala.Dense.MD_Grid: **Pass**  
Scala.Dense.MD_KNN: **Pass**  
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
Scala.Dense.SW: **Pass**  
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
Scala.Sparse.SPMV_CRS: **Pass**  
Scala.Sparse.SPMV_ELL: **Pass**  

### Fixme

Scala.Fixme.Backprop: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Scala.Fixme.SPMV_DumbPack: **Pass**  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/1glAFF586AuSqDxemwGD208yajf9WBqQUTrwctgsW--A) 


# Pass Comments:


# Commits


Spatial commit
```
commit f984a2206b99d836b1e8cec4f491edf56ea09041
Merge: 163b8fd e6a5320
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 2 16:55:56 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit e6a53206ce0fd1be1da66a5630b3632d11715dd6
Merge: 2acd0e6 9d653f0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 2 16:55:37 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 9d653f06735704aa5df97804fbccc4ce9f7cb7fc
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 2 16:55:20 2018 -0800

    change mb to kb

M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextAWS.h
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextXSIM.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h

commit e4b4b939a7794f6482d1966881205fb606ee4d93
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 2 16:52:55 2018 -0800

    fix vcs flushcache and function call to flushcash in cpp

M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala

commit 813d65504361f12a4ade9e6aa94b566d8f43e6e5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 2 16:47:38 2018 -0800

    add flushCache explicit before and after execution and remove it from memcpy

M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextAWS.h
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeDE1SoC/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeDE1SoC/FringeContextDE1SoC.h
M	spatial/core/resources/cppgen/fringeSW/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeSW/FringeContextSim.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextXSIM.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala

commit e010294c0e3e25d135f1f9023945c5c47ed94a86
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 2 15:39:30 2018 -0800

    align memcpy

M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
```

Argon commit
```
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

commit ce91373df000c88b96f3cdaacd13825f02161683
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 22 19:52:20 2018 -0800

    add asic back in

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit c1e6932c7f1dcc943f58a876402a3ba534f94f6e
Merge: f8911cb 27f3e3c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 22 19:48:19 2018 -0800

    Merge remote-tracking branch 'origin/arria10' into fpga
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
commit 482cf7e8d89c3a9fac3de93eb698e0f1246a1ff0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 30 15:55:41 2018 -0800

    multiplexed lb testing

M	src/UnitTests.scala
```

# Test summary



Creation Time- 2018-02-02_16-56-01 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- retime | Spatial- f984a | Argon- dfdda | Virtualized- 1a5ad | Spatial-apps- 482cf
