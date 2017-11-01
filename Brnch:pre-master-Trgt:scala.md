
Time elapsed: 11 minutes, 49 seconds

Flags: --sim

Results
-------



### Unit

Scala.Unit.ArbitraryLambda: **Pass**  
Scala.Unit.BasicCondFSM: **Pass**  
Scala.Unit.BasicFSM: **Pass**  
Scala.Unit.BlockReduce1D: **Pass**  
Scala.Unit.BlockReduce2D: **Pass**  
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
Scala.Unit.ParFifoLoad: **Pass**  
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
Scala.Sparse.PageRank_Bulk: **Pass**  

### Fixme

Scala.Fixme.Backprop: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Scala.Fixme.GatherStore: **Pass**  
Scala.Fixme.KMP: **Pass**  
Scala.Fixme.PageRank: **Pass**  
Scala.Fixme.ScatterGather: **Pass**  
Scala.Fixme.SPMV_CRS: **Pass**  
Scala.Fixme.SPMV_DumbPack: **Pass**  
Scala.Fixme.SPMV_ELL: **Pass**  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_pre-master_Backend_scala.csv) 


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



Creation Time- 2017-11-01_10-42-02 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- pre-master | Spatial- c0684 | Argon- afc25 | Virtualized- 1a5ad | Spatial-apps- 479e9
