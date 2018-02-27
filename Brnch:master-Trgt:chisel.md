
Time elapsed: 60 minutes, 13 seconds

Flags: --multifile=4 --synth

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
Chisel.Unit.LittleTypeTest: **Pass**  
Chisel.Unit.LUTTest: **Pass**  
Chisel.Unit.MaskedWrite: **Pass**  
Chisel.Unit.Memcpy2D: **Pass**  
Chisel.Unit.MemTest1D: **Pass**  
Chisel.Unit.MemTest2D: **Pass**  
Chisel.Unit.MixedIOTest: **Pass**  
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
Chisel.Unit.SmallTensorLoad: **Pass**  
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
Chisel.Unit.UnalignedTileLoadStore: **Pass**  
Chisel.Unit.UniqueParallelLoad: **Pass**  

### Dense

Chisel.Dense.AES: **Pass**  
Chisel.Dense.BlockReduce1D: **Pass**  
Chisel.Dense.BTC: **Pass**  
Chisel.Dense.Convolution_FPGA: **Pass**  
Chisel.Dense.Differentiator: **Pass**  
Chisel.Dense.DotProduct: **Pass**  
Chisel.Dense.EdgeDetector: **Pass**  
Chisel.Dense.FFT_Strided: **Pass**  
Chisel.Dense.FFT_Transpose: **Pass**  
Chisel.Dense.FixPtMem: **Pass**  
Chisel.Dense.FloatBasics: **Pass**  
Chisel.Dense.GDA: **Pass**  
Chisel.Dense.GEMM_Blocked: **Pass**  
Chisel.Dense.GEMM_NCubed: **Pass**  
Chisel.Dense.Gibbs_Ising2D: **Pass**  
Chisel.Dense.JPEG_Decompress: **Pass**  
Chisel.Dense.JPEG_Markers: **Pass**  
Chisel.Dense.Kmeans: **Pass**  
Chisel.Dense.KMP: **Pass**  
Chisel.Dense.MatMult_inner: **Pass**  
Chisel.Dense.MatMult_outer: **Pass**  
Chisel.Dense.MD_Grid: **Pass**  
Chisel.Dense.MD_KNN: **Pass**  
Chisel.Dense.MultiplexedWriteTest: **Pass**  
Chisel.Dense.Niter: **Pass**  
Chisel.Dense.NW: **Pass**  
Chisel.Dense.OuterProduct: **Pass**  
Chisel.Dense.SGD_minibatch: **Pass**  
Chisel.Dense.SGD: **Pass**  
Chisel.Dense.SHA1: **Pass**  
Chisel.Dense.SimpleRowStridedConv: **Pass**  
Chisel.Dense.Sobel: **Pass**  
Chisel.Dense.Sort_Merge: **Pass**  
Chisel.Dense.Sort_Radix: **Pass**  
Chisel.Dense.Stencil2D: **Pass**  
Chisel.Dense.Stencil3D: **Pass**  
Chisel.Dense.SVRG: **Pass**  
Chisel.Dense.SW: **Pass**  
Chisel.Dense.SYRK_col: **Pass**  
Chisel.Dense.Tensor3D: **Pass**  
Chisel.Dense.Tensor4D: **Pass**  
Chisel.Dense.Tensor5D: **Pass**  
Chisel.Dense.TPCHQ6: **Pass**  
Chisel.Dense.TRSM: **Pass**  
Chisel.Dense.Viterbi: **Pass**  

### Sparse

Chisel.Sparse.BFS_Bulk: **Pass**  
Chisel.Sparse.BFS_Queue: **Pass**  
Chisel.Sparse.GatherStore: **Pass**  
Chisel.Sparse.PageRank_Bulk: **Pass**  
Chisel.Sparse.PageRank: **Pass**  
Chisel.Sparse.ScatterGather: **Pass**  
Chisel.Sparse.SPMV_CRS: **Pass**  
Chisel.Sparse.SPMV_ELL: **Pass**  

### Fixme

Chisel.Fixme.Backprop: **Pass**  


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



Creation Time- 2018-02-26_18-59-43 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- master | Spatial- d380e | Argon- d04ed | Virtualized- 1a5ad | Spatial-apps- 74f2c
