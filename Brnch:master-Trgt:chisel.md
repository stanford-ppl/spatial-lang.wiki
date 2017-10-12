
Time elapsed: 19 minutes, 24 seconds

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
Chisel.Dense.Gibbs_Ising2D: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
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
Chisel.Fixme.GatherStore: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.KMP: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:195: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  
Chisel.Fixme.PageRank: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.ScatterGather: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.SPMV_CRS: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
Chisel.Fixme.SPMV_ELL: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit b79cae2b4fc1e3d83e67658fb2526acd22b4976f
Merge: b5bcc04 4a86b07
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 23:42:17 2017 -0700

    automerge manuallY

commit 4a86b07c0570b5b9561b7ca0e5e8f79daad8003a
Merge: 95c9a4c 385a5ad
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 23:36:48 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit 385a5adc72d0c2024efd9ddf7fe967ebbaa6ce8e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 23:36:27 2017 -0700

    move evil backporp to fixme category

M	apps

commit 95c9a4c6bb6d1c7cf5441cec11e93639719cc3b5
Author: raghu <raghup17@gmail.com>
Date:   Wed Oct 11 20:28:09 2017 -0700

    Replace ShiftRegister occurrences in templates with getRetimed

M	spatial/core/resources/chiselgen/template-level/templates/Metapipe.scala
M	spatial/core/resources/chiselgen/template-level/templates/Parallel.scala
M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala
M	spatial/core/resources/chiselgen/template-level/templates/Sequential.scala

commit d30ba43ee38b821c04887ba15ac410398e876064
Merge: d399099 8b98572
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 17:00:35 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit 8b98572b25acfa1eeede18617b866b7d0a123088
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 17:00:19 2017 -0700

    fix bound without renaming bug

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit d39909992ef615d0535d7ba6aa80b11b901684d2
Merge: b990898 bb7eec6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 15:45:36 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit bb7eec673e6e061dc8a5bbee9e113e5c4a074a39
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 15:45:19 2017 -0700

    fix reg bug

M	bin/receive.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala

commit b990898d7b8eb52726e4e6d1d09681fbef2247f2
Merge: f5c9e8b 8bffc99
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 15:15:01 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit 8bffc99e65553f5330f79aa18a0b61f9431a6471
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 15:14:28 2017 -0700

    better compression

M	argon
M	bin/receive.sh
M	bin/regression_functions.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStateMachine.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStructs.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit b6160936c843630f00631e7b3360f6b22c6279c8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 11:56:44 2017 -0700

    compress some bound syms

M	apps
M	argon
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit f5c9e8b843d56afde7faa1dab41c1ba6e829c996
Merge: e333944 9b8d325
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 10:32:17 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit 9b8d32592fe07637e2710aa65cb09b37d647ca26
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 10:31:55 2017 -0700

    forgot to merge argon in the previous one.  I would forget my head if it weren't attached to my body

M	argon

commit e333944c7b3e5fd22db4376f4a69ef24dd6f441e
Merge: e25c7cf c440fb9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 10:30:06 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit c440fb98bb3461bacbf19486d92eb9ffd71a95b6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 10:29:02 2017 -0700

    fix mf 4 bug

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit e25c7cf589bbeec43091ff6b7b7b70729819f870
Merge: 3332542 f3524da
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 20:49:58 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit f3524da2a1a7940731a84dd81a9290c0821d6e30
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 20:49:36 2017 -0700

    fix floatingpoints in multifile 5 6

M	argon

commit f1072519686a22d7a5769bfa1c7f9166c03be71d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 20:33:41 2017 -0700

    seek and destroy more multifile 5 6 stuffz'

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStructs.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenVector.scala

commit 3332542441f50ee0db72c399ea11c73aaeccdc5e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 19:54:02 2017 -0700

    auto merge

M	argon

commit 5d1eae93d62a2f6899a6d53ee68d6c9992885fc4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 19:53:36 2017 -0700

    whoops

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 94e64c89541bb91c427c8ca3a5ec66d0089a8f8f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 19:53:13 2017 -0700

    instrument compression added and fix bug

