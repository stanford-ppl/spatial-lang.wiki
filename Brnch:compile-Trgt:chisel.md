
Time elapsed: 1 minutes, 15 seconds


Results
-------



### Unit


### Dense


### Sparse


### Fixme



***



# Pass Comments:


# Commits


Spatial commit
```
commit a61d638637a86a7b6f13f23048b44964731dc1de
Merge: 695c64f 60ec043
Author: Matthew <mattfel@stanford.edu>
Date:   Fri Jan 12 11:45:49 2018 -0800

    merge in latest develop

commit 60ec04385a1dbbfb56fddc4e30552d071572c815
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 12 10:15:49 2018 -0800

    aodd resources to apps

M	apps

commit e557d311ea66be76a76a2d9f9c28cbb5f4483974
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Jan 11 18:55:46 2018 -0800

    move some apps resources

M	apps

commit 457fe495ecd655cd06fd54dad0bf79383b08c148
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Jan 11 16:36:38 2018 -0800

    fix naming of argouts

M	spatial/core/src/spatial/codegen/cppgen/CppGenHostTransfer.scala

commit 1116f9c9cd08e6809d1461fcf252dad70f6ba027
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Jan 11 16:28:21 2018 -0800

    add flow to aws shift reg

M	spatial/core/resources/chiselgen/template-level/fringeAWS/RetimeShiftRegister.sv

commit e78081af103f35be84478290935aa8eb1aebc731
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Jan 11 16:06:27 2018 -0800

    fix zynq arg interface for passing in neg values

M	spatial/core/src/spatial/codegen/cppgen/CppGenHostTransfer.scala

commit 793dd238decd4c00c9c4667fe7693fb165f176ca
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 10 19:43:31 2018 -0800

    fix python for perf regression and fix inoutarg in scala since it uses an assert now

M	apps
M	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
M	utilities/tid.py

commit d7e3c6a5a9897e69283609e3b2e8e7d53982dab7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 10 17:17:49 2018 -0800

    fix minor quoting bugs with assert stuff and make regression delete the properties passing bit vector

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala
M	utilities/tid.py

commit e19f29778af1770e4863012cf72ee71434dae5e6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 10 13:31:53 2018 -0800

    fix alignment of debugregs with instrumentation turned on

M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextXSIM.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h

commit 9859418a340978c4b6033cac26a054cde439663a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 10 13:03:35 2018 -0800

    add assert rules if it is inside the accel, add some more app properties for unaligned transactions

M	apps
M	argon
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeGlobals.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenDebugging.scala

commit 1cd43e1e1c1a96bd581f5919d921fd12a48b3945
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 20:48:00 2018 -0800

    refactor some data files for regression and fix readme

M	README.md
M	apps

commit 1b7978ad0e5c5add493a0aa7b939186f17b32db7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 14:17:58 2018 -0800

    clean up zcu minimistakes

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	utilities/tid.py

commit 7bd1e8766486462146105da899eeff4e5f10684b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 12:45:49 2018 -0800

    reinserted regression script since SOMEONE accidentally deleted it (sorry)

A	bin/regression

commit daa831ece0c33ddd2934be8538c36f721b6f0ce5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 12:27:45 2018 -0800

    safer python

M	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
M	spatial/core/resources/chiselgen/app-level/scripts/report.py
M	spatial/core/resources/chiselgen/app-level/scripts/scrape.py

commit a73373440d3ac702357db37f599b97477ad1b03a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 11:31:35 2018 -0800

    hotfix streamid slicing

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGToAXI4Bridge.scala
M	utilities/tid.py

commit e7b9c0df2fead8d56544b537de7752061b18bb70
Merge: c33b8ce 2f8f092
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 10:54:29 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 2f8f092928915a7d0ebda69757a6ab93a1c4bed4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 10:53:32 2018 -0800

    refactor to make bin directory less cluttered and add zcu reg

M	README.md
M	apps
D	bin/aws.sh
D	bin/aws_scraper.py
D	bin/clean_backlog.sh
D	bin/converter.py
D	bin/ezgit.sh
D	bin/gspread_key.json.aes-128-cbc
D	bin/matmult.py
D	bin/pir_regression.sh
D	bin/pygsheets_key.json.aes-128-cbc
D	bin/receive.sh
D	bin/regression
D	bin/regression_functions.sh
D	bin/run_backlog.sh
D	bin/run_regression.sh
D	bin/synth_launcher.sh
D	bin/synth_regression.sh
D	bin/tid.py
D	bin/vulture.sh
D	bin/window.sh
D	bin/zynq.sh
D	bin/zynq_scrape.sh
M	spatial/core/resources/chiselgen/app-level/scripts/report.py
M	spatial/core/resources/chiselgen/app-level/scripts/scrape.py
A	utilities/aws_scraper.py
A	utilities/converter.py
A	utilities/ezgit.sh
A	utilities/gspread_key.json.aes-128-cbc
A	utilities/matmult.py
A	utilities/pygsheets_key.json.aes-128-cbc
A	utilities/receive.sh
A	utilities/regression_functions.sh
A	utilities/run_regression.sh
A	utilities/synth_launcher.sh
A	utilities/synth_regression.sh
A	utilities/tid.py
A	utilities/vulture.sh
A	utilities/window.sh
A	utilities/zynq_scrape.sh

commit c33b8ce9131f547c7c5c9998b425021d89e94fe2
Merge: e054296 0a88f64
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 09:25:00 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 0a88f648a2bc715ba47a26e5200627271739542b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 09:24:04 2018 -0800

    strip away those extra debug regs

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala

commit e0542965e5c8f3d07195eb2a13fd91faa41d5e76
Merge: 51521d4 8097ed9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 23:52:31 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 8097ed956009dea7b62e883c88f6ac88cada59d1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 23:51:35 2018 -0800

    fix vcs streamid slicing and fix slicing that happens in magcore

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeDE1SoC.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala

commit 51521d4eae4699f519683c129a13a39c8fd80544
Merge: cf227b6 edc17b0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 21:17:11 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit edc17b078f139ba2c479dc41aca921dfc28ccb31
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 21:15:03 2018 -0800

    fix name of missing int

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala

commit ca899c3ef735658f398af548dfc4387cb207b4fd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 21:14:15 2018 -0800

    add more debug regs

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala

commit dece7ed94b17820d078ca8212904b543bb429fc0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 21:12:36 2018 -0800

    move slicing to magcore instead of bridge interface

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGToAXI4Bridge.scala

commit cf227b6ddf5dfb9d4d3c0cb53f42edebe8ec391c
Merge: f79294e 6ef3a64
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 20:02:43 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 6ef3a642aec6a1d56293aa6fda5bea52bbfbba8b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 19:58:55 2018 -0800

    fix typo

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 91c3939a76973a260446f9724462a7380b05f6b1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 19:38:47 2018 -0800

    fix argout laziness in cpp and remove the clock converter and bit slice streamId properly

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGToAXI4Bridge.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextAWS.h
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeDE1SoC/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeDE1SoC/FringeContextDE1SoC.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextXSIM.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala

commit c2f11671fdebd160478b7ad20f5a6776328dfa34
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 17:30:12 2018 -0800

    bypass clock converter

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 20393858b6b35ef0364a747a8eff3e724593049e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 17:12:01 2018 -0800

    more quick fixes

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit d9446756cfe9a1945b8d0b0a78a0052636f8704f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 16:57:28 2018 -0800

    delete lines that weren't supposed to be in the MAGA core

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala

commit 7e67da5829316534a623ead3a2e8f80302478e79
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 16:54:06 2018 -0800

    hopefully break critical path on sobel by adding reg to global reset

M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala

commit 91ec8214c033c3537c4a4ca80b7fc1bbe42b3b30
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 15:59:42 2018 -0800

    update debugging stuff

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit b16dc03a42e829b73a42f02b0b72fd898ca9dc53
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 13:31:21 2018 -0800

    fix broken debug signal connection and add some debug regs

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 2e334ef7a15d151ad1b60fde75d086bce2f3e6f4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 12:32:33 2018 -0800

    add top intefrace probe

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 2e0a3d013dc168f37a978b872ad94d3970d05b8e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 8 11:48:19 2018 -0800

    full loopback of axi debug signals

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/axi4/Bundles.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 84e2634bee750707a457a1b18212dabe1f135308
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Jan 7 18:35:48 2018 -0800

    wire up loopback signals for debugging axi

M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 4abe6236fc9ca252d62dab9e16c8e07c504ebb5a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Jan 6 18:46:09 2018 -0800

    more debug reg tweaks

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala

commit d38cc3e0b32733e51ff19fc85467264d091fc8fb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Jan 6 18:38:47 2018 -0800

    fix typo

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala

commit 5c22cbbad7780a463b1d07608db665f7c8979aeb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Jan 6 18:38:07 2018 -0800

    more tweaks to debugregs

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala

commit 29896d49ea03987ba7d14c814bd67567e21122e0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Jan 6 17:54:54 2018 -0800

    make debug regs play nicely with instrumentation

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/cppgen/fringeAWS/headers/FringeContextAWS.h
M	spatial/core/resources/cppgen/fringeDE1SoC/FringeContextDE1SoC.h
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/cppgen/fringeXSIM/FringeContextXSIM.h
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h
M	spatial/core/src/spatial/codegen/cppgen/CppGenController.scala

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

commit 0fdb7eac30e551537c6e8dfe44e5e30b78f7b56b
Merge: be4cf35 a6e8bd8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 2 15:27:56 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit be4cf35618f25f2b250afffa8a91f672b6ceac12
Merge: 3e3deac dff6996
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 2 11:56:05 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 3e3deacd287ab97992ae6b373ec580724ed434fb
Merge: 3cb5518 6adb0be
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 22:44:53 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 3cb55187032e0568fd3fef65ee42a3d5da675a82
Merge: 3165fe2 9e2a07e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 18:08:03 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 3165fe21ee14618af74f47cb767497640f9fa539
Merge: 2550cc6 f43b8f1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 1 17:28:56 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 2550cc6bb9a7a495ec6f95a2262a59e035981a9a
Merge: 4650ee3 7ce51f5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Dec 31 17:06:52 2017 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 4650ee3877bf9d2a541b22e325a24c1e2621e9e7
Merge: 3be2858 095db0c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Dec 31 10:46:17 2017 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 3be28581a0a3a84247026eaa7345d05bc32f8433
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 29 18:10:26 2017 -0800

    auto merge

M	apps
```

Argon commit
```
commit 9518b8c5810ffbba646b4e5631325c55648e31d9
Merge: 3246d9f 858e06b
Author: Matthew <mattfel@stanford.edu>
Date:   Fri Jan 12 11:44:16 2018 -0800

    Merge remote-tracking branch 'origin/develop' into compile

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
commit a570480b3482fa7c1f8a067b770a48b5b9e4e440
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Jan 12 10:15:37 2018 -0800

    add files

A	data/crypto/sha_txt.csv
A	data/mpeg/mpeg2_inRdBfr.csv
A	data/mpeg/mpeg2_out_ld_Rdptr.csv
```

# Test summary



Creation Time- 2018-01-12_11-46-09 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- tucson | Destination- london | Branch- compile | Spatial- a61d6 | Argon- 9518b | Virtualized- 1a5ad | Spatial-apps- a5704
