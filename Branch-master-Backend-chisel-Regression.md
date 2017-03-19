
Edited at Sun Mar 19 14:49:42 PDT 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



**pass.9_SingleFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SingleFifoLoad.csv)  
**pass.8_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleTileLoadStore.csv)  
**pass.7_DeviceMemcpy**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_DeviceMemcpy.csv)  
**pass.6_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleSequential.csv)  
**pass.5_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoad.csv)  
**pass.4_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest2D.csv)  
**pass.3_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MemTest1D.csv)  
**pass.2_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Niter.csv)  
**pass.22_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoPushPop.csv)  
**pass.21_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ChangingCtrMax.csv)  
**pass.20_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SequentialWrites.csv)  
**pass.1_FileSplitter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FileSplitter.csv)  
**pass.17_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce2D.csv)  
**pass.15_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlockReduce1D.csv)  
**pass.14_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Memcpy2D.csv)  
**pass.13_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleFold.csv)  
**pass.12_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SimpleReduce.csv)  
**pass.11_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_FifoLoadStore.csv)  
**pass.10_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ParFifoLoad.csv)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_InOutArg.csv)  
<----failed_execution_validation.18_MultiplexedWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MultiplexedWriteTest.csv)  
<--------------------failed_app_spatial_compile.16_UnalignedLd[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_UnalignedLd.csv)  
<----------------------------failed_app_initialized.19_BubbledWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BubbledWriteTest.csv)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_ScatterGather.csv)  
<------------------------failed_app_not_written.1_SMV[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_SMV.csv)  


# DENSE:



**pass.6_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_OuterProduct.csv)  
**pass.1_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_DotProduct.csv)  
**pass.0_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_TPCHQ6.csv)  
<----failed_execution_validation.5_BlackScholes[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_BlackScholes.csv)  
<--------failed_execution_nonexistent_validation.4_MatMult_outer[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_outer.csv)  
<--------failed_execution_nonexistent_validation.2_MatMult_inner[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_MatMult_inner.csv)  
<------------failed_execution_backend_crash.7_Kmeans[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_Kmeans.csv)  
<----------------failed_compile_cpp_crash.3_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/comptimes_master_chisel_GDA.csv)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_chisel.csv) 


# Pass Comments:

 (BlackScholes)  Remember to change the exp, square, and log hacks, which was a hack so we can used fix point numbers

# Commits