M	argon
M	bin/receive.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 938f2b6eae041640e98606c5932926440782ac02
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 18:13:16 2017 -0700

    fix convolution I guess but mainly I focused of the general fix for compressing types

M	argon
D	spatial/core/resources/chiselgen/template-level/fringeZynq/build/RetimeShiftRegister.v
M	spatial/core/resources/chiselgen/template-level/templates/RetimeShiftRegister.scala
M	spatial/core/resources/files_list
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/stdlib/Convolution.scala

commit 0e60cb513e5f2f700c1e2d7a583d2b9ea1f984b9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 16:43:04 2017 -0700

    add s10.22 for stefan, fix zynq backend, add multifilter conv

M	apps
M	argon
M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/template-level/fringeVCS/RetimeShiftRegister.sv
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/RetimeShiftRegister.v
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/settings.tcl
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/vivado.tcl
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/stdlib/Convolution.scala
A	spatial/core/src/spatial/targets/ZCU102.scala

commit cabfc9b1b5a527cb9cc5509cb56120b2a5ab18f9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 12:01:29 2017 -0700

    escape backticks in results md

M	bin/regression_functions.sh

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

commit aca067dc70d38b4371d725cf1b34d35cb504e947
Merge: f797dbe c3cb2c5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 11:28:34 2017 -0700

    Merge remote-tracking branch 'origin/develop' into fpga

commit c3cb2c5ba458de226b751297d0788e8c1fb9df71
Author: Stefan Hadjis <shadjis@stanford.edu>
Date:   Tue Oct 10 01:13:39 2017 -0700

    add missing files_list file

M	spatial/core/resources/chiselgen/app-level/Makefile
A	spatial/core/resources/chiselgen/template-level/fringeAWS/RetimeShiftRegister.sv
M	spatial/core/resources/files_list

commit f797dbe9b3963e4ef1dfd20cb329edb5d8d6074b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 9 10:45:38 2017 -0700

    unhack arbitary lambda?

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 22a5735f1a522ec329c89b25bd2faf0771243a06
Merge: d6ba2a8 b7bfab3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 9 00:08:51 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit d6ba2a8b5b0951d7618f7c6dce140e6f9afefb3a
Merge: cebe48d d755680
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 9 00:07:12 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit b7bfab3d5f7aadbb123e80637414a866ee15f021
Merge: d755680 cebe48d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 9 00:06:54 2017 -0700

    Merge remote-tracking branch 'origin/develop' into fpga

commit d755680b42e208c18e7402e13edffa6eee832934
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 9 00:06:35 2017 -0700

    whoops forgot 2 push

M	apps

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

commit 6f30d4dd568782be0e255abd13113bc27783c773
Author: raghu <raghup17@gmail.com>
Date:   Sun Oct 8 17:11:26 2017 -0700

    Re-introducing ideal DRAM simulation for N3XT memory experiments. The
    memory system can be configured with 3 environment variables:
    1: N3XT_LOAD_DELAY: Load latency in cycles (clock period assumed to be
    same as the design)
    2. N3XT_STORE_DELAY: Store latency in cycles
    3. N3XT_NUM_CHANNELS: Number of channels (max 128, capped arbitrarily).
    The current change implements multiple channels in software, where
    requests from a single channel from Top is spread out to multiple queues
    in software. This hides some of the benefits of multiple channels. A
    "true" multi-channel system will be here soon-ish.

M	spatial/core/resources/chiselgen/app-level/run.sh
M	spatial/core/resources/chiselgen/template-level/fringeVCS/DRAM.h
M	spatial/core/resources/chiselgen/template-level/fringeVCS/Top-harness.sv
M	spatial/core/resources/chiselgen/template-level/fringeVCS/sim.cpp
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/files_list

commit ee85ca3eec2d11713495503b282c65f22a5937d1
Author: raghu <raghup17@gmail.com>
Date:   Sun Oct 8 17:10:16 2017 -0700

    Layer of indirection to map big addresses into 32-bit address space to play well with other simulators

A	spatial/core/resources/chiselgen/template-level/fringeVCS/AddrRemapper.h

