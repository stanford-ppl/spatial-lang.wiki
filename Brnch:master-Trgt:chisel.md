
Time elapsed: 65 minutes, 24 seconds

Flags: --multifile=5 --synth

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



## [Performance Results](https://docs.google.com/spreadsheets/d/1eAVNnz2170dgAiSywvYeeip6c4Yw6MrPTXxYkJYbHWo) 


# Pass Comments:


# Commits


Spatial commit
```
commit 363705e431e83e8982665d0906c501cfaf176ca9
Merge: 7434864 f79294e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Jan 6 00:12:42 2018 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit f79294ebaad02658f4fb902106e3a898b68d73da
Merge: d7ace8d 02d876c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 5 22:55:00 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 02d876cbcae4f3a553c2103bed9abdf1fcf0768b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 5 22:54:23 2018 -0800

    missed a change in previous commit

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 6d37c835172ed52202b9fced0788e1ead59cb90c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 5 22:40:26 2018 -0800

    fix the hang in stencil3D, which was due to the done signal that is supposed to reset the inhibitor of a pipe flashing while the retime pipeline is stalled, so fixed by special casing inhibitors to obey a delayed flow signal rather than the real-time flow signal which should be the correct thing to do, even though logic has become very complicated (works only on fridays during rain while standing on one leg?)

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 1727c6d65000945b31a1ae5b8197468b9b6a0380
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 5 22:21:32 2018 -0800

    fix syncmem gda bug with the sync sram template not respecting flow halts by routing flow signal all the way down to it

M	spatial/core/resources/chiselgen/template-level/fringeAWS/SRAMVerilogAWS.v
M	spatial/core/resources/chiselgen/template-level/fringeHW/FIFOCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/SRAM.scala
M	spatial/core/resources/chiselgen/template-level/fringeVCS/SRAMVerilogSim.v
M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala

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

commit e317797b94f79cd4891e6c1eaf717836dbedac61
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 22:49:26 2018 -0800

    auto merge

M	apps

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

commit 47f0fe078808ebd050fc741020df0f2532b8eff0
Merge: 590d256 86103b6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 18:09:30 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 86103b6f929dbd76e1928df4a14a594416bcfea9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 18:08:28 2018 -0800

    remove dependency check just to check if all apps are healthy

M	spatial/core/src/spatial/analysis/ControllerSanityCheck.scala

commit 590d256d62edf9b7b1f551beb4ae097181074aa0
Merge: 8aaa360 98295da
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 17:17:16 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 98295da29dd91bf315cc900440eb5c0055f923d1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 15:46:48 2018 -0800

    use depsOf instead of antiDepsOf

M	argon
M	spatial/core/src/spatial/analysis/ControllerSanityCheck.scala

commit 8aaa360a241947028ce873d55b7eff0c477b276a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 15:41:26 2018 -0800

    auto merge

M	apps

commit 64e9d5b4f00bf11559bf9e5c3170a981790bfbc1
Merge: 0fdb7ea 43f9f98
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 15:41:25 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 7739cf9d49c7b32e8f39598d911cf3e52413a3aa
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 15:39:15 2018 -0800

    throw error if the code exhibits bug #244 since this kind of structure is always dangerous

M	apps
M	argon
M	spatial/core/src/spatial/analysis/ControllerSanityCheck.scala

commit 43f9f987b00de7467ec04bc96140ffb9a27efe3e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 14:33:57 2018 -0800

    implement partial reduce for bug #242. Fix warnings per bug #252

M	apps
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/bigIP/BigIP.scala
M	spatial/core/resources/chiselgen/template-level/templates/Utils.scala
M	spatial/core/src/spatial/lang/control/MemReduce.scala
M	spatial/core/src/spatial/lang/control/Reduce.scala

commit c616f36de66f5047a76a1273d9b71dd9733764b5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 13:19:24 2018 -0800

    move scala hwblock into its own def so that the exit node can escape the Accel only and not the entire app

M	spatial/core/src/spatial/codegen/scalagen/ScalaGenController.scala
M	spatial/core/src/spatial/codegen/scalagen/ScalaGenDebugging.scala

commit 1f78e234730fde08b8d44b7a5f2dd05afa2e9ef8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 11:20:53 2018 -0800

    fix python error.... -_-

M	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
M	spatial/core/resources/chiselgen/app-level/scripts/report.py
M	spatial/core/resources/chiselgen/app-level/scripts/scrape.py

commit 67f81adb54ea0fed30b4a92633f707fd49701b3f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 10:14:09 2018 -0800

    fix dumb typo

M	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
M	spatial/core/resources/chiselgen/app-level/scripts/report.py
M	spatial/core/resources/chiselgen/app-level/scripts/scrape.py

commit 0037fac8d438ad1695599952f970318fd85514fa
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 2 19:36:46 2018 -0800

    try different try catch

M	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
M	spatial/core/resources/chiselgen/app-level/scripts/report.py
M	spatial/core/resources/chiselgen/app-level/scripts/scrape.py

commit 0dabf01e7a6cbf19c0c2bc71ba5d39434a53250f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 2 19:17:45 2018 -0800

    safe pygsheets writes

M	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
M	spatial/core/resources/chiselgen/app-level/scripts/report.py
M	spatial/core/resources/chiselgen/app-level/scripts/scrape.py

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

commit be4cf35618f25f2b250afffa8a91f672b6ceac12
Merge: 3e3deac dff6996
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 2 11:56:05 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit dff6996165c756c657b8da94d35e07b1500a0acd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 2 11:55:27 2018 -0800

    fix bug with double-counting instrumentation regs

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 3e3deacd287ab97992ae6b373ec580724ed434fb
Merge: 3cb5518 6adb0be
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 22:44:53 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 6adb0beaa4b5297793b7c9acdf87b244ee4b3759
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 22:43:56 2018 -0800

    fix breakpoitns bug

M	apps
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 3cb55187032e0568fd3fef65ee42a3d5da675a82
Merge: 3165fe2 9e2a07e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 18:08:03 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 9e2a07e72624e6bd61eb15b642ece0a9de1c4a5f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 18:07:07 2018 -0800

    fix reg scala script

M	apps

commit e2003fd4c560cb7aed951c016d8f8b19f6880868
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 17:51:52 2018 -0800

    make change that #234 is talking about to unify pir with fpga tile store.  Could not reproduce bug

M	spatial/core/src/spatial/lang/DRAMTransfersInternal.scala

commit 3165fe21ee14618af74f47cb767497640f9fa539
Merge: 2550cc6 f43b8f1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 17:28:56 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit f43b8f1ff4de24c8980d301934ab6939f084bb7a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 17:25:35 2018 -0800

    forgot to reference bug #103 in previous commit.  Add sleep api

M	spatial/core/src/spatial/lang/static/DebuggingApi.scala

commit bf1bb48346562c77489de16aad0e0f5b7aafd746
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 17:24:40 2018 -0800

    make generated directory tidier, add sleep api

M	apps
M	argon
M	spatial/core/resources/chiselgen/app-level/Makefile
D	spatial/core/resources/chiselgen/app-level/de1soc.mk
D	spatial/core/resources/chiselgen/app-level/instrument.sh
D	spatial/core/resources/chiselgen/app-level/regression_report.py
D	spatial/core/resources/chiselgen/app-level/regression_run.sh
D	spatial/core/resources/chiselgen/app-level/report.py
D	spatial/core/resources/chiselgen/app-level/scrape.py
D	spatial/core/resources/chiselgen/app-level/scrape.sh
A	spatial/core/resources/chiselgen/app-level/scripts/de1soc.mk
A	spatial/core/resources/chiselgen/app-level/scripts/instrument.sh
A	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
A	spatial/core/resources/chiselgen/app-level/scripts/regression_run.sh
A	spatial/core/resources/chiselgen/app-level/scripts/report.py
A	spatial/core/resources/chiselgen/app-level/scripts/scrape.py
A	spatial/core/resources/chiselgen/app-level/scripts/scrape.sh
A	spatial/core/resources/chiselgen/app-level/scripts/stats.sh
A	spatial/core/resources/chiselgen/app-level/scripts/vcs.mk
A	spatial/core/resources/chiselgen/app-level/scripts/verilator.mk
A	spatial/core/resources/chiselgen/app-level/scripts/xsim.mk
A	spatial/core/resources/chiselgen/app-level/scripts/zcu.mk
A	spatial/core/resources/chiselgen/app-level/scripts/zynq.mk
D	spatial/core/resources/chiselgen/app-level/stats.sh
D	spatial/core/resources/chiselgen/app-level/vcs.mk
D	spatial/core/resources/chiselgen/app-level/verilator.mk
D	spatial/core/resources/chiselgen/app-level/xsim.mk
D	spatial/core/resources/chiselgen/app-level/zcu.mk
D	spatial/core/resources/chiselgen/app-level/zynq.mk
M	spatial/core/resources/files_list
M	spatial/core/src/spatial/lang/static/DebuggingApi.scala

commit 99892952ff57f07bc23edf1d23d231f56ec005f2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 13:52:02 2018 -0800

    fix breakpoint mf 5/6 bug

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit f7a9d0068acf0208a83a387f3ab5dae70da0c958
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 13:34:33 2018 -0800

    hold on to regression directory longer

M	bin/regression_functions.sh

commit 2550cc6bb9a7a495ec6f95a2262a59e035981a9a
Merge: 4650ee3 7ce51f5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Dec 31 17:06:52 2017 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 7ce51f581bdfa3eb3706efaf69680d6583cd7100
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Dec 31 16:13:45 2017 -0800

    add breakpoints to solve bug #99

M	apps
M	argon
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenDebugging.scala
A	spatial/core/src/spatial/stdlib/PilotAI.scala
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



Creation Time- 2018-01-06_00-12-48 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- master | Spatial- 36370 | Argon- 1aa74 | Virtualized- 1a5ad | Spatial-apps- f0ad4
