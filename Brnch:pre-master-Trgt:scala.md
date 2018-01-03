
Time elapsed: 17 minutes, 52 seconds

Flags: --sim

Results
-------



### Unit

Scala.Unit.ArbitraryLambda: **Pass**  
Scala.Unit.BasicCondFSM: **Pass**  
Scala.Unit.BasicFSM: **Pass**  
Scala.Unit.BlockReduce1D: **Pass**  
Scala.Unit.BlockReduce2D: **Pass**  
Scala.Unit.Breakpoint: Indeterminate  
↳&nbsp;&nbsp;Cause: Application did not report validation result.  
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
commit 0fdb7eac30e551537c6e8dfe44e5e30b78f7b56b
Merge: be4cf35 a6e8bd8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 2 15:27:56 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit a6e8bd8adb25bda939686aa0b90cc95fb76e70c8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 2 15:22:58 2018 -0800

    fix bug with densestore cmd looking at the ready signal from the wdata stream and not the cmd stream

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala

commit 25779d66cd3a39718f9925f4ebea988f0923da9b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 2 15:12:13 2018 -0800

    fix runaway property reports and add some porperties

M	bin/tid.py
M	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 245007b05290df80b8a490b9988a53588f3f3f11
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 2 14:58:04 2018 -0800

    add app property reporter to regression. Add BuiltInLatency field for pipe retimer to handle cases like a fifodeq that has a bulit in single cycle retime.  Hopefully this change to fifo template breaks the critical path in some apps like jpegmarker

M	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
M	spatial/core/resources/chiselgen/app-level/scripts/regression_run.sh
M	spatial/core/resources/chiselgen/template-level/templates/FIFO.scala
M	spatial/core/resources/models/StratixVLatency.csv
M	spatial/core/resources/models/UltraScalePlusLatency.csv
M	spatial/core/resources/models/ZynqLatency.csv
M	spatial/core/src/spatial/analysis/ModelingTraversal.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/models/LatencyModel.scala
M	spatial/core/src/spatial/targets/AlteraDevice.scala
M	spatial/core/src/spatial/targets/XilinxDevice.scala
M	spatial/core/src/spatial/transform/PipeRetimer.scala
```

Argon commit
```
commit 60d6cf58d6d744bebb37c9001598617ccfd1df38
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 17:22:38 2018 -0800

    move generated makefiles to their own directory to make things look tidier

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala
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
commit 8296b28dd269a68542e559057fbbc40c03d970f5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 22:43:43 2018 -0800

    fix breakpoitns test

M	src/Regression.scala
M	src/UnitTests.scala
```

# Test summary



Creation Time- 2018-01-02_15-28-20 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- pre-master | Spatial- 0fdb7 | Argon- 60d6c | Virtualized- 1a5ad | Spatial-apps- 8296b