commit c4db8ecf65a8a056595fae2fca9056e688be9c3d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 21:06:15 2017 -0700

    fix sm bug if notDone is a bound sym

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStateMachine.scala

commit ec66155b7aa9b63a3dc5be1c70e6e030ca5033af
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 19:38:19 2017 -0700

    fix linebufs

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala

commit 1804719a9a971f1a36b89cbf5c2d5c2d48ba753a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 19:14:48 2017 -0700

    fix unrforeach

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 4d782239d9ac76f5f0a824722196c00edbcf98fa
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 19:09:34 2017 -0700

    fix fifo filo

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFILO.scala

commit 7814ff148e8ab35cef57a89ebb3076da413dda71
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 18:08:17 2017 -0700

    wtf is going on with these inihibit sigs...

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 1d2d50ba237103e5503ae580d8b4126cdc171fc0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 17:54:28 2017 -0700

    fix inhibitor bug

M	bin/run_regression.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 49cce518b3da831e452d81f877aca0e95758ee5c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 16:10:36 2017 -0700

    squished more buggy bugs in LUT and reg reset

M	bin/run_regression.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala

commit fca046565acb88324899709dba101b3dfeefabfb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 16:03:54 2017 -0700

    fix bug with sramload

M	bin/receive.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit ac65acadf3d35939aaa8181ca1c7c60710cc3f1e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 15:55:44 2017 -0700

    scrub mf 5 6 more

M	argon
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenMath.scala

commit bc803535c83fc8b014466184e33d95747b07c00e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 15:38:35 2017 -0700

    more mf 5 stuff'
    and fix travis button

M	argon
M	bin/regression_functions.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRetiming.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStateMachine.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenVector.scala

commit 0ba31c2464100d30f1092f4595b1feecd1bc46f5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 11:34:43 2017 -0700

    add thredz to be server specific in reg

M	bin/receive.sh
M	bin/regression_functions.sh

commit d4c5f8ba621cdd5a98ea13c572e2f493b0464bc6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 11:33:00 2017 -0700

    add fix32, uint, sint to mf 5 6, add server specific sbt opts for regression, add flags from regression

M	apps
M	argon
M	bin/receive.sh
M	bin/regression_functions.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala

commit 51956694e46632ff628085a6a68157d3752be867
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 09:19:03 2017 -0700

    prettier print

M	bin/regression_functions.sh

commit 8525c48be8b18357851b4064d7b16c24ab6d96c9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 09:17:40 2017 -0700

    fix sm apps

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit e001e29ada9dd31bdd6d8529234a33236b6db6bc
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 08:59:42 2017 -0700

    remove servers

M	bin/run_regression.sh

commit becfa320efbc914e4c8ce1bc0d36c4e0cd848161
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 6 16:49:06 2017 -0700

    fix bug in sm

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStateMachine.scala

commit c788f8dd22abfbaf92335cf8cc2f7190b0bb866f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 6 16:31:50 2017 -0700

    fix some mf 5 to take new signals and update regerssion

M	argon
M	bin/regression_functions.sh
M	bin/run_regression.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala

commit e593a9bc0fb13b5a3da0e3e204de71995c1b1d0e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 6 14:18:35 2017 -0700

    remove tucson bc it is using sbt 1.0.0

M	bin/run_regression.sh

commit 3cda157c37fa2c352a0b1d0e8c1de1c7d6be7973
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 6 13:49:50 2017 -0700

    add some crap to xsim and continual updates to new reg

M	bin/receive.sh
M	bin/regression_functions.sh
M	bin/run_regression.sh
M	spatial/core/resources/chiselgen/template-level/fringeXSIM/Makefile
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/include/cl_dram_dma.h
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/include/sh_dpi_tasks.h
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/scripts/top.vivado.f
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/scripts/waves.tcl
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/src/test_dram_dma.c
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/src/test_null.c
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_ddr.sv
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_dram_dma.sv
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_int.sv
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_null.sv
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_peek_poke.sv
A	spatial/core/resources/chiselgen/template-level/fringeXSIM/verif/test_peek_poke_pcis_axsize.sv