Spatial commit
```
commit 45e6eb7721b940224536d6280973c6ae49681c57
Merge: d76b8c6 ecdc185
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Mar 19 13:15:43 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit ecdc185324b2646f3447478f704ff57a6ca572a1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Mar 19 13:14:28 2017 -0700

    fix cpp dram generation. boost regression time. change dram analizer name

M	apps/src/UnitTests.scala
M	bin/regression_functions.sh
A	src/spatial/analysis/ArgMappingAnalyzer.scala
D	src/spatial/analysis/DRAMAddrAnalyzer.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Utils.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala

commit d0964b102bee2e31a9bd4131d0594c227ff0b2fe
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Mar 18 20:01:27 2017 -0700

    fix some issues with nbuf sram but it still may not work in complicated cases. Change mapping for drams to their streams because one dram needs one argin but should be on differnt streams for different directions or else the fring signals get overwritten incorrectly. matmult outer generality change

M	apps/src/MatMult_outer.scala
M	apps/src/UnitTests.scala
M	src/spatial/Spatial.scala
M	src/spatial/analysis/DRAMAddrAnalyzer.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/analysis/UnrolledControlAnalyzer.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/app-level/verilator.mk
M	src/spatial/codegen/chiselgen/resources/template-level/templates/SRAM.scala

commit c411eb01fd60488a577942f9acbf24f1ebd1c077
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Mar 17 15:49:16 2017 -0700

    fix blackscholes typing

M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenStructs.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Utils.scala

commit 3e683a8db45a6daf71447d8a1e8bafecde62b798
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Mar 17 14:49:07 2017 -0700

    fix printline in bubbled

M	apps/src/UnitTests.scala

commit 83c181b5f9eefee4d163e1557d14b9a2b8ec6c83
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Thu Mar 16 20:42:17 2017 -0700

    make regression a little harder

M	apps/src/MatMult_outer.scala

commit 80a213787ba578e6adb1a64c03cbe4fc29455292
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Thu Mar 16 20:29:46 2017 -0700

    change matmults to be more regression friendly. add regression time. Deprecate a long-awaited thing in gencontroller

M	apps/src/MatMult_inner.scala
M	apps/src/MatMult_outer.scala
M	apps/src/UnitTests.scala
M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 18b75c2cf49a9653708bf14463e8f1fed4b3e035
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Thu Mar 16 18:27:03 2017 -0700

    try changing parfifodeq signal to see if it fixes fifoload and fifoloadstore

M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit f0ca54c3a855867459e4ec3a6ede6ebfd4e9fc97
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Thu Mar 16 15:00:22 2017 -0700

    fix matmult inner maybe yay

M	.gitignore
M	apps/src/MatMult_inner.scala
M	apps/src/OuterProduct.scala

commit 014e9b4180bb064812f456cdc5d3896eda7387be
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Thu Mar 16 14:18:51 2017 -0700

    change rules again for an StreamInner's hasStreamIns logic in codegen.  If it is a streaminner with a real streamIn, or a streaminner that is not a unitpipe, then we allow the done to happen when the enable is off

M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 69d9a62dee8e5e8d8eddedf79fcbf3e49fd71bf4
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Thu Mar 16 13:50:42 2017 -0700

    fix multiwr apps

M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 4a84cdc7a4518e5076c854fe6860083de0a6b8e5
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Thu Mar 16 13:35:44 2017 -0700

    fix fifoloadstore by changing some connections with stream enable, fifo pop, and wdata valid signals.  Maybe broke other apps

M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 086de1724ba67883e375033a0bd5886441ed6faa
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Wed Mar 15 23:35:30 2017 -0700

    fifo arbiter fix where it thought empty fifos are active

M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOArbiter.scala

commit 975ee7f425e2bcbb3c31b8a9fdc78c974e4e3231
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Wed Mar 15 22:40:22 2017 -0700

    fix bug when we alternate between loads stores

M	apps/src/OuterProduct.scala
M	apps/src/UnitTests.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGCore.scala

commit 37180791947aac4b95bd503adeb448532023a0c8
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Wed Mar 15 22:06:28 2017 -0700

    fix pointer trickiness between std vectors and mallocs

M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala

commit e2ed0e125aa4169472b2d3fb6c9f38f636c58a15
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Wed Mar 15 20:06:06 2017 -0700

    working on 2d arrays but getting segfault

M	apps/src/UnitTests.scala
M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala

commit a8f312b403ea14792194b24e864bcbafd02adc2e
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Wed Mar 15 14:46:01 2017 -0700

    changed rule for inner pipe done signalling. May be more correct

M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Innerpipe.scala

commit 036322ca7c470c8573415772f6a7a5214ae3c7a6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Mar 15 02:12:42 2017 -0700

    fixed memcpy2d with stream stages handled the right way. not sure what may have broke along the way though

M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOArbiter.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Counter.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Innerpipe.scala

commit 5840a2bc39277044134e35a91754b3ac4d10556a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 14 19:04:06 2017 -0700

    make sw drain dramQ before finishing

M	apps/src/UnitTests.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGCore.scala
M	src/spatial/codegen/cppgen/resources/fringeSW/Callbacks.h
M	src/spatial/codegen/cppgen/resources/fringeSW/DUTTester.h
M	src/spatial/codegen/cppgen/resources/fringeSW/PeekPokeTester.h

commit bda66ed33cc63e5d9ce5fdc573da45c756fb5f08
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 14 12:29:56 2017 -0700

    fix some unit etst compiles, 2d still broke

M	apps/src/UnitTests.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Innerpipe.scala

commit 90f059fd486666d00cc39d81f1636fbe86e5ca93
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 14 10:11:06 2017 -0700

    fix src quote bug

M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/app-level/run.sh

commit f60e4f50d13d150176373fd8353876e02366bb70
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 13 22:29:40 2017 -0700

    fix peekpoketester

M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/cppgen/resources/fringeSW/PeekPokeTester.h

commit a0463adef6cdcd64029352ad921be8208ea54347
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 13 20:12:50 2017 -0700

    add some dram sim delay and fix stream ctr enabling

M	apps/src/UnitTests.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/StreamAnalyzer.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenStream.scala

commit 970940675366e969eae29a424ccc4117f7c6666b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 13 00:57:19 2017 -0700

    fix parfifo

M	apps/src/UnitTests.scala

commit 85e9c2bc8808158ffb596c64274290ccf8eefeef
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Mar 13 00:39:49 2017 -0700

    fix infinite wdata push

M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 21733bac19f7ce73c9fe53aff56f3639d7945100
Author: raghu <raghup17@gmail.com>
Date:   Sun Mar 12 15:07:19 2017 -0700

    Decouple DRAM request and response handling. Added new API in
    PeekPokeTester to register functions that need to be called every cycle.
    Useful to monitor DRAM queues and poke responses.

M	src/spatial/codegen/cppgen/resources/fringeSW/Callbacks.h
M	src/spatial/codegen/cppgen/resources/fringeSW/DUTTester.h
M	src/spatial/codegen/cppgen/resources/fringeSW/PeekPokeTester.h

commit 5c668f35941668f001fa84a7f84838be9c1b3156
Author: raghu <raghup17@gmail.com>
Date:   Sun Mar 12 00:15:46 2017 -0800

    - Fix tag logic in FifoArbiter to respond in one cycle after enq or deq.
    - Use addrFifo's tag to drive dataFifo arbitration, as the same FIFO needs
    to be selected for arbitration in both places
    - Expose an 'almostEmpty' signal from FIFOCore to indicate that the next
    deq will empty the FIFO

M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOArbiter.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOCore.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGCore.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/UpDownCtr.scala

commit d53c44d7ff028eb0b53fadefb11db0c062afca95
Author: raghu <raghup17@gmail.com>
Date:   Sat Mar 11 21:29:14 2017 -0800

    Force-flush VCD output every 10 cycles

M	src/spatial/codegen/cppgen/resources/fringeSW/DUTTester.h
M	src/spatial/codegen/cppgen/resources/fringeSW/PeekPokeTester.h

commit 48098274749f56fdd0ec96e27d03e28106f9ab08
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 9 18:48:31 2017 -0800

    parfifoload strangeness

M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/resources/fringeSW/Callbacks.h

commit e3fa07fdb97c14ca64710e500b2bbd2f64fc24bb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 9 14:41:36 2017 -0800

    2d mem things compile but are still broken.  ParFifoLoad also hanging. Something with tag/addr slicing is messed up

M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 0e9cb4b8795d9aa8889b31ef4761c3e19f4a228a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 9 10:58:48 2017 -0800

    fix ctr_en miswiring

M	bin/receive.sh
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenCounter.scala

commit c1d21fe9801cc97a35babce83fbde8266b013838
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 23:30:43 2017 -0800

    fix unr counter usage

M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit fe46215c0e5cf6f3d9a8232aa88fa919082dd36d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 23:27:21 2017 -0800

    change counter generation for stream childs. may be busted

M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenCounter.scala

commit 6f1750407d0ccf44b14b1bdfcb0bf56981a3a778
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 23:16:35 2017 -0800

    working on 2d loads, stream controller counter copies

M	apps/src/UnitTests.scala
M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenCounter.scala

commit 7c3eb280dd735ec8d6e580d0913b8dca027e2db1
Merge: 2dc122c d8909c3
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 22:37:55 2017 -0800

    Merge remote-tracking branch 'origin/compile' into fpga

commit d8909c30f498031d272cbd4f920a5858fdac7990
Merge: 20c8f69 2d95d70
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Mar 8 20:31:15 2017 -0800

    Added loop invariant register reads

commit 2dc122c0049e2040fc944b75234344ce82355dfa
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 20:15:25 2017 -0800

    fix dram trasnfer math

M	apps/src/UnitTests.scala
M	src/spatial/api/DRAMTransfers.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Parallel.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala

commit 20c8f69d299bb96a15cad170c7960f18e100f241
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Mar 8 19:46:04 2017 -0800

    Line buffer, reg file, and shift register in progress

M	apps/src/UnitTests.scala
M	src/spatial/Spatial.scala
A	src/spatial/api/LineBuffers.scala
A	src/spatial/api/RegisterFile.scala
A	src/spatial/api/ShiftRegisters.scala

commit 2d95d7051a5a7d85966d959c5128849db23d8971
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 19:44:32 2017 -0800

    catch new kind of error in reg test

M	bin/regression_functions.sh

commit 3c37798b9cd09ea60d785ffbfb764284236b450a
Merge: f128a5d b661671
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 19:35:18 2017 -0800

    merge changes and work on UnalignedLD

commit f128a5d03638bebbb46c04d684ad0c6a52d4f63f
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 17:32:03 2017 -0800

    fix tile loader and reg test

M	apps/src/UnitTests.scala
M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOArbiter.scala

commit 46643007e390e5ca36249b254763744ffe6cde12
Author: raghu <raghup17@gmail.com>
Date:   Wed Mar 8 11:30:23 2017 -0800

    Temporarily load/store just one burst

M	apps/src/UnitTests.scala

commit 4d5ddfba896fd3f5177fa7e554919ad3ff11263d
Author: raghu <raghup17@gmail.com>
Date:   Wed Mar 8 11:27:08 2017 -0800

    Fix arbitration logic at empty (initial) stage in FIFOArbiter

M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOArbiter.scala

commit 387407d0e0f9df3be2a5859057e493b2b6903c5a
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 01:21:43 2017 -0800

    re-added _ready signal that was erroneously removed

M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala

commit 1c065a27806e9f192129ca9f79814b9b13a11533
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 01:11:36 2017 -0800

    fixed tile store maybegit add src/spatial/codegen/*

M	apps/src/UnitTests.scala
M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit a6b2f2242b77b2b3b1ad759e342215fc009239cb
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 00:20:43 2017 -0800

    remove some warnings and fix issues with parallel reads and tile load into srams

M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/DRAMAddrAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/analysis/StreamAnalyzer.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/Bundles.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/SRAM.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Utils.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Accum.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Launcher.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala

commit 9cde87debdd4d5e4aad65d39bb81c11b964161c2
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 22:26:46 2017 -0800

    tile load done right

M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGCore.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/Bundles.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala
M	src/spatial/codegen/cppgen/resources/fringeSW/Callbacks.h
M	src/spatial/codegen/cppgen/resources/fringeSW/DUTTester.h

commit d26e9a0d97e323c33a8b52d4581846bb6770a3c9
Merge: 140589b 1bb6f95
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 21:34:04 2017 -0800

    Merge remote-tracking branch 'origin/fringe' into fpga

commit 140589b167100e9d7a53c5aefa5d21a6b4cf7a19
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 16:58:31 2017 -0800

    weirdness with cpp arrays

M	src/spatial/analysis/DRAMAddrAnalyzer.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala

commit ab072288de2eeb43982f572040ff201b1f9b27ad
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 16:06:09 2017 -0800

    fix nbuf ctr

M	src/spatial/codegen/chiselgen/resources/template-level/templates/Counter.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala
M	src/spatial/codegen/cppgen/resources/fringeSW/Callbacks.h

commit 1bb6f95bd544f099b25232d97ef6822468b2e4e1
Author: Raghu Prabhakar <raghup17@gmail.com>
Date:   Tue Mar 7 15:47:58 2017 -0800

    Integrate AXI4 bridge to access DRAM from AccelTop

M	src/spatial/codegen/chiselgen/resources/app-level/Top.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FringeZynq.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGToAXI4Bridge.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeZynq/vivado.tcl

commit b4e492a2a4948a235893c4eec9addb5d5cd8b281
Author: raghu <raghup17@gmail.com>
Date:   Tue Mar 7 12:52:33 2017 -0800

    Add AXI4 bridge to FringeZynq, AXI interface to Top's ZynqInterface

M	src/spatial/codegen/chiselgen/resources/app-level/Top.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FringeZynq.scala

commit 6478c992837b1390829b24b5f9d5e8e6cb84db98
Author: raghu <raghup17@gmail.com>
Date:   Tue Mar 7 12:35:58 2017 -0800

    Add AXI4 bundle, MAG to AXI4M bridge

A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGToAXI4Bridge.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/Bundles.scala

commit f43938c39a35020c4b2deb298c8db118e957b69b
Author: raghu <raghup17@gmail.com>
Date:   Tue Mar 7 12:35:27 2017 -0800

    Use DRAM ready signal in Fringe

M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Fringe.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGCore.scala
M	src/spatial/codegen/cppgen/resources/fringeSW/DUTTester.h

commit 1226c3fe7a99b01047dd6edfe2625e1d48e87133
Author: raghu <raghup17@gmail.com>
Date:   Tue Mar 7 12:34:52 2017 -0800

    Remove symlink and vcd file with sim-clean

M	src/spatial/codegen/chiselgen/resources/app-level/Makefile

commit 61828775d70ef4df2c2df1f958aa69b32b4ebdaa
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 10:53:25 2017 -0800

    arg fix

M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala

commit 2d63dd722d8c15d1f63892c392a58075bb304a02
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 10:49:40 2017 -0800

    fix many arg thing

M	src/spatial/analysis/DRAMAddrAnalyzer.scala
M	src/spatial/analysis/UnrolledControlAnalyzer.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala

commit f671b60d17242e16869f7243439cd80795892eda
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 10:38:26 2017 -0800

    cpp changes to properly do host transfers

M	src/spatial/Spatial.scala
M	src/spatial/analysis/DRAMAddrAnalyzer.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/analysis/UnrolledControlAnalyzer.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/cppgen/CppGenController.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala
M	src/spatial/codegen/cppgen/CppGenReg.scala

commit 3c61aabb75e8c568b061228fac787b5a60f759af
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 01:55:14 2017 -0800

    fix tile load

M	apps/src/DotProduct.scala
M	apps/src/MatMult_inner.scala
M	apps/src/MatMult_outer.scala
M	apps/src/TPCHQ6.scala
M	apps/src/UnitTests.scala
M	bin/regression_functions.sh
M	src/spatial/Spatial.scala
M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/analysis/StreamAnalyzer.scala
M	src/spatial/api/DRAMTransfers.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Launcher.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala
M	src/spatial/codegen/cppgen/CppGenReg.scala
M	src/spatial/codegen/cppgen/resources/fringeSW/Callbacks.h

commit b6616710d595f48f7c4ad40122663a2650d6c9aa
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Mar 7 01:24:43 2017 -0800

    Added Cycle-accurate sim generation (WIP). Changed DRAM transfer addresses and sizes to be byte-based rather than word-based

M	src/spatial/api/DRAMTransfers.scala
M	src/spatial/codegen/scalagen/ScalaGenDRAM.scala
A	src/spatial/codegen/simgen/SimCodegen.scala
A	src/spatial/codegen/simgen/SimFileGen.scala
A	src/spatial/codegen/simgen/SimGenArray.scala
A	src/spatial/codegen/simgen/SimGenArrayExt.scala
A	src/spatial/codegen/simgen/SimGenAssert.scala
A	src/spatial/codegen/simgen/SimGenBool.scala
A	src/spatial/codegen/simgen/SimGenController.scala
A	src/spatial/codegen/simgen/SimGenCounter.scala
A	src/spatial/codegen/simgen/SimGenDRAM.scala
A	src/spatial/codegen/simgen/SimGenFIFO.scala
A	src/spatial/codegen/simgen/SimGenFixPt.scala
A	src/spatial/codegen/simgen/SimGenFltPt.scala
A	src/spatial/codegen/simgen/SimGenHashMap.scala
A	src/spatial/codegen/simgen/SimGenHostTransfer.scala
A	src/spatial/codegen/simgen/SimGenIfThenElse.scala
A	src/spatial/codegen/simgen/SimGenMath.scala
A	src/spatial/codegen/simgen/SimGenMixedNumeric.scala
A	src/spatial/codegen/simgen/SimGenPrint.scala
A	src/spatial/codegen/simgen/SimGenRange.scala
A	src/spatial/codegen/simgen/SimGenReg.scala
A	src/spatial/codegen/simgen/SimGenSRAM.scala
A	src/spatial/codegen/simgen/SimGenStream.scala
A	src/spatial/codegen/simgen/SimGenStringCast.scala
A	src/spatial/codegen/simgen/SimGenStructs.scala
A	src/spatial/codegen/simgen/SimGenText.scala
A	src/spatial/codegen/simgen/SimGenUnrolled.scala
A	src/spatial/codegen/simgen/SimGenVector.scala
A	src/spatial/codegen/simgen/SimGenVoid.scala
A	src/spatial/codegen/simgen/resources/Controllers.scala
A	src/spatial/codegen/simgen/resources/Data.scala
A	src/spatial/codegen/simgen/resources/Module.scala
A	src/spatial/codegen/simgen/resources/State.scala
M	src/spatial/transform/UnitPipeTransformer.scala
M	test/spatial/tests/BankingTests.scala

commit 496f32fa994598544464e86ca447922b9563bbef
Merge: e24308d 3f08c2a
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Mar 6 19:06:06 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into compile

commit e24308d1bde2df8d1792631fa90f6e83d829bd84
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Mar 6 19:05:28 2017 -0800

    Updates to node classes

M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/api/Vectors.scala
M	src/spatial/transform/UnitPipeTransformer.scala
M	test/spatial/tests/BankingTests.scala

commit 3f08c2a40b2a3515293c219bffa730b538031a81
Merge: b6123e3 d0f8b40
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Mar 6 17:59:40 2017 -0800

    burst addr calculations getting downcasted, but hw seems to be doing the correct thing at least

commit b6123e365f81d9e92345d5af70779ff940143afb
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Mar 6 12:56:48 2017 -0800

    change tile size to one burst

M	apps/src/UnitTests.scala

commit d0f8b400639a6d8d0e88f21f092236528327243b
Author: raghu <raghup17@gmail.com>
Date:   Mon Mar 6 12:52:59 2017 -0800

    Recognize 'aws' as a valid target

M	src/spatial/codegen/chiselgen/resources/template-level/Top.scala

commit 148fc8f2619dacd8b97f5489faedff0d7f0a12ef
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Mar 6 12:14:31 2017 -0800

    some hacks for tile load. Need to get parallelization properly and set fifo enq enables properly

M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FF.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGCore.scala

commit a25a3d83683518cb45437272f8fa98854e13a835
Merge: e0bcd19 98b802b
Author: raghu <raghup17@gmail.com>
Date:   Mon Mar 6 11:18:56 2017 -0800

    Merge branch 'tmp_raghu' into fringe
    
    Conflicts:
    	src/spatial/codegen/chiselgen/resources/app-level/Makefile

commit 946538d40ad942c4a0b76d5844d890682f63680d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Mar 5 11:23:01 2017 -0800

    fix filegen

M	src/spatial/codegen/chiselgen/ChiselGenStream.scala

commit 56593314616b4d18ca1f58e5b4f8194753f519ac
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sat Mar 4 23:26:39 2017 -0800

    fix memory but sims quit early

M	apps/src/UnitTests.scala
M	src/spatial/codegen/cppgen/resources/fringeSW/Callbacks.h

commit d316fa2dc0c207db1029d9c79632c0c04f4718ff
Merge: 0b9fa8c 934eda6
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sat Mar 4 10:11:52 2017 -0800

    fix tile loader

commit 934eda625c7b6fd96715d01a5d75fb79bfd07d60
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Fri Mar 3 22:55:44 2017 -0800

    Buffer coalescing

M	src/spatial/analysis/BankingMetadata.scala
M	src/spatial/analysis/MemoryAnalyzer.scala
M	src/spatial/api/DRAMTransfers.scala
M	test/spatial/tests/BankingTests.scala

commit 98b802b3d9ca77016feb5107801cf95c65694351
Author: Stefan Hadjis <shadjis@stanford.edu>
Date:   Fri Mar 3 22:37:32 2017 -0800

    checkin for Raghu

M	src/spatial/Spatial.scala
M	src/spatial/codegen/chiselgen/resources/app-level/Makefile
A	src/spatial/codegen/cppgen/CppGenFringeCopy.scala
A	src/spatial/targets/AWS_F1.scala

commit e0bcd197495ad539b62abab11638a3aed9a75e7a
Author: raghu <raghup17@gmail.com>
Date:   Fri Mar 3 01:01:30 2017 -0800

    - Integrate Fringe software API for Zynq
    - Ensure that the 'reset' signal passed to AccelTop is negated at the
    TopModule, as AXI comes with an active low reset but the design assumes
    an active high reset.

M	src/spatial/codegen/chiselgen/resources/app-level/Makefile
A	src/spatial/codegen/chiselgen/resources/app-level/zynq.mk
M	src/spatial/codegen/chiselgen/resources/template-level/Top.scala
A	src/spatial/codegen/cppgen/resources/fringeZynq/FringeContext.h
A	src/spatial/codegen/cppgen/resources/fringeZynq/FringeContextBase.h
A	src/spatial/codegen/cppgen/resources/fringeZynq/FringeContextZynq.h
A	src/spatial/codegen/cppgen/resources/fringeZynq/Makefile
A	src/spatial/codegen/cppgen/resources/fringeZynq/ZynqAddressMap.h
A	src/spatial/codegen/cppgen/resources/fringeZynq/ZynqUtils.cpp
A	src/spatial/codegen/cppgen/resources/fringeZynq/ZynqUtils.h
A	src/spatial/codegen/cppgen/resources/fringeZynq/utils/run.sh
A	src/spatial/codegen/cppgen/resources/fringeZynq/utils/set_perms

commit 0b9fa8cb94a4ada38b41a69bed15a63a65a2bcea
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Mar 3 00:47:57 2017 -0800

    some temporary changes to fringeSW templates

M	src/spatial/codegen/cppgen/resources/fringeSW/Callbacks.h
M	src/spatial/codegen/cppgen/resources/fringeSW/FringeContextSim.h
M	src/spatial/codegen/cppgen/resources/fringeSW/PeekPokeTester.h

commit 7b6c80dfb63961b409261f5b98ccb00e11b7c4e1
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Mar 2 18:27:34 2017 -0800

    work on cpp side of codegen

M	apps/src/UnitTests.scala
M	src/spatial/analysis/TreeGenSpatial.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	src/spatial/codegen/chiselgen/ChiselGenStructs.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
A	src/spatial/codegen/chiselgen/resources/app-level/Top.scala
D	src/spatial/codegen/chiselgen/resources/template-level/Top.scala
M	src/spatial/codegen/chiselgen/resources/template-level/TopTest.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Accel.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Counter.scala
M	src/spatial/codegen/cppgen/CppGenController.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala

commit 6882f12f44823d36c7644ca2b7e8df456276242b
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Mar 2 17:29:43 2017 -0800

    Added parallelized stream enq/deq. Changed dequeue to have write effect, since it changes contents of fifo/stream

M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/StreamAnalyzer.scala
M	src/spatial/api/FIFOs.scala
M	src/spatial/api/Streams.scala
M	src/spatial/api/UnrolledOps.scala
M	src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	src/spatial/codegen/scalagen/ScalaGenStream.scala
M	src/spatial/codegen/scalagen/ScalaGenUnrolled.scala
M	src/spatial/transform/UnrollingTransformer.scala

commit 57b582c19c87bdb4ec1086d6aa6c3d9e32799ea5
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Mar 2 16:27:37 2017 -0800

    Memory analyzer coalescing wip

M	src/spatial/analysis/MemoryAnalyzer.scala

commit ec65bb9c56bef6000349e132e933846708c2d0ca
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Mar 2 15:53:37 2017 -0800

    add tile load support

M	src/spatial/analysis/TreeGenSpatial.scala
M	src/spatial/codegen/chiselgen/ChiselGenCounter.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	src/spatial/codegen/chiselgen/ChiselGenStructs.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CounterChainCore.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CounterCore.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOCore.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGCore.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MuxN.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/RegFile.scala

commit c21aabdd79d6d3f6e724b01c912e0e331aafcb62
Author: raghu <raghup17@gmail.com>
Date:   Thu Mar 2 15:18:55 2017 -0800

    Add static files required for Zynq shell
    Update makefile and CommonMain to generate verilog and build with vivado

M	src/spatial/codegen/chiselgen/resources/app-level/Makefile
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CommonMain.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeZynq/AXI4LiteToRFBridgeVerilog.v
A	src/spatial/codegen/chiselgen/resources/template-level/fringeZynq/Makefile
A	src/spatial/codegen/chiselgen/resources/template-level/fringeZynq/convert_bitstream
A	src/spatial/codegen/chiselgen/resources/template-level/fringeZynq/devicetree.dtb
A	src/spatial/codegen/chiselgen/resources/template-level/fringeZynq/fsbl.elf._
A	src/spatial/codegen/chiselgen/resources/template-level/fringeZynq/u-boot.elf._
A	src/spatial/codegen/chiselgen/resources/template-level/fringeZynq/vivado.tcl

commit d21eba4b6e800cef1a240a81069e6d2d36f783a1
Author: raghu <raghup17@gmail.com>
Date:   Thu Mar 2 14:04:20 2017 -0800

    Add static files required to handle AXI, modify Top as needed.

M	src/spatial/codegen/chiselgen/resources/template-level/Top.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/AXI4LiteToRFBridge.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FringeZynq.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/Buffer.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/Bundles.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/Fragmenter.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/Nodes.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/Parameters.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/Protocol.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/RegisterRouter.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/SRAM.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/Test.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/ToTL.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/axi4/package.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/diplomacy/AddressDecoder.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/diplomacy/LazyModule.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/diplomacy/Nodes.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/diplomacy/Parameters.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/diplomacy/package.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/util/GenericParameterizedBundle.scala

commit c3e762a2e949532e9d4f4e769d93c42827409a73
Author: raghu <raghup17@gmail.com>
Date:   Thu Mar 2 13:33:26 2017 -0800

    Instantiate target-specific versions of Top
    Remove TopTest.scala

M	src/spatial/codegen/chiselgen/resources/template-level/Top.scala
D	src/spatial/codegen/chiselgen/resources/template-level/TopTest.scala

commit 1646673ff63ee6da536a6257063242111d2fcd4d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Mar 2 11:07:30 2017 -0800

    remove some warns

M	src/spatial/codegen/chiselgen/resources/app-level/run.sh
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/IdealMemory.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MemoryStreamer.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Pulser.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/SRAM.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/UpDownCtr.scala

commit 4fe19707974ea79ffd12d172e039d3a26b3bd597
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Mar 2 10:58:08 2017 -0800

    got inoutarg working end to end

M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/resources/app-level/Makefile
M	src/spatial/codegen/chiselgen/resources/template-level/Top.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOArbiter.scala
D	src/spatial/codegen/cppgen/resources/cppDeliteArrayTupint32_tint32_t.h

commit ba2cef0004513d316074f0a72ddfe65bd55bc80c
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 1 17:36:54 2017 -0800

    laptop keeps dying even with charger plugged in.  Working on fringe

M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/resources/app-level/Makefile
M	src/spatial/codegen/chiselgen/resources/template-level/Top.scala
M	src/spatial/codegen/chiselgen/resources/template-level/TopTest.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Accum.scala

commit 7e5fc035259340c01e39988a1328fbd34bd3accd
Merge: 45bf825 f3e901e
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 1 15:45:00 2017 -0800

    merge fringe for completeness

commit 45bf8257239e489eee297cd535524c178f91a881
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 1 15:40:21 2017 -0800

    working on fringe changes

A	bin/clean_backlog.sh
M	bin/run_backlog.sh
M	src/spatial/Spatial.scala
M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/analysis/StreamAnalyzer.scala
M	src/spatial/codegen/chiselgen/ChiselGenAlteraVideo.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/ChiselGenStream.scala
A	src/spatial/codegen/chiselgen/resources/app-level/verilator.mk
A	src/spatial/codegen/chiselgen/resources/template-level/Top.scala
A	src/spatial/codegen/chiselgen/resources/template-level/TopTest.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Accel.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CommonMain.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Counter.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CounterChainCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CounterCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Depulser.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FF.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOArbiter.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Fringe.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/GCD.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/IdealMemory.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MemoryStreamer.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MuxN.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Pulser.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/RegFile.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/SRAM.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/UpDownCtr.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala

commit acfa98ac8db3963857585b9abb04e3bac0fdc03f
Merge: d2113ae 5b8bd71
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 1 10:38:40 2017 -0800

    merge stream loaders

commit d2113ae1957ce4bce1437e21a03c119e23861bf7
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 1 10:36:42 2017 -0800

    add sgd and smv

A	apps/src/SGD.scala
A	apps/src/SMV.scala

commit 5b8bd715e2265aab8c8e2b0dc2519bb6f83028ba
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Mar 1 00:36:15 2017 -0800

    Tile load/store, scatter, and gather in streaming form. Added Scala codegen rules for these. All unit tests for Scala currently passing again.

M	src/spatial/Spatial.scala
M	src/spatial/analysis/MemoryAnalyzer.scala
M	src/spatial/api/DRAMTransfers.scala
M	src/spatial/api/Streams.scala
M	src/spatial/codegen/scalagen/ScalaGenDRAM.scala
A	src/spatial/codegen/scalagen/ScalaGenStream.scala

commit 90779169c13ed2feab03b24fa04f073181c095a9
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Feb 28 10:10:55 2017 -0800

    fix kmeans hanging

M	apps/src/Kmeans.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala

commit db6738bab4dd6ed418877718200e08d783f5a620
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 28 05:26:12 2017 -0800

    Streaming burst and scatter/gather. Still needs implementation of StreamIn/StreamOut for any codegen to work properly. May require more work to couple streams correctly (possibly add Fringe nodes?).

M	src/spatial/Spatial.scala
M	src/spatial/analysis/BankingMetadata.scala
M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/DRAMAddrAnalyzer.scala
M	src/spatial/analysis/MemoryAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/PipeLevelAnalyzer.scala
M	src/spatial/analysis/SpatialAccessAnalyzer.scala
M	src/spatial/analysis/TreeGenSpatial.scala
M	src/spatial/analysis/UnrolledControlAnalyzer.scala
M	src/spatial/api/AlteraVideo.scala
D	src/spatial/api/BurstTransfers.scala
A	src/spatial/api/DRAMTransfers.scala
M	src/spatial/api/DRAMs.scala
M	src/spatial/api/FIFOs.scala
M	src/spatial/api/SRAMs.scala
M	src/spatial/api/Streams.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/pirgen/PIRAllocation.scala
M	src/spatial/codegen/pirgen/PIRScheduler.scala
M	src/spatial/codegen/scalagen/ScalaGenDRAM.scala
M	src/spatial/targets/DE1.scala
M	src/spatial/targets/FPGATarget.scala
M	src/spatial/transform/RegisterCleanup.scala
M	src/spatial/transform/TransferSpecialization.scala
M	src/spatial/transform/UnrollingTransformer.scala

commit 802e435257ce4bd71b91f53080386dcb0f646ce3
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 27 20:28:03 2017 -0800

    fix quoting bug in kmeans

M	src/spatial/codegen/chiselgen/ChiselGenStructs.scala
M	src/spatial/codegen/cppgen/CppGenCounter.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenFIFO.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala
M	src/spatial/codegen/cppgen/CppGenMath.scala
M	src/spatial/codegen/cppgen/CppGenReg.scala
M	src/spatial/codegen/cppgen/CppGenSRAM.scala
M	src/spatial/codegen/cppgen/CppGenUnrolled.scala
M	src/spatial/codegen/cppgen/CppGenVector.scala

commit be1b26a371ecb1e4090ee48be022988406b5f0ce
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 27 20:06:56 2017 -0800

    fix hashmap segfaults

M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Accum.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Counter.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Delay.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/FF.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/FIFO.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Innerpipe.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/MemController.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Metapipe.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Parallel.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/SRAM.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Sequential.scala

commit 3b70b34e6bc8dd5dcb659ae01f455ab069d9c48b
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 26 23:33:26 2017 -0800

    fixed hashmap and struct on chisel and cpp side

M	apps/src/Kmeans.scala
M	src/spatial/Spatial.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/ChiselGenStructs.scala
M	src/spatial/codegen/cppgen/CppGenVector.scala
A	src/spatial/codegen/cppgen/resources/cppDeliteArrayTupint32_tint32_t.h
M	src/spatial/codegen/cppgen/resources/cppDeliteArrayint32_t.h

commit f3e901ea41b52a7f8d6126459e2f1e939a96cb02
Author: raghu <raghup17@gmail.com>
Date:   Sat Feb 25 16:45:45 2017 -0800

    Do not delete .v files in Makefile

M	src/spatial/codegen/chiselgen/resources/app-level/Makefile

commit 1b32057307acb6283baaf34c842a275757bb7fb9
Author: raghu <raghup17@gmail.com>
Date:   Fri Feb 24 18:47:12 2017 -0800

    Support 'aws-sim' target in Makefile, pass target name to hardware build
    process.

M	src/spatial/codegen/chiselgen/resources/app-level/Makefile

commit 28176d1e8991c67b3cd8b3d57a468d2a3fdf2dfc
Author: raghu <raghup17@gmail.com>
Date:   Fri Feb 24 18:28:26 2017 -0800

    Update Fringe with usage of Decoupled() interfaces, support to directly
    pass argins, argouts, enable, and done from Top based on target.

M	src/spatial/codegen/chiselgen/resources/template-level/Top.scala
M	src/spatial/codegen/chiselgen/resources/template-level/TopTest.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Accel.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Fringe.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MemoryStreamer.scala
M	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/RegFile.scala

commit dda6766da3693bcafa1394a2ee07a5dacc2c6d8d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 24 18:12:46 2017 -0800

    video api updates

M	src/spatial/api/AlteraVideo.scala
M	src/spatial/codegen/chiselgen/ChiselGenAlteraVideo.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenFIFO.scala
M	src/spatial/codegen/cppgen/CppGenStream.scala

commit 615de157db022cb65331720b7f1415946fd2d17a
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 24 17:42:42 2017 -0800

    fix silly bugsZ

M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/StreamAnalyzer.scala
M	src/spatial/api/AlteraVideo.scala
M	src/spatial/codegen/chiselgen/ChiselGenAlteraVideo.scala

commit 4026b26d8e1b1896396e483532ddf16530421c3a
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 24 17:30:36 2017 -0800

    fix some video stuff.  Alphaconversion support. struct support

M	apps/src/Kmeans.scala
M	bin/regression_functions.sh
M	src/spatial/Spatial.scala
M	src/spatial/api/AlteraVideo.scala
M	src/spatial/codegen/chiselgen/ChiselGenAlteraVideo.scala
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
A	src/spatial/codegen/chiselgen/ChiselGenStructs.scala
M	src/spatial/codegen/cppgen/CppGenAlteraVideo.scala

commit 5fec2cd57bc5c992b2d06428ae74905553b22707
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 24 10:52:40 2017 -0800

    remove faulty println

M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Accum.scala

commit 782cba31749f1143086bee7106a5baf78d1e5f18
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 24 10:52:21 2017 -0800

    Update README.md

M	README.md

commit e4139b5db821883365f3be72b19099b541673659
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 24 10:30:34 2017 -0800

    add more types of accumulators

M	bin/regression_functions.sh
M	src/spatial/analysis/TreeGenSpatial.scala
M	src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Accum.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Types.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Accum.scala
M	src/spatial/codegen/chiselgen/resources/template-level/tests/templates/Launcher.scala

commit 6810fc4ffe6dd3710f787f89800b98551bafadb0
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Fri Feb 24 05:37:56 2017 -0800

    Fixed (?) issue #5

M	src/spatial/transform/RegisterCleanup.scala

commit 6101928be1ff3308ef7d34d7e170dd75b1cd7185
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Fri Feb 24 04:14:35 2017 -0800

    Fix Issue #6 w/ corresponding argon update

M	docs/source/cpu/transfer.rst
M	src/spatial/api/Controllers.scala
M	src/spatial/api/UnrolledOps.scala
M	src/spatial/transform/UnrollingTransformer.scala

commit 7b7ea559921694eaf309fa2fcc5c1a11e9aec305
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 19:13:42 2017 -0800

    had to move treegen back because directory isn't created yet

M	src/spatial/Spatial.scala

commit 4add8f654d7a865ef9cfbea2f060bfef5a0b92a1
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 18:39:55 2017 -0800

    make tree gen happen before codegen. Fix unrolled bug

M	bin/receive.sh
M	src/spatial/Spatial.scala
M	src/spatial/analysis/TreeGenSpatial.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 39c283999200ad59ca089b60bd2294f54130e9de
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 17:30:52 2017 -0800

    reg changes on the machines. portland back up and running

M	bin/receive.sh
M	bin/regression_functions.sh

commit 651df5e834e1af7e22be2f60700070961d1797ed
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 10:47:04 2017 -0800

    fix new outer accum bug

M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 6842f49e586bc96a4f032ba913cbb20798858b0a
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 10:27:05 2017 -0800

    1 to 1 memory transfers work now

M	apps/src/UnitTests.scala

commit dba26996a2a0dd5b9403a1b6d48c17a2494d64b2
Merge: b933bfc f05f9e5
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 10:17:38 2017 -0800

    Merge remote-tracking branch 'origin/compile' into fpga

commit b933bfc8d2b6bfd1276c109fcb46982e3fd69d81
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 10:14:55 2017 -0800

    add some altera utils

M	bin/receive.sh
M	src/spatial/codegen/chiselgen/ChiselGenAlteraVideo.scala
A	src/spatial/codegen/chiselgen/resources/altera-goodies/AlteraBundles.scala

commit f05f9e5382430f6ba677fa66d879a924fe25bef9
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Thu Feb 23 01:43:20 2017 -0800

    Added load and store operating directly on DRAMs

M	src/spatial/api/DRAMs.scala
M	src/spatial/api/FIFOs.scala
M	src/spatial/api/SRAMs.scala

commit dcdbf56f7829826e13f4d901220ca8305e3e7845
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 01:35:55 2017 -0800

    and with aggressive file splitting

M	bin/regression_functions.sh

commit 63968a0901d702f918aa822240d354f8fb9b865a
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 01:35:30 2017 -0800

    try again with normal file splitting

M	bin/regression_functions.sh

commit 59d3587db9587339bc13f0e03ea3002d94618c32
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 22 22:43:25 2017 -0800

    Resolve Issue #4

M	apps/src/Video.scala
M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/MemoryAnalyzer.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	src/spatial/transform/RegisterCleanup.scala

commit 25fa81abec37e1ee28b0a7eaf9a27c55a6f30ed3
Merge: 1cb383c c62f509
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 22 21:53:36 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into compile

commit c62f509ba91a854b8727ed6860e5ac164b15c20e
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 22 20:42:39 2017 -0800

    switch to super multifile gengit add bin/regression_functions.sh

M	bin/regression_functions.sh

commit 8be089074d00821e775ff17767ca072c65765234
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 22 20:41:47 2017 -0800

    fix reg bug, and last push before super multifile gen

M	apps/src/Kmeans.scala
M	apps/src/UnitTests.scala
M	bin/regression_functions.sh

commit 201bdc74bb48a2194a4e1484bff2237fe691f857
Author: raghu <raghup17@gmail.com>
Date:   Wed Feb 22 16:52:01 2017 -0800

    Re-add run.sh

A	src/spatial/codegen/chiselgen/resources/app-level/run.sh

commit 942c2eeed31833b835c14aaabd438d15561488f9
Author: raghu <raghup17@gmail.com>
Date:   Wed Feb 22 10:58:27 2017 -0800

    Remove extra indent for MemStreamsBundle

M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala

commit 0f60d4d5082e7cf81f6a21eec3c1880084f7ff6d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 22 10:30:41 2017 -0800

    update to reg test

M	bin/regression_functions.sh

commit 1cb383c89345ada42a96a57e2aeb4087f5b56735
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 22 05:18:38 2017 -0800

    Use Avalon struct bus in Video example

M	apps/src/Video.scala
M	src/spatial/targets/DE1.scala

commit d3933cf6215383768308eb70aaa8cb2701f4114a
Merge: 3dfae84 e25428c
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 22 05:10:22 2017 -0800

    Fix conflict (it wasn't real..)

commit 3dfae8493c29d53105071aef1961e06156f20a64
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 22 05:09:17 2017 -0800

    Spatial uses argon macros now. Added @struct defintion of 'Avalon' bus to video example

M	apps/src/Video.scala
M	project/Build.scala

commit a1921c1c2c00be26d2eea8cb06a985a352f14368
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 21:16:56 2017 -0800

    Ignore *.o, *.d (cpp compilation artifacts) from version control

M	.gitignore

commit 144176dfca3361827233999e7c8eca86b983e8bb
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 21:16:09 2017 -0800

    Move Cpp existing static files into a 'datastructures' dir. Create a new
    'fringeSW' static file dir for Fringe harness.

D	src/spatial/codegen/cppgen/resources/cppDeliteArraybool.h
D	src/spatial/codegen/cppgen/resources/cppDeliteArraycppDeliteArrayint32_t.h
D	src/spatial/codegen/cppgen/resources/cppDeliteArraydouble.h
D	src/spatial/codegen/cppgen/resources/cppDeliteArrayint32_t.h
D	src/spatial/codegen/cppgen/resources/cppDeliteArrays.h
D	src/spatial/codegen/cppgen/resources/cppDeliteArraystring.h
D	src/spatial/codegen/cppgen/resources/cppDeliteStructs.h
D	src/spatial/codegen/cppgen/resources/cppDeliteVariables.h
D	src/spatial/codegen/cppgen/resources/cppRefbool.h
D	src/spatial/codegen/cppgen/resources/cppRefcppDeliteArraybool.h
D	src/spatial/codegen/cppgen/resources/cppRefcppDeliteArraycppDeliteArrayint32_t.h
D	src/spatial/codegen/cppgen/resources/cppRefcppDeliteArraydouble.h
D	src/spatial/codegen/cppgen/resources/cppRefcppDeliteArrayint32_t.h
D	src/spatial/codegen/cppgen/resources/cppRefcppDeliteArraystring.h
D	src/spatial/codegen/cppgen/resources/cppRefint32_t.h
D	src/spatial/codegen/cppgen/resources/cppRefstring.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppDeliteArraybool.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppDeliteArraycppDeliteArrayint32_t.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppDeliteArraydouble.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppDeliteArrayint32_t.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppDeliteArrays.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppDeliteArraystring.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppDeliteStructs.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppDeliteVariables.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppRefbool.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppRefcppDeliteArraybool.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppRefcppDeliteArraycppDeliteArrayint32_t.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppRefcppDeliteArraydouble.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppRefcppDeliteArrayint32_t.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppRefcppDeliteArraystring.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppRefint32_t.h
A	src/spatial/codegen/cppgen/resources/datastructures/cppRefstring.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/Config.cpp
A	src/spatial/codegen/cppgen/resources/datastructures/static/Config.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteCpp.cpp
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteCpp.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteCppProfiler.cpp
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteCppProfiler.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteCppRandom.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteDatastructures.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteFileInputStream.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteFileOutputStream.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteFileSystem.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteMemory.cpp
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteMemory.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteNamespaces.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteString.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/DeliteThreadPool.cpp
A	src/spatial/codegen/cppgen/resources/datastructures/static/MultiLoopSync.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/cppDeliteArray.cpp
A	src/spatial/codegen/cppgen/resources/datastructures/static/cppHashMap.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/cppInit.cpp
A	src/spatial/codegen/cppgen/resources/datastructures/static/cppInit.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/cppList.cpp
A	src/spatial/codegen/cppgen/resources/datastructures/static/cppList.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/cppRef.cpp
A	src/spatial/codegen/cppgen/resources/datastructures/static/cppRef.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/pcmHelper.cpp
A	src/spatial/codegen/cppgen/resources/datastructures/static/pcmHelper.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/standalone/DeliteStandaloneMain.cpp
A	src/spatial/codegen/cppgen/resources/datastructures/static/standalone/DeliteStandaloneMain.h
A	src/spatial/codegen/cppgen/resources/datastructures/static/standalone/Makefile.standalone
A	src/spatial/codegen/cppgen/resources/fringeSW/Callbacks.h
A	src/spatial/codegen/cppgen/resources/fringeSW/DUT.h
A	src/spatial/codegen/cppgen/resources/fringeSW/DUT.mk
A	src/spatial/codegen/cppgen/resources/fringeSW/DUTTester.h
A	src/spatial/codegen/cppgen/resources/fringeSW/FringeContext.h
A	src/spatial/codegen/cppgen/resources/fringeSW/FringeContextBase.h
A	src/spatial/codegen/cppgen/resources/fringeSW/FringeContextSim.h
A	src/spatial/codegen/cppgen/resources/fringeSW/PeekPokeTester.h
D	src/spatial/codegen/cppgen/resources/static/Config.cpp
D	src/spatial/codegen/cppgen/resources/static/Config.h
D	src/spatial/codegen/cppgen/resources/static/DeliteCpp.cpp
D	src/spatial/codegen/cppgen/resources/static/DeliteCpp.h
D	src/spatial/codegen/cppgen/resources/static/DeliteCppProfiler.cpp
D	src/spatial/codegen/cppgen/resources/static/DeliteCppProfiler.h
D	src/spatial/codegen/cppgen/resources/static/DeliteCppRandom.h
D	src/spatial/codegen/cppgen/resources/static/DeliteDatastructures.h
D	src/spatial/codegen/cppgen/resources/static/DeliteFileInputStream.h
D	src/spatial/codegen/cppgen/resources/static/DeliteFileOutputStream.h
D	src/spatial/codegen/cppgen/resources/static/DeliteFileSystem.h
D	src/spatial/codegen/cppgen/resources/static/DeliteMemory.cpp
D	src/spatial/codegen/cppgen/resources/static/DeliteMemory.h
D	src/spatial/codegen/cppgen/resources/static/DeliteNamespaces.h
D	src/spatial/codegen/cppgen/resources/static/DeliteString.h
D	src/spatial/codegen/cppgen/resources/static/DeliteThreadPool.cpp
D	src/spatial/codegen/cppgen/resources/static/MultiLoopSync.h
D	src/spatial/codegen/cppgen/resources/static/cppDeliteArray.cpp
D	src/spatial/codegen/cppgen/resources/static/cppHashMap.h
D	src/spatial/codegen/cppgen/resources/static/cppInit.cpp
D	src/spatial/codegen/cppgen/resources/static/cppInit.h
D	src/spatial/codegen/cppgen/resources/static/cppList.cpp
D	src/spatial/codegen/cppgen/resources/static/cppList.h
D	src/spatial/codegen/cppgen/resources/static/cppRef.cpp
D	src/spatial/codegen/cppgen/resources/static/cppRef.h
D	src/spatial/codegen/cppgen/resources/static/pcmHelper.cpp
D	src/spatial/codegen/cppgen/resources/static/pcmHelper.h
D	src/spatial/codegen/cppgen/resources/static/standalone/DeliteStandaloneMain.cpp
D	src/spatial/codegen/cppgen/resources/static/standalone/DeliteStandaloneMain.h
D	src/spatial/codegen/cppgen/resources/static/standalone/Makefile.standalone

commit 342b182bdfc61481d1313964d796285ad6d6cdc2
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 21:13:38 2017 -0800

    Auto-set JAVA_HOME based on location of the 'java' binary. Relies on
    existence of 'readlink' and 'dirname' commands.

M	init-env.sh

commit 666dd08e23dd0c136001a34b16df733963b6d85b
Merge: 141cd37 e25428c
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 20:44:46 2017 -0800

    Merge branch 'fpga' into fringe

commit 141cd37704ebc53642c25d3b368a1c8484d44c54
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 20:43:46 2017 -0800

    Cleaner Makefiles and build process

M	src/spatial/codegen/chiselgen/resources/app-level/Makefile
A	src/spatial/codegen/chiselgen/resources/app-level/verilator.mk

commit aeffbefaff443f75c9feefcac9850659b2eff034
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 20:43:16 2017 -0800

    Add the Fringe hardware files

A	src/spatial/codegen/chiselgen/resources/template-level/Top.scala
A	src/spatial/codegen/chiselgen/resources/template-level/TopTest.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Accel.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CommonMain.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Counter.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CounterChainCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/CounterCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Depulser.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FF.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOArbiter.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/FIFOCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Fringe.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/GCD.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/IdealMemory.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MAGCore.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/MuxN.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/Pulser.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/RegFile.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/SRAM.scala
A	src/spatial/codegen/chiselgen/resources/template-level/fringeHW/UpDownCtr.scala

commit 35a0bebf1248ad5c2fc72b5002586f977e17e430
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 20:41:14 2017 -0800

    Delete some static files that are no longer required

D	src/spatial/codegen/chiselgen/resources/app-level/app-test/apps/Launcher.scala
D	src/spatial/codegen/chiselgen/resources/app-level/app-test/apps/TopModule.scala
D	src/spatial/codegen/chiselgen/resources/app-level/app-test/utils/AppRunner.scala
D	src/spatial/codegen/chiselgen/resources/app-level/direct-test.sh
D	src/spatial/codegen/chiselgen/resources/app-level/run.sh

commit 581d0e37058ae54048358f90ffde927b593529b9
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 20:40:16 2017 -0800

    Ignore tags file

M	.gitignore

commit a7a6fdfa8b07c71c929844a12e14b1ed1cf1507b
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 20:39:35 2017 -0800

    Remove (comment out) GeneratedPoker

M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala

commit b77dd44fe0c339a9d7dd62c89c1b2c165b55fe33
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 21 17:42:03 2017 -0800

    Changed valid to be directly part of Bus, not part of StreamIn

M	apps/src/UnitTests.scala
M	apps/src/Video.scala
M	src/spatial/api/Streams.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	src/spatial/targets/DE1.scala
M	src/spatial/targets/FPGATarget.scala

commit b77a7e297cfcdceb122affae34c7f665e90df76a
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 21 17:23:29 2017 -0800

    Fixed issue with RegisterCleanup creating unnecessary duplicates of counter chains, register reads. Added ability to create 'forever' Accel block.

M	apps/src/Video.scala
M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/MemoryAnalyzer.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/analysis/PipeLevelAnalyzer.scala
M	src/spatial/analysis/ScopeCheck.scala
M	src/spatial/analysis/TreeGenSpatial.scala
M	src/spatial/api/Counters.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenStream.scala
M	src/spatial/codegen/cppgen/CppGenController.scala
M	src/spatial/codegen/pirgen/PIRAllocation.scala
M	src/spatial/codegen/pirgen/PIRGenController.scala
M	src/spatial/codegen/scalagen/ScalaGenController.scala
M	src/spatial/targets/FPGATarget.scala
M	src/spatial/transform/RegisterCleanup.scala
M	src/spatial/transform/TransferSpecialization.scala
M	src/spatial/transform/UnrollingTransformer.scala
M	test/spatial/tests/SpatialTests.scala

commit 25c0c3265e62498732ddcf2181db58c523636362
Merge: 90c93cb 919b2b0
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 21 15:22:31 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into compile

commit 90c93cb46391dafc18be1c1dee92b29b3ebde341
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 21 15:22:24 2017 -0800

    Added infinite accel, improved analysis methods for * controllers

M	apps/src/UnitTests.scala
M	apps/src/Video.scala
M	src/spatial/analysis/NodeClasses.scala
M	src/spatial/api/Controllers.scala
M	src/spatial/api/Counters.scala
M	src/spatial/api/Streams.scala
M	src/spatial/targets/DE1.scala

commit b650d44881decf05ae20f5bb4984624d21791e4d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 21 00:29:28 2017 -0800

    Initial version of pachinko done

M	src/spatial/analysis/ControlSignalAnalyzer.scala
M	src/spatial/analysis/MemoryAnalyzer.scala
M	src/spatial/analysis/SpatialMetadata.scala
M	test/spatial/tests/BankingTests.scala

commit 281c808537a1647e4bf272af92785144719665b0
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 20 19:04:49 2017 -0800

    Pachinko - complete, still needs some testing to be sure it works for all cases

M	src/spatial/analysis/MemoryAnalyzer.scala
M	src/spatial/transform/UnrollingTransformer.scala
A	test/spatial/tests/BankingTests.scala
M	test/spatial/tests/SpatialTests.scala

commit 0ce2627e58631861f029cf9b300e112e21957642
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 20 16:06:19 2017 -0800

    documentation for controllers and control tags

M	docs/source/accel/controllers.rst
M	docs/source/accel/controllers/foreach.rst
A	docs/source/accel/controllers/memfold.rst
A	docs/source/accel/controltags.rst
A	docs/source/accel/controltags/pipe.rst
A	docs/source/accel/controltags/sequential.rst
A	docs/source/accel/controltags/stream.rst
D	docs/source/accel/tags.rst
M	docs/source/hardware.rst

commit ab672938d335df5121381e5251cc82f6982ec259
Merge: 9c59eeb 6c36f82
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 20 15:27:43 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into compile

commit 9c59eeb78cd83a0ec39f03021c3ad6ac0cc1e4c1
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 20 15:27:20 2017 -0800

    Updates to doc, controller API

M	docs/source/accel/controllers/foreach.rst
M	docs/source/accel/controllers/memreduce.rst
M	src/spatial/api/Controllers.scala

commit 21bf5a76e1fecb4e24e82647523b86dfcd64f77f
Author: mattfel1 <feldman.matthew1@gmail.com>
Date:   Mon Feb 20 14:45:06 2017 -0800

    Update README.md

M	README.md

commit e9d8b8a8f348516b5d6d34be3cbc4e575bf2709e
Author: raghu <raghup17@gmail.com>
Date:   Mon Feb 20 13:14:14 2017 -0800

    Checking in codegen notes

A	codegen-notes.txt
```

