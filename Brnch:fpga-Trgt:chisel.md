
Time elapsed: 52 minutes, 32 seconds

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
Chisel.Unit.CompactingFifo: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-fpga.2017-12-04_10-32-42.chisel.all/spatial-lang/logs/Chisel/Unit/CompactingFifo/make.log  
Chisel.Unit.CtrlEnable: **Pass**  
Chisel.Unit.DeviceMemcpy: **Pass**  
Chisel.Unit.DiagBanking: **Pass**  
Chisel.Unit.DotProductFSM: **Pass**  
Chisel.Unit.FifoLoadSRAMStore: **Pass**  
Chisel.Unit.FifoLoadStore: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-fpga.2017-12-04_10-32-42.chisel.all/spatial-lang/logs/Chisel/Unit/FifoLoadStore/make.log  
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
Chisel.Dense.Gibbs_Ising2D: **Pass**  
Chisel.Dense.JPEG_Decompress: **Pass**  
Chisel.Dense.JPEG_Markers: **Pass**  
Chisel.Dense.Kmeans: **Pass**  
Chisel.Dense.MatMult_inner: **Pass**  
Chisel.Dense.MatMult_outer: **Pass**  
Chisel.Dense.MD_Grid: **Pass**  
Chisel.Dense.MD_KNN: **Pass**  
Chisel.Dense.NW: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-fpga.2017-12-04_10-32-42.chisel.all/spatial-lang/logs/Chisel/Dense/NW/make.log  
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
Chisel.Dense.SW: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /local/ssd/home/mattfel/regression/testdir-fpga.2017-12-04_10-32-42.chisel.all/spatial-lang/logs/Chisel/Dense/SW/make.log  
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
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:195: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 1800 seconds  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit 4d4fb06d9ff92900a36ed395098bb34657ea3599
Merge: 93edf1b 35a814d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 10:30:40 2017 -0800

    Merge remote-tracking branch 'origin/master' into fpga

commit 35a814da5b9f7717ed23a6b69c684927e4ac8de1
Merge: a8ef9a8 479e18c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 15:34:58 2017 -0800

    master merge

commit a8ef9a89d2461bace542536aab60a6c87c7237a2
Merge: d4e651c 989388f
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Nov 29 14:14:06 2017 -0800

    Merge pull request #248 from stanford-ppl/dkoeplin-patch-1
    
    Update Makefile

commit 989388f06a0d72a6c4cf8328b06bf3a3271b4d7a
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Nov 29 14:13:19 2017 -0800

    Update Makefile
    
    change run-main to runMain

M	spatial/core/resources/chiselgen/app-level/Makefile

commit 479e18c7ee071a3669728b4a32f3e9595037836c
Merge: 8d08ab7 c0acfe6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 10:08:24 2017 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit c0acfe62080ede9db966c1d482a03ad781718ebb
Merge: bf8172a 8e05448
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 10:05:30 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 8d08ab7b24f3cff8fd04071d56a40501fe4127cd
Merge: 27766fa bf8172a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 17:49:36 2017 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit bf8172acf200a96dcfb3abd46df80bd98930f91b
Merge: bcf180c cec010f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 17:36:07 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit bcf180cb515ea0100468598c70be8a8721e702e6
Merge: 4822570 b1af043
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 13:11:51 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 4822570e7555274377ba4f7daefab8e0661301ba
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 08:51:29 2017 -0800

    auto merge

M	apps

commit 27766faa63899deceb001fe848435adc4aad93b3
Merge: 828722b ce8ef9e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 27 11:28:14 2017 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit 828722b0d670e4632c72fcf62d6737d2eff66a7f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Nov 26 14:45:38 2017 -0800

    auto merge

M	apps

commit d4e651c5e1d86f8482dfe37f8192af1f65607e74
Merge: 6b64800 f1574b9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 12:40:41 2017 -0800

    Merge remote-tracking branch 'origin/fpga'

commit 6b648007fc6da19e6d3088f537432ab82765df30
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 10:12:55 2017 -0800

    auto merge

M	argon

commit 73ef72741a5b9b5040d7e6e1ae38806c8e12e195
Merge: 06508df 2e6f16e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 10:12:54 2017 -0800

    Merge remote-tracking branch 'origin/fpga'