commit aef332c2560fe41474ff0543b652565ee0e7e40e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 6 13:28:47 2017 -0700

    fix env stuff

M	apps
M	bin/receive.sh
M	bin/regression_functions.sh

commit 96916433587ddf9a31e41fd3c40dc0cd778ae94c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 6 12:45:59 2017 -0700

    more fixing attemptypoos

M	bin/receive.sh
M	bin/regression_functions.sh

commit 6fed7968ea4ca5415b50f72379d7b54376be42af
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 6 11:42:54 2017 -0700

    another dang test

M	apps

commit 3a63adf19c7d6c209fdcad15e48479f139a37fda
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 6 11:30:54 2017 -0700

    testing

M	apps

commit 48e01f7831ce7c198cd67ff22aacf86ec2ed0df2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 6 11:15:17 2017 -0700

    more reg testing'
    p

M	apps

commit 591de81ae7b03f005c78f6fb83e94ad751c6f790
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 6 10:59:53 2017 -0700

    new reg test

M	README.md
M	apps

commit a85221da63f3ddf81e0be0d8c62ecba44a9dd016
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 22:42:35 2017 -0700

    another try for reg

M	bin/regression_functions.sh
M	bin/run_regression.sh

commit 5a784c4fdb349f81cba7d210d5ad155fd6333e33
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 21:16:04 2017 -0700

    update reg

M	bin/regression_functions.sh
M	bin/run_regression.sh

commit e758493066ba4fc783cf168d40d6b3eff0e67b1f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 20:47:44 2017 -0700

    fix string issue'

M	apps

commit 31b4de072d693a9bef339445de794cfb2b984e03
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 20:29:34 2017 -0700

    revamp regression

M	apps
M	bin/receive.sh
M	bin/regression_functions.sh
M	bin/run_regression.sh

commit cb459ecc883650aec497af089f05e0d999df6259
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 17:56:04 2017 -0700

    include argon too

M	argon

commit fed8cbc2e4c36ea6c4de3cf6487ba0c1a0419098
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 17:55:53 2017 -0700

    move ready/valid signals to boolMap

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit c8e3a1e7420ec328cb8dd53276d182a4740bab0a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 15:50:40 2017 -0700

    add multifile 6, it is the old 5 and the new 5 is the same as 4 with bool wire separation

M	argon

commit dc53bb0ca9b83389911b68b327dead06416d5993
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 15:45:10 2017 -0700

    fix quoting of constant retimed value, add manchester to regression, another monkey patch for multifile 5 ooh ooh ah ah

M	bin/receive.sh
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRetiming.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 0368cf93046fd85e3f2cad3ab15022cbb9ac0fcf
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 13:05:59 2017 -0700

    some updoots

M	apps
M	bin/run_regression.sh
M	spatial/core/resources/files_list

commit f382146eb4b7ece3a14ce99ea5ce16836ea6a0db
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 10:49:55 2017 -0700

    get rid of filo file that was all commented

D	spatial/core/resources/chiselgen/template-level/templates/FILO.scala

commit f7c36a96bf7311e88e4398ef7667a0cdcf9162df
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 10:38:16 2017 -0700

    sync up with new regerssion

M	apps

commit 006a8fb5e87152168a315be3559c5e13b8a99926
Merge: 8e9b1ad 0e5f5d5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 10:37:47 2017 -0700

    Merge remote-tracking branch 'origin/develop' into fpga

commit 8e9b1adc3fb982449397534cb23fbc12971ed6a7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 10:36:47 2017 -0700

    fixed booboo with stack

M	spatial/core/resources/chiselgen/template-level/templates/Counter.scala

commit 0e5f5d524c3402b6960906b02da2c50d4c005323
Merge: 63d968c 9ed110e
Author: raghu <raghup17@gmail.com>
Date:   Thu Oct 5 03:11:10 2017 -0700

    Merge branch 'develop' of https://github.com/stanford-ppl/spatial-lang into develop

