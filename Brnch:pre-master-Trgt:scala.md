
Time elapsed: 12 minutes, 25 seconds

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
Scala.Dense.KMP: **Pass**  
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
Scala.Fixme.SPMV_DumbPack: **Pass**  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/18lj4_mBza_908JU0K2II8d6jPhV57KktGaI27h_R1-s) 


# Pass Comments:


# Commits


Spatial commit
```
commit 4650ee3877bf9d2a541b22e325a24c1e2621e9e7
Merge: 3be2858 095db0c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Dec 31 10:46:17 2017 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 095db0cafb724a7928c2aac003d0b274a1e90f5a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Dec 31 10:45:19 2017 -0800

    fully inject register in sram and fix readme

M	README.md
M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala

commit 0b83ec4fe734fed650f356aa9ea79457aa44097c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Dec 30 22:05:29 2017 -0800

    attempting to break critical path for aes appearing somewhere along one of the nbuf ctrs. This commit puts one retime reg after the nbufctr output which has a 1/3 chance of being the correct one and has a 90% chance of breaking apps in regression

M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala

commit 40cfa15737b931b5a0778a4ec571f83046bbbc2c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Dec 30 11:17:31 2017 -0800

    casue tid to check the correct row

M	bin/tid.py

commit bc914972b81df866d1ea8b97e2727fc0799dd82c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Dec 30 10:47:30 2017 -0800

    fix typo

M	spatial/core/resources/chiselgen/app-level/scrape.py

commit ef456a4aae02b59858744004707927a29ce83194
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 29 18:10:16 2017 -0800

    remove some warnings

M	spatial/core/resources/chiselgen/template-level/fringeHW/ScatterBuffer.scala
M	spatial/core/resources/chiselgen/template-level/templates/Utils.scala

commit 8e78c113e74947688dcbb24fd1499453f748f138
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 29 14:39:15 2017 -0800

    grab proper arg # for argouts

M	spatial/core/src/spatial/codegen/cppgen/CppGenReg.scala

commit 089d66d93d1e709ae6b8f889ffd0d7179e397dd9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 29 14:20:15 2017 -0800

    add pygsheets key, encrypted with same password as the aws

A	bin/pygsheets_key.json.aes-128-cbc

commit 6d413699fa66db71084f1cc661d0aee153147255
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 29 14:19:05 2017 -0800

    add arg api header to make cpp nicer to read

M	apps
M	argon
M	spatial/core/resources/chiselgen/app-level/zcu.mk
M	spatial/core/resources/cppgen/fringeZynq/FringeContext.h
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenDRAM.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenHostTransfer.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenReg.scala
```

Argon commit
```
commit 7df75ab38d8cfe4243ad80f2d17bdd0d3353a1ef
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 29 14:18:02 2017 -0800

    add arg api header

M	core/src/argon/codegen/cppgen/CppFileGen.scala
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
commit 8e751703086da6a32c90bb1badfd00bfd8a8efcf
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 29 14:18:23 2017 -0800

    make mixediotest stress the arg api header

M	src/UnitTests.scala
```

# Test summary



Creation Time- 2017-12-31_10-46-45 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- pre-master | Spatial- 4650e | Argon- 7df75 | Virtualized- 1a5ad | Spatial-apps- 8e751
