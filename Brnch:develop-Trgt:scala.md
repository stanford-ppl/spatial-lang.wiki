
Time elapsed: 22 minutes, 17 seconds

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



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_develop_Backend_scala.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit 9339ac047fafe6f76744bd402e268609c4560714
Merge: e52499e ae069fd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 9 00:51:58 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit ae069fda88006b598dc1cd7187d12c72aefe84c4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 9 00:45:45 2017 -0800

    updates

M	bin/synth_regression.sh
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/src/spatial/stdlib/Convolution.scala
```

Argon commit
```
commit e9811d4673ceec583d1636b9b2d896cb8a971523
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 19:13:22 2017 -0800

    add printer

M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala
M	core/src/argon/core/Config.scala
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
commit 6239232d32da8406b63d285251384876b6742f47
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 8 14:38:41 2017 -0800

    fix sort radix check

M	src/MachSuite.scala
```

# Test summary



Creation Time- 2017-11-09_00-52-02 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- develop | Spatial- 9339a | Argon- e9811 | Virtualized- 1a5ad | Spatial-apps- 62392
