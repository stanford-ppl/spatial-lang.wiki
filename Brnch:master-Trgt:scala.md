
Time elapsed: 13 minutes, 34 seconds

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



## [Performance Results](https://docs.google.com/spreadsheets/d/1eAVNnz2170dgAiSywvYeeip6c4Yw6MrPTXxYkJYbHWo) 


# Pass Comments:


# Commits


Spatial commit
```
commit bc8e9b14a7006445a8bd21224703289bff98c7ea
Merge: a8031c9 e3db447
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Jan 18 22:33:43 2018 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit e3db447c69a19623c5986f838eea38e3487d9563
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Jan 18 22:28:26 2018 -0800

    add zcu perf to regression

M	spatial/core/resources/chiselgen/app-level/scripts/scrape.sh

commit a31fbd629c9f5e5f1c1419757bab2a1ab33d4629
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 16 11:28:33 2018 -0800

    make instrument.sh safer by checking for null sym

M	spatial/core/resources/chiselgen/app-level/scripts/instrument.sh

commit 7951a20342729406ba68f9152dba31c8a3acf5a1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 15 17:24:42 2018 -0800

    move packet to trash before sleeping in regression

M	utilities/regression_functions.sh

commit 18e3f67a2a435e8e33b00933fd5263bb3669f960
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 15 17:03:47 2018 -0800

    make file missing assert print filename

M	spatial/core/src/spatial/codegen/cppgen/CppGenFileIO.scala

commit e598791719cc4b35aaa3b911aa0144aadcb509af
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 15 15:34:13 2018 -0800

     add --help and -h printer to scala and chisel backends

M	argon
M	spatial/core/src/spatial/codegen/scalagen/ScalaGenSpatialBool.scala
M	spatial/core/src/spatial/codegen/scalagen/ScalaGenSpatialFixPt.scala
M	spatial/core/src/spatial/codegen/scalagen/ScalaGenSpatialFltPt.scala
```

Argon commit
```
commit cf072df7581d313587b93f1bd8ee21d1e8bc8860
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 15 15:32:43 2018 -0800

    add --help and -h to all apps

M	core/src/argon/codegen/Codegen.scala
M	core/src/argon/codegen/cppgen/CppCodegen.scala
M	core/src/argon/codegen/cppgen/CppFileGen.scala
M	core/src/argon/codegen/cppgen/CppGenArray.scala
M	core/src/argon/codegen/cppgen/CppGenBool.scala
M	core/src/argon/codegen/cppgen/CppGenFixPt.scala
M	core/src/argon/codegen/cppgen/CppGenFltPt.scala
M	core/src/argon/codegen/scalagen/ScalaFileGen.scala
M	core/src/argon/codegen/scalagen/ScalaGenArray.scala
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
commit a570480b3482fa7c1f8a067b770a48b5b9e4e440
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 12 10:15:37 2018 -0800

    add files

A	data/crypto/sha_txt.csv
A	data/mpeg/mpeg2_inRdBfr.csv
A	data/mpeg/mpeg2_out_ld_Rdptr.csv
```

# Test summary



Creation Time- 2018-01-18_22-33-48 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- london | Branch- master | Spatial- bc8e9 | Argon- cf072 | Virtualized- 1a5ad | Spatial-apps- a5704