commit 63d968ca0e78b10c456ca5cd153b642a2ef69485
Author: raghu <raghup17@gmail.com>
Date:   Thu Oct 5 03:10:46 2017 -0700

    More retiming shift registers changed to use blackbox

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 1d3b0808535872f2bb8133e44cf8fc688c0ab34b
Author: raghu <raghup17@gmail.com>
Date:   Thu Oct 5 02:35:43 2017 -0700

    Use helper method 'getRetime' to instantiate blackbox retiming registers

M	spatial/core/resources/chiselgen/template-level/fringeVCS/Makefile
M	spatial/core/resources/chiselgen/template-level/templates/Utils.scala
M	spatial/core/resources/files_list

commit 928e62ecc7457df56aa0842b60653825b90b8c08
Author: raghu <raghup17@gmail.com>
Date:   Thu Oct 5 02:35:00 2017 -0700

    Add Retime shift register black box and sv file with DC directives

A	spatial/core/resources/chiselgen/template-level/fringeVCS/RetimeShiftRegister.sv
A	spatial/core/resources/chiselgen/template-level/templates/RetimeShiftRegister.scala

commit 9ed110eec64b5a18827c2047dc362611eaeabb4c
Merge: 02919c2 4c9aba3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 4 23:55:08 2017 -0700

    Merge remote-tracking branch 'origin/compile' into fpga

commit 02919c2a77f658637f0e7055f8e4a5635e081d96
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 4 23:54:28 2017 -0700

    fix some remaining validation and codegen issues

M	apps
M	spatial/core/resources/chiselgen/template-level/templates/Counter.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 4c9aba3f11dc5525a359ec863c688127f95fac3f
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Oct 4 21:11:53 2017 -0700

    sync

M	apps

commit 87f4c44d91be3194c80c44d1f0c3dd2fdd63aa6f
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Oct 4 19:06:52 2017 -0700

    sync

M	argon

commit c361782cac5cead3f1f08a7a561b4dbc2bb0cef1
Merge: ae0dbe7 9985f6a
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Oct 4 18:55:21 2017 -0700

    Merge remote-tracking branch 'origin/develop' into compile

commit ae0dbe74b765f858a2d3cce44a995b0451945621
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Oct 4 18:50:35 2017 -0700

    Update regression

M	apps
M	argon
M	bin/regression
M	spatial/core/resources/scalagen/FixedPoint.scala

commit 9985f6ae4db008aca0e7c1299fc234f2ad10d249
Merge: 40777e6 53d0cc2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 4 18:42:07 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit 53d0cc2dcb91e21220aca2649bfb47c495d19eef
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 4 18:41:59 2017 -0700

    fix more instrument mistakes

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 40777e6e3952fc9592185034f30ad544487db706
Merge: febbe57 68429e7
Author: raghu <raghup17@gmail.com>
Date:   Wed Oct 4 18:21:17 2017 -0700

    Merge branch 'develop' of https://github.com/stanford-ppl/spatial-lang into develop

commit febbe579f2602ede288be7b8f337865bd9ffc6c6
Author: raghu <raghup17@gmail.com>
Date:   Wed Oct 4 18:20:45 2017 -0700

    Temporarily remove 4 channel support on F1

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/cppgen/fringeAWS/design/cl_dram_dma.sv_TEMPLATE

commit 68429e7a33bd2f56a54821397492bf400b4bf366
Merge: 88aef34 efd2688
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 4 18:12:13 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit efd26888ea737cc96619b973c1a4fe3c7862cc44
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 4 18:11:41 2017 -0700

    make statically configured counters possible for bug #233

M	spatial/core/resources/chiselgen/template-level/templates/Counter.scala
M	spatial/core/resources/chiselgen/template-level/templates/FIFO.scala
M	spatial/core/resources/chiselgen/template-level/templates/Innerpipe.scala
M	spatial/core/resources/chiselgen/template-level/templates/LineBuffer.scala
M	spatial/core/resources/chiselgen/template-level/templates/Metapipe.scala
M	spatial/core/resources/chiselgen/template-level/templates/Sequential.scala
M	spatial/core/resources/chiselgen/template-level/tests/templates/Counter.scala
M	spatial/core/resources/chiselgen/template-level/tests/templates/Launcher.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenCounter.scala

