
Time elapsed: 4 minutes, 47 seconds

Flags: --multifile=5 --synth

Results
-------



### Unit


### Dense


### Sparse


### Fixme



***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit 4719300c75360e208a00dbd96add1639879416db
Merge: 5fb6c52 f66c031
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 25 10:09:43 2017 -0700

    Merge remote-tracking branch 'origin/pre-master'

commit f66c0313cdb52002bc9263422fa942b5f5a46d0d
Merge: cc1d847 6accc77
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 25 00:37:09 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit 6accc779c0935b6c9fa0ea976800f74f86effd63
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 25 00:36:48 2017 -0700

    fix template bug

M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala

commit cc1d8474607654fa196eef409c864c5c3c7ec631
Merge: 4c2cf2b 670eda4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 24 23:07:11 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit 670eda49d894a2490744eaaddbd255e0907aff4e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 24 23:06:53 2017 -0700

    flag to disable debug signals in sram templates added.  Env variable RUNNING_REGRESSION 1 or 0

M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala

commit 4c2cf2b90a7565a3762697c6a9e470b1202d8674
Merge: 6166c21 5c06618
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 24 18:50:33 2017 -0700

    Merge remote-tracking branch 'origin/fpga' into develop

commit 5c06618b354825f53ce42a6846b434e1a5165577
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 24 18:50:23 2017 -0700

    increase zynq freq

M	bin/synth_regression.sh

commit 5d74af4ba602c1fb31f4730fc0f7b11955f7558e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 24 16:53:53 2017 -0700

    fix tyop

M	apps

commit fecdf395052b9606a382e9b97a355094b46164ca
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 24 16:27:53 2017 -0700

    update reg for things that only affect synth

M	apps

commit 6e3882268554e1b1a9314353bb8693f897b3202c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 24 16:27:35 2017 -0700

    update synth reg

M	bin/synth_launcher.sh
M	bin/tid.py

commit 6166c21cf7ac73d806ee84241f392e0309186c69
Merge: 7335850 c601fe7
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 24 15:48:16 2017 -0700

    merge pir

commit 73358501ecdfe982ebeff77ab6b974f9bd82e5ce
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 24 15:40:34 2017 -0700

    temporarily remove templete files due to different file ending unable to merge

D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/alt_types.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/emif.xml
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/hps.xml
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/id
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sdram_io.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer_auto.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer_auto_ac_init.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer_auto_inst_init.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer_defines.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/system.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/tclrpt.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/tclrpt.h

commit e6c59759c9edb9a4bc96104eaacb3b4cf43fb267
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 24 15:26:46 2017 -0700

    update apps

M	apps

commit c601fe71c4d7e853a487bdb0b74d5d4513f5f1d5
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 24 15:20:06 2017 -0700

    fix conflicts

M	spatial/core/src/spatial/SpatialArgParser.scala
M	spatial/core/src/spatial/analysis/ControlLevelAnalyzer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRFileGen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRStats.scala
M	spatial/core/src/spatial/transform/SwitchTransformer.scala

commit a0d3737ba60f9483539f0d322b594f6086c8a9b3
Merge: ab68e78 85e8fc1
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 24 15:05:07 2017 -0700

    fix conflict

commit ab68e7823c27689754881d590a033643af8d02de
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 24 15:01:15 2017 -0700

    minor app change

M	apps

commit bbdb579bddaf4ee96b335f2840f0d901feb98126
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 24 14:34:53 2017 -0700

    bug fix to analysis on sram dimension accessing inner dimension

M	spatial/core/src/spatial/codegen/pirgen/PIRMemoryAnalyzer.scala

commit 85e8fc1cb71434e6612183a1157a04107e7ca9f4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 23 23:58:41 2017 -0700

    add stuff discovered from zcu development to zcu make flow and make linebuffers safe if lca becomes sequential

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/convert_bitstream
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/vivado.tcl
M	spatial/core/src/spatial/analysis/StreamAnalyzer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit e7c76cbe40825c61ea2adb2ec5000ddeed53f663
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Thu Oct 12 21:50:17 2017 -0700

    bug fixes to pir optimizer. Change BitBus -> ControlBus

M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRCodegen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIREnum.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIROptimizer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRRetiming.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRScheduler.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitter.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitting.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala

