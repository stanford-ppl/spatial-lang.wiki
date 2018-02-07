
Time elapsed: 22 minutes, 50 seconds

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
Scala.Unit.PageBoundaryTest: **Pass**  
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



## [Performance Results](https://docs.google.com/spreadsheets/d/1TTzOAntqxLJFqmhLfvodlepXSwE4tgte1nd93NDpNC8) 


# Pass Comments:


# Commits


Spatial commit
```
commit 05f7afc9d4549a5c7109ba43949a440903f938b8
Merge: f984a22 0bae019
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 5 17:28:51 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit 0bae01956910513e70e27c170e0c29e7c1858a1d
Merge: 696be6b af74afe
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 5 17:28:19 2018 -0800

    Merge remote-tracking branch 'origin/develop' into fpga

commit 696be6b3e461340c757d2ca24b6e90e356e1a4b0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 5 17:28:07 2018 -0800

    break out zcu to its own dir and set AxCACHE to 15 for zcu only because it just seems to work for some reason

M	argon
M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/app-level/scripts/zcu.mk
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGToAXI4Bridge.scala
A	spatial/core/resources/cppgen/fringeZCU/FringeContext.h
A	spatial/core/resources/cppgen/fringeZCU/FringeContextBase.h
A	spatial/core/resources/cppgen/fringeZCU/FringeContextZCU.h
A	spatial/core/resources/cppgen/fringeZCU/Makefile
A	spatial/core/resources/cppgen/fringeZCU/ZCUAddressMap.h
A	spatial/core/resources/cppgen/fringeZCU/ZCUUtils.cpp
A	spatial/core/resources/cppgen/fringeZCU/ZCUUtils.h
A	spatial/core/resources/cppgen/fringeZCU/utils/run.sh
A	spatial/core/resources/cppgen/fringeZCU/utils/setClocks.sh
A	spatial/core/resources/cppgen/fringeZCU/utils/set_perms
M	spatial/core/resources/files_list

commit af74afe04d88c7ad7626bc54838350fe003fa6a4
Author: Stefan Hadjis <shadjis@stanford.edu>
Date:   Sat Feb 3 16:14:30 2018 -0800

    fix compiler error

M	spatial/core/resources/cppgen/fringeAWS/design/cl_dram_dma.sv_TEMPLATE
M	spatial/core/resources/cppgen/fringeAWS/design/cl_ocl_slv.sv_TEMPLATE
M	spatial/core/resources/cppgen/fringeAWS/gen_aws_design.py
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextAWS.h
```

Argon commit
```
commit 437971d7a702e6cc498a15de8b22821137ecb12f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Feb 5 17:26:47 2018 -0800

    give zcu its own resources dir

M	core/src/argon/codegen/cppgen/CppCodegen.scala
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
commit 482cf7e8d89c3a9fac3de93eb698e0f1246a1ff0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 30 15:55:41 2018 -0800

    multiplexed lb testing

M	src/UnitTests.scala
```

# Test summary



Creation Time- 2018-02-05_17-30-32 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- syncMem | Spatial- 05f7a | Argon- 43797 | Virtualized- 1a5ad | Spatial-apps- 482cf
