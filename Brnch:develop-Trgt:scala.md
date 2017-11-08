
Time elapsed: 12 minutes, 10 seconds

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
Scala.Dense.Sort_Radix: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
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
commit c795e09e57e5c8af38741233a73143b7c66d3b52
Merge: f584a27 a6080e2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 20:30:01 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit a6080e26416241e49951c29e3f6c5189762763c3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 20:29:02 2017 -0800

    add note to treegen

M	spatial/core/src/spatial/analysis/TreeGenSpatial.scala

commit 3a7b801270d9994f800b5d32f19bd4676738ac43
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 20:28:28 2017 -0800

    add note to treegen

M	spatial/core/src/spatial/analysis/TreeGenSpatial.scala

commit 9f3ce1673a6c6f68a22eb0d9ff9e9dce6554e21e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 19:47:40 2017 -0800

    add slice to wrong target..

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/vivado.tcl

commit a71440989f9886e1b727022ebb18edc49838e877
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 19:14:23 2017 -0800

    treegen update, slice register for retime on zynq, config printer, merge update

M	argon
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/vivado.tcl
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
M	spatial/core/src/spatial/SpatialConfig.scala
M	spatial/core/src/spatial/analysis/TreeGenSpatial.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/transform/PipeMergerTransformer.scala

commit 0d20277491244b1b00a85f225d626819c2c07901
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 17:00:01 2017 -0800

    insert axi slice to meet timing

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 3c186205012e11ae03811927f61e776cc0a141e9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 15:38:07 2017 -0800

    add gold ot sort

M	apps

commit c576866ddf6c69a9f7aeff2c59089f8ed42228d1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 15:25:16 2017 -0800

    portablify reg apps

M	apps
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
commit 969f94a6f51546445d41cb44e1503648890b9e12
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 15:38:00 2017 -0800

    add gold to sort

A	data/sort/sort_gold.csv
```

# Test summary



Creation Time- 2017-11-07_20-30-07 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- develop | Spatial- c795e | Argon- e9811 | Virtualized- 1a5ad | Spatial-apps- 969f9
