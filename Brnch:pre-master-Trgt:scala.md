
Time elapsed: 14 minutes, 34 seconds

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
Scala.Dense.Stencil2D: **Pass**  
Scala.Dense.Stencil3D: **Pass**  
Scala.Dense.SVRG: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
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



## [Performance Results](https://docs.google.com/spreadsheets/d/18lj4_mBza_908JU0K2II8d6jPhV57KktGaI27h_R1-s) 


# Pass Comments:


# Commits


Spatial commit
```
commit 3e71b980eb1ef1abbc5f4a080184b345b2fc9c88
Merge: d5aa994 01fb7a0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 27 09:56:33 2018 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit 01fb7a0107a2cf597264d41099c8e8cb54b741f2
Merge: 12f9de3 4bfc522
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 27 09:56:13 2018 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit 4bfc5227d7619b11d230503b15290b22e188cd7e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 27 09:55:08 2018 -0800

    fix wrong quote

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 2ab86172cccf1bf807dcb30c8f5d4863cd22cd89
Merge: 86c3a79 3addf50
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 27 09:53:58 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 3addf50eeb37ec6f71b56423aec9f5e4d651d036
Merge: 830ae83 86b262e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 27 09:53:39 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit 86b262ef2b673d136449594fabc1d9194933d006
Merge: 3305223 f7da90e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 27 09:53:22 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit f7da90e1e63071c767e88d7f22fa1555bfd394bb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 27 09:53:01 2018 -0800

    fix retime of length double in counter logic

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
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
commit 74f2c6961d2463e36e35ff2037765075e9584565
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 26 18:57:26 2018 -0800

    make spechialmath a little harder to pass

M	src/Regression.scala
M	src/Training.scala
M	src/UnitTests.scala
```

# Test summary



Creation Time- 2018-02-27_10-26-48 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- pre-master | Spatial- 3e71b | Argon- d04ed | Virtualized- 1a5ad | Spatial-apps- 74f2c
