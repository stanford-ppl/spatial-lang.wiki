
Time elapsed: 17 minutes, 47 seconds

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
Scala.Dense.Backprop: **Pass**  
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
Scala.Sparse.SPMV_DumbPack: **Pass**  
Scala.Sparse.SPMV_ELL: **Pass**  

### Fixme



***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_develop_Backend_scala.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit cebe48d68c775ac3beac5dd6d616df87fe6cb7d4
Merge: 6f30d4d 02ec941
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 9 00:05:19 2017 -0700

    merge

commit 02ec9413545e0cdc60d8cdfcc30d4e18c50e65cc
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 9 00:02:07 2017 -0700

    i don't know why the fixes I did are fixing kmp but let's see if regression has anything to say about it, for reg unrreduce and statemachine inhibits

M	spatial/core/resources/chiselgen/template-level/fringeXSIM/Makefile
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/RetimeShiftRegister.sv
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/accel.prj
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/include/cl_dram_dma.h
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/include/sh_dpi_tasks.h
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/scripts/top.vivado.f
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/scripts/waves.tcl
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/src/test_dram_dma.c
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/src/test_null.c
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_ddr.sv
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_dram_dma.sv
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_int.sv
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_null.sv
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_peek_poke.sv
D	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_peek_poke_pcis_axsize.sv
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/xsi_loader.cpp
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/xsi_loader.h
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/xsi_shared_lib.h
M	spatial/core/resources/files_list
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStateMachine.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
```

Argon commit
```
commit 8d1f74a6e093d0752a4f268cf8d568c483331f52
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 15:55:33 2017 -0700

    scrubbed multifile 5 6 more

M	core/src/argon/codegen/chiselgen/ChiselGenFixPt.scala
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
commit 7473523c29c2c200b7710d059220f1e2136bbef3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 11:31:38 2017 -0700

    add flags thing

M	src/Regression.scala
```

# Test summary



Creation Time- 2017-10-09_00-05-23 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- develop | Spatial- cebe4 | Argon- 8d1f7 | Virtualized- 1a5ad | Spatial-apps- 74735
