
Time elapsed: 12 minutes, 4 seconds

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
Scala.Sparse.SPMV_ELL: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-pre-master.2017-11-27_11-28-18.scala.all/spatial-lang/logs/Scala/Sparse/SPMV_ELL/run.log  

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
commit 27766faa63899deceb001fe848435adc4aad93b3
Merge: 828722b ce8ef9e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 27 11:28:14 2017 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit ce8ef9ed71e48607c96f7f736b6d50fc6cac2c44
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 27 11:25:10 2017 -0800

    tighten up buffer swap logic to fix sobel and stencil3d where there was a metapipe stage with a switchcase whose else was empty and the done/enable came at teh same time and broke the swap logic

M	apps
M	spatial/core/resources/chiselgen/template-level/templates/FF.scala
M	spatial/core/resources/chiselgen/template-level/templates/Metapipe.scala

commit 9fc57d18412966055ca5e34a9a702219b1a75955
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Nov 26 21:59:18 2017 -0800

    squeeze more performance out of sequential and metapipes, awaiting regression. Shoudl compare runtimes in this commit and previous commit, and also some commit way back in the day when things like rstCtr were set to 3 or something to see if this really hepls

M	spatial/core/resources/chiselgen/template-level/fringeHW/SRAM.scala
M	spatial/core/resources/chiselgen/template-level/templates/FF.scala
M	spatial/core/resources/chiselgen/template-level/templates/Metapipe.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit e5c1acef50f71d2c9f93c515a35413ab0ee390d2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Nov 26 14:41:28 2017 -0800

    update apps and files after scatgat merge

M	apps
M	spatial/core/resources/files_list

commit c17257ea1691b9e621d7828b5e09e3692af0986e
Merge: 14bcc1b 479b950
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Nov 26 07:47:36 2017 -0800

    Merge remote-tracking branch 'origin/develop' into fpga

commit 479b950230c6c71005723c4fb900e4d87245eb64
Merge: 2f71f75 b70e228
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Nov 25 22:06:47 2017 -0800

    Merge branch 'matthewvilim-scattergather' into develop

commit b70e2285df9803da5164060c077209ade78bf349
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Nov 25 22:05:42 2017 -0800

    updated argon

M	argon

commit 14bcc1b3663eb8e9f97617b67570069719a0d082
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Nov 25 21:49:07 2017 -0800

    add length for tensors

M	spatial/core/src/spatial/lang/Matrix.scala

commit 9b0b640108e6d53935d1623648300a0034d0bab2
Author: Matthew Vilim <mvilim@stanford.edu>
Date:   Thu Nov 23 18:37:11 2017 -0800

    Added scatter/gather support in Fringe

M	argon
M	spatial/core/resources/chiselgen/app-level/Top.scala
D	spatial/core/resources/chiselgen/template-level/fringeHW/CoalescingCache.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Counter.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Crossbar.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FF.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FIFOArbiter.scala
D	spatial/core/resources/chiselgen/template-level/fringeHW/FIFOArbiterWidthConvert.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FIFOCore.scala
A	spatial/core/resources/chiselgen/template-level/fringeHW/FIFOWidthConvert.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeBundles.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
A	spatial/core/resources/chiselgen/template-level/fringeHW/GatherBuffer.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MuxN.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/SRAM.scala
A	spatial/core/resources/chiselgen/template-level/fringeHW/ScatterBuffer.scala
D	spatial/core/resources/chiselgen/template-level/fringeHW/WidthConverterFIFO.scala
M	spatial/core/resources/chiselgen/template-level/fringeVCS/DRAM.h
M	spatial/core/resources/chiselgen/template-level/fringeVCS/Top-harness.sv
M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala
M	spatial/core/resources/files_list
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala

commit 2f71f755b866fc6df37151c52b0620e12bde0fdf
Merge: 54d2c3d 47b7bcd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 23:12:40 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 47b7bcdc1c21c842d4d71bf03ea0e0fbe0568e6f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 23:12:30 2017 -0800

    make instrument hooks print data at all times

M	spatial/core/resources/chiselgen/app-level/scrape.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 54d2c3d8c0f545a3cc2ec697d9817fac29876cb4
Merge: 8971b94 f1574b9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 12:41:01 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit f1574b93d48db207b44cdc7a9decf4e15e6e3251
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 12:40:28 2017 -0800

    dang missing ampersand screwed up regression on zynq

M	spatial/core/resources/chiselgen/app-level/scrape.sh

commit 2e6f16e3163661a01c7ff5da0ad3abcab55002d8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 10:12:47 2017 -0800

     add bootgen to path

M	bin/synth_regression.sh
```

Argon commit
```
commit 16f6540f965a4aa4ca5495960d7ca7629663707b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Nov 25 22:05:24 2017 -0800

    fix to scattergather with no streams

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
commit 59dbccdd6cd4775d2b3cd349bc5de0f24cae7c38
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 27 11:24:34 2017 -0800

    make souble faster and add untracked test for debugging efficiency

M	src/Classics.scala
M	src/UnitTests.scala
```

# Test summary



Creation Time- 2017-11-27_11-28-18 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- pre-master | Spatial- 27766 | Argon- 16f65 | Virtualized- 1a5ad | Spatial-apps- 59dbc
