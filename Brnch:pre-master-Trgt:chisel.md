
Time elapsed: 48 minutes, 55 seconds

Flags: --multifile=5 --instrument --synth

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
Chisel.Dense.Sort_Radix: **Pass**  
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
Chisel.Sparse.GatherStore: **Pass**  
Chisel.Sparse.PageRank_Bulk: **Pass**  
Chisel.Sparse.PageRank: **Pass**  
Chisel.Sparse.ScatterGather: **Pass**  
Chisel.Sparse.SPMV_CRS: **Pass**  
Chisel.Sparse.SPMV_ELL: **Pass**  

### Fixme

Chisel.Fixme.Backprop: **Pass**  
Chisel.Fixme.KMP: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:195: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 1800 seconds  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_pre-master_Backend_chisel.csv) 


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



Creation Time- 2017-11-27_11-28-18 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- pre-master | Spatial- 27766 | Argon- 16f65 | Virtualized- 1a5ad | Spatial-apps- 59dbc
