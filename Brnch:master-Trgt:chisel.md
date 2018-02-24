
Time elapsed: 55 minutes, 48 seconds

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
commit 8fa25e6824db0223c89cc72807556ea7b056c992
Merge: 890d098 8114d37
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 23:39:51 2018 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit 8114d37274f367e1a634f94252f2b7f4176b75e1
Merge: 038e32e eb2468e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 23:39:29 2018 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit eb2468ea3c16fca6c128090b2dc0c435a7da5f7b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 17:54:56 2018 -0800

    auto merge

M	apps

commit 038e32e2a50393eb147eb84cf8a47d343db0d4ac
Merge: 05d1fba cd84076
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 17:13:24 2018 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit cd84076dc52f1893e075610695c297217cd0df35
Merge: 667e6ca aad905a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 16:32:16 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit aad905ae9a8fccd44cdd084c900cbafedb81df81
Merge: 0a2931f 373d192
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 16:31:51 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 373d192ec7571324645f37f2311b0effeb6c274d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 16:31:39 2018 -0800

    clean refactor errors in kmeans and more tweaking of reset signals on board

M	apps
M	argon
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/cppgen/fringeZCU/FringeContextZCU.h
M	spatial/core/resources/cppgen/fringeZCU/ZCUUtils.h
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSpatial.scala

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

commit 05d1fbac7f21456ac40fc888ae0c7814e935ee31
Merge: 508386c 6f59ae4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 22 13:56:53 2018 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit 6f59ae4ae90fd55635ed05b9ce669890adc65e59
Merge: 8f520a3 b9787ee
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 22 13:56:19 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit b9787ee512ce1dbf507d4e03ed2d6763fb6e08c8
Merge: 78bdb72 cd36a50
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 22 13:55:56 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit cd36a50e4f6a7336427d97ac753da8fbce6bfe5f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 22 13:39:30 2018 -0800

    fix bug #259 and make InOutArg test this. Add reset to accel and set commandReg == 2 as soft reset. Fix Issue with multiple args with the exact same name and use ParFifoLoad to test this

M	apps
M	argon
M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeArria10/FringeArria10.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeDE1SoC.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeZCU/FringeContextZCU.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSpatial.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStateMachine.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenDRAM.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenReg.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenSRAM.scala

commit 78bdb72867eff854939e4a5d402f172181a56a6a
Merge: fdd65a4 224702f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 20:29:02 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 224702fe77a5b3cde0e770c201a4113ce29c0faf
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 20:28:54 2018 -0800

    break critical paths on reset signals in outer controllers and fix variablecounter codegen to be leaner

M	spatial/core/resources/chiselgen/template-level/templates/Metapipe.scala
M	spatial/core/resources/chiselgen/template-level/templates/Sequential.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 9e155c6d9312ebfa42ce425629ae5b12074ce0fb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 19:42:33 2018 -0800

    delete row in regression so spreadsheets don't get massive

M	utilities/gdocs.py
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
commit a8a2b2901c1de6c622e0296775ab0cc048cf7a17
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 23 17:54:10 2018 -0800

    remove double specialmath tests

M	src/Regression.scala
```

# Test summary



Creation Time- 2018-02-23_23-39-57 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- master | Spatial- 8fa25 | Argon- d04ed | Virtualized- 1a5ad | Spatial-apps- a8a2b
