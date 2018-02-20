
Time elapsed: 25 minutes, 42 seconds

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
Scala.Dense.SpecialMath: **Pass**  
Scala.Dense.Stencil2D: **Pass**  
Scala.Dense.Stencil3D: **Pass**  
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
commit 14484550dbfdf338e6e1a3deaf7daa7c60c2f5ce
Merge: 65d6092 c07de81
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 19 23:25:17 2018 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit c07de81347de813c0f878c73b50ff59c91e7793d
Merge: 64bbfdb 7ed12c7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 19 23:24:57 2018 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit 7ed12c7ab3aac2f6df5d787638d468da5389f759
Merge: 2e02817 6785ffb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 19 23:24:18 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit 6785ffb6e85ad6eaaddf80e74cb2631667a29e68
Merge: d13f1a1 0dcf421
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 19 23:24:08 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 0dcf42129bd373b695d0e97573bd6bbe2df55ebd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 19 23:23:57 2018 -0800

    fix zynq 64 bit register read (64 bit register write still tbd) and fix IO args on zynq

M	apps
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextAWS.h
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeZCU/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeZCU/FringeContextZCU.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
M	spatial/core/resources/cppgen/fringeZynq/ZynqAddressMap.h
M	spatial/core/src/spatial/codegen/cppgen/CppGenHostTransfer.scala
```

Argon commit
```
commit 6d3d2e24f37f6a2ac8ebd0cdb978c6aa2688e366
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 12 17:21:47 2018 -0800

    fix dumb mistake with 64 bit axi bus in zcu

M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala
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
commit cd0e5d899809d10a221637a7d61f337fad82da87
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 19 23:22:59 2018 -0800

    some test cleanup and refactoring

M	src/Classics.scala
A	src/Training.scala
M	src/UnitTests.scala
```

# Test summary



Creation Time- 2018-02-19_23-25-23 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- master | Spatial- 14484 | Argon- 6d3d2 | Virtualized- 1a5ad | Spatial-apps- cd0e5
