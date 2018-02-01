
Time elapsed: 4 minutes, 33 seconds


Results
-------



### Unit


### Dense


### Sparse


### Fixme



***



## [Performance Results](https://docs.google.com/spreadsheets/d/18swzCk2i7u1pqA5RaeLaEE62nEZI7JhM0Y2D3WnUiBQ) 


# Pass Comments:


# Commits


Spatial commit
```
commit 343ebf9b2f2dac97b72f7a9d5c42905987fab4c5
Merge: 6d509dc 2acd0e6
Author: Matthew <mattfel@stanford.edu>
Date:   Thu Feb 1 11:07:12 2018 -0800

    merge develop

commit 2acd0e6df9af3c5b93361a243b982b8c3bc9c165
Merge: ab3865c 74a4eb1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 17:57:07 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 74a4eb1173dbcdaf28b924f11a0fcdbe8fa06ac9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 17:56:39 2018 -0800

    not sure how datetime went back to its messed up version

M	utilities/gdocs.py

commit ab3865cd1c9a0a8522fe5cea13ea81148eec9ded
Merge: 5bfa6a2 c4ac211
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 17:35:33 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit c4ac2117d1a6266a8c17ab2834db42d43d78236e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 17:31:30 2018 -0800

    flipped args

M	utilities/gdocs.py

commit 5bfa6a29f2c96e71ca5b1c23cfe05b76b7b028ad
Merge: 2960201 48c728d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 16:47:10 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 48c728d392a6922bc76ca4f1fc835eda7cb07625
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 16:46:52 2018 -0800

    fix typos

M	utilities/gdocs.py

commit 2960201a1669da465d718296a6f01857b33a504d
Merge: 1e03a4b 4f4f743
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 16:30:06 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 4f4f743a0a548235a5366b285cd5c8b95f323bd7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 16:29:44 2018 -0800

    fix convolutions 2d ordering of connectWport for linebuffers and scala missing a switch as lca of linebuf nodes

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/scalagen/ScalaGenSwitch.scala

commit 1e03a4bd69bedcd73dde0563f8fbe60b8a4aff44
Merge: 466848b d0017fb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 14:57:34 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit d0017fbbe3bd72ea01760f635a471d2087a8a7c9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 14:57:16 2018 -0800

    update files list

M	spatial/core/resources/files_list

commit 466848ba41a8f9f3a54c44efba2d86f1c1974339
Merge: 3dd8159 45b8816
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 14:52:57 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 45b8816b0b935226e3990ab5ba30be213f280d4c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 14:52:39 2018 -0800

    unify all the scripts that interact with gdocs and make them search for correct column per-page

D	spatial/core/resources/chiselgen/app-level/scripts/regression_report.py
M	spatial/core/resources/chiselgen/app-level/scripts/regression_run.sh
D	spatial/core/resources/chiselgen/app-level/scripts/report.py
D	spatial/core/resources/chiselgen/app-level/scripts/scrape.py
M	spatial/core/resources/chiselgen/app-level/scripts/scrape.sh
A	utilities/gdocs.py
M	utilities/regression_functions.sh
M	utilities/synth_regression.sh
D	utilities/tid.py

commit 3dd8159039f76ca7f7f678f4263800da731038d5
Merge: efad09d 55d92ed
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 10:48:11 2018 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 8db862068daea708a2d32ed73a987d30c420dbae
Merge: 55d92ed efad09d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 10:47:59 2018 -0800

    Merge remote-tracking branch 'origin/develop' into fpga

commit efad09d11862469cccb6fbc73390f2231ba67067
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Tue Jan 30 19:12:50 2018 -0800

    updated arria10 soc membase address

M	spatial/core/resources/cppgen/fringeArria10/Arria10AddressMap.h

commit 55d92ed123974b922a1a7ae1045052a2adf53807
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 30 16:30:31 2018 -0800

    delete dirs properly on arria10 and zcu

M	spatial/core/resources/chiselgen/app-level/scripts/scrape.sh

commit 09b6cfda3d2fe6e18e2da3b4ddadc527b93c38fc
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 30 15:56:21 2018 -0800

    corrections to multiplexed lb writers with transient and safe check when synth time is missing

M	apps
M	spatial/core/resources/chiselgen/app-level/scripts/scrape.sh
M	spatial/core/resources/chiselgen/template-level/templates/LineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala

commit 985aa32c07b39b2ec3b48044df18e1a489c2f187
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 30 14:54:51 2018 -0800

    implemnet multiplexed writers to linebuffer, add end/start stamps to arria make

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/template-level/templates/LineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala

commit b5de909d5b0e924f9d379499b5e0441daa0e8f3d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 29 17:45:13 2018 -0800

    monkey patch zcu addr mapping to give it 1G instead of 512M of memory

M	spatial/core/resources/chiselgen/app-level/Makefile

commit 3eee2519e5f275d06ae8943d3d27143c16816333
Merge: 72920e6 3d68da3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 29 17:18:35 2018 -0800

    Merge remote-tracking branch 'origin/develop' into fpga

commit 3d68da30bc5e9ce88aa782077f192904404dfaf7
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 29 14:24:04 2018 -0800

    updated gitignore to ignore some local utility files

M	.gitignore

commit 72920e6462bc79de51c82db346ba1df2ac043ac5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 29 14:08:02 2018 -0800

    clean magcore and bd project to show some new signals. Change aws synth to 250mhz. Add slack to travis yml for regression

M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	utilities/regression_functions.sh
M	utilities/synth_regression.sh

commit 211570d2325b6591dc54a7a670af73adbd59eeb6
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 29 13:55:21 2018 -0800

    updated addressmap of arria10 so that memory starts from 0x20000000

M	bin/arria10_debuggers/read_sdram_hps.c
M	bin/arria10_debuggers/test_arria10.sh
M	spatial/core/resources/cppgen/fringeArria10/Arria10AddressMap.h

commit a4a4635e854235510e7eba15a21041a797386b6b
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Sat Jan 27 18:13:00 2018 -0800

    updated the base image to be a 130 by 210 region. Roughly 70% of available region on arria10 soc

M	apps
M	argon
M	regen.sh
M	spatial/core/resources/chiselgen/app-level/Makefile

commit 8cc30f9f1de72efa8b51f2161e150c6c4feb569a
Merge: 756d706 3e99488
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Sat Jan 27 12:57:17 2018 -0800

    Merge branch 'develop' of https://github.com/stanford-ppl/spatial-lang into arria10

commit 756d7063d7e41ead7a09062e91b85da4e84f8d57
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Fri Jan 26 17:47:39 2018 -0800

    updated regen with instrumentation flag

M	regen.sh

commit a1ded1404150314cdfcbc0966d60155fee323d61
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Fri Jan 26 17:07:10 2018 -0800

    updated fpga mask for a bigger region

M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_10as066n2.qpf
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/output_files/pr_base.pr_region.pmsf
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/output_files/pr_base.static.msf
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_fit.qsf
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_fit.qws
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_synth.qws
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_base.qsf
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_base.qws
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/qdb/_compiler/pr_alternate_fit/_flat/17.1.0/legacy/1/pr_alternate_fit.db_info
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/qdb/_compiler/pr_alternate_synth/_flat/17.1.0/legacy/1/pr_alternate_synth.db_info
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/qdb/_compiler/pr_base/_flat/17.1.0/legacy/1/pr_base.db_info

commit 906bff4eee006e2f802222678dcc43cf3a0cedb0
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 25 21:09:50 2018 -0800

    updated arria10 mk

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/app-level/scripts/arria10.mk

commit 94164b78c20615d584a4992bdd8725ea832635dc
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 25 21:03:51 2018 -0800

    updated arria10sw again

M	regen.sh
M	spatial/core/resources/chiselgen/app-level/Makefile
A	spatial/core/resources/cppgen/fringeArria10/Arria10AddressMap.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContext.h
A	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h
A	spatial/core/resources/cppgen/fringeArria10/FringeContextZynq.h
M	spatial/core/resources/cppgen/fringeArria10/Makefile
A	spatial/core/resources/cppgen/fringeArria10/ZynqAddressMap.h
A	spatial/core/resources/cppgen/fringeArria10/ZynqUtils.cpp
A	spatial/core/resources/cppgen/fringeArria10/ZynqUtils.h
M	spatial/core/resources/files_list

commit 3e99488c47cbf97255df4dfb1f545747327d5af6
Author: Matthew Vilim <mvilim@stanford.edu>
Date:   Thu Jan 25 16:44:02 2018 -0800

    update apps

M	apps

commit 7dde4044653c555392b67f67e4531a0538db0ae9
Author: Matthew Vilim <mvilim@stanford.edu>
Date:   Wed Jan 24 17:02:40 2018 -0800

    move streamId to tag and expand Zynq tag width to 32 bits

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeBundles.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/GatherBuffer.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGToAXI4Bridge.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/ScatterBuffer.scala
M	spatial/core/resources/chiselgen/template-level/fringeVCS/DRAM.h
M	spatial/core/resources/chiselgen/template-level/fringeVCS/Top-harness.sv
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 7f358f26df81733c559feabeebac95d97fd759dd
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 25 14:19:01 2018 -0800

    updated fringeArria10 with some fringeZynq modes

M	spatial/core/resources/chiselgen/app-level/Makefile
D	spatial/core/resources/cppgen/fringeArria10/Arria10AddressMap.h
D	spatial/core/resources/cppgen/fringeArria10/Arria10Utils.cpp
D	spatial/core/resources/cppgen/fringeArria10/Arria10Utils.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContext.h
D	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContextBase.h
M	spatial/core/resources/cppgen/fringeArria10/Makefile

commit 1948fe001d35b354269a1e64469e59fddb4a3ff4
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 24 16:43:49 2018 -0800

    updated apps at regression

M	apps

commit 5e77752a8a5d6394f6bbaef109aaa528fec04a12
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 24 15:51:30 2018 -0800

    updated .pmsf of the base image for arria10soc partial reconfiguration masking verification

M	apps
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/output_files/pr_base.pr_region.pmsf
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/output_files/pr_base.sld
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/output_files/pr_base.static.msf
M	spatial/core/resources/files_list

commit 9758fcdf82cfbe8c61f4837807a2d72a09a7c301
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 24 13:34:16 2018 -0800

    fix typop

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala

commit f25205817177f9c906291d20f33584177230b441
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 24 11:46:18 2018 -0800

    not sure why apps changed but adding it

M	apps

commit f865e1084cb1183a5f47f8f09146756ea4a4eace
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 24 11:45:18 2018 -0800

    testing new dram stream logic per shadjis bug

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala

commit 7edf30dfedf4d447e1460623e5807af15bcdc930
Merge: a988196 0f02f2c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 23 21:04:43 2018 -0800

    Merge remote-tracking branch 'origin/develop' into fpga

commit 0f02f2c3fe2e1e4d91064450829fcde162508592
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Jan 23 19:56:22 2018 -0800

    Fix CSE across unrelated type casts

M	argon

commit a98819683ecb19efc2cb5c450cc8774c9072a84d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 23 16:12:52 2018 -0800

    forgot to delete a "

M	utilities/synth_regression.sh

commit e337afb2e485114d57c6c9a5eff94fb40839888e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 23 16:00:14 2018 -0800

    quick fix

M	utilities/synth_regression.sh

commit 3800a88f68c92989d7e04eb9b9d818a3c3edca0b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 23 15:33:26 2018 -0800

    furthur arria10 deubg

M	spatial/core/resources/chiselgen/app-level/Makefile
M	utilities/synth_regression.sh

commit 096efdc2b40d1a323673cfc48af00fae24531dac
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 23 14:06:24 2018 -0800

    update arria10 env

M	utilities/synth_regression.sh

commit 74cb6523ce255345ddf973bc3b27dea008e3fd1c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 23 13:00:59 2018 -0800

    update arria10 env

M	spatial/core/resources/chiselgen/app-level/Makefile
M	utilities/synth_regression.sh

commit 353786b6c6b5acc9e9c8f87a9cd90782aba2a1b3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 23 12:38:28 2018 -0800

    update argon??

M	argon

commit 66669f054bd4bef66da182537185cce73e8c2127
Merge: 973be13 3512ad5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 23 12:35:22 2018 -0800

    Merge remote-tracking branch 'origin/arria10' into fpga

commit 3512ad5334536c3f4a8a84a9f24516d4e9043803
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Tue Jan 23 12:18:36 2018 -0800

    added output files

M	bin/scrape.py
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/.synth_bak/pr_region_alternate.v
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_avalon_sc_fifo_171/synth/altera_avalon_sc_fifo.v
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_avalon_st_adapter_171/synth/pr_region_alternate_altera_avalon_st_adapter_171_yxzsrmq.v
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_demultiplexer_171/synth/pr_region_alternate_altera_merlin_demultiplexer_171_qxprg2y.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_demultiplexer_171/synth/pr_region_alternate_altera_merlin_demultiplexer_171_t7zxpci.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_master_agent_171/synth/altera_merlin_master_agent.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_master_translator_171/synth/altera_merlin_master_translator.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_multiplexer_171/synth/altera_merlin_arbitrator.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_multiplexer_171/synth/pr_region_alternate_altera_merlin_multiplexer_171_7tds3oi.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_multiplexer_171/synth/pr_region_alternate_altera_merlin_multiplexer_171_bwlg3ma.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_router_171/synth/pr_region_alternate_altera_merlin_router_171_dz476wq.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_router_171/synth/pr_region_alternate_altera_merlin_router_171_tzwfaga.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_slave_agent_171/synth/altera_merlin_burst_uncompressor.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_slave_agent_171/synth/altera_merlin_slave_agent.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_slave_translator_171/synth/altera_merlin_slave_translator.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_traffic_limiter_171/synth/altera_avalon_sc_fifo.v
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_traffic_limiter_171/synth/altera_avalon_st_pipeline_base.v
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_traffic_limiter_171/synth/altera_merlin_reorder_memory.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_traffic_limiter_171/synth/altera_merlin_traffic_limiter.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_mm_interconnect_171/synth/pr_region_alternate_altera_mm_interconnect_171_7ub5spi.v
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/error_adapter_171/synth/pr_region_alternate_error_adapter_171_nt3czwq.sv
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.bsf
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.cmp
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.html
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.qgsynthc
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.qip
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.regmap
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.sopcinfo
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.xml
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate_bb.v
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate_generation.rpt
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate_generation_previous.rpt
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate_inst.v
D	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/output_files/pr_base.pin
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/output_files/pr_base.pr_region.pmsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/output_files/pr_base.sld
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/output_files/pr_base.sof
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/output_files/pr_base.static.msf

commit 8a12f6fdac1a3e3ef50a9ba64270bc5d119f6d86
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 22 21:48:21 2018 -0800

    commit with argon

M	argon
M	regen_all.sh

commit 25eb1a574d2de85bd65cc78cc9c778885ad6f3dc
Merge: 79b1caf e8e5faa
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 22 21:19:38 2018 -0800

    merged again with develop

commit 79b1caff7f23f500e8ae2216c3bacf04399cadec
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 22 20:01:08 2018 -0800

    updatd apps and regen_all

M	apps
M	regen_all.sh

commit 5d811ea1fbd9849de8126dd8bc40d76c56d3f0dc
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 22 16:37:37 2018 -0800

    updated regen

M	regen_all.sh

commit 3c375be761d056ec80f1766ff7d23c6904a358c8
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 22 16:29:30 2018 -0800

    fixed the SRAM issue. Basically the SRAM used for implementing the FIFO contains one cycle delay. This seems to be a legacy implementation from zynq and aws.

M	apps
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/SRAM.scala

commit 21c1e085cbd001d8260eea916798f70ac6242678
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 22 15:55:44 2018 -0800

    working on fixing one-burst-one-load. missing the first element in a burst.

A	bin/arria10_debuggers/FringeContextArria10.h
A	bin/arria10_debuggers/regen_cpp.sh
A	regen_all.sh

commit 8628db6fd626ab0d70ecc3e2b9e4995aed2914c4
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 22 15:55:33 2018 -0800

    working on fixing one-burst-one-load. missing the first element in a burst.

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/app-level/scripts/arria10.mk
M	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h

commit c717ab0b2775f02dc22c144b502ce77676e34509
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Sun Jan 21 18:37:50 2018 -0800

    updated ignore

M	.gitignore

commit c59c87e8e3297d944f3aafc937d5a687afa33e50
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Fri Jan 19 21:35:41 2018 -0800

    added two templates for debugging

A	bin/arria10_debuggers/FringeContextZynq.h
A	bin/arria10_debuggers/ZynqAddressMap.h

commit aa71c951a572ce00015e651e55ae4da3c2bab0a6
Merge: 5ed7ce5 e3db447
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Fri Jan 19 17:24:59 2018 -0800

    merged with develop

commit 5ed7ce596eb1eea140d04942fedf33681708015d
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Fri Jan 19 16:19:10 2018 -0800

    added test scripts for checking the major axi on hps2fpga bridge

A	bin/arria10_debuggers/read_c0000000.c
D	bin/arria10_debuggers/read_sdram_hps
A	bin/arria10_debuggers/testbenches/Arria10_tb.v
A	bin/arria10_debuggers/testbenches/RetimeShiftRegister.sv
A	bin/arria10_debuggers/testbenches/RetimeShiftRegister.v
A	bin/arria10_debuggers/testbenches/SRAMVerilogAWS.v
A	bin/arria10_debuggers/testbenches/Top_DUT.v
A	bin/arria10_debuggers/testbenches/arria10Test
A	bin/arria10_debuggers/testbenches/arria10_argInOuts.vcd
A	bin/arria10_debuggers/testbenches/dramwritetest.gtkw
A	bin/arria10_debuggers/testbenches/simulate.sh

commit 70aa10993f6a25e16d2bd2b6a74245a8aa8e6d84
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Fri Jan 19 16:17:56 2018 -0800

    updated FringeContextArria10 to remove unnecessary writes to DRAM

M	bin/arria10_debuggers/test_arria10.sh
M	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h

commit 8752ce05b70759d30487e607c665ae1411ac7a53
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Fri Jan 19 13:01:48 2018 -0800

    added deps

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_10as066n2.qpf
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_synth.qsf
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_synth.qws
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/qdb/_compiler/pr_alternate_fit/_flat/17.1.0/legacy/1/pr_alternate_fit.db_info
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/qdb/_compiler/pr_alternate_synth/_flat/17.1.0/legacy/1/pr_alternate_synth.db_info
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/qdb/_compiler/pr_base/_flat/17.1.0/legacy/1/pr_base.db_info
M	spatial/core/resources/files_list

commit 21529c6150633174d12a818697aaf67b37b2dc43
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Fri Jan 19 12:43:36 2018 -0800

    added dependencies to the build folder

M	apps
M	spatial/core/resources/chiselgen/app-level/Makefile
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/RetimeShiftRegister.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/SRAMVerilogAWS.v
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_10as066n2.qpf
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_fit.qsf
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_fit.qws
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_base.qws
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/qdb/_compiler/pr_alternate_fit/_flat/17.1.0/legacy/1/pr_alternate_fit.db_info
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/qdb/_compiler/pr_base/_flat/17.1.0/legacy/1/pr_base.db_info

commit 35d973e7d19fcefc1e1df5d5cbda2b93e2ae3c97
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 18 19:01:21 2018 -0800

    added cleaner script

A	bin/arria10_debuggers/clean.c

commit 25473f81798cac735336c25dd46a0ebdd59800bb
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 18 19:01:01 2018 -0800

     seems that the store misalign is triggered by the software

M	.gitignore
M	bin/arria10_debuggers/read_sdram_hps
M	bin/arria10_debuggers/read_sdram_hps.c
M	bin/arria10_debuggers/test_arria10.sh

commit b502afc96da24736e15ecb93a02483076382ea60
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 18 16:48:49 2018 -0800

    updated apps

M	.gitignore

commit e7334a22a3f785e59d4f001ef043ef00820f5b08
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 18 16:48:34 2018 -0800

    updated

M	bin/arria10_debuggers/read_sdram_hps
M	bin/arria10_debuggers/read_sdram_hps.c
M	regen.sh

commit 2562eabedfbd41eee3226866bf27e10ebb3f2012
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 18 11:35:19 2018 -0800

    updated addressmap and context pointer in arria10 cpp

M	spatial/core/resources/cppgen/fringeArria10/Arria10AddressMap.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h

commit 06ed1ce47982197c7f68b47c1397f6c758cc16e2
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 18 10:23:24 2018 -0800

    arria10 DRAMWrites with one burst is finally working...

A	bin/arria10_debuggers/crosscomp
A	bin/arria10_debuggers/generated_debugRegs.h
A	bin/arria10_debuggers/get_page_size.c
A	bin/arria10_debuggers/hello-world.c
A	bin/arria10_debuggers/read_sdram_hps
A	bin/arria10_debuggers/read_sdram_hps.c
A	bin/arria10_debuggers/read_sram.c
A	bin/arria10_debuggers/read_sysid.c
A	bin/arria10_debuggers/run_app.c
A	bin/arria10_debuggers/run_inoutarg.c
A	bin/arria10_debuggers/set_sdram_hps.c
A	bin/arria10_debuggers/test_arria10.sh

commit fa7067d55d60532b728ef7fa86f5fb98f49dfdd0
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 18 09:57:31 2018 -0800

    updated Makefile to include Structs.h

M	spatial/core/resources/chiselgen/app-level/Makefile

commit dbf72b9958e531a567ab6cf522629940e18334eb
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 22:42:04 2018 -0800

    updated apps. SRAMRW passed

M	apps

commit 7634313748862cb4888c6ddd898bf04053ef942d
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 22:35:48 2018 -0800

    updated context and apps so that the Top can place .rbf into /lib/firmware/

M	apps
M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h

commit 9c249ceb8d01aefd4df8f1237dd1f8ca13b7d0ec
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 21:13:39 2018 -0800

    updated files for arria10 in cppgen

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContextBase.h

commit 5edaab5b9377e3e4edd70464d8e3d517bff34537
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 20:20:59 2018 -0800

    fixed the issue that contextbase is missing argouts

M	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h
M	spatial/core/resources/cppgen/fringeArria10/FringeContextBase.h

commit 16a80fc34bc020cbeb21163baba444eb06adcc49
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 16:56:47 2018 -0800

    quartus throws internal error when i am running the fit... what?

A	regen.sh

commit 327017971963754f3df19784266e5397d507f250
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 16:56:40 2018 -0800

    quartus throws internal error when i am running the fit... what?

M	bin/update_resources.sh
D	dramtest.csv
M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/files_list

commit 87363cf10ddd2e897015d7c330a62b4e211f0bf7
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 16:03:05 2018 -0800

    updated RetimeShiftRegister and SRAMVerilogAWS templates

M	.gitignore
M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/template-level/fringeArria10/RetimeShiftRegister.v
M	spatial/core/resources/chiselgen/template-level/fringeArria10/SRAMVerilogAWS.v
M	spatial/core/resources/chiselgen/template-level/fringeArria10/build/fit.sh

commit 082d3172935c982acbe2411fa684dcab9071148b
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 15:18:15 2018 -0800

    pointing links to ghrd_pr dir in intelFPGA_pro 17.1

M	bin/update_resources.sh
M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/files_list

commit 24a7609dd17b16e346e9cba9d770f4e19df7b084
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 15:05:45 2018 -0800

    changed tag => streamTag

M	spatial/core/resources/chiselgen/template-level/fringeArria10/FringeArria10.scala

commit 28c047929f8bf261b2288237c0b99788bf54f89c
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 14:48:45 2018 -0800

    updated fringeArria10 to add in axiParams

M	spatial/core/resources/chiselgen/template-level/fringeArria10/FringeArria10.scala

commit e8b5811beb27b3d0c9cc7bb01e7bd523a887584b
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 14:39:01 2018 -0800

    updated makefile

M	spatial/core/resources/chiselgen/app-level/Makefile

commit 0399977608befec757af6e14342abb8e50da8f96
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 14:34:17 2018 -0800

    added build files for partial reconfig static region

M	spatial/core/resources/files_list

commit 08ad78afcd8e693681a53e8bef19e6675ec2fba0
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 14:32:42 2018 -0800

    added changes for arria10

M	spatial/core/resources/chiselgen/app-level/Makefile
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/.synth_bak/pr_region_alternate.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_avalon_sc_fifo_171/synth/altera_avalon_sc_fifo.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_avalon_st_adapter_171/synth/pr_region_alternate_altera_avalon_st_adapter_171_yxzsrmq.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_demultiplexer_171/synth/pr_region_alternate_altera_merlin_demultiplexer_171_qxprg2y.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_demultiplexer_171/synth/pr_region_alternate_altera_merlin_demultiplexer_171_t7zxpci.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_master_agent_171/synth/altera_merlin_master_agent.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_master_translator_171/synth/altera_merlin_master_translator.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_multiplexer_171/synth/altera_merlin_arbitrator.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_multiplexer_171/synth/pr_region_alternate_altera_merlin_multiplexer_171_7tds3oi.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_multiplexer_171/synth/pr_region_alternate_altera_merlin_multiplexer_171_bwlg3ma.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_router_171/synth/pr_region_alternate_altera_merlin_router_171_dz476wq.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_router_171/synth/pr_region_alternate_altera_merlin_router_171_tzwfaga.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_slave_agent_171/synth/altera_merlin_burst_uncompressor.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_slave_agent_171/synth/altera_merlin_slave_agent.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_slave_translator_171/synth/altera_merlin_slave_translator.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_traffic_limiter_171/synth/altera_avalon_sc_fifo.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_traffic_limiter_171/synth/altera_avalon_st_pipeline_base.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_traffic_limiter_171/synth/altera_merlin_reorder_memory.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_merlin_traffic_limiter_171/synth/altera_merlin_traffic_limiter.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/altera_mm_interconnect_171/synth/pr_region_alternate_altera_mm_interconnect_171_7ub5spi.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/error_adapter_171/synth/pr_region_alternate_error_adapter_171_nt3czwq.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.regmap
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.pr_region_alternate_bak/pr_region_alternate_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.qsys_edit/filters.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.qsys_edit/ghrd_10as066n2.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.qsys_edit/ghrd_10as066n2_post_transform_layout.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.qsys_edit/pr_region_alternate.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.qsys_edit/pr_region_default.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/.qsys_edit/preferences.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/Makefile
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/Top.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/Top_DUT_hw.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/Top_hw.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/fit.sh
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/fpga_dp.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/fpga_niosii.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/fpga_pcie.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/fpga_pr.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/fpga_sgmii.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_10as066n2
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_10as066n2.dtb
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_10as066n2.dts
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_10as066n2.qpf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_10as066n2.qsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_10as066n2.qsys
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_10as066n2.qws
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_a10_top.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_reset.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_sc_script.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ghrd_timing.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/hps_a10_common_board_info.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/hps_a10_devkit_board_info.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/hps_isw_handoff/emif.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/hps_isw_handoff/hps.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/hps_isw_handoff/id
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/hps_sgmii.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ack_delay_logic/ack_delay_logic.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/altera_a10_gmii_to_sgmii/altera_gmii_to_sgmii_converter_hw.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/bitec_reconfig_alt_a10/bitec_reconfig_alt_a10.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/buslvds/buslvds.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/debounce/debounce.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/diffin/construct_diffin.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/edge_detect/altera_edge_detector.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/external_logo_module/ICON_GEN_ST.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/external_logo_module/ICON_GEN_ST_hw.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/external_logo_module/altera_B_16.mif
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/external_logo_module/altera_G_16.mif
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/external_logo_module/altera_R_16.mif
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/external_logo_module/rawlogo_b.mif
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/external_logo_module/rawlogo_g.mif
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/external_logo_module/rawlogo_r.mif
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/freeze_conduit_bridge/freeze_conduit_bridge.sv.terp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/freeze_conduit_bridge/freeze_conduit_bridge_hw.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC.regmap
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/ghrd_10as066n2_ILC_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/interrupt_latency_counter_171/synth/interrupt_latency_counter.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/interrupt_latency_counter_171/synth/irq_detector.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/interrupt_latency_counter_171/synth/state_machine_counter.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ILC/synth/ghrd_10as066n2_ILC.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/altera_avlmm_pr_freeze_bridge_171/synth/ghrd_10as066n2_avlmm_pr_freeze_bridge_0_altera_avlmm_pr_freeze_bridge_171_bb3qwvq.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/altera_avlmm_slv_freeze_bridge_171/synth/altera_avlmm_slv_freeze_bridge.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/ghrd_10as066n2_avlmm_pr_freeze_bridge_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_0/synth/ghrd_10as066n2_avlmm_pr_freeze_bridge_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/altera_avlmm_mst_freeze_bridge_171/synth/altera_avlmm_mst_freeze_bridge.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/altera_avlmm_pr_freeze_bridge_171/synth/ghrd_10as066n2_avlmm_pr_freeze_bridge_1_altera_avlmm_pr_freeze_bridge_171_yvsimhi.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/ghrd_10as066n2_avlmm_pr_freeze_bridge_1_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_avlmm_pr_freeze_bridge_1/synth/ghrd_10as066n2_avlmm_pr_freeze_bridge_1.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/altera_axi_bridge_171/synth/altera_avalon_st_pipeline_base.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/altera_axi_bridge_171/synth/altera_axi_bridge.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/ghrd_10as066n2_axi_bridge_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/ghrd_10as066n2_axi_bridge_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/ghrd_10as066n2_axi_bridge_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/ghrd_10as066n2_axi_bridge_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/ghrd_10as066n2_axi_bridge_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/ghrd_10as066n2_axi_bridge_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/ghrd_10as066n2_axi_bridge_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/ghrd_10as066n2_axi_bridge_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/ghrd_10as066n2_axi_bridge_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/ghrd_10as066n2_axi_bridge_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/ghrd_10as066n2_axi_bridge_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_axi_bridge_0/synth/ghrd_10as066n2_axi_bridge_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/altera_avalon_pio_171/synth/ghrd_10as066n2_button_pio_altera_avalon_pio_171_3t26uui.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio.regmap
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/ghrd_10as066n2_button_pio_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_button_pio/synth/ghrd_10as066n2_button_pio.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/ghrd_10as066n2_clk_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_clk_0/synth/ghrd_10as066n2_clk_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_conduit_bridge_0/ghrd_10as066n2_conduit_bridge_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/altera_avalon_pio_171/synth/ghrd_10as066n2_dipsw_pio_altera_avalon_pio_171_67u3hiq.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio.regmap
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/ghrd_10as066n2_dipsw_pio_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_dipsw_pio/synth/ghrd_10as066n2_dipsw_pio.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_a10_hps_171/synth/ghrd_10as066n2_emif_hps_altera_emif_a10_hps_171_or5co3i.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_abphy_mux.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_afi_if.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_buf_bdir_df.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_buf_bdir_se.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_buf_udir_cp_i.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_buf_udir_df_i.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_buf_udir_df_o.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_buf_udir_se_i.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_buf_udir_se_o.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_buf_unused.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_bufs.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_cal_counter.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_core_clks_rsts.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_hmc_amm_data_if.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_hmc_ast_data_if.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_hmc_avl_if.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_hmc_mmr_if.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_hmc_sideband_if.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_hps_clks_rsts.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_io_tiles.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_io_tiles_abphy.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_io_tiles_wrap.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_oct.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_pll.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_pll_extra_clks.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_pll_fast_sim.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_regs.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_emif_arch_nf_seq_if.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_oct.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_oct_um_fsm.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/altera_std_synchronizer_nocut.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/emif.pre.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_io_aux.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_ip_parameters.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_parameters.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_pin_map.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_readme.txt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_report_io_timing.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_report_timing.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_report_timing_core.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_seq_cal.hex
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_seq_params_sim.hex
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_seq_params_sim.txt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_seq_params_synth.hex
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_seq_params_synth.txt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_top.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/ghrd_10as066n2_emif_hps_altera_emif_arch_nf_171_qhcayby_utils.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/twentynm_io_12_lane_abphy.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/twentynm_io_12_lane_encrypted_abphy.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/altera_emif_arch_nf_171/synth/twentynm_io_12_lane_nf5es_encrypted_abphy.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/ghrd_10as066n2_emif_hps_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_emif_hps/synth/ghrd_10as066n2_emif_hps.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_avalon_packets_to_master_171/synth/altera_avalon_packets_to_master.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_avalon_sc_fifo_171/synth/altera_avalon_sc_fifo.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_avalon_st_bytes_to_packets_171/synth/altera_avalon_st_bytes_to_packets.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_avalon_st_packets_to_bytes_171/synth/altera_avalon_st_packets_to_bytes.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_avalon_master_171/synth/ghrd_10as066n2_f2sdram0_m_altera_jtag_avalon_master_171_wqhllki.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_clock_crosser.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_idle_inserter.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_idle_remover.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_jtag_interface.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_jtag_interface.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_pipeline_base.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_pipeline_stage.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_dc_streaming_171/synth/altera_jtag_dc_streaming.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_dc_streaming_171/synth/altera_jtag_sld_node.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_dc_streaming_171/synth/altera_jtag_streaming.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_jtag_dc_streaming_171/synth/altera_std_synchronizer_nocut.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_reset_controller_171/synth/altera_reset_controller.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_reset_controller_171/synth/altera_reset_controller.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/altera_reset_controller_171/synth/altera_reset_synchronizer.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/channel_adapter_171/synth/ghrd_10as066n2_f2sdram0_m_channel_adapter_171_2swajja.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/channel_adapter_171/synth/ghrd_10as066n2_f2sdram0_m_channel_adapter_171_vh2yu6y.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/ghrd_10as066n2_f2sdram0_m_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/synth/ghrd_10as066n2_f2sdram0_m.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram0_m/timing_adapter_171/synth/ghrd_10as066n2_f2sdram0_m_timing_adapter_171_xf5weri.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_avalon_packets_to_master_171/synth/altera_avalon_packets_to_master.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_avalon_sc_fifo_171/synth/altera_avalon_sc_fifo.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_avalon_st_bytes_to_packets_171/synth/altera_avalon_st_bytes_to_packets.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_avalon_st_packets_to_bytes_171/synth/altera_avalon_st_packets_to_bytes.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_avalon_master_171/synth/ghrd_10as066n2_f2sdram2_m_altera_jtag_avalon_master_171_wqhllki.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_clock_crosser.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_idle_inserter.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_idle_remover.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_jtag_interface.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_jtag_interface.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_pipeline_base.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_pipeline_stage.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_dc_streaming_171/synth/altera_jtag_dc_streaming.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_dc_streaming_171/synth/altera_jtag_sld_node.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_dc_streaming_171/synth/altera_jtag_streaming.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_jtag_dc_streaming_171/synth/altera_std_synchronizer_nocut.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_reset_controller_171/synth/altera_reset_controller.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_reset_controller_171/synth/altera_reset_controller.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/altera_reset_controller_171/synth/altera_reset_synchronizer.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/channel_adapter_171/synth/ghrd_10as066n2_f2sdram2_m_channel_adapter_171_2swajja.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/channel_adapter_171/synth/ghrd_10as066n2_f2sdram2_m_channel_adapter_171_vh2yu6y.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/ghrd_10as066n2_f2sdram2_m_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/synth/ghrd_10as066n2_f2sdram2_m.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_f2sdram2_m/timing_adapter_171/synth/ghrd_10as066n2_f2sdram2_m_timing_adapter_171_xf5weri.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_avalon_packets_to_master_171/synth/altera_avalon_packets_to_master.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_avalon_sc_fifo_171/synth/altera_avalon_sc_fifo.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_avalon_st_bytes_to_packets_171/synth/altera_avalon_st_bytes_to_packets.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_avalon_st_packets_to_bytes_171/synth/altera_avalon_st_packets_to_bytes.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_avalon_master_171/synth/ghrd_10as066n2_fpga_m_altera_jtag_avalon_master_171_wqhllki.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_clock_crosser.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_idle_inserter.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_idle_remover.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_jtag_interface.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_jtag_interface.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_pipeline_base.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_pipeline_stage.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_dc_streaming_171/synth/altera_jtag_dc_streaming.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_dc_streaming_171/synth/altera_jtag_sld_node.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_dc_streaming_171/synth/altera_jtag_streaming.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_jtag_dc_streaming_171/synth/altera_std_synchronizer_nocut.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_reset_controller_171/synth/altera_reset_controller.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_reset_controller_171/synth/altera_reset_controller.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/altera_reset_controller_171/synth/altera_reset_synchronizer.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/channel_adapter_171/synth/ghrd_10as066n2_fpga_m_channel_adapter_171_2swajja.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/channel_adapter_171/synth/ghrd_10as066n2_fpga_m_channel_adapter_171_vh2yu6y.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/ghrd_10as066n2_fpga_m_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/synth/ghrd_10as066n2_fpga_m.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_fpga_m/timing_adapter_171/synth/ghrd_10as066n2_fpga_m_timing_adapter_171_xf5weri.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_avalon_packets_to_master_171/synth/altera_avalon_packets_to_master.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_avalon_sc_fifo_171/synth/altera_avalon_sc_fifo.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_avalon_st_bytes_to_packets_171/synth/altera_avalon_st_bytes_to_packets.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_avalon_st_packets_to_bytes_171/synth/altera_avalon_st_packets_to_bytes.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_avalon_master_171/synth/ghrd_10as066n2_hps_m_altera_jtag_avalon_master_171_wqhllki.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_clock_crosser.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_idle_inserter.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_idle_remover.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_jtag_interface.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_jtag_interface.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_pipeline_base.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_dc_streaming_171/synth/altera_avalon_st_pipeline_stage.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_dc_streaming_171/synth/altera_jtag_dc_streaming.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_dc_streaming_171/synth/altera_jtag_sld_node.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_dc_streaming_171/synth/altera_jtag_streaming.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_jtag_dc_streaming_171/synth/altera_std_synchronizer_nocut.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_reset_controller_171/synth/altera_reset_controller.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_reset_controller_171/synth/altera_reset_controller.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/altera_reset_controller_171/synth/altera_reset_synchronizer.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/channel_adapter_171/synth/ghrd_10as066n2_hps_m_channel_adapter_171_2swajja.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/channel_adapter_171/synth/ghrd_10as066n2_hps_m_channel_adapter_171_vh2yu6y.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/ghrd_10as066n2_hps_m_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/synth/ghrd_10as066n2_hps_m.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_hps_m/timing_adapter_171/synth/ghrd_10as066n2_hps_m_timing_adapter_171_xf5weri.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/altera_in_system_sources_probes_171/synth/altsource_probe_top.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/ghrd_10as066n2_issp_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_issp_0/synth/ghrd_10as066n2_issp_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/altera_avalon_pio_171/synth/ghrd_10as066n2_led_pio_altera_avalon_pio_171_yz2rppa.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio.regmap
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/ghrd_10as066n2_led_pio_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_led_pio/synth/ghrd_10as066n2_led_pio.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_merlin_axi_translator_0/ghrd_10as066n2_merlin_axi_translator_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/altera_avalon_mm_bridge_171/synth/altera_avalon_mm_bridge.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/ghrd_10as066n2_mm_bridge_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_mm_bridge_0/synth/ghrd_10as066n2_mm_bridge_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/altera_avalon_onchip_memory2_171/synth/ghrd_10as066n2_ocm_0_altera_avalon_onchip_memory2_171_ehvj5ii.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/altera_avalon_onchip_memory2_171/synth/ghrd_10as066n2_ocm_0_ocm_0.hex
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/ghrd_10as066n2_ocm_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_ocm_0/synth/ghrd_10as066n2_ocm_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/altera_avalon_mm_bridge_171/synth/altera_avalon_mm_bridge.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/ghrd_10as066n2_pb_lwh2f_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pb_lwh2f/synth/ghrd_10as066n2_pb_lwh2f.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/altera_conduit_merger_171/synth/ghrd_10as066n2_pr_region_controller_0_altera_conduit_merger_171_nva7cjy.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/altera_freeze_control_171/synth/altera_freeze_control.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/altera_freeze_csr_171/synth/altera_freeze_csr.sv
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/altera_pr_region_controller_171/synth/ghrd_10as066n2_pr_region_controller_0_altera_pr_region_controller_171_lvntgla.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0.regmap
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/ghrd_10as066n2_pr_region_controller_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_pr_region_controller_0/synth/ghrd_10as066n2_pr_region_controller_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/ghrd_10as066n2_rst_bdg_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_bdg/synth/ghrd_10as066n2_rst_bdg.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/ghrd_10as066n2_rst_in_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_rst_in/synth/ghrd_10as066n2_rst_in.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/altera_avalon_sysid_qsys_171/synth/altera_avalon_sysid_qsys.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id.regmap
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/ghrd_10as066n2_sys_id_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/ghrd_10as066n2/ghrd_10as066n2_sys_id/synth/ghrd_10as066n2_sys_id.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pdo/pdo.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/.qsys_edit/filters.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/.qsys_edit/preferences.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_Top_DUT_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/pr_region_alternate_clock_in_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_clock_in/synth/pr_region_alternate_clock_in.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/altera_avalon_mm_bridge_171/synth/altera_avalon_mm_bridge.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/pr_region_alternate_mm_bridge_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_mm_bridge_0/synth/pr_region_alternate_mm_bridge_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/pr_region_alternate_reset_in_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_reset_in/synth/pr_region_alternate_reset_in.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/altera_avalon_sysid_qsys_171/synth/altera_avalon_sysid_qsys.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0.regmap
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/pr_region_alternate_sysid_qsys_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_alternate/pr_region_alternate_sysid_qsys_0/synth/pr_region_alternate_sysid_qsys_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/Top_10/synth/Top.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/pr_region_default_Top_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_Top_0/synth/pr_region_default_Top_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/pr_region_default_clock_in_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_clock_in/synth/pr_region_default_clock_in.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/altera_avalon_mm_bridge_171/synth/altera_avalon_mm_bridge.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/pr_region_default_mm_bridge_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_0/synth/pr_region_default_mm_bridge_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/altera_avalon_mm_bridge_171/synth/altera_avalon_mm_bridge.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/pr_region_default_mm_bridge_1.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/pr_region_default_mm_bridge_1.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/pr_region_default_mm_bridge_1.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/pr_region_default_mm_bridge_1.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/pr_region_default_mm_bridge_1.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/pr_region_default_mm_bridge_1.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/pr_region_default_mm_bridge_1.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/pr_region_default_mm_bridge_1_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/pr_region_default_mm_bridge_1_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/pr_region_default_mm_bridge_1_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/pr_region_default_mm_bridge_1_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_mm_bridge_1/synth/pr_region_default_mm_bridge_1.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/altera_avalon_onchip_memory2_171/synth/pr_region_default_onchip_memory2_0_altera_avalon_onchip_memory2_171_z7z2goy.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/pr_region_default_onchip_memory2_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/pr_region_default_onchip_memory2_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/pr_region_default_onchip_memory2_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/pr_region_default_onchip_memory2_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/pr_region_default_onchip_memory2_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/pr_region_default_onchip_memory2_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/pr_region_default_onchip_memory2_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/pr_region_default_onchip_memory2_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/pr_region_default_onchip_memory2_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/pr_region_default_onchip_memory2_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/pr_region_default_onchip_memory2_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_onchip_memory2_0/synth/pr_region_default_onchip_memory2_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/pr_region_default_reset_in_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_reset_in/synth/pr_region_default_reset_in.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0.ip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/altera_avalon_sysid_qsys_171/synth/altera_avalon_sysid_qsys.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0.bsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0.cmp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0.html
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0.qgsynthc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0.qip
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0.regmap
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0.sopcinfo
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0.xml
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0_bb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0_generation.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0_generation_previous.rpt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0_inst.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/pr_region_default_sysid_qsys_0_inst.vhd
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/pr_region_default/pr_region_default_sysid_qsys_0/synth/pr_region_default_sysid_qsys_0.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/vesa_tpg/vesa_tpg.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/ip/vesa_tpg/vesa_tpg_hw.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/jtag.sdc
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_fit.qsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_fit.qws
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_fit_description.txt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_synth.done
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_synth.qsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_synth.qws
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_alternate_synth_description.txt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_base.qsf
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_base_description.txt
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_region_alternate.qsys
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_region_default.qsys
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/pr_region_default.qsysquartus_sh_tcl_file_for_qsyspro.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/quartus_sh_tcl_file_for_qsyspro.tcl
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/top_level_template.v.terp
A	spatial/core/resources/chiselgen/template-level/fringeArria10/build/update_sysid.tcl

commit d0c38044b9bc3074e11eb1390f3f79df323133f4
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Jan 17 13:55:19 2018 -0800

    updated files_list to include arria10mk

M	apps
M	spatial/core/resources/files_list

commit 10f644302751b1d655ef68b11807128cf35fff51
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 15 18:46:40 2018 -0800

    modified scripts

A	spatial/core/resources/chiselgen/app-level/scripts/arria10.mk

commit ae41b6b6bf076806bc0bbf6ad63dedbbc87b380d
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 15 18:46:31 2018 -0800

    modified scripts

M	argon
D	spatial/core/resources/chiselgen/app-level/arria10.mk

commit aa8ba5262415185f742170356c2d15c784270fc6
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 15 18:34:01 2018 -0800

    updated resources

M	spatial/core/resources/files_list

commit 2412552e22dbc8a2127bf4c2aec759ce5c9c199f
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 15 16:59:12 2018 -0800

    updated argon

M	argon

commit 26ee7a7f6c32b90b2edef6eedc10e8aab83beabc
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 15 15:56:52 2018 -0800

    update argon

M	argon
M	spatial/core/resources/files_list

commit 95fb7975176e5bc03332a77327ddcbd16a428a48
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 15 15:18:51 2018 -0800

    removed bandwidth test from app for now

M	apps

commit cc10cea4078ef419d44383a62948878507f834bc
Merge: 177689d 793dd23
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 11 16:19:57 2018 -0800

    merged all new changes

commit 177689db078d413e6cac69b086879ca9d6528e05
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Thu Jan 11 15:33:24 2018 -0800

    added test supports with savalon and maxi

M	apps
M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeArria10/FringeArria10.scala

commit c694d0191ced5b3b8fd7b7f3207dfd903439d58d
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Tue Dec 12 15:54:04 2017 -0800

    working on dram interface access for arria10

A	dramtest.csv

commit 1c49f1651e5103cd7333c6c01fb7232758133c3f
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Dec 11 21:36:43 2017 -0800

    updated makefile for aux files in zynq

M	spatial/core/resources/chiselgen/app-level/Makefile

commit c4941f77583c03a9312941419f7e6f88c88f3733
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Dec 11 19:21:11 2017 -0800

    added sw scalar interfaces for arria10

M	spatial/core/resources/chiselgen/app-level/Makefile
A	spatial/core/resources/chiselgen/app-level/arria10.mk
A	spatial/core/resources/cppgen/fringeArria10/Arria10AddressMap.h
A	spatial/core/resources/cppgen/fringeArria10/Arria10Utils.cpp
A	spatial/core/resources/cppgen/fringeArria10/Arria10Utils.h
A	spatial/core/resources/cppgen/fringeArria10/FringeContext.h
A	spatial/core/resources/cppgen/fringeArria10/FringeContextArria10.h
A	spatial/core/resources/cppgen/fringeArria10/FringeContextBase.h
A	spatial/core/resources/cppgen/fringeArria10/Makefile
A	spatial/core/resources/cppgen/fringeArria10/utils/run.sh
A	spatial/core/resources/cppgen/fringeArria10/utils/setClocks.sh
A	spatial/core/resources/cppgen/fringeArria10/utils/set_perms
M	spatial/core/resources/files_list

commit 0c960e080ca5928abfa90ccea8dee3442f0de83a
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Dec 11 18:55:30 2017 -0800

    updated arria10 branch

D	.ee109_old/Computer_System_tb.v
D	.ee109_old/Intro2Linux/README.md
D	.ee109_old/Intro2Linux/increment_leds/Makefile
D	.ee109_old/Intro2Linux/increment_leds/address_map_arm.h
D	.ee109_old/Intro2Linux/increment_leds/led.c
D	.ee109_old/Intro2Linux/pushbutton_irq_handler/Makefile
D	.ee109_old/Intro2Linux/pushbutton_irq_handler/README
D	.ee109_old/Intro2Linux/pushbutton_irq_handler/pushbutton_irq_handler.c
D	.ee109_old/Intro2Spatial/README.md
D	.ee109_old/Top_tb.v
D	.ee109_old/VideoSysSim/fringeDE1SoC/.qsys_edit/Computer_System.xml
D	.ee109_old/VideoSysSim/fringeDE1SoC/.qsys_edit/Computer_System_schematic.nlv
D	.ee109_old/VideoSysSim/fringeDE1SoC/.qsys_edit/Video_In_Subsystem_schematic.nlv
D	.ee109_old/VideoSysSim/fringeDE1SoC/.qsys_edit/filters.xml
D	.ee109_old/VideoSysSim/fringeDE1SoC/.qsys_edit/preferences.xml
D	.ee109_old/VideoSysSim/fringeDE1SoC/VGA_Subsystem.qsys
D	.ee109_old/VideoSysSim/fringeDE1SoC/Video_In_Subsystem.qsys
D	.ee109_old/VideoSysSim/fringeDE1SoC/Video_In_Subsystem/Computer_System.bsf
D	.ee109_old/VideoSysSim/fringeDE1SoC/Video_In_Subsystem/Computer_System.cmp
D	.ee109_old/VideoSysSim/fringeDE1SoC/Video_In_Subsystem/Computer_System_bb.v
D	.ee109_old/VideoSysSim/fringeDE1SoC/Video_In_Subsystem/Computer_System_inst.v
D	.ee109_old/VideoSysSim/fringeDE1SoC/Video_In_Subsystem/Computer_System_inst.vhd
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/Top.v
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/Top_tb.v
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/a.out
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/gtk_template.gtkw
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/simulate.sh
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/test.vcd
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/topSim.cr.mti
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/topSim.mpf
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/topTest
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/work/_info
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/work/_lib.qdb
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/work/_lib1_4.qdb
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/work/_lib1_4.qpg
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/work/_lib1_4.qtl
D	.ee109_old/VideoSysSim/fringeDE1SoC/simulation/work/_vmake
D	.ee109_old/moduleSims/Computer_System_Expansion_JP1.v
D	.ee109_old/moduleSims/Computer_System_Expansion_JP1_tb.v
D	.ee109_old/moduleSims/JP1Test
D	.ee109_old/moduleSims/Top.v
D	.ee109_old/moduleSims/a.out
D	.ee109_old/moduleSims/gtk_template.gtkw
D	.ee109_old/moduleSims/simulate.sh
D	.ee109_old/moduleSims/test.vcd
D	.ee109_old/newCppAPIChanges/Makefile
D	.ee109_old/newCppAPIChanges/Top
D	.ee109_old/newCppAPIChanges/TopHost.cpp
D	.ee109_old/newCppAPIChanges/cpptypes.h
D	.ee109_old/newCppAPIChanges/datastructures/cppDeliteArraybool.h
D	.ee109_old/newCppAPIChanges/datastructures/cppDeliteArraycppDeliteArrayint32_t.h
D	.ee109_old/newCppAPIChanges/datastructures/cppDeliteArraydouble.h
D	.ee109_old/newCppAPIChanges/datastructures/cppDeliteArrayint32_t.h
D	.ee109_old/newCppAPIChanges/datastructures/cppDeliteArrays.h
D	.ee109_old/newCppAPIChanges/datastructures/cppDeliteArraystring.h
D	.ee109_old/newCppAPIChanges/datastructures/cppDeliteStructs.h
D	.ee109_old/newCppAPIChanges/datastructures/cppDeliteVariables.h
D	.ee109_old/newCppAPIChanges/datastructures/cppRefbool.h
D	.ee109_old/newCppAPIChanges/datastructures/cppRefcppDeliteArraybool.h
D	.ee109_old/newCppAPIChanges/datastructures/cppRefcppDeliteArraycppDeliteArrayint32_t.h
D	.ee109_old/newCppAPIChanges/datastructures/cppRefcppDeliteArraydouble.h
D	.ee109_old/newCppAPIChanges/datastructures/cppRefcppDeliteArrayint32_t.h
D	.ee109_old/newCppAPIChanges/datastructures/cppRefcppDeliteArraystring.h
D	.ee109_old/newCppAPIChanges/datastructures/cppRefint32_t.h
D	.ee109_old/newCppAPIChanges/datastructures/cppRefstring.h
D	.ee109_old/newCppAPIChanges/datastructures/cpptypes.h
D	.ee109_old/newCppAPIChanges/datastructures/static/Config.cpp
D	.ee109_old/newCppAPIChanges/datastructures/static/Config.h
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteCpp.cpp
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteCpp.h
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteCppProfiler.cpp
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteCppProfiler.h
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteCppRandom.h
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteDatastructures.h
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteFileInputStream.h
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteFileOutputStream.h
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteFileSystem.h
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteMemory.cpp
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteMemory.h
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteNamespaces.h
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteString.h
D	.ee109_old/newCppAPIChanges/datastructures/static/DeliteThreadPool.cpp
D	.ee109_old/newCppAPIChanges/datastructures/static/MultiLoopSync.h
D	.ee109_old/newCppAPIChanges/datastructures/static/PrettyPrintMacros.h
D	.ee109_old/newCppAPIChanges/datastructures/static/cppDeliteArray.cpp
D	.ee109_old/newCppAPIChanges/datastructures/static/cppHashMap.h
D	.ee109_old/newCppAPIChanges/datastructures/static/cppInit.cpp
D	.ee109_old/newCppAPIChanges/datastructures/static/cppInit.h
D	.ee109_old/newCppAPIChanges/datastructures/static/cppList.cpp
D	.ee109_old/newCppAPIChanges/datastructures/static/cppList.h
D	.ee109_old/newCppAPIChanges/datastructures/static/cppRef.cpp
D	.ee109_old/newCppAPIChanges/datastructures/static/cppRef.h
D	.ee109_old/newCppAPIChanges/datastructures/static/pcmHelper.cpp
D	.ee109_old/newCppAPIChanges/datastructures/static/pcmHelper.h
D	.ee109_old/newCppAPIChanges/datastructures/static/standalone/DeliteStandaloneMain.cpp
D	.ee109_old/newCppAPIChanges/datastructures/static/standalone/DeliteStandaloneMain.h
D	.ee109_old/newCppAPIChanges/datastructures/static/standalone/Makefile.standalone
D	.ee109_old/newCppAPIChanges/files_listfringeSW/Callbacks.h
D	.ee109_old/newCppAPIChanges/files_listfringeSW/DUT.h
D	.ee109_old/newCppAPIChanges/files_listfringeSW/DUT.mk
D	.ee109_old/newCppAPIChanges/files_listfringeSW/DUTTester.h
D	.ee109_old/newCppAPIChanges/files_listfringeSW/FringeContext.h
D	.ee109_old/newCppAPIChanges/files_listfringeSW/FringeContextBase.h
D	.ee109_old/newCppAPIChanges/files_listfringeSW/FringeContextSim.h
D	.ee109_old/newCppAPIChanges/files_listfringeSW/PeekPokeTester.h
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/DE1SoC.h
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/DE1SoCAddressMap.h
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/FringeContext.h
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/FringeContextBase.h
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/FringeContextDE1SoC.h
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/FringeContextZynq
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/Makefile
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/ZynqAddressMap
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/ZynqUtils.cpp
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/ZynqUtils.h
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/utils/run.sh
D	.ee109_old/newCppAPIChanges/fringeDE1SoC/utils/set_perms
D	.ee109_old/newCppAPIChanges/fringeVCS/FringeContext.h
D	.ee109_old/newCppAPIChanges/fringeVCS/FringeContextBase.h
D	.ee109_old/newCppAPIChanges/fringeVCS/FringeContextVCS.h
D	.ee109_old/newCppAPIChanges/fringeVCS/channel.h
D	.ee109_old/newCppAPIChanges/fringeVCS/commonDefs.h
D	.ee109_old/newCppAPIChanges/fringeVCS/simDefs.h
D	.ee109_old/newCppAPIChanges/fringeZynq/FringeContext.h
D	.ee109_old/newCppAPIChanges/fringeZynq/FringeContextBase.h
D	.ee109_old/newCppAPIChanges/fringeZynq/Makefile
D	.ee109_old/newCppAPIChanges/fringeZynq/ZynqAddressMap.h
D	.ee109_old/newCppAPIChanges/fringeZynq/ZynqUtils.cpp
D	.ee109_old/newCppAPIChanges/fringeZynq/ZynqUtils.h
D	.ee109_old/newCppAPIChanges/fringeZynq/utils/run.sh
D	.ee109_old/newCppAPIChanges/fringeZynq/utils/set_perms
D	.ee109_old/newCppAPIChanges/functions.cpp
D	.ee109_old/newCppAPIChanges/functions.h

commit dee808a82c77f34f75e68426fc280c925e0893d0
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Wed Nov 29 13:58:05 2017 -0800

    automates builds in quartus

M	spatial/core/resources/chiselgen/app-level/Makefile
D	spatial/core/resources/chiselgen/template-level/fringeArria10/Arria10_tb.v
D	spatial/core/resources/chiselgen/template-level/fringeArria10/simulate.sh
A	spatial/core/resources/chiselgen/template-level/fringeArria10/testbenches/Arria10_tb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/testbenches/simulate.sh
M	spatial/core/resources/chiselgen/template-level/fringeHW/CommonMain.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeDE1SoC.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/axi4/Bundles.scala
M	spatial/core/resources/files_list

commit 70824b70e9ca9735b7b789437c6a9a1d7aa29709
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Tue Nov 28 20:01:36 2017 -0800

    updated argon for file deps

M	argon
A	bin/files_list
M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/files_list

commit 9e881d54e428ad924f135db299fad1b471617806
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Tue Nov 28 19:37:29 2017 -0800

    added support files for fringe arria10

A	spatial/core/resources/chiselgen/template-level/fringeArria10/Arria10_tb.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/FringeArria10.scala
A	spatial/core/resources/chiselgen/template-level/fringeArria10/RetimeShiftRegister.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/SRAMVerilogAWS.v
A	spatial/core/resources/chiselgen/template-level/fringeArria10/bigIP/BigIPArria10.scala
A	spatial/core/resources/chiselgen/template-level/fringeArria10/simulate.sh

commit 8c15bf95b6ad15abb8c37e8674d4222c28f0121b
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Tue Nov 28 19:35:49 2017 -0800

    updated for fringeArria10

D	spatial/core/resources/chiselgen/altera-goodies/AlteraBundles.scala
D	spatial/core/resources/chiselgen/altera-goodies/StreamPixBuffer2ARM.scala
D	spatial/core/resources/chiselgen/altera-goodies/address_map_arm.h
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_decoder/altera_up_avalon_video_decoder_hw.tcl
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_decoder/hdl/altera_up_avalon_video_decoder.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_decoder/hdl/altera_up_video_camera_decoder.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_decoder/hdl/altera_up_video_camera_decoder_RGB.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_decoder/hdl/altera_up_video_camera_decoder_bayer.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_decoder/hdl/altera_up_video_decoder_add_endofpacket.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_decoder/hdl/altera_up_video_dual_clock_fifo.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_decoder/hdl/altera_up_video_itu_656_decoder.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_dma_controller/HAL/inc/altera_up_avalon_video_dma_controller.h
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_dma_controller/HAL/src/altera_up_avalon_video_dma_controller.c
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_dma_controller/altera_up_avalon_video_dma_controller_hw.tcl
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_dma_controller/hdl/altera_up_avalon_video_dma_controller.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_dma_controller/hdl/altera_up_video_dma_control_slave.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_dma_controller/hdl/altera_up_video_dma_to_memory.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_dma_controller/hdl/altera_up_video_dma_to_stream.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_dma_ctrl_addr_trans/altera_up_avalon_video_dma_ctrl_addr_trans.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_dma_ctrl_addr_trans/altera_up_avalon_video_dma_ctrl_addr_trans_hw.tcl
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_vga_controller/altera_up_avalon_video_vga_controller_hw.tcl
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_vga_controller/hdl/altera_up_avalon_video_vga_controller.v
D	spatial/core/resources/chiselgen/altera-goodies/altera_up_avalon_video_vga_controller/hdl/altera_up_avalon_video_vga_timing.v
D	spatial/core/resources/chiselgen/altera-goodies/interfaces.v
M	spatial/core/resources/chiselgen/app-level/Makefile
```