commit 384b6c34618f019e316301e43e3b82463b6c3104
Merge: 3ed2849 7c43164
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Oct 4 16:52:36 2017 -0700

    merge, add lazyvar fix for Partitions in PIR gen

commit 88aef34264002e9d65f75c1b3c34e4b5a0fc2d66
Merge: 7c43164 b8234df
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 4 14:50:51 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit b8234dfd2b040ebf67bc2254e21d7a112dbff9f4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 4 14:50:29 2017 -0700

    fixed a stray _done for ertime

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit c453e9911934a40de8befe4372f9b7a56047363a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 4 14:46:21 2017 -0700

    more fixes for retime + multifile 5 not playing nicely.  Did you buy that toaster yet?

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 7c43164624d8dea7963827e0c98f770b4c7e1259
Merge: 7dcc339 a1baadc
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 4 11:00:39 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit a1baadc37e797e8506eb7edc5b992606329eb96e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 4 11:00:00 2017 -0700

    fix more stray unswapped signals

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala

commit 3ed284991955cf1b89e8e4c3e83da26b5cdd0be0
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Oct 4 02:07:54 2017 -0700

    sync

M	apps
M	bin/regression

commit 7bbe042d7b1323c3e0619aebf4f8f7d7e90d08b3
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Oct 4 01:01:24 2017 -0700

    MAC! (but not used yet)

M	spatial/core/src/spatial/lang/Math.scala
M	spatial/core/src/spatial/nodes/Math.scala

commit 7dcc3394aca9809f520e8f1dbd6d3a2b703c5dfa
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 3 23:34:20 2017 -0700

    auto merge

M	argon

commit 0a22e1cec8cd9b7ee06cfb79069c349e8207dc84
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 3 23:33:51 2017 -0700

    fix more multifile 5 things.  Still, buy a toaster if you want something guarnateed to work

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFILO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStateMachine.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 0ee099c5eef325374a7ef2519a92b0851e61f5d9
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Oct 3 19:04:27 2017 -0700

    sync

M	apps

commit 75905c71967d433b15ddeb9934553b252cdd392e
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Oct 3 18:59:01 2017 -0700

    added regression 'script'

A	bin/regression

commit 300d783ee0f23e90f741ee026456a7b9a635104c
Merge: f98011c 5601a77
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Oct 3 18:40:23 2017 -0700

    merge develop

commit f98011c1289c4f20459dbc03f02611d595daec6b
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Oct 3 18:38:25 2017 -0700

    sync

M	apps

commit fa7b39a042a68dde3a0b29e10d77ac5e59f33f92
Merge: 95a7dc8 27d194f
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Oct 3 18:37:51 2017 -0700

    Config is part of State now!

commit 8895d673b0a3cdf2db47312e26d8c67377e9912f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 3 17:30:18 2017 -0700

    fix missing swaps

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 1b3a506a17dada33fec14f97c833bb86405ee232
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 3 17:20:34 2017 -0700

    fix blockreduce2d, but did some very dangerous things to get it working.  If you want a guarantee, buy a toaster

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit f9241b1cb1340ec06a23681500eada2f6a2cc8b0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 3 13:45:48 2017 -0700

    bool wire separation for mf=5

M	argon
M	bin/regression_functions.sh
M	spatial/core/resources/chiselgen/template-level/fringeXSIM/Makefile
M	spatial/core/resources/cppgen/fringeXSIM/FringeContext.h
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStateMachine.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 95a7dc87fdbe831617c0a32b3d8479abd43cd1b2
Merge: f03350e 882b7e4
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Sun Oct 1 23:34:52 2017 -0700

    Updating to thread-safe Config

commit f03350ed81ae566e6d12eea7a088f1d38dd6c092
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Fri Sep 29 20:15:51 2017 -0700

    refactoring config to be part of state