commit 06508df6a3f4bb284b9e419a9ea11e9b7d9e4a17
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 09:48:54 2017 -0800

    update argon

M	argon

commit e06499545053320bae564ce967bbe5218d4ec244
Merge: 8a67f23 0db74db
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 09:09:01 2017 -0800

    Merge remote-tracking branch 'origin/fpga'

commit 8a67f23784a1dce0c775f364595affc2ed465c5e
Merge: 9a899cb de1a57b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 21 15:01:38 2017 -0800

    Merge remote-tracking branch 'origin/fpga'

commit 9a899cb40e29394a25c606ac9282e6dd900eb321
Merge: 4e5ba07 8cd7ee1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 21 15:01:05 2017 -0800

    what?

commit 4e5ba070602f00e62629be71e75b1f92e87d0e28
Merge: 72695cb 3df978f
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 20 17:25:38 2017 -0800

    update

commit 72695cb7899647c38aea9ee2a93127e2fb3f5caf
Merge: aa7e6da 0fa550a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Nov 10 11:28:08 2017 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit aa7e6da70de04a63e0d7a6b7f3b2388c49ba4cc3
Merge: 396b188 ea226f5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Nov 10 00:43:20 2017 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit 396b188c6a935c4e2d2f6e3ea38d78fe56643c18
Merge: eafd409 e4935af
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 9 23:18:19 2017 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit eafd4092485e55910d493e1a741d564ac9754f71
Merge: f9dffb3 fe96733
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 9 23:12:43 2017 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit f9dffb3343e25439bd43434d4e64a09f6c8bfcb4
Merge: 362014c ae069fd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 9 00:45:58 2017 -0800

    Merge remote-tracking branch 'origin/fpga'

commit 362014c6b11fc5b68921464224b477b8b4e91d33
Merge: cc3f17a e52499e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 8 15:42:53 2017 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit cc3f17a1b554a2968faa9a71d415bc275f87a839
Merge: 2985b90 a6080e2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 20:29:12 2017 -0800

    Merge remote-tracking branch 'origin/fpga'

commit 2985b90d8602fb71ed11c75ae9d23e5b49c2c4b3
Merge: 728934e 9f3ce16
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 19:47:48 2017 -0800

    Merge remote-tracking branch 'origin/fpga'

commit 728934e3d729306e7a41c086da550b77b48fbd43
Merge: dfddd10 a714409
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 19:16:36 2017 -0800

    manual

commit dfddd10526f6918cd942604c36a8f3f581dbcb71
Merge: f75cf50 0d20277
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 17:02:56 2017 -0800

    Merge remote-tracking branch 'origin/fpga'

commit f75cf50cb5d93be780af4f58aacbcbdd1995a971
Merge: 2d6ed37 f584a27
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 15:24:46 2017 -0800

    manual merge

commit 2d6ed37519da39d67a245742b5a23e938cf53de6
Merge: 3101da4 4f11626
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 2 15:20:15 2017 -0700

    merge

commit 3101da45e81e6649b6af47312eade15e83cc26bd
Merge: 694fc76 c06847b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 1 10:42:45 2017 -0700

    Merge remote-tracking branch 'origin/pre-master'

commit 694fc768da46d8375a05024812e36b6f401c146e
Merge: d8aff0c 681c880
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Oct 31 13:54:13 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit d8aff0cb2889774455cef9edc9b0aa8ccd3a8356
Merge: d19feee 21b2164
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 30 12:27:57 2017 -0700

    update

commit d19feee9af4c858194a0f19d7a4f03b2b048bc9a
Merge: 72f2ae9 c6e02dd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 27 23:44:56 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 72f2ae978bd75813d623aed3340423678c7ae790
Merge: c4972b5 ca8fa4e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 27 18:56:24 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit c4972b59ef6241690f06400d7c3f700d7b3a8742
Merge: 3dd8f7d 4d1e410
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 27 17:24:53 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 3dd8f7d65a7e9a86058e6ae74c36d283a0ed150c
Merge: 3f98b5a 7c60dcd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 27 16:18:43 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 3f98b5a0950a9cc97fb84f465d713629e6f8da68
Merge: 3936a51 32084f3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Oct 27 15:39:15 2017 -0700

    Merge remote-tracking branch 'origin/pre-master'

