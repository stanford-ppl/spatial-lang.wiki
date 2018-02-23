
Time elapsed: 60 minutes, 46 seconds

Flags: --retiming --tightCtrl --multifile=4 --synth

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
Chisel.Unit.InOutArg: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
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
Chisel.Dense.Kmeans: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: argon.GenerationFailedException: Don't know how to generate node BuildHashMap(x6312,Block((x6312,b183) => x6961),Block((x6961) => x6976),Block((x6961) => x6961),Block((b184,b185) => x221),(b184,b185),b183)  
↳&nbsp;&nbsp;&nbsp;&nbsp;Don't know how to generate node BuildHashMap(x6312,Block((x6312,b183) => x6961),Block((x6961) => x6976),Block((x6961) => x6961),Block((b184,b185) => x221),(b184,b185),b183)  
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
Chisel.Dense.SpecialMath: **Pass**  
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



Creation Time- 2018-02-23_12-35-46 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- retime | Spatial- 667e6 | Argon- 5bdc7 | Virtualized- 1a5ad | Spatial-apps- d7862
