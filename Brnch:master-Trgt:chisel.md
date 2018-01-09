
Time elapsed: 69 minutes, 45 seconds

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

Chisel.Dense.AES: **Pass**  
Chisel.Dense.BasicBLAS: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /home/mattfel/regression/testdir-master.2018-01-08_20-53-09.chisel.all/spatial-lang/logs/Chisel/Dense/BasicBLAS/make.log  
Chisel.Dense.BTC: **Pass**  
Chisel.Dense.Convolution_FPGA: **Pass**  
Chisel.Dense.Convolutions: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /home/mattfel/regression/testdir-master.2018-01-08_20-53-09.chisel.all/spatial-lang/logs/Chisel/Dense/Convolutions/make.log  
Chisel.Dense.Differentiator: **Pass**  
Chisel.Dense.DotProduct: **Pass**  
Chisel.Dense.EdgeDetector: **Pass**  
Chisel.Dense.FFT_Strided: **Pass**  
Chisel.Dense.FFT_Transpose: **Pass**  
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
Chisel.Dense.SW: **Pass**  
Chisel.Dense.SYRK_col: **Pass**  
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
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 2000 seconds  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/1eAVNnz2170dgAiSywvYeeip6c4Yw6MrPTXxYkJYbHWo) 


# Pass Comments:


# Commits


Spatial commit
```
commit 7b0dfad614a8212970b36645ba2f1626bd49485c
Merge: 363705e cf227b6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 20:53:04 2018 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit cf227b6ddf5dfb9d4d3c0cb53f42edebe8ec391c
Merge: f79294e 6ef3a64
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 20:02:43 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 6ef3a642aec6a1d56293aa6fda5bea52bbfbba8b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 19:58:55 2018 -0800

    fix typo

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 91c3939a76973a260446f9724462a7380b05f6b1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 19:38:47 2018 -0800

    fix argout laziness in cpp and remove the clock converter and bit slice streamId properly

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGToAXI4Bridge.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextAWS.h
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeDE1SoC/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeDE1SoC/FringeContextDE1SoC.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextXSIM.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala

commit c2f11671fdebd160478b7ad20f5a6776328dfa34
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 17:30:12 2018 -0800

    bypass clock converter

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 20393858b6b35ef0364a747a8eff3e724593049e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 17:12:01 2018 -0800

    more quick fixes

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit d9446756cfe9a1945b8d0b0a78a0052636f8704f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 16:57:28 2018 -0800

    delete lines that weren't supposed to be in the MAGA core

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala

commit 7e67da5829316534a623ead3a2e8f80302478e79
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 16:54:06 2018 -0800

    hopefully break critical path on sobel by adding reg to global reset

M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 91ec8214c033c3537c4a4ca80b7fc1bbe42b3b30
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 15:59:42 2018 -0800

    update debugging stuff

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit b16dc03a42e829b73a42f02b0b72fd898ca9dc53
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 13:31:21 2018 -0800

    fix broken debug signal connection and add some debug regs

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 2e334ef7a15d151ad1b60fde75d086bce2f3e6f4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 12:32:33 2018 -0800

    add top intefrace probe

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 2e0a3d013dc168f37a978b872ad94d3970d05b8e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 11:48:19 2018 -0800

    full loopback of axi debug signals

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/axi4/Bundles.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 84e2634bee750707a457a1b18212dabe1f135308
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Jan 7 18:35:48 2018 -0800

    wire up loopback signals for debugging axi

M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 4abe6236fc9ca252d62dab9e16c8e07c504ebb5a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Jan 6 18:46:09 2018 -0800

    more debug reg tweaks

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala

commit d38cc3e0b32733e51ff19fc85467264d091fc8fb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Jan 6 18:38:47 2018 -0800

    fix typo

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala

commit 5c22cbbad7780a463b1d07608db665f7c8979aeb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Jan 6 18:38:07 2018 -0800

    more tweaks to debugregs

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala

commit 29896d49ea03987ba7d14c814bd67567e21122e0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Jan 6 17:54:54 2018 -0800

    make debug regs play nicely with instrumentation

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextAWS.h
M	spatial/core/resources/cppgen/fringeDE1SoC/FringeContextDE1SoC.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextXSIM.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala
```

Argon commit
```
commit 1aa7430c6218e833d3e135f7045be1a140c9c87b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 15:46:20 2018 -0800

    remove antiDepsOf because there is already depsOf

M	core/src/argon/core/Effects.scala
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
commit f0ad42dbd72382e522b74546efbdf10ff438c49e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 22:48:31 2018 -0800

    make gda compile faster

M	src/Classics.scala
```

# Test summary



Creation Time- 2018-01-08_20-53-09 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- master | Spatial- 7b0df | Argon- 1aa74 | Virtualized- 1a5ad | Spatial-apps- f0ad4
