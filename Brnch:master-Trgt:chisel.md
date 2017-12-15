
Time elapsed: 68 minutes, 44 seconds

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
Chisel.Dense.BasicBLAS: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 1800 seconds  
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
Chisel.Sparse.GatherStore: **Pass**  
Chisel.Sparse.PageRank_Bulk: **Pass**  
Chisel.Sparse.PageRank: **Pass**  
Chisel.Sparse.ScatterGather: **Pass**  
Chisel.Sparse.SPMV_CRS: **Pass**  
Chisel.Sparse.SPMV_ELL: **Pass**  

### Fixme

Chisel.Fixme.Backprop: **Pass**  
Chisel.Fixme.KMP: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 1800 seconds  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/1eAVNnz2170dgAiSywvYeeip6c4Yw6MrPTXxYkJYbHWo) 


# Pass Comments:


# Commits


Spatial commit
```
commit 99c90a2ec042a1a53de671ca424ee101e04d7def
Merge: 7cf54f9 b9a6c06
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 14 20:43:29 2017 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit b9a6c066f138e30264f791c9bbf120df0a3b7c80
Merge: ef9291f c2858a8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 14 15:58:55 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit c2858a8be2a2261bbec42b11bd12a12964626cdf
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 14 15:58:37 2017 -0800

    fix JPEG by looking through retime node when matching up delayed bound syms in enable logic and fix bug #251 by including LocalReadStatus and LocalAccess nodes to cycle checker.  Had to override fixptmem optimization in a way that is probably dangerous and not elegent though

M	apps
M	bin/regression_functions.sh
M	spatial/core/src/spatial/analysis/ModelingTraversal.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit ef9291f37c81ba9c0bdc31b1700d077fe13c901d
Author: Raghu Prabhakar <raghup17@gmail.com>
Date:   Thu Dec 14 11:07:35 2017 -0800

    Designware IP library path fix. Also add back in.txt creation in Makefile

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/template-level/fringeVCS/Makefile

commit 9f2b87f3bfa5f9fcab863ddc949b56a7a6a2d17f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 13 17:29:33 2017 -0800

    try to break up new resetter critical path in some apps

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 0e6e6486bbcb819a41bb727c2042a49ebf20cd6b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 13 16:38:50 2017 -0800

    I think regression is finalyl fixed. Add status report

M	spatial/core/resources/chiselgen/app-level/regression_report.py

commit cc8922c3f64ef98a62ef850f9bb97bfd96f9d596
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 13 15:43:20 2017 -0800

    properly search for app existing in regression speardsheet

M	spatial/core/resources/chiselgen/app-level/regression_report.py

commit 281467bac9e52b9c887bdb38f77d4b2e0fd9c97e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 13 14:49:54 2017 -0800

    ugly relative path for regression tid finding

M	spatial/core/resources/chiselgen/app-level/regression_run.sh

commit 0dc5d4143992f33e817faa190345a2a772545048
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 13 11:48:05 2017 -0800

    debugging regression perf still

M	spatial/core/resources/chiselgen/app-level/regression_report.py

commit 5946dea6a755aa746131834dcf7531a87ff1cdb3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 22:51:59 2017 -0800

    forgot to pop up a directory..

M	bin/regression_functions.sh

commit aa34a34b75d58de89ba0b0dbb276821539f955bd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 22:42:19 2017 -0800

    fix regression maybe????

M	bin/regression_functions.sh

commit e169681b9fa7999cb234778d92454d97b6ce262b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 22:22:57 2017 -0800

    fix regression again and try to debug

M	bin/regression_functions.sh
M	spatial/core/resources/chiselgen/app-level/regression_report.py

commit 43af9fd75457140bd2728f7641d94baea4c85cbf
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 20:47:25 2017 -0800

    fix dumb mistake with tid path

M	bin/regression_functions.sh

commit 0fa2891a77cfc181d7e17ca9abd125362b6fc5d9
Merge: 9360c57 5a5c645
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 20:33:49 2017 -0800

    auto merge

commit 5a5c645a93534bb84bec76581d8f852a25aa91e8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 20:33:20 2017 -0800

    finalyl found silent crash in regression and fixed it. Env variable wasn't set

M	bin/regression_functions.sh

commit 214024bdc0fc3c4bde221852546d42077aa5e249
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 20:10:21 2017 -0800

    naughty tricky python failing quietly still

M	bin/regression_functions.sh

commit 03ffe208d899788eff6fcf7631b611ec4849b12b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 20:06:46 2017 -0800

    another subtle but important fix to partial retiming, turns out delay insertion math is associative, i.e. (0.5 + 10.2) - (10.2) != (10.2) - (10.2 - 0.5) when casting to nearest whole reg

M	spatial/core/src/spatial/transform/PipeRetimer.scala

commit b3d6e484f2250f188aa0c79cf8a42f7a0fb1b619
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 20:05:13 2017 -0800

    trying to debug perf regression further, python3 script is silently failing

M	bin/regression_functions.sh

commit 2862244b88364a4a2d9e3c3cbd202e7b8ce074f3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 18:51:59 2017 -0800

    ... bash being silly in regression

M	bin/regression_functions.sh

commit b3d4a33826bf62f4c09b3dd13111f1034ee663ac
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 18:38:33 2017 -0800

    debug line for perf reg

M	bin/regression_functions.sh

commit a4765467c4a4fa0d2fc30056d5dd1439120e069c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 18:16:55 2017 -0800

    fix regression and asic dep that was reverted. Add gspread key encrypted with same passwd as our amazon ec2 stuff

M	argon
A	bin/gspread_key.json.aes-128-cbc
M	bin/regression_functions.sh
M	spatial/core/resources/files_list

commit 1d6134ef2782b844a72b565cc44fb991b659dee5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 17:55:08 2017 -0800

    add performance tracking to regression

M	apps
M	argon
M	bin/regression_functions.sh
M	bin/tid.py
A	spatial/core/resources/chiselgen/app-level/regression_report.py
A	spatial/core/resources/chiselgen/app-level/regression_run.sh
M	spatial/core/resources/chiselgen/app-level/scrape.py

commit 9360c57129bea6c6ffc4207d2150cae09a165661
Merge: ecff828 98b19d7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 14:21:41 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 98b19d7e79b837cf3255755576e267d30ec077ab
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 14:21:31 2017 -0800

    logic for partial retime pipeline injection was wrong.  Fixed but some apps still failing

M	spatial/core/src/spatial/transform/PipeRetimer.scala

commit ecff828703c7f32b797642ad8d7784df53a5d795
Merge: cff71ef 5f70356
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 13:49:19 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 5f70356092ef203c9bffa661dc484c3af358dabc
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 13:48:49 2017 -0800

    fix partial retime hopefully by rounding up instead of down when injecting regs

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/transform/PipeRetimer.scala

commit cff71ef3bd5a8d2fff312221ec32d76f5543070d
Merge: 303c584 1a96cf5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 13:12:10 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 1a96cf57c309354626725a95e59746b09de0107b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 13:11:58 2017 -0800

    fix nw sw

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 303c58437abeb751d07c8ee62d511a13ebf742b9
Merge: 8bc2dea 033e35e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 11 22:29:31 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 033e35eb334ed2ea8b5b25393fcf9847e0f8a3fd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 11 22:29:13 2017 -0800

    fix para-retime thingZ

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 8bc2deaec69d14623816a17939e8825dc66a523b
Merge: 5664987 bb87427
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 11 18:52:34 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit bb87427b01516109a695063ae60027665628b858
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 11 18:52:26 2017 -0800

    turn off the para-retime when retiming disabled..

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 56649879bcb0b96b58e6a2c44f26896c30310d7e
Merge: ff8804e f09b369
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 11 18:50:14 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit f09b369dc8a7a93edd4a7d16859b48bdda561de3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 11 18:49:55 2017 -0800

    fix the para-retiming along standard signals to match the enable coming into the node.  Let's see how many things this breaks :D

M	spatial/core/resources/chiselgen/template-level/templates/Utils.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFILO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/transform/PipeRetimer.scala

commit ff8804e2f6d61d089b3044117365f7187872c548
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 11 17:32:48 2017 -0800

    auto merge

M	argon

commit d5b59a76a5ad7537b97937587c8ecb90559789de
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 11 17:32:35 2017 -0800

    fix fringeASIC dependency issues

M	argon
M	spatial/core/resources/chiselgen/template-level/build.sbt

commit 308f3db5f93cb2b70ecade8ea12c8d3434ed773f
Merge: 37fb5f8 6a720be
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 11 17:20:23 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 6a720bed4ae5d0ffdec6137df93b5f65b17a96eb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 11 17:20:00 2017 -0800

    fix double loss of precision screwing up retiming

M	spatial/core/resources/models/StratixVLatency.csv
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenMath.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/transform/PipeRetimer.scala

commit 37fb5f8b4bab4db5e6e7e43696a666b5aada4e42
Author: Raghu Prabhakar <raghup17@gmail.com>
Date:   Mon Dec 11 13:23:19 2017 -0800

    Use wildcard to include all .v and .sv files

M	spatial/core/resources/chiselgen/template-level/fringeVCS/Makefile

commit e8b86d714b9207f680353fc706e23afe8600cf8a
Author: Raghu Prabhakar <raghup17@gmail.com>
Date:   Mon Dec 11 13:16:10 2017 -0800

    Add an 'asic' build target for generated apps. The 'asic' target borrows
    from the 'vcs' target, but uses different bigIP, and will likely require
    different flags to vcs. Invoking DC, ICC etc will likely also be
    sub-targets within 'asic'.

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/app-level/Top.scala
A	spatial/core/resources/chiselgen/template-level/fringeASIC/bigIP/ASICBlackBoxes.scala
A	spatial/core/resources/chiselgen/template-level/fringeASIC/bigIP/BigIPASIC.scala
A	spatial/core/resources/chiselgen/template-level/fringeASIC/build/RetimeShiftRegister.sv
A	spatial/core/resources/chiselgen/template-level/fringeASIC/build/designware_divmod.v
A	spatial/core/resources/chiselgen/template-level/fringeASIC/build/designware_mult.v
M	spatial/core/resources/chiselgen/template-level/fringeHW/CommonMain.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeGlobals.scala
M	spatial/core/resources/files_list

commit daca38459c16b2b99678a1b5df73b5d0eacf31ea
Author: Raghu Prabhakar <raghup17@gmail.com>
Date:   Mon Dec 11 13:15:36 2017 -0800

    Update argon pointer with fringeASIC change

M	argon

commit b06ac0b7692d0a613c592de24f6f50947610a7ff
Merge: ad48726 fee7ee4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Dec 10 18:54:42 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit fee7ee4357062c430223b5dbee8feb08d92ef17f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Dec 10 18:54:11 2017 -0800

    update arithmetic to be aware of latency

M	argon
M	spatial/core/resources/chiselgen/template-level/templates/LineBuffer.scala
M	spatial/core/resources/chiselgen/template-level/templates/RegFile.scala
M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala
M	spatial/core/resources/chiselgen/template-level/templates/Types.scala
M	spatial/core/resources/chiselgen/template-level/templates/Utils.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenMath.scala

commit ad48726a4782ef96be2c2b0e4fa02472ae5a0479
Merge: 9ce3154 862faf3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Dec 9 16:23:42 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 862faf39e740f8f9306d3a5fc19468013313d770
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Dec 9 16:23:24 2017 -0800

    fix retime bug where latency was rounded down too early in the computation

M	spatial/core/src/spatial/transform/PipeRetimer.scala

commit 9ce31543e2f373a73696216aba0a4bc47a23ab04
Merge: 36f670f cc197de
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Dec 9 09:16:39 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit cc197deea984e06b156d6101c9190368f113f5fb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Dec 9 09:16:19 2017 -0800

    fix fixmul reduction crash

M	spatial/core/src/spatial/models/LatencyModel.scala

commit 36f670f32395bd33b9af659d221161177262ab46
Merge: b11e04a 51d3215
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 8 22:47:13 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 51d32158b2671e3f286979121a370908938ba1cb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 8 22:46:53 2017 -0800

    fix fifo and filo with new partial retime

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFILO.scala

commit b11e04ae56031904991acc9f7e8425e2a6327b78
Merge: 5c5b7b4 e75ce0a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 8 20:57:27 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit e75ce0a3eb6a8d0fc3ef76b78101eaf36e2f71a4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 8 20:41:03 2017 -0800

    implement partial retime registers.  Need to see if regression validates and how much this improves latencies

M	argon
M	spatial/core/resources/models/StratixVLatency.csv
M	spatial/core/resources/models/UltraScalePlusLatency.csv
M	spatial/core/resources/models/ZynqLatency.csv
M	spatial/core/src/spatial/analysis/AreaAnalyzer.scala
M	spatial/core/src/spatial/analysis/InitiationAnalyzer.scala
M	spatial/core/src/spatial/analysis/LatencyAnalyzer.scala
M	spatial/core/src/spatial/analysis/ModelingTraversal.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStateMachine.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRHackyLatencyAnalyzer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRHackyModelingTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/PlasticineLatencyModel.scala
M	spatial/core/src/spatial/dse/DSEThread.scala
M	spatial/core/src/spatial/lang/control/Foreach.scala
M	spatial/core/src/spatial/lang/control/MemReduce.scala
M	spatial/core/src/spatial/lang/control/Reduce.scala
M	spatial/core/src/spatial/metadata/SpatialMetadata.scala
M	spatial/core/src/spatial/models/LatencyModel.scala
M	spatial/core/src/spatial/models/altera/StratixVLatencyModel.scala
M	spatial/core/src/spatial/models/package.scala
M	spatial/core/src/spatial/models/xilinx/ZynqLatencyModel.scala
M	spatial/core/src/spatial/transform/PipeRetimer.scala
```

Argon commit
```
commit 51a2f49a3a1ba4d0a37350057ffc8231f50e3929
Merge: 7dfde62 4348e43
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 20:33:35 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 4348e43dc750e14382089309b6e59fe86a7e525b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 18:16:08 2017 -0800

    rever asic dep

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 14c0a89b0dd8c896113760d06d812e6b8a8db9c2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 17:54:20 2017 -0800

    add regression performance filesz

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
commit 7be432ed53b51ac4c9321248b3e1c0c645dd8ae8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 14 15:57:01 2017 -0800

    add unit test for bug #251

M	src/Regression.scala
M	src/UnitTests.scala
```

# Test summary



Creation Time- 2017-12-14_20-43-33 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- master | Spatial- 99c90 | Argon- 51a2f | Virtualized- 1a5ad | Spatial-apps- 7be43
