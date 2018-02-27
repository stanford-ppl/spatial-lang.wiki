
Time elapsed: 21 minutes, 27 seconds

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



## [Performance Results](https://docs.google.com/spreadsheets/d/1eAVNnz2170dgAiSywvYeeip6c4Yw6MrPTXxYkJYbHWo) 


# Pass Comments:


# Commits


Spatial commit
```
commit d380e3293182ed7472d79246715d0d4760b46ddf
Merge: 8fa25e6 2b19c25
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 26 18:59:37 2018 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit 2b19c25fae63821d1e1edaaf08985c6d10f2bf96
Merge: fa5f5d3 42d5fee
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 26 18:59:18 2018 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit 42d5fee15f56dba574037218ece798a35f04ca7b
Merge: e97f172 ff1f1f8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 26 18:59:00 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit ff1f1f8c2418a5206910707cedd9fc58b579ead3
Merge: d559e9c 5760c6d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 26 18:58:41 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit 5760c6dbfa421499af4424a3b36bff4946dee199
Merge: 3d5edcb 68d7174
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 26 18:58:23 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 68d71746b02c982f979c04fc2404d0280aff21d6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 26 18:58:06 2018 -0800

    fix retimed saturating rounding by delaying msb checks with the operation. Fix regression python sheet delete_rows interaction

M	apps
M	spatial/core/resources/chiselgen/template-level/templates/Types.scala
M	utilities/gdocs.py

commit dadca1c3dd174f2d51cc4b870db5435f16500e3a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 26 12:50:33 2018 -0800

    fix latency bug on special math nodes.  Fix reset command on zynq and zcu (turned out to be inverted reset getting sent back to ps over axi2regfile bridge). Add nondebugregs printer

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/AXI4LiteToRFBridge.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeZCU/FringeContextZCU.h
M	spatial/core/resources/cppgen/fringeZCU/ZCUAddressMap.h
M	spatial/core/resources/cppgen/fringeZCU/ZCUUtils.cpp
M	spatial/core/resources/models/StratixVLatency.csv
M	spatial/core/resources/models/UltraScalePlusLatency.csv
M	spatial/core/resources/models/ZynqLatency.csv
M	spatial/core/src/spatial/models/LatencyModel.scala

commit fa5f5d3b97240305cc8df2b48974658d67aaa174
Merge: 8114d37 e97f172
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Feb 24 20:58:23 2018 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit e97f172f29081e99d4253368b95f553a2d466c92
Merge: eb2468e d559e9c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Feb 24 11:29:05 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit d559e9cfef8d75661290839c2b87a6e6b9ddbe6f
Merge: cd84076 3d5edcb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 21:23:09 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit 3d5edcb2f1860a85e6b046ffdf8201e16f8eceb0
Merge: 644e309 b45a4ad
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 17:54:36 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit b45a4ad93ee31ccab8dc607bfd3e853c6e0210fa
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 17:54:20 2018 -0800

    remove double specialmath test'

M	apps

commit 644e309de43983a8f881931142618fac1ed23fc3
Merge: aad905a 5dae99e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 17:51:56 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 5dae99ee2da0ee8af8fb9519ab43cb7e161a7632
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 17:51:39 2018 -0800

    fix specialmath

M	apps
```

Argon commit
```
commit d04edf8049fc5eb102c2519e4f0c1f2ff67339dc
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 15:43:29 2018 -0800

    change saturating and unbiased ops to conform to scala op priorities

M	core/src/argon/emul/FixedPoint.scala
M	core/src/argon/lang/FixPt.scala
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
commit 74f2c6961d2463e36e35ff2037765075e9584565
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 26 18:57:26 2018 -0800

    make spechialmath a little harder to pass

M	src/Regression.scala
M	src/Training.scala
M	src/UnitTests.scala
```

# Test summary



Creation Time- 2018-02-26_18-59-43 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- master | Spatial- d380e | Argon- d04ed | Virtualized- 1a5ad | Spatial-apps- 74f2c