commit 3936a519c5febf69a732c4dfbb41468dd5b20607
Merge: 1173b26 10a2a97
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 26 17:05:28 2017 -0700

    Merge remote-tracking branch 'origin/pre-master'

commit 1173b2676db173113ec780d00b3da3ad17abf11a
Merge: 618e009 c2cf5f6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 26 16:44:00 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 618e00980352a5bd0c1c3d258a7e91eaacd465a8
Merge: a28c6ab 1ba6f49
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Oct 26 10:32:55 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit a28c6abd18dbc713022acf6f5a1f45e29df6f006
Merge: dc2ae77 1bba6f6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 25 23:05:36 2017 -0700

    Merge remote-tracking branch 'origin/pre-master'

commit dc2ae77dd0e44bc3971249e16fba4a33a3c6d96b
Merge: ccfb1fa e062f5c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 25 17:38:35 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit ccfb1fa0ac907064bfcfe7ee33a6cce3e483a9e5
Merge: 9970529 b1708ef
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 25 17:21:34 2017 -0700

    Merge remote-tracking branch 'origin/pre-master'

commit 99705292de094ca41a6d46e75b343625b1a0b9f0
Merge: 8e25dae ef84891
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 25 15:15:53 2017 -0700

    update

commit 8e25daea0b04816ec8416426f8fa1fe64c60f901
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 25 12:20:36 2017 -0700

    auto merge

M	apps

commit 9077758b11a52977f1e1806ab77f60b20b662955
Merge: 4719300 a1e17d4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 25 12:20:35 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 4719300c75360e208a00dbd96add1639879416db
Merge: 5fb6c52 f66c031
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Oct 25 10:09:43 2017 -0700

    Merge remote-tracking branch 'origin/pre-master'

commit 5fb6c522f60573652f902c4020bf9bd912c40c0e
Merge: 1dca02a 76956b8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 23 11:35:15 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 1dca02a4b1bd2ea865edcc5268973322a45b2743
Merge: bc456ed b5f5d0c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Oct 23 10:37:33 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit bc456ed0587eb3ffc81160942a9e3b5655069774
Merge: 2164f05 d9981db
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Oct 22 23:20:59 2017 -0700

    Merge remote-tracking branch 'origin/pre-master'

commit 2164f055165017092c5fb8dee0b94c69b48ef46f
Merge: 8ac5121 1658df2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Oct 22 14:14:22 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 8ac5121f686735e3c982d04782388d3c4b2b3f89
Merge: 089c3dc 48340fe
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Oct 22 13:53:50 2017 -0700

    Merge remote-tracking branch 'origin/fpga'

commit 089c3dc805104d7ed4fbe7a8d2a40692a97cf675
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Oct 22 13:36:14 2017 -0700

    auto merge

M	argon

commit ba29cc07f12cb11519f1610c5f20e7e90fbf6f30
Merge: a2ef51b 8a82669
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Oct 22 13:36:13 2017 -0700

    Merge remote-tracking branch 'origin/pre-master'

commit a2ef51bd7a7f7f14d9a763eaf3a2529175efe1a4
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Sat Oct 21 02:51:05 2017 -0700

    Create LICENSE

A	LICENSE
```

Argon commit
```
commit b792179d486cfbe5d475ede5c3226cdd32d0eed5
Merge: 3bb3cbf 641b85c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 15:00:15 2017 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit 641b85cbcf2c69e15398fd8edb2e9a16e152e67c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 28 07:54:04 2017 -0800

    add stats tracker.  Need to move scripts to their own folder soon

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit 16f6540f965a4aa4ca5495960d7ca7629663707b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Nov 25 22:05:24 2017 -0800

    fix to scattergather with no streams

M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala

commit b2630a9b244d959ebaaca57e54da94a5139c6951
Merge: 7d0dc4d 0f76530
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 09:49:26 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop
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
commit db60d18000e29fe9ddeb7c0620e59dbc334d1111
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 10:04:53 2017 -0800

    update bug #244 test, temp fix to spmv_crs to bypass this bug

M	src/MachSuite.scala
M	src/Regression.scala
M	src/UnitTests.scala
```

# Test summary



Creation Time- 2017-12-04_10-32-42 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- fpga | Spatial- 4d4fb | Argon- b7921 | Virtualized- 1a5ad | Spatial-apps- db60d
