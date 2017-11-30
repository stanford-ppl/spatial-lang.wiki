
Time elapsed: 48 minutes, 57 seconds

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
Chisel.Unit.IndirectLoad: **Pass**  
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



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit 35a814da5b9f7717ed23a6b69c684927e4ac8de1
Merge: a8ef9a8 479e18c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 15:34:58 2017 -0800

    master merge

commit 479e18c7ee071a3669728b4a32f3e9595037836c
Merge: 8d08ab7 c0acfe6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 10:08:24 2017 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit c0acfe62080ede9db966c1d482a03ad781718ebb
Merge: bf8172a 8e05448
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 10:05:30 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 8e05448609d62f0ff4ebd06022b9a0695290cadb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 10:05:06 2017 -0800

    fix spmv_crs retimed

M	apps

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

commit 828722b0d670e4632c72fcf62d6737d2eff66a7f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Nov 26 14:45:38 2017 -0800

    auto merge

M	apps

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

commit 8971b9473d116e954f08ada916898e43988e2cdb
Merge: 3df978f 0db74db
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 09:50:37 2017 -0800

    automerge
```

Argon commit
```
commit b792179d486cfbe5d475ede5c3226cdd32d0eed5
Merge: 3bb3cbf 641b85c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 15:00:15 2017 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit 641b85cbcf2c69e15398fd8edb2e9a16e152e67c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 07:54:04 2017 -0800

    add stats tracker.  Need to move scripts to their own folder soon

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 16f6540f965a4aa4ca5495960d7ca7629663707b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Nov 25 22:05:24 2017 -0800

    fix to scattergather with no streams

M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala

commit b2630a9b244d959ebaaca57e54da94a5139c6951
Merge: 7d0dc4d 0f76530
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 09:49:26 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop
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
commit db60d18000e29fe9ddeb7c0620e59dbc334d1111
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 10:04:53 2017 -0800

    update bug #244 test, temp fix to spmv_crs to bypass this bug

M	src/MachSuite.scala
M	src/Regression.scala
M	src/UnitTests.scala
```

# Test summary



Creation Time- 2017-11-29_15-35-05 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- master | Spatial- 35a81 | Argon- b7921 | Virtualized- 1a5ad | Spatial-apps- db60d
