
Time elapsed: 54 minutes, 20 seconds

Flags: --multifile=5 --instrument --synth

Results
-------



### Unit

Chisel.Unit.ArbitraryLambda: **Pass**  
Chisel.Unit.BasicCondFSM: **Pass**  
Chisel.Unit.BasicFSM: **Pass**  
Chisel.Unit.BlockReduce1D: **Pass**  
Chisel.Unit.BlockReduce2D: **Pass**  
Chisel.Unit.Breakpoint: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.RuntimeException: Could not quote or remap UnitTests.scala:831:20 (class org.virtualized.SourceContext$ConcreteSourceContext)  
↳&nbsp;&nbsp;&nbsp;&nbsp;Could not quote or remap UnitTests.scala:831:20 (class org.virtualized.SourceContext$ConcreteSourceContext)  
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
Chisel.Unit.InOutArg: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-pre-master.2018-01-10_14-04-24.chisel.all/spatial-lang/logs/Chisel/Unit/InOutArg/make.log  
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
Chisel.Dense.Convolutions: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.Differentiator: **Pass**  
Chisel.Dense.DotProduct: **Pass**  
Chisel.Dense.EdgeDetector: **Pass**  
Chisel.Dense.FFT_Strided: **Pass**  
Chisel.Dense.FFT_Transpose: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.GDA: **Pass**  
Chisel.Dense.GEMM_Blocked: **Pass**  
Chisel.Dense.GEMM_NCubed: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.Gibbs_Ising2D: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-pre-master.2018-01-10_14-04-24.chisel.all/spatial-lang/logs/Chisel/Dense/Gibbs_Ising2D/run.log  
Chisel.Dense.JPEG_Decompress: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.JPEG_Markers: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.Kmeans: **Pass**  
Chisel.Dense.KMP: **Pass**  
Chisel.Dense.MatMult_inner: **Pass**  
Chisel.Dense.MatMult_outer: **Pass**  
Chisel.Dense.MD_Grid: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.MD_KNN: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.NW: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.OuterProduct: **Pass**  
Chisel.Dense.SGD_minibatch: **Pass**  
Chisel.Dense.SGD: **Pass**  
Chisel.Dense.SHA1: **Pass**  
Chisel.Dense.SimpleRowStridedConv: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.lang.RuntimeException: Could not quote or remap UnitTests.scala:4300:34 (class org.virtualized.SourceContext$ConcreteSourceContext)  
↳&nbsp;&nbsp;&nbsp;&nbsp;Could not quote or remap UnitTests.scala:4300:34 (class org.virtualized.SourceContext$ConcreteSourceContext)  
Chisel.Dense.Sobel: **Pass**  
Chisel.Dense.Sort_Merge: **Pass**  
Chisel.Dense.Sort_Radix: **Pass**  
Chisel.Dense.Stencil2D: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.Stencil3D: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.SW: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.SYRK_col: **Pass**  
Chisel.Dense.TPCHQ6: **Pass**  
Chisel.Dense.TRSM: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Dense.Viterbi: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  

### Sparse

Chisel.Sparse.BFS_Bulk: **Pass**  
Chisel.Sparse.BFS_Queue: **Pass**  
Chisel.Sparse.GatherStore: **Pass**  
Chisel.Sparse.PageRank_Bulk: **Pass**  
Chisel.Sparse.PageRank: **Pass**  
Chisel.Sparse.ScatterGather: **Pass**  
Chisel.Sparse.SPMV_CRS: **Pass**  
Chisel.Sparse.SPMV_ELL: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  

### Fixme

Chisel.Fixme.Backprop: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.util.NoSuchElementException: None.get  
↳&nbsp;&nbsp;&nbsp;&nbsp;None.get  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 2000 seconds  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/18lj4_mBza_908JU0K2II8d6jPhV57KktGaI27h_R1-s) 


# Pass Comments:


# Commits


Spatial commit
```
commit e19f29778af1770e4863012cf72ee71434dae5e6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 10 13:31:53 2018 -0800

    fix alignment of debugregs with instrumentation turned on

M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextXSIM.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
```

Argon commit
```
commit 858e06b23a8a769381a0bcb3bf88bf307022ec5d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 10 13:02:16 2018 -0800

    update assert inside accel

M	core/src/argon/codegen/chiselgen/ChiselGenPrint.scala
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
commit c1bae90b541a1354ef9241de0c42071988472a92
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 10 13:02:35 2018 -0800

    add assert to inoutarg

M	src/UnitTests.scala
```

# Test summary



Creation Time- 2018-01-10_14-04-24 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- pre-master | Spatial- e19f2 | Argon- 858e0 | Virtualized- 1a5ad | Spatial-apps- c1bae
