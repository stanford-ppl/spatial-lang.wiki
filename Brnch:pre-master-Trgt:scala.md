
Time elapsed: 17 minutes, 15 seconds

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
commit 8971b9473d116e954f08ada916898e43988e2cdb
Merge: 3df978f 0db74db
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 09:50:37 2017 -0800

    automerge

commit 0db74db956c99a027dbb68b1bbf8ae43b4159e39
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 09:08:31 2017 -0800

    minor changes to reg

M	spatial/core/resources/chiselgen/app-level/report.py
M	spatial/core/resources/chiselgen/app-level/scrape.sh
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h

commit de1a57b833b2ff530ce183a803208161b5969cdc
Author: Matt Feldman <matt@pilot.ai>
Date:   Tue Nov 21 14:57:53 2017 -0800

    udpate regression scala

M	apps

commit 8cd7ee1ed60f102c929689d99c14266417eb0cd7
Author: Matt Feldman <matt@pilot.ai>
Date:   Tue Nov 21 14:52:21 2017 -0800

    add runtime regression to zynq

M	argon
A	spatial/core/resources/chiselgen/app-level/report.py
M	spatial/core/resources/chiselgen/app-level/scrape.py
M	spatial/core/resources/chiselgen/app-level/scrape.sh

commit 383e3ff819c5f6a3c3f0b2737326bd2a7778842e
Author: Matt Feldman <matt@pilot.ai>
Date:   Fri Nov 17 15:03:50 2017 -0800

     fix booboo, forgot to overwrite 99M in zcu

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/vivado.tcl

commit 3178a74039fa2bf65ab9d49c874508cb1dbe4e47
Author: Matt Feldman <matt@pilot.ai>
Date:   Fri Nov 17 14:50:55 2017 -0800

    fix zcu things, programmatic clock rates, scrape zcu

M	spatial/core/resources/chiselgen/app-level/scrape.py
M	spatial/core/resources/chiselgen/app-level/scrape.sh
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/vivado.tcl
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
```

Argon commit
```
commit b2630a9b244d959ebaaca57e54da94a5139c6951
Merge: 7d0dc4d 0f76530
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 09:49:26 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 0f7653097837ef9ec8acab888b2a815f7e5518af
Author: Matt Feldman <matt@pilot.ai>
Date:   Tue Nov 21 14:51:20 2017 -0800

    add report.py for zynq regression

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit bcf7bcfdbe9b37a6583e8a31c99949fc56c237b9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 20 22:30:28 2017 -0800

    string impl

M	core/src/argon/codegen/chiselgen/ChiselGenString.scala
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
commit 292dbe595de39aee69190be57c333982de5d76f5
Merge: 2e196f1 d8c8817
Author: Matt Feldman <matt@pilot.ai>
Date:   Tue Nov 21 14:57:28 2017 -0800

    Merge branch 'regression' of https://github.com/stanford-ppl/spatial-apps into regression

commit d8c8817a948c65b4a385dd5650caa8195662c6d6
Merge: 8c676b2 163e970
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Mon Nov 13 18:35:58 2017 -0800

    Merge branch 'regression' of github.com:stanford-ppl/spatial-apps into regression

commit 8c676b2e30c240ad4fad0eddf61fab871ca02fa1
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Mon Nov 13 18:35:54 2017 -0800

    Banking tests

A	src/BankingTests.scala
```

# Test summary



Creation Time- 2017-11-22_09-53-42 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- pre-master | Spatial- 8971b | Argon- b2630 | Virtualized- 1a5ad | Spatial-apps- 292db
