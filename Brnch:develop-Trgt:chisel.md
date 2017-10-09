
Time elapsed: 43 minutes, 33 seconds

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
Chisel.Dense.Backprop: **Pass**  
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
Chisel.Dense.GEMM_Blocked: Fail [Execution]  
&nbsp;&nbsp;Cause: Execution timed out after 1800 seconds  
Chisel.Dense.GEMM_NCubed: **Pass**  
Chisel.Dense.Gibbs_Ising2D: **Pass**  
Chisel.Dense.JPEG_Decompress: **Pass**  
Chisel.Dense.JPEG_Markers: **Pass**  
Chisel.Dense.Kmeans: **Pass**  
Chisel.Dense.KMP: Fail [Execution]  
&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:195: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion `0' failed.  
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
Chisel.Dense.Stencil2D: Fail [Execution]  
&nbsp;&nbsp;Cause: Execution timed out after 1800 seconds  
Chisel.Dense.Stencil3D: **Pass**  
Chisel.Dense.SW: **Pass**  
Chisel.Dense.SYRK_col: **Pass**  
Chisel.Dense.TPCHQ6: **Pass**  
Chisel.Dense.TRSM: **Pass**  
Chisel.Dense.Viterbi: **Pass**  

### Sparse

Chisel.Sparse.BFS_Bulk: **Pass**  
Chisel.Sparse.BFS_Queue: **Pass**  
Chisel.Sparse.GatherStore: Fail [Execution]  
&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  
Chisel.Sparse.PageRank_Bulk: **Pass**  
Chisel.Sparse.PageRank: Fail [Execution]  
&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  
Chisel.Sparse.ScatterGather: Fail [Execution]  
&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  
Chisel.Sparse.SPMV_CRS: Fail [Execution]  
&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  
Chisel.Sparse.SPMV_DumbPack: Fail [Execution]  
&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  
Chisel.Sparse.SPMV_ELL: Fail [Execution]  
&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  

### Fixme



***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_develop_Backend_chisel.csv) 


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



Creation Time- 2017-10-09_00-05-23 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- develop | Spatial- cebe4 | Argon- 8d1f7 | Virtualized- 1a5ad | Spatial-apps- 74735
