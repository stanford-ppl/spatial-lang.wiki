
Time elapsed: 21 minutes, 22 seconds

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



## [Performance Results](https://docs.google.com/spreadsheets/d/1glAFF586AuSqDxemwGD208yajf9WBqQUTrwctgsW--A) 


# Pass Comments:


# Commits


Spatial commit
```
commit 667e6caa1711eab2ef7310737e7cc2bed9a72a43
Merge: 6f59ae4 0a2931f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 12:35:40 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit 0a2931f778c0a0fc5903b9a63466a7ea4a5b8855
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 12:35:19 2018 -0800

    auto merge

M	apps

commit 968f2d5e1baec76801f4de2d02bcfc6900b22c94
Merge: 3b6083e 3a7558f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 12:35:18 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 3a7558f6ead049016cc648b231592560bcd810b2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 12:35:05 2018 -0800

    fix minor bugs and warnings and make attempts to thread reset signal through zynq and zcu

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FF.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala
M	spatial/core/resources/chiselgen/template-level/templates/Types.scala
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextAWS.h
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeZCU/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeZCU/FringeContextZCU.h
M	spatial/core/resources/cppgen/fringeZCU/ZCUAddressMap.h
M	spatial/core/resources/cppgen/fringeZCU/ZCUUtils.cpp
M	spatial/core/resources/cppgen/fringeZCU/ZCUUtils.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala

commit 3b6083ec946a75fc0228094bb6f8833bac13493a
Merge: b9787ee 4b1a71e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 22 14:07:15 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 4b1a71e55e5dca8955ffb1837fca5e41b01a477d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 22 14:07:00 2018 -0800

    refactor chiselgen from argon

M	argon
A	spatial/core/src/spatial/codegen/chiselgen/ChiselCodegen.scala
A	spatial/core/src/spatial/codegen/chiselgen/ChiselFileGen.scala
A	spatial/core/src/spatial/codegen/chiselgen/ChiselGenArray.scala
A	spatial/core/src/spatial/codegen/chiselgen/ChiselGenBoolean.scala
A	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFixPt.scala
A	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFltPt.scala
A	spatial/core/src/spatial/codegen/chiselgen/ChiselGenHashMap.scala
A	spatial/core/src/spatial/codegen/chiselgen/ChiselGenIfThenElse.scala
A	spatial/core/src/spatial/codegen/chiselgen/ChiselGenPrint.scala
A	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRange.scala
A	spatial/core/src/spatial/codegen/chiselgen/ChiselGenString.scala
A	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnit.scala
```

Argon commit
```
commit 5bdc7d70f834b9cdcc2c97a45e74d189ccd17f77
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 22 14:06:30 2018 -0800

    refactor chiselgen to spatial

D	core/src/argon/codegen/chiselgen/ChiselCodegen.scala
D	core/src/argon/codegen/chiselgen/ChiselFileGen.scala
D	core/src/argon/codegen/chiselgen/ChiselGenArray.scala
D	core/src/argon/codegen/chiselgen/ChiselGenBoolean.scala
D	core/src/argon/codegen/chiselgen/ChiselGenFixPt.scala
D	core/src/argon/codegen/chiselgen/ChiselGenFltPt.scala
D	core/src/argon/codegen/chiselgen/ChiselGenHashMap.scala
D	core/src/argon/codegen/chiselgen/ChiselGenIfThenElse.scala
D	core/src/argon/codegen/chiselgen/ChiselGenPrint.scala
D	core/src/argon/codegen/chiselgen/ChiselGenString.scala
D	core/src/argon/codegen/chiselgen/ChiselGenUnit.scala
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
commit d786219a73fa88b505982a56af516b17b20a9abb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 22 14:59:34 2018 -0800

    move SVRG to top and add some comments and DSE annotations

M	src/Training.scala
```

# Test summary



Creation Time- 2018-02-23_12-35-46 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- retime | Spatial- 667e6 | Argon- 5bdc7 | Virtualized- 1a5ad | Spatial-apps- d7862