Argon commit
```
commit 7ac8fd94bfeddeb84dd6ccbb684781acadd9318b
Merge: b64c539 dfdda6b
Author: Matthew <mattfel@stanford.edu>
Date:   Thu Feb 1 11:05:04 2018 -0800

    Merge remote-tracking branch 'origin/develop' into compile

commit dfdda6bd2d1e4a88e1ac26a52d1fc9ae3e9532c2
Merge: dd8ba76 578f2f6
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Sat Jan 27 12:57:32 2018 -0800

    Merge branch 'develop' of https://github.com/stanford-ppl/argon into arria10

commit 578f2f6d0981f31e40d3e29fd5b6f8c4b5473025
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Jan 23 19:55:41 2018 -0800

    Fix CSE across unrelated type casts

M	core/src/argon/core/cake/LayerStaging.scala
M	core/src/argon/lang/FixPt.scala
M	core/src/argon/lang/FltPt.scala
M	core/src/argon/nodes/FixPt.scala
M	core/src/argon/nodes/FltPt.scala

commit dd8ba760dd3df0330135feab4c9b9dc1d4f2a98b
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 22 21:48:07 2018 -0800

    pulled from argon

M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala

commit b9f22664690fe7492c188d2b7c99bbad14775c85
Merge: 27f3e3c f8911cb
Author: kelayamatoz <zhaotian1991713@gmail.com>
Date:   Mon Jan 22 21:47:15 2018 -0800

    Merge branch 'develop' of https://github.com/stanford-ppl/argon into arria10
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



Creation Time- 2018-02-01_11-07-34 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- tucson | Destination- london | Branch- compile | Spatial- 343eb | Argon- 7ac8f | Virtualized- 1a5ad | Spatial-apps- 482cf
