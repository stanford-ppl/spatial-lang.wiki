
Time elapsed: 54 minutes, 25 seconds

Flags: --syncMem --multifile=4 --synth

Results
-------



### Unit

Chisel.Unit.ArbitraryLambda: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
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
Chisel.Dense.MD_Grid: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.MD_KNN: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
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
Chisel.Dense.Viterbi: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  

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



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_syncMem_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit b24a9efcf6c45cdd1fbc48b6a7e16efd6a63daa2
Merge: 79b3ae9 162c2c7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 5 10:49:06 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 162c2c719e0672cfde8a740f6d947b2373b6c780
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 5 10:48:57 2017 -0800

    add stats printers for app properties to help debug

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit c2c8c7e563adfe506a61e0a600a33284d7365aaa
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 5 10:12:14 2017 -0800

    fix ctr_inc and rst both being on for innerpipes

M	spatial/core/resources/chiselgen/template-level/templates/Innerpipe.scala

commit 7def440550b5920fee90b0ef25097ecf5739d19b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 22:04:41 2017 -0800

    fix md grid (innerpipe rst output was not wired to innerpipe rst input) and stencil3d (regfile missing new nbuf logic)

M	spatial/core/resources/chiselgen/template-level/templates/Innerpipe.scala
M	spatial/core/resources/chiselgen/template-level/templates/RegFile.scala

commit 4bf9a9999bf256c9c6fe05a9639353a2ed12c284
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 19:33:29 2017 -0800

    fix bug with parallel ignoring masks and make ff nbuf consintent

M	spatial/core/resources/chiselgen/template-level/templates/FF.scala
M	spatial/core/resources/chiselgen/template-level/templates/Parallel.scala

commit c3cdb73e1d5c825fe922d0cc536b5d1d219e43ca
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 18:38:54 2017 -0800

    fix new bug with tightened templates about sram buffer swapping. Will probably need to do the same for other nbufs?

M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala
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



Creation Time- 2017-12-05_10-49-55 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- syncMem | Spatial- b24a9 | Argon- b7921 | Virtualized- 1a5ad | Spatial-apps- db60d
