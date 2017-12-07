
Time elapsed: 60 minutes, 10 seconds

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
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:195: virtual uint64_t FringeContextVCS::readReg(uint32_t): Assertion \`0' failed.  
Chisel.Fixme.SPMV_DumbPack: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 1800 seconds  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit 7cf54f93f7c36aea73c1e02d332fcfdb0f79cfd0
Merge: 5f82e72 5c5b7b4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 7 14:29:06 2017 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit 5c5b7b4d08299b010d601bd260ce2b18f8056ac5
Merge: 97c04ad 3740a58
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 7 10:53:08 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 3740a5841f7c0cb610491e73637391313b00408d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 7 10:52:50 2017 -0800

    fix MD apps because accum reset was delayed one cycle too many

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 97c04adf1ce1e4dacfe1cbd859967af693268db4
Merge: dfc0500 bcfaaf6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 6 18:33:08 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit bcfaaf68789fcec3275ab5c905043c0efb2e0017
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 6 18:32:51 2017 -0800

    fix sw and nw bug with reg reset causing comb loop

M	spatial/core/resources/chiselgen/template-level/templates/FF.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala

commit dfc050064eb947c6aff116fde6a210e4867888f1
Merge: 18869a8 09bd82c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 6 16:41:21 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 09bd82cb0426b80fa27285ead538c73b07e7444c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 6 16:41:04 2017 -0800

    change banking on mag cmdfifo to try to save fringe area, fix sort_radix bug and md bugs simultaneously with something kind of hacky but is kind of correct since 1 bit regs are used in logic paths so we need to break combinational loops without retiming, and add strided dram load

M	apps
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/templates/FF.scala
M	spatial/core/src/spatial/analysis/MemoryAnalyzer.scala
M	spatial/core/src/spatial/lang/DRAMTransfers.scala
M	spatial/core/src/spatial/lang/DRAMTransfersInternal.scala
M	spatial/core/src/spatial/nodes/DRAMTransfers.scala

commit 18869a8e3cf362d255d476bd1cef5892053aa595
Merge: ec3dc06 a34e5df
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 6 13:05:21 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit a34e5dffcee227436f7d91cd3f2d66ca724e0299
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 6 10:34:14 2017 -0800

    disable both reset and enable simultaneously on FF to fix mdgrid and mdknn

M	spatial/core/resources/chiselgen/template-level/templates/FF.scala

commit ec3dc06e95e80f91b9df623b715b009a9aee3086
Merge: 956141e e0fb687
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 6 00:20:25 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit e0fb687cc590bbdcf4922b3bcc06da803de9960a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 6 00:20:06 2017 -0800

    fix swapping of the new retime signal I added. Sorry everyone

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit 956141ed3c5a37032106a9be9c7604d9cf23dfeb
Merge: b24a9ef c774489
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 5 14:18:21 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit c774489e0302c6a6ee7f85a4268d14fb1b5fb7ca
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 5 14:17:54 2017 -0800

    fix retime bug with reset not getting retimed with the parent controller on unspecialized reductions

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenReg.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala

commit b24a9efcf6c45cdd1fbc48b6a7e16efd6a63daa2
Merge: 79b3ae9 162c2c7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 5 10:49:06 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 162c2c719e0672cfde8a740f6d947b2373b6c780
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 5 10:48:57 2017 -0800

    add stats printers for app properties to help debug

M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenController.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenLineBuffer.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenRegFile.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit c2c8c7e563adfe506a61e0a600a33284d7365aaa
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 5 10:12:14 2017 -0800

    fix ctr_inc and rst both being on for innerpipes

M	spatial/core/resources/chiselgen/template-level/templates/Innerpipe.scala

commit 7def440550b5920fee90b0ef25097ecf5739d19b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 22:04:41 2017 -0800

    fix md grid (innerpipe rst output was not wired to innerpipe rst input) and stencil3d (regfile missing new nbuf logic)

M	spatial/core/resources/chiselgen/template-level/templates/Innerpipe.scala
M	spatial/core/resources/chiselgen/template-level/templates/RegFile.scala

commit 4bf9a9999bf256c9c6fe05a9639353a2ed12c284
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 19:33:29 2017 -0800

    fix bug with parallel ignoring masks and make ff nbuf consintent

M	spatial/core/resources/chiselgen/template-level/templates/FF.scala
M	spatial/core/resources/chiselgen/template-level/templates/Parallel.scala

commit c3cdb73e1d5c825fe922d0cc536b5d1d219e43ca
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 18:38:54 2017 -0800

    fix new bug with tightened templates about sram buffer swapping. Will probably need to do the same for other nbufs?

M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala

commit 79b3ae925ade507b1e857a5f392517b3e31c404f
Merge: 75f1718 acb94df
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 15:16:12 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit acb94df24ecb9fb7df6503246033aeac8418bd73
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 15:15:53 2017 -0800

     possibly fixed all innerpipe bugs

M	spatial/core/resources/chiselgen/template-level/templates/Innerpipe.scala

commit 8a30611644ec66e0ffba9c9364f718240846caed
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 14:15:14 2017 -0800

     fix non-retimed combinational loop with innerpipe reset change

M	spatial/core/resources/chiselgen/template-level/templates/Innerpipe.scala

commit 75f1718bedc034a050e44f4b5045a24c9c522b73
Merge: f9a3cc2 4d4fb06
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 10:33:00 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 4d4fb06d9ff92900a36ed395098bb34657ea3599
Merge: 93edf1b 35a814d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 10:30:40 2017 -0800

    Merge remote-tracking branch 'origin/master' into fpga

commit 93edf1b255ad8a392c6f8956fdfdb4c61c2ba7b7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Dec 4 09:59:25 2017 -0800

    fix retime bug on innerpipe rst_en not enabling on tightened template because rst state was bypassed

M	spatial/core/resources/chiselgen/template-level/templates/Innerpipe.scala

commit f9a3cc2002f55a14b411ca800eee55ed2e3b7756
Merge: c0acfe6 32d53ad
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 15:35:46 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 32d53adec03599a667c46de73549e00d56563b5c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 29 15:35:26 2017 -0800

    shave cycle from beginnign

M	spatial/core/resources/chiselgen/template-level/templates/Innerpipe.scala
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
commit f7fdd50e1b4ce2164434bc9f2bd3e5afbd77da1d
Merge: 14a2be6 3854ec0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Dec 6 16:39:43 2017 -0800

    Merge branch 'regression' of github.com:stanford-ppl/spatial-apps into regression

commit 3854ec001634149b37b93e807a2ae899e0f0f3eb
Merge: db60d18 c936ac7
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Nov 29 15:06:10 2017 -0800

    Merge commit 'c936ac7' into regression

commit c936ac79c769b3394f27fe8eab787818bf88f47f
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Nov 15 12:54:32 2017 -0800

    Modified size bounds

M	src/Classics.scala
M	src/MatMults.scala

commit 61a49fd35081dfc06feb230ea3bdcb9c6ad9b50e
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Nov 15 00:03:40 2017 -0800

    Added bounds to DSE apps

M	src/Classics.scala
M	src/MatMults.scala

commit 44de422b0ab0d20886416434038729fb29925338
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Nov 14 05:09:30 2017 -0800

    update targets

M	src/Classics.scala
M	src/MatMults.scala
M	src/Products.scala

commit d28bb5367d48dbb9d8b98b472848f8af35766b2f
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Nov 14 03:23:38 2017 -0800

    Removed particle filter stuff since it's not used for paper anyway

D	src/MiniParticleFilter.scala
D	src/RaoBlackParticleFilter.scala
D	src/StreamInOutAdd.scala

commit ca4e1d03ea2c3ceb3fd6a521d19a86fa596d7369
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Nov 14 02:45:36 2017 -0800

    ..

M	src/CHStone.scala
M	src/MachSuite.scala
M	src/UnitTests.scala

commit 8c3d24140bb8b1e2defbc3a8adb0e710c6ee11ea
Merge: b45e0c1 d8c8817
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Mon Nov 13 18:47:13 2017 -0800

    Merge regression

commit b45e0c1a556429890a3149bf778c7da67d51b705
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Thu Aug 10 21:47:15 2017 -0700

    dse stuff

M	src/UnitTests.scala

commit 943e898b1f4ab24085251e3100e74c95c1599360
Merge: 35d41ca 7282ecd
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Mon Jul 24 16:28:25 2017 -0700

    Merge remote-tracking branch 'origin/ruben' into compile

commit 7282ecd8bb106ada724b3c910f9dfe037ab65024
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Mon Jul 24 16:22:52 2017 -0700

    merge with develop

M	src/RaoBlackParticleFilter.scala

commit d7c6277eb9cc632289b4d3e9c302826801f6b615
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Mon Jul 24 16:21:17 2017 -0700

    merge with develop

D	src/ParticleFilter.scala

commit 35d41ca75785b5e76f935f8e3ecb7b8ddbcce851
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Mon Jul 24 16:18:11 2017 -0700

    small change to default BlackScholes params

M	src/BlackScholes.scala

commit 52e31ffa36dd01dd8ed514d8346985c7f79b1442
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Mon Jul 24 02:59:17 2017 -0700

    interpreter version seem ok

M	src/MiniParticleFilter.scala
M	src/RaoBlackParticleFilter.scala

commit cb72d41a7b74de7304327b7c90af1de97e74a3aa
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sun Jul 23 22:22:04 2017 -0700

    30% ALM

M	src/MiniParticleFilter.scala
M	src/RaoBlackParticleFilter.scala

commit 60e6536c935332bcbff32b6e70f2f3c5913597da
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sun Jul 23 15:46:21 2017 -0700

    FixPt

M	src/MiniParticleFilter.scala
M	src/RaoBlackParticleFilter.scala

commit bb4cbf328587353b07e168dd7175443d77a9b2b8
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sat Jul 22 17:08:41 2017 -0700

    Before FixPt conversion

M	src/MiniParticleFilter.scala

commit 15ece22805ebaf227025c3fefa24252eff414fac
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sat Jul 22 16:28:00 2017 -0700

    fixed offset issues

M	src/MiniParticleFilter.scala

commit e98c3cfec7b4407f670a5f3c25ab3530b5a3fd86
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sat Jul 22 16:18:13 2017 -0700

    Mini Particle Filter

A	src/MiniParticleFilter.scala
M	src/RaoBlackParticleFilter.scala

commit 192d70ec545bc6025200cc5d6cecc375627b74b8
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sat Jul 22 03:44:06 2017 -0700

    RBPF

M	src/ParticleFilter.scala
A	src/RaoBlackParticleFilter.scala
M	src/StreamInOutAdd.scala

commit 5346c02c445e826ae1d22acf405837f00da05055
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Fri Jul 21 00:29:54 2017 -0700

    Add .buffer annotation to memories that are n-buffered writes

M	src/UnitTests.scala

commit f4a0c67644f6e22a0920375015e4f79698b8d0f7
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Thu Jul 20 23:57:01 2017 -0700

    update tile size in dot product

M	src/Products.scala

commit a23f00f09ae97ffc0f868f7f9d2365076c36c6d3
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Thu Jul 20 21:05:44 2017 -0700

    Fix products parameters

M	src/Products.scala

commit 080891c6cd73f7e816091214d6fd457dafe1cbfb
Merge: 209cbe6 89c9404
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Thu Jul 20 14:15:04 2017 -0700

    merge

commit 89c940436ace0fae81945672726c696bb3a82407
Merge: dc89ca6 99f4ed7
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Thu Jul 20 14:12:03 2017 -0700

    merge

commit dc89ca626cde48b7e019ac541f324a7a2d8639a1
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Thu Jul 20 14:10:43 2017 -0700

    add .gitignore

A	.gitignore

commit 99f4ed7612342acd9bacd01e53ffac5aa63e84f7
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Thu Jul 20 11:42:36 2017 -0700

    StreamInOut fix

M	src/StreamInOutAdd.scala

commit 5b7010bbda1b148b0a5d17103af5685019764dc7
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Thu Jul 20 11:01:24 2017 -0700

    clean up

M	build.sbt
M	src/CHStone.scala
M	src/FIRFilter.scala
M	src/MachSuite.scala

commit 36bb2a3db5ac78863fc7c48d43a6fbb296a1c14a
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Thu Jul 20 10:58:41 2017 -0700

    cleanup

M	src/StreamInOutAdd.scala

commit 211dd816c42ebb9c5ba48225f6a171bbbfdd8344
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Thu Jul 20 10:51:28 2017 -0700

    clean up

D	gen/StreamInOutMult/controller_tree.html
M	resources/application.conf
D	src/Interpreter.scala
A	src/StreamInOutAdd.scala
D	src/StreamInOutMult.scala

commit 3efc4eac7ade5f890d421670e1bc4d1d511167ca
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Thu Jul 20 10:34:45 2017 -0700

    rm SpatialDebug

M	.gitignore
D	src/SpatialDebug.scala

commit 645a5bbd7ff2e947e31328f6393bf9af3f68ca0c
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Thu Jul 20 10:25:12 2017 -0700

    SpatialDebug

M	src/ParticleFilter.scala
A	src/SpatialDebug.scala

commit 209cbe6ec18f1458fbdc5bbb8abd5a396dc3aa8b
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Jul 19 18:01:47 2017 -0700

    update ranges for products

M	src/Products.scala

commit cff943fa07fec4e74432613fb7972d354f4016e7
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Jul 19 17:01:14 2017 -0700

    .

M	src/Products.scala

commit a298283eae83fa4c10955e06131717db18632350
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Wed Jul 19 16:14:08 2017 -0700

    scala-flow

M	src/CHStone.scala
M	src/Interpreter.scala
M	src/ParticleFilter.scala

commit 36c41198e9912795239cfb42b30621c7e2bb787e
Merge: 93cca32 7e63753
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Jul 19 15:19:20 2017 -0700

    Merge

commit 7e63753d92603a2740924d0c172f8b3ed6f090b9
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Jul 19 15:16:36 2017 -0700

    Update BlackScholes tile size

M	src/BlackScholes.scala

commit ff534a6ab64b1cbd5533eafc56c16cd5edf2060c
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Jul 19 00:24:30 2017 -0700

    Minor update to BlackScholes

M	src/ArgInOut.scala
M	src/BlackScholes.scala

commit 1a5b76e16e50cbb1d47e1087c6f6145b0883a70d
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Jul 18 13:55:33 2017 -0700

    Updates to old apps

M	src/Rasters.scala
M	src/SILIComm.scala
M	src/UnitTests.scala
M	src/Videos.scala

commit 5452a7751e1d422df6421f424247229c91cbd13d
Merge: 5cf8922 57cf75e
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Mon Jul 17 20:05:25 2017 -0700

    merge:

commit 5cf8922b92608ad7f8585126a0c94b287614115d
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Mon Jul 17 20:03:48 2017 -0700

    before scheduling focus

M	src/ParticleFilter.scala

commit 9ce56aea898431294f8b0068b6ec82bb5fc20495
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Mon Jul 17 19:43:41 2017 -0700

    fixed logLike

M	src/ParticleFilter.scala

commit 5b5a23a5da6af5e1e95081909c52c0f3b4a81c19
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Mon Jul 17 16:47:42 2017 -0700

    Interpreter done ?

M	src/ParticleFilter.scala

commit 67d34321c9bc8da3f93cc2b51212b85fa0ad112d
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Mon Jul 17 02:06:25 2017 -0700

    In2

M	src/ParticleFilter.scala

commit 54605873d4fe85c00144618870311805581fbc3b
Merge: b967aba 7653ac3
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sun Jul 16 15:01:32 2017 -0700

    Merge branch 'interpreter' of https://github.com/stanford-ppl/spatial-apps into interpreter

commit b967abaf84c33fbf62df12dbf5b09a009e1e5c22
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sun Jul 16 15:01:30 2017 -0700

    exp fix

M	src/ParticleFilter.scala

commit 7653ac38291cdf5c7626185cce38d8c6b2b6c90e
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Sun Jul 16 14:57:06 2017 -0700

    Workaround for parallel writes to RegFile not working yet

M	src/ParticleFilter.scala

commit f4d9f761c5582f71b51e70bdca35b9f5bfe47caf
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sun Jul 16 14:31:17 2017 -0700

    Pipe waiting for concurrent analyzer fixed

M	src/ParticleFilter.scala

commit d0071a4964155430d7862b9dd1f24ea618f01ce2
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sun Jul 16 14:25:11 2017 -0700

    RegFile version

M	src/ParticleFilter.scala

commit 0a6459d2b3275faa8496bb9bb8ea5be71453c7b2
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sat Jul 15 18:34:06 2017 -0700

    done

M	src/ParticleFilter.scala

commit 66aac8161c450f38ccb0199fd3ec5ab61de873cd
Merge: f1566f9 87ce6ba
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sat Jul 15 16:53:57 2017 -0700

    Merge remote-tracking branch 'origin/develop' into interpreter

commit f1566f9e54087b0ef53e050ad1dec767514f16bc
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sat Jul 15 16:45:20 2017 -0700

    all except normW, normPDF and resampling

M	src/ParticleFilter.scala

commit 202c20ba81fd4b931614f7c2773b0964d0cb3844
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sat Jul 15 15:13:37 2017 -0700

    app done

M	src/ParticleFilter.scala

commit 6572adb662238ae23637f3e10698e6ec5a3f0ff6
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Fri Jul 14 12:56:12 2017 -0700

    verbosity and pf

M	src/ParticleFilter.scala

commit 133d98edcce98f2bcb2160b9cb6850d7c20e32d0
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Thu Jul 13 23:38:33 2017 -0700

    before peek node

M	src/ParticleFilter.scala

commit 57cf75eb99464dff5dd0831dc40828cbb7a9955d
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Thu Jul 13 15:13:47 2017 -0700

    Uncommented code in Bug162

M	src/CHStone.scala

commit d9bda08118f57f3e9790e7cdf8616d0e61ddb948
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Thu Jul 13 11:52:29 2017 -0700

    PF progress

M	src/ParticleFilter.scala

commit 0516ad4395103fdbf6d6f6a3fc2cfa8ca54db020
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Thu Jul 13 00:44:36 2017 -0700

    FSM

A	.gitignore
M	src/Interpreter.scala
M	src/ParticleFilter.scala

commit dd814599ebbd4270eb37d9ea51c8f82e9f96f2dc
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Wed Jul 12 21:36:31 2017 -0700

    ParticleFilter

M	src/Interpreter.scala
M	src/ParticleFilter.scala

commit 0938c35e4dd936b73bd6dd8b8a2e9afb95554667
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Jul 12 14:18:49 2017 -0700

    update .gitignore

M	.gitignore

commit 4d0455f57eecf15b4ac491f1d6bd19e8934513e3
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Wed Jul 12 14:06:55 2017 -0700

    Added .gitignore

A	.gitignore

commit 93cca3290e91685b9bb5dd1af86376936a223e27
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Tue Jul 11 22:43:38 2017 -0700

    Improvements to area model, bug fixes with change from Boolean to Int in Ctrl.

M	src/CHStone.scala

commit 7e1452064b280eae557b7083e746447913471a6e
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Tue Jul 11 22:01:00 2017 -0700

    breakpoint

M	src/ParticleFilter.scala

commit 690884fc5c65678c2909f105d6e515b32665311e
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Tue Jul 11 19:44:44 2017 -0700

    colors

M	resources/application.conf
M	src/Interpreter.scala
M	src/ParticleFilter.scala
M	src/StreamInOutMult.scala

commit 2951e01a3842f1244c4d4d1697a608239c0d7f20
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Mon Jul 10 17:42:59 2017 -0700

    const struct

M	src/Interpreter.scala
M	src/ParticleFilter.scala

commit ac17c427794656ba3639df7c3ebe8c5075ed853c
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sat Jul 8 17:37:37 2017 -0700

    apps interpreter

A	src/Interpreter.scala
A	src/ParticleFilter.scala
M	src/StreamInOutMult.scala

commit 84d07bf416d73322647fdf1906fcefef31b21b22
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sat Jul 8 12:31:22 2017 -0700

    call interpreter from outisde

M	src/StreamInOutMult.scala

commit 1f371fac881417cb034961e4811b3962c1bc6c14
Author: Ruben Fiszel <ruben.fiszel@epfl.ch>
Date:   Sat Jul 8 10:38:42 2017 -0700

    Stream

M	build.sbt
A	gen/StreamInOutMult/controller_tree.html
M	src/FIRFilter.scala
A	src/StreamInOutMult.scala
```

# Test summary



Creation Time- 2017-12-07_14-29-12 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- master | Spatial- 7cf54 | Argon- b7921 | Virtualized- 1a5ad | Spatial-apps- f7fdd