commit 8bd7234f92fb1144ee74ac1a10b11fd1f3b3cc50
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Thu Oct 12 17:57:13 2017 -0700

    bug fix to getInnerPar

M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRMetadata.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala

commit 9f0ad59cbd9fea96b24b0b4538eaf24507c8ae0d
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 10 14:06:16 2017 -0700

    emit bufferSize for multibuffer

M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitting.scala

commit a085e1445aa8611976a69630325904df0823946e
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 10 12:30:05 2017 -0700

    add CChainInstance to Mapping

M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAreaModelHack.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala

commit d306ae762889c9acbaf1e53681b477ebb7e8fdd5
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 10 12:13:31 2017 -0700

    refactor mappingOf to be exp -> PIR

M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAreaModelHack.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRCodegen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRDSE.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRMetadata.scala
M	spatial/core/src/spatial/codegen/pirgen/PIROptimizer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRPrintout.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRScheduler.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitter.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRStats.scala

commit 42a2832d1e73b2310cbdc6e1e3a36b4f898292fd
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 10 11:24:11 2017 -0700

    refactor splitter

M	spatial/core/src/spatial/codegen/pirgen/PIRCodegen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitter.scala
M	spatial/core/src/spatial/codegen/pirgen/maps/MutableMaps.scala

commit f782fcaf0b4bf4a3ece38afc0ec4498c5755b95d
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Mon Oct 9 13:56:03 2017 -0700

    add par in CUVector

M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitting.scala

commit f5854724a98c2de1b56e134812d30dd9639faefd
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Mon Oct 9 10:42:59 2017 -0700

    refactor + bug fix to reduction cost calculation + bug fix to pir optimizer

D	spatial/core/src/spatial/codegen/pirgen/Metadata.scala
M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAreaModelHack.scala
A	spatial/core/src/spatial/codegen/pirgen/PIREnum.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRLogger.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRMetadata.scala
M	spatial/core/src/spatial/codegen/pirgen/PIROptimizer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRScheduler.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitter.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitting.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/Partitions.scala
M	spatial/core/src/spatial/codegen/pirgen/maps/MutableMaps.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala

commit 856f2b82724468ad88ada81f94a312994d450f7d
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Oct 4 16:01:22 2017 -0700

    bug fix to PIROptimizer

M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRLogger.scala
M	spatial/core/src/spatial/codegen/pirgen/PIROptimizer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRRetiming.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitting.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/Partitions.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala

commit 285dd8867291fd975e4ccb9c6cc540fd927be724
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Oct 4 13:39:03 2017 -0700

    remove readerCUs

M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala

commit 58021e0bc9a8f3c1b9e4c815d5e2d028b6591f2f
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 3 22:48:18 2017 -0700

    change readerCUsOf to metadata

M	spatial/core/src/spatial/codegen/pirgen/Metadata.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/maps/MutableMaps.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala

commit c47a13e4841a5a1f43407415a28d54a2d016f8a5
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 3 22:29:07 2017 -0700

    change cusOf -> mappingOf

M	spatial/core/src/spatial/codegen/pirgen/Metadata.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAreaModelHack.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRCodegen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRDSE.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIROptimizer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRPrintout.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRScheduler.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitter.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRStats.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala

commit e99a372303b2850bdbc4240d3e414a42e48040c5
Merge: 5235e01 c9253b0
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 3 22:27:20 2017 -0700

    track develop on argon

commit 5235e018d0095bcb32c8b6d0c407d95a2aa883d8
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 3 22:26:37 2017 -0700

    remove pcu. Leave only cu

M	spatial/core/src/spatial/codegen/pirgen/Metadata.scala
M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRCodegen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRLogger.scala
M	spatial/core/src/spatial/codegen/pirgen/PIROptimizer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRPrintout.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRScheduler.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitter.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitting.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala

commit 9c5ac594387a18e5401b3e43355e2aea83b34402
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 3 11:38:18 2017 -0700

    track argon

M	argon

commit 964fe53ffa093a7dd074db1ce1cfca894da95558
Merge: 100fe24 5601a77
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 3 11:37:25 2017 -0700

    track pir apps

commit 100fe24cbcd1855012b27e68c9ad9171aad168fd
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Oct 3 11:36:48 2017 -0700

    add pir metadata. Move MemoryCU bank and inst to metadata. Refactor PIRGen

