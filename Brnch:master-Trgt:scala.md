
Time elapsed: 12 minutes, 9 seconds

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



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_scala.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit 2d6ed37519da39d67a245742b5a23e938cf53de6
Merge: 3101da4 4f11626
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 2 15:20:15 2017 -0700

    merge

commit 4f116265fcd079de99dc8d076dbc90023f5f92b7
Merge: b870f34 3df6a17
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 2 12:59:13 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit 3df6a17b76e2d478b3536a196753e8609d3c758d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 2 12:58:55 2017 -0700

    update resources

M	spatial/core/resources/files_list

commit b870f34173382c79e0ee9decbf65fb9d9afe9763
Merge: c06847b 534d65b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 2 12:57:55 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit 534d65b48b671752b09a9aff207101e3bc82cac5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 2 12:56:31 2017 -0700

    whoops forgot that mul, div, mod latencies are already embedded in the ops

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 068b9379fb1edca2dc9d0066d0c5f28768d9ceb6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 2 12:27:13 2017 -0700

    make utils delays 0 if retime is off

M	bin/tid.py
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 45c5dbde537527c7dd78d036191cac523c42c6ec
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 1 23:32:05 2017 -0700

    lower timeout and safer regfile enable checks

M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h

commit 678c158b10a64a95d3eb5a6366f179b5547a007c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 1 23:03:44 2017 -0700

    do beter timeout

M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h

commit 7b4693b1f6c0643929a06103295d50ffffbd3818
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 1 23:00:49 2017 -0700

    add zyn timeout

M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h

commit c7a07be01736a0c8dbe9384845cc58099aef3ee3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 1 19:14:12 2017 -0700

    make both backends 32 bit addr

M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala

commit 8092454f11ee900508fd9b76d9ca45cd65f1437a
Merge: ead21bf e585b60
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 1 15:56:16 2017 -0700

    Merge branch 'fpga' of github.com:stanford-ppl/spatial-lang into fpga

commit ead21bfa819aa53c9d7230bce313e4c985718cf1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 1 15:56:10 2017 -0700

    argon trubble, 40 bit cu change

M	argon
M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala

commit e585b606a89aea5f17dfaa22287cfa225f28c4fd
Author: Matt Feldman <matt@pilot.ai>
Date:   Wed Nov 1 13:50:16 2017 -0700

    fix aws parsing and add zcu in fringeglobals

M	spatial/core/resources/chiselgen/app-level/scrape.sh
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeGlobals.scala

commit c49fd0ffaebcb1266a33664835d3d41f22cff0b2
Author: Matt Feldman <matt@pilot.ai>
Date:   Wed Nov 1 12:56:15 2017 -0700

    fix bigIP set for zcu

M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeGlobals.scala
```

Argon commit
```
commit 0cd8d8ddebaac3977d5e970865d99ad9b562d4aa
Merge: 5269b48 4b0464a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 2 15:19:49 2017 -0700

    Merge remote-tracking branch 'origin/pre-master'

commit 4b0464ad490972d817f31fa64c8456933e160865
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 1 15:55:20 2017 -0700

    git trubbles

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 3beedbd451226158a9ceea50ed2feb2cad3c7370
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 1 15:54:33 2017 -0700

    Revert "fix zcu bug"
    
    This reverts commit afc25d36650f8cd46c43ad800e0e1b487c25f629.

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



Creation Time- 2017-11-02_15-20-29 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- master | Spatial- 2d6ed | Argon- 0cd8d | Virtualized- 1a5ad | Spatial-apps- 479e9
