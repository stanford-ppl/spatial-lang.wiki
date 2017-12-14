
Time elapsed: 19 minutes, 59 seconds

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
Scala.Unit.IndirectLoad: **Pass**  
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
Scala.Unit.StridedLoad: **Pass**  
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
Scala.Dense.SYRK_col: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /home/mattfel/regression/testdir-pre-master.2017-12-13_21-21-32.scala.all/spatial-lang/logs/Scala/Dense/SYRK_col/make.log  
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
Scala.Fixme.KMP: **Pass**  
Scala.Fixme.SPMV_DumbPack: **Pass**  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/1suh5eJcIRCmpTnEbyhGC1vnuFOmie-7saovvGH-gv-s) 


# Pass Comments:


# Commits


Spatial commit
```
commit 9f2b87f3bfa5f9fcab863ddc949b56a7a6a2d17f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 13 17:29:33 2017 -0800

    try to break up new resetter critical path in some apps

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
```

Argon commit
```
commit 51a2f49a3a1ba4d0a37350057ffc8231f50e3929
Merge: 7dfde62 4348e43
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 20:33:35 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 4348e43dc750e14382089309b6e59fe86a7e525b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 18:16:08 2017 -0800

    rever asic dep

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 14c0a89b0dd8c896113760d06d812e6b8a8db9c2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 17:54:20 2017 -0800

    add regression performance filesz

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
commit d3ef4bfaeaa0be7e1fcfc0669b40e22f01298152
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 17:54:01 2017 -0800

    make regression track performance

M	src/Regression.scala
```

# Test summary



Creation Time- 2017-12-13_21-21-32 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- pre-master | Spatial- 9f2b8 | Argon- 51a2f | Virtualized- 1a5ad | Spatial-apps- d3ef4
