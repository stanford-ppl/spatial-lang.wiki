
Time elapsed: 59 minutes, 5 seconds

Flags: --multifile=5 --synth

Results
-------



### Unit

Chisel.Unit.ArbitraryLambda: **Pass**  
Chisel.Unit.BasicCondFSM: **Pass**  
Chisel.Unit.BasicFSM: **Pass**  
Chisel.Unit.BlockReduce1D: **Pass**  
Chisel.Unit.BlockReduce2D: **Pass**  
Chisel.Unit.Breakpoint: **Pass**  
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
Chisel.Unit.RetimedFifoBranch: **Pass**  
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
Chisel.Unit.StridedLoad: **Pass**  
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
Chisel.Dense.KMP: **Pass**  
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
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 2000 seconds  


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



Creation Time- 2018-01-18_22-33-48 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- master | Spatial- bc8e9 | Argon- cf072 | Virtualized- 1a5ad | Spatial-apps- a5704
