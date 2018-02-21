
Time elapsed: 14 minutes, 0 seconds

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



## [Performance Results](https://docs.google.com/spreadsheets/d/1eAVNnz2170dgAiSywvYeeip6c4Yw6MrPTXxYkJYbHWo) 


# Pass Comments:


# Commits


Spatial commit
```
commit 890d09833fb9997c58a6c6b73cffe61b3d030507
Merge: 1c7f2b3 508386c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 19:41:28 2018 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit 508386cc9bb6586dbe53128c6b3d484c38e68035
Merge: fb3cb00 8f520a3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 19:41:07 2018 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit 8f520a32c2a5fdd4096bc6dfa2f7559ca866fbfc
Merge: e1355ef fdd65a4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 19:40:21 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit fdd65a48d55b9e001d64d52957df535df33f29d8
Merge: bb995b9 9436612
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 19:39:59 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 943661287dc43cb74cba98f84d2193f69e61895d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 19:39:26 2018 -0800

    get build-specific hashes in scrape.sh

M	spatial/core/resources/chiselgen/app-level/scripts/scrape.sh

commit 9a0bd2d36bbfb2fe439b283923b5671465403960
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 18:08:05 2018 -0800

    change zcu102 to holodeck-zcu102 to be consistent

M	spatial/core/resources/chiselgen/app-level/scripts/scrape.sh

commit 18f4d3082a7e91ccac240c61b3a25709fb7b8033
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 18:04:58 2018 -0800

    fix scrambled args in FifoStackFSM (numArgIns = 0 was wrong on zynq and zcu

M	apps
M	argon
M	spatial/core/resources/cppgen/fringeZCU/FringeContextZCU.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
```

Argon commit
```
commit dfc41a7ff993042f436ad569c59b0d4023416815
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 18:04:24 2018 -0800

    fix float -> uint on arm issues

M	core/src/argon/codegen/cppgen/CppGenArrayExt.scala
M	core/src/argon/codegen/cppgen/CppGenFixPt.scala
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
commit 3cb6c46d109d93cc87c069e7c92c93eb0bc10fd1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 20 18:03:40 2018 -0800

    add svrg to regression

M	src/Regression.scala
M	src/Training.scala
```

# Test summary



Creation Time- 2018-02-20_19-41-34 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- master | Spatial- 890d0 | Argon- dfc41 | Virtualized- 1a5ad | Spatial-apps- 3cb6c
