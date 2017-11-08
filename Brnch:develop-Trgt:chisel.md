
Time elapsed: 22 minutes, 23 seconds

Flags: --multifile=5 --synth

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
Chisel.Dense.JPEG_Decompress: **Pass**  
Chisel.Dense.JPEG_Markers: **Pass**  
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
Chisel.Dense.Sort_Radix: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.Stencil2D: **Pass**  
Chisel.Dense.Stencil3D: **Pass**  
Chisel.Dense.SW: **Pass**  
Chisel.Dense.SYRK_col: **Pass**  
Chisel.Dense.TPCHQ6: **Pass**  
Chisel.Dense.TRSM: **Pass**  
Chisel.Dense.Viterbi: **Pass**  

### Sparse

Chisel.Sparse.BFS_Bulk: **Pass**  
Chisel.Sparse.BFS_Queue: **Pass**  
Chisel.Sparse.PageRank_Bulk: **Pass**  

### Fixme

Chisel.Fixme.Backprop: **Pass**  
Chisel.Fixme.GatherStore: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.KMP: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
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



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_develop_Backend_chisel.csv) 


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



Creation Time- 2017-11-07_20-30-07 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- develop | Spatial- c795e | Argon- e9811 | Virtualized- 1a5ad | Spatial-apps- 969f9
