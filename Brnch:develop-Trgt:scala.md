
Time elapsed: 44 minutes, 25 seconds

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
Scala.Dense.SW: **Pass**  
Scala.Dense.SYRK_col: **Pass**  
Scala.Dense.Tensor3D: **Pass**  
Scala.Dense.Tensor4D: **Pass**  
Scala.Dense.Tensor5D: **Pass**  
Scala.Dense.TPCHQ6: **Pass**  
Scala.Dense.TRSM: **Pass**  
Scala.Dense.Viterbi: **Pass**  

### Sparse


### Fixme

Scala.Fixme.Backprop: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Scala.Fixme.BFS_Bulk: **Pass**  
Scala.Fixme.BFS_Queue: **Pass**  
Scala.Fixme.GatherStore: **Pass**  
Scala.Fixme.PageRank_Bulk: **Pass**  
Scala.Fixme.PageRank: **Pass**  
Scala.Fixme.ScatterGather: **Pass**  
Scala.Fixme.SPMV_CRS: **Pass**  
Scala.Fixme.SPMV_DumbPack: **Pass**  
Scala.Fixme.SPMV_ELL: **Pass**  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/13GW9IDtg0EFLYEERnAVMq4cGM7EKg2NXF4VsQrUp0iw) 


# Pass Comments:


# Commits


Spatial commit
```
commit 9c75d9707ba187ba9babbda69f5094d15965a481
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 12 10:53:29 2018 -0800

    fix ready delay line holder issues and explicitly add DLI to fringestore

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
```

Argon commit
```
commit 9a522c84a60535b475e9f9e485247b75856d9f89
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Feb 10 14:26:33 2018 -0800

    fix simulation wrong v and w for app

M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala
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
commit 9e288c18da28206fed6f0bd72863e9fc6ee0ae8a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Feb 11 12:27:36 2018 -0800

    move spares to fixme

M	src/Regression.scala
```

# Test summary



Creation Time- 2018-02-12_10-53-54 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- develop | Spatial- 9c75d | Argon- 9a522 | Virtualized- 1a5ad | Spatial-apps- 9e288
