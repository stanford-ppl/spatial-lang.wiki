
Time elapsed: 47 minutes, 49 seconds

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

Chisel.Fixme.Backprop: **Pass**  
Chisel.Fixme.GatherStore: **Pass**  
Chisel.Fixme.KMP: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:195: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  
Chisel.Fixme.PageRank: **Pass**  
Chisel.Fixme.ScatterGather: **Pass**  
Chisel.Fixme.SPMV_CRS: **Pass**  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 1800 seconds  
Chisel.Fixme.SPMV_ELL: **Pass**  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_develop_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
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
commit 292dbe595de39aee69190be57c333982de5d76f5
Merge: 2e196f1 d8c8817
Author: Matt Feldman <matt@pilot.ai>
Date:   Tue Nov 21 14:57:28 2017 -0800

    Merge branch 'regression' of https://github.com/stanford-ppl/spatial-apps into regression

commit d8c8817a948c65b4a385dd5650caa8195662c6d6
Merge: 8c676b2 163e970
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Mon Nov 13 18:35:58 2017 -0800

    Merge branch 'regression' of github.com:stanford-ppl/spatial-apps into regression

commit 8c676b2e30c240ad4fad0eddf61fab871ca02fa1
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Mon Nov 13 18:35:54 2017 -0800

    Banking tests

A	src/BankingTests.scala
```

# Test summary



Creation Time- 2017-11-25_22-07-02 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- develop | Spatial- 479b9 | Argon- 16f65 | Virtualized- 1a5ad | Spatial-apps- 292db