M	argon
M	spatial/core/src/spatial/SpatialConfig.scala
M	spatial/core/src/spatial/lang/static/SpatialApi.scala
```

Argon commit
```
commit 6e75aeeb3473d58be7f4a558eebb8a517b4bd22f
Merge: 438a1b2 cb27660
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 23:41:35 2017 -0700

    Merge remote-tracking branch 'origin/pre-master'

commit cb27660e9cc3e57d19cf16582183671b1530de88
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 15:13:54 2017 -0700

    better compression

M	core/src/argon/codegen/Codegen.scala
M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 5cd7e96603a2f4db479d75fe48f953ad9910612b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 11:56:02 2017 -0700

    compress some bound syms

M	core/src/argon/codegen/Codegen.scala
M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 621eacba4ad178b8287a3711aded4a621619b4b2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 10:31:32 2017 -0700

    fix mf 4 bug

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit eeeb94d5e5bb5e727138e6065b8475be45021ea9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 20:49:27 2017 -0700

    fix float mf 5 6

M	core/src/argon/codegen/Codegen.scala

commit 18216d59cf1c9b6c4f5a29984aa848ea2ecdafb4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 19:51:40 2017 -0700

    fix mf 5 6 and new compression scheme

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 425ace55ff598a3a5c86617ba0e138085e9a64c3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 18:12:23 2017 -0700

    general fix for compression

M	core/src/argon/codegen/Codegen.scala
M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 77a9ff34941cfe8bc64c084610a9f73b47700547
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 10 16:41:42 2017 -0700

    add s 10 22 fixpt for stefan

M	core/src/argon/codegen/Codegen.scala
M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 8d1f74a6e093d0752a4f268cf8d568c483331f52
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 15:55:33 2017 -0700

    scrubbed multifile 5 6 more

M	core/src/argon/codegen/chiselgen/ChiselGenFixPt.scala

commit 0b0f8f248b5ae576e2f8c8d487b2d6780ea76847
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 15:38:13 2017 -0700

    more mf bugs fixed

M	core/src/argon/codegen/Codegen.scala
M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 7d0e598abcc1dd46bcb12479191f18e20387ac78
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 11:32:05 2017 -0700

    add uint, sint, and fix32 to mf 5/6

M	core/src/argon/codegen/Codegen.scala
M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala
M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala
M	core/src/argon/codegen/chiselgen/ChiselGenFixPt.scala

commit 5518a7e784f228030686e5e01d87eb86743dacf7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 6 16:31:29 2017 -0700

    add sym remaps to multifile 5

M	core/src/argon/codegen/Codegen.scala
M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala
M	core/src/argon/codegen/chiselgen/ChiselGenBoolean.scala
M	core/src/argon/codegen/chiselgen/ChiselGenFixPt.scala

commit cb1d36b2f25262cd1cca665c9aab700f05e1f608
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 17:55:33 2017 -0700

    fix something with quotinig I think

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit fbf97b2b36c1df239d0235609c251e50f8cc55b4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 5 15:50:10 2017 -0700

    add multifile 6, which is the old 5 and the new 5 is like 4 with bool wire remapping

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala
M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala

commit e05f73300dc5e79b66d4d008ed68697928f6dec4
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Oct 4 19:06:40 2017 -0700

    Have to use _ rather than _= in setter method in macro

M	forge/src/forge/lazyvar.scala

commit 0a0d62a968372f908aefe4702f26fcb0035488ca
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Oct 4 18:49:24 2017 -0700

    Moved startup print to compileProgram method

M	core/src/argon/ArgonApp.scala

commit 1dba7e6c432510cce7aa413543b84c1c053f1879
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Oct 4 16:52:13 2017 -0700

    merge, add lazyvar macro

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala
A	forge/src/forge/lazyvar.scala

commit 50be624700afc4ad6e30095ce3fa594ee86ba372
Merge: f506cf0 8600976
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Oct 4 13:52:01 2017 -0700

    Merge remote-tracking branch 'origin/develop' into compile

commit 86009761a271aff4b21d5ad809609b1989f41336
Merge: 82e7b64 1f6bdce
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 3 23:34:12 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit f506cf0f120fba02bae8e29a0c8dcde7dbfeed3e
Merge: d5a0030 82e7b64
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Oct 3 18:39:38 2017 -0700

    Merge remote-tracking branch 'origin/develop' into compile