A	spatial/core/src/spatial/codegen/pirgen/Metadata.scala
M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAreaModelHack.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRCodegen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRDSE.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRLogger.scala
A	spatial/core/src/spatial/codegen/pirgen/PIRMemoryAnalyzer.scala
A	spatial/core/src/spatial/codegen/pirgen/PIRMetadata.scala
M	spatial/core/src/spatial/codegen/pirgen/PIROptimizer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRPrintout.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRScheduler.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitter.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitting.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRStats.scala
D	spatial/core/src/spatial/codegen/pirgen/PIRStruct.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/Partitions.scala
A	spatial/core/src/spatial/codegen/pirgen/maps/BiMaps.scala
A	spatial/core/src/spatial/codegen/pirgen/maps/ImutableMaps.scala
A	spatial/core/src/spatial/codegen/pirgen/maps/Maps.scala
A	spatial/core/src/spatial/codegen/pirgen/maps/MutableMaps.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala

commit c9253b038487ad0029fb8cab6d14743c6b103cfa
Merge: b7cca54 f426ab5
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Fri Sep 29 16:02:21 2017 -0700

    Merge branch 'pir' of github.com:stanford-ppl/spatial-lang into pir

commit f426ab5c6db33b9d288ae234fd00a63c2d43ed0b
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Sep 29 16:02:08 2017 -0700

    working on supporting switch in pir

M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRCodegen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIROptimizer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRRetiming.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitting.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala

commit b7cca547463ddd0822c13b85d88367a704bfa8cf
Merge: 49d40dd db03cd9
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Fri Sep 29 15:54:53 2017 -0700

    merge develop

commit 49d40dd3130e32711aa2381a597614bfecb18911
Merge: 85aa9b0 61d40b7
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Fri Sep 29 15:54:17 2017 -0700

    merge develop

commit db03cd9678a92799ab7a3dbb10d3443ace14f53d
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Sep 29 13:33:56 2017 -0700

    track argon same as develop

M	argon

commit ee6d209047aae2721d6628878a0b5ef3ca37b97b
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Sep 29 13:32:20 2017 -0700

    fix line ending

D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/Computer_System_ARM_A9_HPS.hiof
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/alt_types.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/emif.xml
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/hps.xml
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/id
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sdram_io.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer_auto.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer_auto_ac_init.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer_auto_inst_init.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/sequencer_defines.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/system.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/tclrpt.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_ARM_A9_HPS/tclrpt.h

commit 5b219cb88992a00ba5008095c5344a3382366993
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Sep 29 13:31:22 2017 -0700

    fix the line ending

D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/Computer_System_Arm_A9_HPS.hiof
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/alt_types.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/emif.xml
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/hps.xml
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/id
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/sdram_io.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/sequencer.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/sequencer.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/sequencer_auto.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/sequencer_auto_ac_init.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/sequencer_auto_inst_init.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/sequencer_defines.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/system.h
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/tclrpt.c
D	spatial/core/resources/chiselgen/template-level/fringeDE1SoC/hps_isw_handoff/Computer_System_Arm_A9_HPS/tclrpt.h

commit f16c015f9c14c661bbdf611ba4c9e292b7402f84
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Sep 29 13:18:41 2017 -0700

    track argon same as develop

M	argon

commit f17aa87b6322cf03609e42ea93d39e43054f0bd1
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Sep 29 13:17:31 2017 -0700

    fix spatial config

M	spatial/core/src/spatial/SpatialConfig.scala

commit 3203915b88ea49de2512ac3eff04842d0af35906
Merge: 85aa9b0 6b76e88
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Sep 29 13:16:38 2017 -0700

    track argon on develop

commit 85aa9b0afd52f70af5ca23adddb1b75ae43e963d
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Sep 27 20:14:20 2017 -0700

    Switches as outer controllers for PIR

M	apps
M	argon
M	spatial/core/src/spatial/SpatialConfig.scala
M	spatial/core/src/spatial/analysis/PipeLevelAnalyzer.scala
M	spatial/core/src/spatial/transform/SwitchTransformer.scala
M	spatial/core/src/spatial/utils.scala

commit 42e93620ec520dbe501933fbe064a912a208e48a
Merge: 3eab040 1131bf2
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Sep 27 19:47:58 2017 -0700

    Merge remote-tracking branch 'origin/develop' into pir

