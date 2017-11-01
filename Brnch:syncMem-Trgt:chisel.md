
Time elapsed: 60 minutes, 44 seconds

Flags: --syncMem --multifile=4 --synth

Results
-------



### Unit

Chisel.Unit.ArbitraryLambda: **Pass**  
Chisel.Unit.BasicCondFSM: **Pass**  
Chisel.Unit.BasicFSM: **Pass**  
Chisel.Unit.BlockReduce1D: **Pass**  
Chisel.Unit.BlockReduce2D: **Pass**  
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
Chisel.Unit.Tensor3D: **Pass**  
Chisel.Unit.Tensor4D: **Pass**  
Chisel.Unit.Tensor5D: **Pass**  
Chisel.Unit.UnalignedFifoLoad: **Pass**  
Chisel.Unit.UnalignedLd: **Pass**  
Chisel.Unit.UniqueParallelLoad: **Pass**  

### Dense

Chisel.Dense.AES: **Pass**  
Chisel.Dense.BasicBLAS: **Pass**  
Chisel.Dense.BTC: **Pass**  
Chisel.Dense.Convolution_FPGA: **Pass**  
Chisel.Dense.Convolutions: **Pass**  
Chisel.Dense.Differentiator: **Pass**  
Chisel.Dense.DotProduct: **Pass**  
Chisel.Dense.EdgeDetector: **Pass**  
Chisel.Dense.FFT_Strided: **Pass**  
Chisel.Dense.FFT_Transpose: **Pass**  
Chisel.Dense.GDA: **Pass**  
Chisel.Dense.GEMM_Blocked: **Pass**  
Chisel.Dense.GEMM_NCubed: **Pass**  
Chisel.Dense.Gibbs_Ising2D: **Pass**  
Chisel.Dense.JPEG_Decompress: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.JPEG_Markers: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.Kmeans: **Pass**  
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
Chisel.Dense.SYRK_col: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.TPCHQ6: **Pass**  
Chisel.Dense.TRSM: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.Viterbi: **Pass**  

### Sparse

Chisel.Sparse.BFS_Bulk: **Pass**  
Chisel.Sparse.BFS_Queue: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Sparse.PageRank_Bulk: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  

### Fixme

Chisel.Fixme.Backprop: **Pass**  
Chisel.Fixme.GatherStore: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.KMP: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 1800 seconds  
Chisel.Fixme.PageRank: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.ScatterGather: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.SPMV_CRS: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.SPMV_ELL: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_syncMem_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit c06847bd5b6c7d3336779bca63329e1018bfceb4
Merge: ed8fd30 afa23f6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 1 10:39:19 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit afa23f6d0737f34037c997f0c3ad5a43d3fe93f9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 1 10:38:55 2017 -0700

    fix numiter missing delays and change things for zynq

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 681c88002f5ccdb9e7f0e6ee4d2d914ae58bd82a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 31 13:54:05 2017 -0700

    fix tdelta bug for synth regression

M	bin/tid.py

commit 9f58fbcd2cf5568e29894ee1a0b06cdfbfaa958d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 31 13:33:54 2017 -0700

    fix hanging zcu issue because axi bridge was not created in FringeZynq.scala

M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala

commit e70480a5b7e99202a48164b98e5f1e84aeb133cd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 31 12:23:08 2017 -0700

    make zynq synth faster

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/vivado.tcl

commit d3d7af64013204a4600c391d17fcf66f00a302c6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 30 14:08:32 2017 -0700

    fix issues

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/vivado.tcl

commit 21b216465e9d25354fc2842c7428b1a71539e283
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 30 12:06:06 2017 -0700

     add apps, not sure what is new

M	apps

commit 5aa1b24abc52b5fc4e39657a06bea22c3c8641a9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 30 12:05:32 2017 -0700

    zcu development and fix retime_released not actually breaking critical path

M	argon
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/vivado.tcl
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 3271612ab9d05d1bcec9ab0c694483dc0e69315b
Author: Matt Feldman <matt@pilot.ai>
Date:   Sun Oct 29 18:16:56 2017 -0700

    zcu integration

M	argon
M	spatial/core/resources/chiselgen/app-level/Makefile
A	spatial/core/resources/chiselgen/app-level/zcu.mk
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit c6e02dd70cbcb4b00d955ddca6dd2e1dab2f8b41
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 27 23:44:48 2017 -0700

    dumb mistake

M	bin/tid.py
```

Argon commit
```
commit afc25d36650f8cd46c43ad800e0e1b487c25f629
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 30 12:05:02 2017 -0700

    fix zcu bug

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala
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
commit 479e973df710c4c89769b61ea5fef9c0a062e7d7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 27 15:23:03 2017 -0700

    increase zynq timeout

M	src/Regression.scala
```

# Test summary



Creation Time- 2017-11-01_10-41-36 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- syncMem | Spatial- c0684 | Argon- afc25 | Virtualized- 1a5ad | Spatial-apps- 479e9