commit d5a00309db319bff919b66a8a5a1d2557312d886
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Oct 3 18:37:33 2017 -0700

    Config is part of State now!

M	core/src/argon/ArgonApp.scala
M	core/src/argon/ArgonAppRunner.scala
M	core/src/argon/ArgonExceptions.scala
M	core/src/argon/analysis/AccessPatternAnalyzer.scala
M	core/src/argon/codegen/Codegen.scala
M	core/src/argon/codegen/FileGen.scala
M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala
M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala
M	core/src/argon/codegen/cppgen/CppFileGen.scala
M	core/src/argon/codegen/dotgen/DotCodegen.scala
M	core/src/argon/codegen/dotgen/DotFileGen.scala
M	core/src/argon/codegen/dotgen/DotGenBoolean.scala
M	core/src/argon/codegen/dotgen/DotGenFixPt.scala
M	core/src/argon/core/Config.scala
D	core/src/argon/core/Globals.scala
M	core/src/argon/core/State.scala
M	core/src/argon/core/cake/LayerReporting.scala
M	core/src/argon/core/cake/LayerStatements.scala
M	core/src/argon/core/cake/package.scala
M	core/src/argon/graphs/Graph.scala
M	core/src/argon/interpreter/Interpreter.scala
M	core/src/argon/lang/MetaAny.scala
M	core/src/argon/lang/Struct.scala
M	core/src/argon/transform/ForwardTransformer.scala
M	core/src/argon/transform/SubstTransformer.scala
M	core/src/argon/traversal/BlockTraversal.scala
M	core/src/argon/traversal/CompilerPass.scala
M	core/src/argon/traversal/IRPrinter.scala
M	core/src/argon/traversal/Traversal.scala
M	core/src/argon/util/Report.scala
M	core/test/argon/test/AtomicWriteTests.scala
M	core/test/argon/test/HashMapTests.scala
M	core/test/argon/test/MirroringTest.scala
M	core/test/argon/test/Test.scala

commit 1f6bdceb70faef6cfcdd85a7ff7cd0130020987c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 3 13:45:10 2017 -0700

    fix more bool wire separation stuff for mf=5

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala
M	core/src/argon/codegen/cppgen/CppCodegen.scala

commit 82e7b646cb26aa4be411ef7fa43b0fb2ca34a1b6
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 3 11:37:58 2017 -0700

    bug fix to macro

M	forge/src/forge/api.scala

commit 5c227268cf00cb8dcd0d6016f66752336d6f5ed1
Merge: 3ccc24a 6bb14d5
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Sun Oct 1 23:35:08 2017 -0700

    Merge remote-tracking branch 'origin/develop' into compile

commit 3ccc24a54ff1214c4d773b8924d0486bfcfc5ae6
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Sun Oct 1 23:35:03 2017 -0700

    updating to thread-safe Config

M	core/src/argon/ArgonApp.scala
M	core/src/argon/core/Config.scala
M	core/src/argon/util/ArgParser.scala

commit fc34739799e551ad5c77513edf092e834df9ce29
Merge: dc296cd e064558
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Fri Sep 29 20:20:38 2017 -0700

    Merge remote-tracking branch 'origin/develop' into compile

commit dc296cde8ad489c0496d87ec61196f1b1201651a
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Fri Sep 29 20:15:41 2017 -0700

    Refactoring config to be part of state

M	core/src/argon/ArgonApp.scala
M	core/src/argon/ArgonArgParser.scala
M	core/src/argon/core/Config.scala
M	core/src/argon/core/State.scala
M	core/src/argon/core/cake/ArgonCake.scala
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
commit 2b9916e3a13c6ad04bd530c97d59b53479ae4eb8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 11 23:36:12 2017 -0700

    move backprop to fixme

M	src/Regression.scala
```

# Test summary



Creation Time- 2017-10-11_23-42-22 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- master | Spatial- b79ca | Argon- 6e75a | Virtualized- 1a5ad | Spatial-apps- 2b991
