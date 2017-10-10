
Time elapsed: 31 minutes, 50 seconds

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
Chisel.Sparse.PageRank_Bulk: **Pass**  

### Fixme

Chisel.Fixme.GatherStore: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  
Chisel.Fixme.KMP: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:195: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion `0' failed.  
Chisel.Fixme.PageRank: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  
Chisel.Fixme.ScatterGather: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  
Chisel.Fixme.SPMV_CRS: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  
Chisel.Fixme.SPMV_ELL: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion `0' failed.  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit a57c62c0fec4de5d812956e91aaabaf5cdc5dcb1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 11:56:26 2017 -0700

    try to revive zynq, update regression

M	apps
M	bin/regression_functions.sh
M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/template-level/fringeAWS/RetimeShiftRegister.sv
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeVCS/RetimeShiftRegister.sv
M	spatial/core/resources/chiselgen/template-level/fringeXSIM/Makefile
M	spatial/core/resources/chiselgen/template-level/fringeXSIM/RetimeShiftRegister.sv
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/RetimeShiftRegister.v
M	spatial/core/resources/chiselgen/template-level/fringeXSIM/sim.cpp
A	spatial/core/resources/chiselgen/template-level/fringeZynq/build/RetimeShiftRegister.sv
A	spatial/core/resources/chiselgen/template-level/fringeZynq/build/RetimeShiftRegister.v
M	spatial/core/resources/chiselgen/template-level/templates/RetimeShiftRegister.scala
M	spatial/core/resources/files_list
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
commit c0e8adf04ca1648acba3de9deea6cce3ebe561ec
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 11:55:14 2017 -0700

    update reg for fixme

M	src/Regression.scala
```

# Test summary



Creation Time- 2017-10-10_11-56-31 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- fpga | Spatial- a57c6 | Argon- 8d1f7 | Virtualized- 1a5ad | Spatial-apps- c0e8a