Argon commit
```
commit 0bdf0e157d1e8d7ec5ba2a6e7992c0e252661fbd
Merge: 71ba53e 2eb6d68
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Mar 19 13:15:25 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 2eb6d68a6d7a5cefb86c688e53e493d7a9d3f25a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Mar 19 13:13:15 2017 -0700

    add a few exceptions and fix bubbledwritetest dram complaint and struct array hashmap gen

M	src/argon/codegen/cppgen/CppGenArray.scala
M	src/argon/codegen/cppgen/CppGenArrayExt.scala
M	src/argon/codegen/cppgen/CppGenHashMap.scala
M	src/argon/codegen/cppgen/CppGenIfThenElse.scala
M	src/argon/core/Exceptions.scala

commit 273e8db23c28042b06ed876bb0f4bcadfdd9923c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Mar 18 19:59:08 2017 -0700

    make trace-to-root line cleaner

M	src/argon/codegen/chiselgen/ChiselFileGen.scala

commit 7d7721dc5d6262619911c0d670ef0ec1215963e9
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Thu Mar 16 20:10:43 2017 -0700

    fix cpp vectors

M	src/argon/codegen/cppgen/CppGenArray.scala

commit 1dbb095fd71627fd85947f44982b2a3009cc0688
Author: Matt Feldman <mattfel@stanford.edu>
Date:   Wed Mar 15 20:05:45 2017 -0700

    working on 2d arrays

M	src/argon/codegen/cppgen/CppGenArray.scala
M	src/argon/codegen/cppgen/CppGenArrayExt.scala

commit 28a19734b9e5cd6c7386e4bae57d4021e0b130e1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 14 19:04:28 2017 -0700

    change file gen and array stuff

M	src/argon/codegen/cppgen/CppFileGen.scala
M	src/argon/codegen/cppgen/CppGenArray.scala

commit e9e2a5a2a9fd6e0e626855985e9b9289d989e043
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Mar 8 20:31:31 2017 -0800

    Added reverse lookup from loop index to loop

M	src/argon/analysis/AccessPatternAnalyzer.scala

commit ccfb7a98ad221fa4de720e7233ac481a491551db
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 8 19:35:35 2017 -0800

    update chisel codegen slightly

M	src/argon/codegen/chiselgen/ChiselCodegen.scala

commit c51a377c109b8d64b69c179b1d509aa99d2580b2
Merge: 91439ad 67f5496
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 22:26:34 2017 -0800

    tileload done right

commit 91439ad633af77bd7d9438115f8186aba0a2241f
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 16:58:54 2017 -0800

    weirdness

M	src/argon/codegen/cppgen/CppCodegen.scala

commit 3d5d43b18989201afe6a669567a4085141ef2820
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 10:37:35 2017 -0800

    cpp changes

M	src/argon/codegen/cppgen/CppFileGen.scala

commit 67f54962ab44b77e70d2a67bd1f322ced14a38ac
Merge: c21f04c 313dcb5
Author: raghu <raghup17@gmail.com>
Date:   Tue Mar 7 09:37:32 2017 -0800

    Merge branch 'fpga' into fringe
    
    Conflicts:
    	src/argon/codegen/chiselgen/ChiselFileGen.scala

commit 313dcb5425314417174cb7ee3a47d27784f4c89c
Author: mattfel1 <mattfel@stanford.edu>
Date:   Tue Mar 7 01:04:02 2017 -0800

    tile load works?!

M	src/argon/codegen/chiselgen/ChiselFileGen.scala
M	src/argon/codegen/chiselgen/ChiselGenFixPt.scala
M	src/argon/codegen/cppgen/CppCodegen.scala
M	src/argon/codegen/cppgen/CppFileGen.scala

commit 172189f0509c5f2f2ef568582dd8010bdaa3a508
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sat Mar 4 10:12:06 2017 -0800

    fix tile loader kind of

M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/chiselgen/ChiselFileGen.scala
M	src/argon/codegen/cppgen/CppFileGen.scala

commit c21f04cc5ec640bc52128299b0a6cd841d7d97ff
Author: raghu <raghup17@gmail.com>
Date:   Fri Mar 3 01:10:59 2017 -0800

    Copy over fringe software implementation for Zynq and build makefiles

M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/cppgen/CppCodegen.scala
M	src/argon/codegen/cppgen/CppFileGen.scala

commit 20f58a8386152b1008bb4aadd7baaabc111ed2f7
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Mar 3 00:47:42 2017 -0800

    tile loading

M	src/argon/codegen/cppgen/CppFileGen.scala

commit df3859eefef4bae51703c8fcb3238dddeb988415
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Mar 2 18:27:10 2017 -0800

    work on tile load on cpp side

M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/chiselgen/ChiselFileGen.scala
M	src/argon/codegen/cppgen/CppCodegen.scala
M	src/argon/codegen/cppgen/CppFileGen.scala

commit 030c16e5158b7d8168ebd21567b91a837f02680b
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Mar 2 15:52:59 2017 -0800

    hook up tile load

M	src/argon/codegen/FileDependencies.scala
M	src/argon/codegen/chiselgen/ChiselFileGen.scala
M	src/argon/codegen/chiselgen/ChiselGenFixPt.scala

commit ff09e7350b04027e2158e974479e78079e5b982d
Author: raghu <raghup17@gmail.com>
Date:   Thu Mar 2 15:19:48 2017 -0800

    Support zynq as a valid target

M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/chiselgen/ChiselFileGen.scala

commit 3226634d778451dd297d4dfe650cb5a1199d8b6c
Author: raghu <raghup17@gmail.com>
Date:   Thu Mar 2 13:32:35 2017 -0800

    Remove peekpoketester unit test code

M	src/argon/codegen/chiselgen/ChiselFileGen.scala

commit cf441d61af55baf62b9ae196c12d6920aa168e00
Author: raghu <raghup17@gmail.com>
Date:   Thu Mar 2 12:03:21 2017 -0800

    Import chisel3.util._ in AccelTop

M	src/argon/codegen/chiselgen/ChiselFileGen.scala

commit 1959a82e8d5d943a5cb2e664df7a4ff6fcb65442
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Mar 2 11:07:44 2017 -0800

    fix naming

M	src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 1355db45752dcbedafb18a0b51711fdb380d316b
Merge: 6b44a45 b394341
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Mar 2 10:57:53 2017 -0800

    arginout working

commit 6b44a4560668548cc92453a2891bbb4b5cf0d486
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Mar 2 10:34:12 2017 -0800

    push some integration

M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/chiselgen/ChiselFileGen.scala
M	src/argon/codegen/cppgen/CppCodegen.scala

commit 33912ad101625dcacb9cbd238db7e241fa7ff4b7
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Mar 1 17:37:08 2017 -0800

    work on fringe. laptop dying

M	src/argon/codegen/FileDependencies.scala
M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/chiselgen/ChiselFileGen.scala
M	src/argon/codegen/cppgen/CppCodegen.scala
M	src/argon/codegen/cppgen/CppGenStruct.scala

commit bc8a207793b6e241d5c2559de4aebe2be1d89d5a
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 27 20:27:50 2017 -0800

    quote bug

M	src/argon/codegen/cppgen/CppGenHashMap.scala

commit eaeb6efb9b53e4e765e4ba420f9cba797f056212
Merge: 30b992a b66aad1
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 27 20:18:26 2017 -0800

    Merge remote-tracking branch 'origin/compile' into fpga

commit b66aad15c7715622a521448ede5877c1983d548b
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 27 20:17:49 2017 -0800

    Print Defs in addition to Ops in IRPrinter

M	src/argon/core/Statements.scala
M	src/argon/core/Symbols.scala
M	src/argon/traversal/IRPrinter.scala

commit 30b992a6f7ead53f1f5ae1093eeef7bc39ba00d9
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 27 20:07:07 2017 -0800

    fix hashmap segfaults

M	src/argon/codegen/cppgen/CppGenHashMap.scala

commit 9b8475d73c21a1cd84f737e127d88fc354c562a7
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 26 23:32:28 2017 -0800

    lots of work on hashmaps and structs

M	src/argon/codegen/cppgen/CppCodegen.scala
M	src/argon/codegen/cppgen/CppGenArray.scala
M	src/argon/codegen/cppgen/CppGenArrayExt.scala
M	src/argon/codegen/cppgen/CppGenHashMap.scala
M	src/argon/codegen/cppgen/CppGenIfThenElse.scala
A	src/argon/codegen/cppgen/CppGenStruct.scala

commit b2d22d25f01813089b9664feab785150cb177b45
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 24 18:12:32 2017 -0800

    fix codegen

M	src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 470d70362651c4c6a9bf94ebc50d0c435aa06211
Author: mattfel1 <mattfel@stanford.edu>
Date:   Fri Feb 24 17:30:07 2017 -0800

    add hashmap shell. Add alphaconversion mapping

M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/chiselgen/ChiselGenBool.scala
A	src/argon/codegen/chiselgen/ChiselGenHashMap.scala
A	src/argon/codegen/cppgen/CppGenHashMap.scala
M	src/argon/core/Exceptions.scala

commit c0924baac4f3464528c94f51dca63ae50ac3c10e
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Fri Feb 24 04:14:04 2017 -0800

    Fix Spatial issue #6. Tunnel symbols were causing all dependents of the tunnel that were also used in the binding def to appear to be in inner scope. Changed tunnels to instead take begin and end nodes, which describe bound paths rather than just the bound symbol. Added verbose timing logging to compiler passes

M	src/argon/Core.scala
M	src/argon/core/Definitions.scala
M	src/argon/core/Reporting.scala
A	src/argon/core/Scheduling.scala
M	src/argon/core/Staging.scala
M	src/argon/graphs/AbstractHDAG.scala
M	src/argon/ops/ArraysExt.scala
M	src/argon/ops/HashMap.scala
M	src/argon/traversal/BlockTraversal.scala
M	src/argon/traversal/CompilerPass.scala

commit 4db029b8900db04a07a838f69d806e9eb20f95d5
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 10:26:48 2017 -0800

    fix little bug

M	src/argon/codegen/chiselgen/ChiselFileGen.scala

commit b3725ec2c7299bec2c9cad3dbdc438a9f9e1f20b
Merge: 449904f a012979
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 10:17:28 2017 -0800

    Merge remote-tracking branch 'origin/compile' into fpga

commit 449904f12522786d8c1a149fc3fc915780b87a7d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Thu Feb 23 10:15:08 2017 -0800

    fix mulitifile = 4 bug

M	src/argon/codegen/chiselgen/ChiselFileGen.scala

commit a012979cb5796ed5f32d239e53c49c91be08d303
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 22 23:38:28 2017 -0800

    Implicit (conditional) Arith evidence for custom structs

A	macros/src/macros/Ariths.scala
M	macros/src/macros/Bits.scala
M	macros/src/macros/Structs.scala
M	src/argon/Core.scala
M	test/argon/test/StructTests.scala

commit ae727647f8593ac9504da7cd13ad43232b0c166d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 22 22:43:47 2017 -0800

    Add name lookup to Symbols, IRPrinter

D	src/argon/analysis/Names.scala
M	src/argon/codegen/FileDependencies.scala
M	src/argon/core/Symbols.scala
M	src/argon/traversal/IRPrinter.scala

commit b8f887ac416041c12dc88ce295b0798289130c41
Merge: 8129e7e d562a5b
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 22 21:53:46 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into compile

commit d562a5b0e8d47e63e20c124e123236736ea89571
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 22 20:41:01 2017 -0800

    multifile gen

M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/chiselgen/ChiselFileGen.scala

commit 8129e7edd8d6c50a47c780d38958a60da4741002
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 22 19:17:22 2017 -0800

    Fixed IfThenElse staging (Thanks Ruben\!)

M	src/argon/ops/IfThenElse.scala
A	test/argon/test/IfThenElseTest.scala
M	test/argon/test/Test.scala

commit b3943414c008f6045fb1cde7feb01ab40a07719c
Author: raghu <raghup17@gmail.com>
Date:   Wed Feb 22 16:52:30 2017 -0800

    Re-add run.sh as regression tests

M	src/argon/codegen/chiselgen/ChiselCodegen.scala

commit b141c19d95d2844b6c03a4ec3fb308251ec71013
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 22 05:15:00 2017 -0800

    Comment out debugging for struct macro

M	macros/src/macros/Structs.scala

commit bd932d340c1e95c8e20d847f3c86ebef70e2ce85
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 22 05:08:29 2017 -0800

    Crap ton of macro messing around just to get optional type class evidence for Bits on custom structs. Should be able to duplicate for Arith.

D	build.sbt
A	macros/src/macros/Bits.scala
A	macros/src/macros/Structs.scala
A	project/Build.scala
M	src/argon/codegen/scalagen/ScalaGenStructs.scala
M	src/argon/ops/HashMap.scala
M	src/argon/ops/Structs.scala
M	src/argon/ops/Tuples.scala
M	src/argon/typeclasses/Bits.scala
A	test/argon/test/StructTests.scala

commit 837a772f6fbb7646de3cad1df1ef6cf3591d3542
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 21:20:45 2017 -0800

    Update Top_run, try to still keep it static. Update statically copied
    files.

M	src/argon/codegen/cppgen/CppCodegen.scala
M	src/argon/codegen/cppgen/CppFileGen.scala

commit 8409483c7b6bad25246d003dc602f25c5162e46f
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 20:45:45 2017 -0800

    Remove GeneratedPoker, clean up and  update files statically copied over

M	src/argon/codegen/chiselgen/ChiselCodegen.scala
M	src/argon/codegen/chiselgen/ChiselFileGen.scala

commit 8a4baba31ca9ffed1ad503bb3727698fb9dfb65d
Author: raghu <raghup17@gmail.com>
Date:   Tue Feb 21 19:35:52 2017 -0800

    Ignore tags from version control

M	.gitignore

commit a22dbd82b26ebcde6acf97c6a6a27322773fc65d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 21 17:24:34 2017 -0800

    Added summary reporting for warnings. ForwardTransformer's default inlineBlock and transformBlock are now overrideable. Added flag for disabling warnings in a compiler pass.

M	src/argon/Config.scala
M	src/argon/Core.scala
M	src/argon/analysis/AccessPatternAnalyzer.scala
M	src/argon/core/Reporting.scala
M	src/argon/transform/ForwardTransformer.scala
M	src/argon/traversal/CompilerPass.scala

commit b36e2201d0a08344a53eece56b9d5366d6b26860
Merge: 240e017 af8004a
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 20 15:28:25 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into compile

commit 240e01777f0df67da1b3ba538dc18c6c41c9f77f
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Mon Feb 20 15:28:14 2017 -0800

    Add cold effects to context list

M	src/argon/core/Staging.scala
```

Virtualized commit
```
commit bdbad40497eeba309964562216fb2028a8c266b5
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Feb 14 03:04:15 2017 -0800

    Update to 2.12.1

M	build.sbt
M	test/org/virtualized/test/RecordsTest.scala
M	test/org/virtualized/test/VirtualizeTest.scala
```

# Test summary



Creation Time- 2017-03-19_13-15-48 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- portland | Branch- master | Spatial- 45e6e | Argon- 0bdf0 | Virtualized- bdbad
