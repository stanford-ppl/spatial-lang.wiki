
Time elapsed: 15 minutes, 31 seconds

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



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_pre-master_Backend_scala.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit 8d08ab7b24f3cff8fd04071d56a40501fe4127cd
Merge: 27766fa bf8172a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 17:49:36 2017 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit bf8172acf200a96dcfb3abd46df80bd98930f91b
Merge: bcf180c cec010f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 17:36:07 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit cec010f6511c6516b308c97eb53c34b63b8ee8ea
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 17:35:58 2017 -0800

    update apps

M	apps

commit bcf180cb515ea0100468598c70be8a8721e702e6
Merge: 4822570 b1af043
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 13:11:51 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit b1af0432d8f9b1ecf79a32a250635d6c6673054c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 13:10:58 2017 -0800

    fix empty stats bug

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 4822570e7555274377ba4f7daefab8e0661301ba
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 08:51:29 2017 -0800

    auto merge

M	apps

commit 05983a57f93761895ffe9d61ed3386f313a84d8c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 08:51:08 2017 -0800

    move par nodes to more logical files. Add statistics printers

M	argon
M	spatial/core/resources/chiselgen/app-level/Makefile
A	spatial/core/resources/chiselgen/app-level/stats.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFILO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit d4941bbf6148fad0611084768046518f5f5f2d5f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 27 16:31:56 2017 -0800

    fix zynq bug

M	spatial/core/resources/chiselgen/template-level/fringeHW/SRAM.scala
```

Argon commit
```
commit 641b85cbcf2c69e15398fd8edb2e9a16e152e67c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 07:54:04 2017 -0800

    add stats tracker.  Need to move scripts to their own folder soon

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
commit 769ad91fa2407b8a74baed995b458899e0b889c7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 08:40:05 2017 -0800

    add stats scraper to regression

M	src/Regression.scala
```

# Test summary



Creation Time- 2017-11-28_17-49-40 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- pre-master | Spatial- 8d08a | Argon- 641b8 | Virtualized- 1a5ad | Spatial-apps- 769ad
