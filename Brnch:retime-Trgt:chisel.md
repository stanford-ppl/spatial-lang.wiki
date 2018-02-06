
Time elapsed: 58 minutes, 16 seconds

Flags: --retiming --multifile=5 --synth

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
Chisel.Unit.FixPtInOutArg: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-retime.2018-02-05_17-28-56.chisel.all/spatial-lang/logs/Chisel/Unit/FixPtInOutArg/run.log  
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
Chisel.Unit.PageBoundaryTest: **Pass**  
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



## [Performance Results](https://docs.google.com/spreadsheets/d/1glAFF586AuSqDxemwGD208yajf9WBqQUTrwctgsW--A) 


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



Creation Time- 2018-02-05_17-28-56 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- retime | Spatial- 05f7a | Argon- 43797 | Virtualized- 1a5ad | Spatial-apps- 482cf