commit 3eab040c174172c229e7313132803fb2edca16ea
Merge: 7863665 223fdb2
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Sep 27 19:08:22 2017 -0700

    fix conflict

commit 7863665c7af698b69506da388fd4d79253e4d440
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Sep 27 19:07:43 2017 -0700

    track apps

M	apps

commit f879660c568ff67c833610dca546fd9e239c9da9
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Sep 27 19:00:53 2017 -0700

    enhanced script exp in apps

M	apps

commit 091a59701cf7d91570face83d382abaf7f290474
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Wed Sep 27 16:32:54 2017 -0700

    add pirsrc option for spatial

M	spatial/core/src/spatial/SpatialArgParser.scala
M	spatial/core/src/spatial/SpatialConfig.scala

commit 197db15493b4a62a4195c93fc9e27319daa44667
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Sep 26 18:08:23 2017 -0700

    fix stats

M	spatial/core/src/spatial/codegen/pirgen/PIRStats.scala

commit c2538c0b90eb127f4309d1f0835e758deb4d8bae
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Sep 26 13:48:20 2017 -0700

    refactor PIRCodegen

M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRCodegen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
A	spatial/core/src/spatial/codegen/pirgen/PIRLogger.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitter.scala
A	spatial/core/src/spatial/codegen/pirgen/PIRStats.scala
A	spatial/core/src/spatial/codegen/pirgen/PIRStruct.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/Partitions.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala

commit c997e3eaf032541b495480b7c8f2325e142a3a27
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Mon Sep 25 12:20:27 2017 -0700

    remove handling of parallel in pirgen

M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRHackyLatencyAnalyzer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/PlasticineLatencyModel.scala

commit c4f4d50ffd6842270580dbef2d7137582281fc4f
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Sat Sep 23 20:20:58 2017 -0700

    pir package change

M	apps

commit 3951d0fbff75ee41049f3c41c54a60702673b866
Merge: 42fc532 48793f8
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Sat Sep 23 20:18:10 2017 -0700

    fix conflict

commit 42fc532ffb510a64fa374a25c43e00cc0760ae69
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Sat Sep 23 19:13:18 2017 -0700

    pir package change

M	spatial/core/src/spatial/SpatialConfig.scala
M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRFileGen.scala

commit a9ce426fe3da45d7621963e886b73e3b6ba29868
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Sep 8 15:02:03 2017 -0700

    move remote addr calculation of sram to a saperate CU

M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRCodegen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRScheduler.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala

commit bef63166a5fc50cb4c7a7974d4b012eb4f3dff13
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Sep 8 13:25:36 2017 -0700

    refactor PIRCodegen

M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAreaModelHack.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRCodegen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRDSE.scala
M	spatial/core/src/spatial/codegen/pirgen/PIROptimizer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRPrintout.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRScheduler.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitter.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala

commit c1af42dfa5d38bc7951340f74f9709cbcc7a5a6e
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Sep 8 13:05:45 2017 -0700

    track apps

M	apps

commit fdaebcc5b8ad3dd71b1b0dc6d00d3ca4788d16e3
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Fri Sep 8 12:15:54 2017 -0700

    refactor PIRGen

M	spatial/core/src/spatial/SpatialConfig.scala
M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAreaModelHack.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRFileGen.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIROptimizer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala

commit 4f9fe09cb0066fea26cfe240f764f2a173bd9e5d
Author: Yaqi Zhang <hsbzyq@gmail.com>
Date:   Tue Aug 29 22:54:57 2017 -0700

    fixing outer loop counter iterator in progress

M	spatial/core/src/spatial/codegen/pirgen/PIR.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAreaModelHack.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRGenController.scala
M	spatial/core/src/spatial/codegen/pirgen/PIROptimizer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRSplitting.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala
```

Argon commit
```
commit 9405435cc9e85072577cd0b7c5a9765653d52342
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Sat Oct 21 02:56:36 2017 -0700

    Create LICENSE

A	LICENSE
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
commit 12647fe2a07685dfb35d756cd4c620faca6af91c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 24 16:53:44 2017 -0700

    fix typo

M	src/Regression.scala
```

# Test summary



Creation Time- 2017-10-25_10-09-49 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- master | Spatial- 47193 | Argon- 94054 | Virtualized- 1a5ad | Spatial-apps- 12647
