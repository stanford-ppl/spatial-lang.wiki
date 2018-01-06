
Time elapsed: 68 minutes, 40 seconds

Flags: --syncMem --multifile=4 --synth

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
Chisel.Dense.GDA: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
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
Chisel.Dense.Stencil3D: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 2000 seconds  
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



## [Performance Results](https://docs.google.com/spreadsheets/d/1TTzOAntqxLJFqmhLfvodlepXSwE4tgte1nd93NDpNC8) 


# Pass Comments:


# Commits


Spatial commit
```
commit d7ace8da6c0e77826a2a8e1c2b37d478de379ea6
Merge: e317797 efe4bff
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 5 17:38:58 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit efe4bffb4907bcab938885d9e26171e58816dcca
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 5 17:38:23 2018 -0800

    connect flow signal to the sram that sits inside the lb

M	spatial/core/resources/chiselgen/template-level/templates/LineBuffer.scala

commit 3c3b3742b953893f1d7d1e6cc34e4ba005a9a935
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 5 15:33:18 2018 -0800

    safer python scripts

M	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
M	spatial/core/resources/chiselgen/app-level/scripts/report.py
M	spatial/core/resources/chiselgen/app-level/scripts/scrape.py

commit f02091c5775145b76271e3173acd3867e2095da8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 5 14:52:39 2018 -0800

    fix typo

M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala

commit e952954c1049366e8db08b8b0d277134c5cc8770
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 5 14:12:05 2018 -0800

    fix matmult_inner hang, which was due to an unfortunate cycle when the stream out ready went low the same time that the done came out of the reg chain.  Fixed by checking the rising edge instead of the signal directly but this bug may come back again.  Properly wire through flow signals into sram templates since their retime chains are implicit

M	spatial/core/resources/chiselgen/template-level/fringeVCS/RetimeShiftRegister.sv
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/RetimeShiftRegister.sv
M	spatial/core/resources/chiselgen/template-level/templates/RetimeShiftRegister.scala
M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala
M	spatial/core/resources/chiselgen/template-level/templates/Utils.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 826812bd207b2152de58c12ff126451a39b3ffef
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 5 09:37:10 2018 -0800

    fix remaining typos in DL changes and implement enabled delay lines for streamout pipes

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala

commit 8113ec9612c401e49e349ad6448cbf34207a2b85
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Jan 4 21:18:21 2018 -0800

    fix typos with recent retime changes

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFILO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala

commit 58ea98686993494611c8a08844c32b9238c70bc3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Jan 4 19:12:45 2018 -0800

    prepare to reimplement retimed stream interface in a safe way that allows ready to go low by including an enable on the retime shift registers. Running regression to make sure we are in the same place as before

M	spatial/core/resources/chiselgen/template-level/fringeVCS/RetimeShiftRegister.sv
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/RetimeShiftRegister.sv
M	spatial/core/resources/chiselgen/template-level/templates/RetimeShiftRegister.scala
M	spatial/core/resources/chiselgen/template-level/templates/Utils.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFILO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStateMachine.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 0a82f46c8387683dc2414d1120eec8ba12cbbdd0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 22:48:45 2018 -0800

    make gda compile faster and less likely to timeout in regression

M	apps

commit cf95972eb2f11149ce0dc26d5052914cdcac92cb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 20:17:43 2018 -0800

    another catch exceptions for pygsheets failures..

M	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
M	spatial/core/resources/chiselgen/app-level/scripts/report.py
M	spatial/core/resources/chiselgen/app-level/scripts/scrape.py
```

Argon commit
```
commit 1aa7430c6218e833d3e135f7045be1a140c9c87b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 15:46:20 2018 -0800

    remove antiDepsOf because there is already depsOf

M	core/src/argon/core/Effects.scala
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
commit f0ad42dbd72382e522b74546efbdf10ff438c49e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 22:48:31 2018 -0800

    make gda compile faster

M	src/Classics.scala
```

# Test summary



Creation Time- 2018-01-05_17-39-04 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- syncMem | Spatial- d7ace | Argon- 1aa74 | Virtualized- 1a5ad | Spatial-apps- f0ad4
