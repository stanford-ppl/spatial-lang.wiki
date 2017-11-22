
Time elapsed: 45 minutes, 14 seconds

Flags: --syncMem --multifile=4 --synth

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
Chisel.Unit.UnalignedFifoLoad: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Execution timed out after 1800 seconds  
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



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_syncMem_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit 8971b9473d116e954f08ada916898e43988e2cdb
Merge: 3df978f 0db74db
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 09:50:37 2017 -0800

    automerge

commit 0db74db956c99a027dbb68b1bbf8ae43b4159e39
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 09:08:31 2017 -0800

    minor changes to reg

M	spatial/core/resources/chiselgen/app-level/report.py
M	spatial/core/resources/chiselgen/app-level/scrape.sh
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h

commit de1a57b833b2ff530ce183a803208161b5969cdc
Author: Matt Feldman <matt@pilot.ai>
Date:   Tue Nov 21 14:57:53 2017 -0800

    udpate regression scala

M	apps

commit 8cd7ee1ed60f102c929689d99c14266417eb0cd7
Author: Matt Feldman <matt@pilot.ai>
Date:   Tue Nov 21 14:52:21 2017 -0800

    add runtime regression to zynq

M	argon
A	spatial/core/resources/chiselgen/app-level/report.py
M	spatial/core/resources/chiselgen/app-level/scrape.py
M	spatial/core/resources/chiselgen/app-level/scrape.sh

commit 383e3ff819c5f6a3c3f0b2737326bd2a7778842e
Author: Matt Feldman <matt@pilot.ai>
Date:   Fri Nov 17 15:03:50 2017 -0800

     fix booboo, forgot to overwrite 99M in zcu

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/vivado.tcl

commit 3178a74039fa2bf65ab9d49c874508cb1dbe4e47
Author: Matt Feldman <matt@pilot.ai>
Date:   Fri Nov 17 14:50:55 2017 -0800

    fix zcu things, programmatic clock rates, scrape zcu

M	spatial/core/resources/chiselgen/app-level/scrape.py
M	spatial/core/resources/chiselgen/app-level/scrape.sh
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/vivado.tcl
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
```

Argon commit
```
commit b2630a9b244d959ebaaca57e54da94a5139c6951
Merge: 7d0dc4d 0f76530
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Nov 22 09:49:26 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit 0f7653097837ef9ec8acab888b2a815f7e5518af
Author: Matt Feldman <matt@pilot.ai>
Date:   Tue Nov 21 14:51:20 2017 -0800

    add report.py for zynq regression

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit bcf7bcfdbe9b37a6583e8a31c99949fc56c237b9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 20 22:30:28 2017 -0800

    string impl

M	core/src/argon/codegen/chiselgen/ChiselGenString.scala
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
commit 292dbe595de39aee69190be57c333982de5d76f5
Merge: 2e196f1 d8c8817
Author: Matt Feldman <matt@pilot.ai>
Date:   Tue Nov 21 14:57:28 2017 -0800

    Merge branch 'regression' of https://github.com/stanford-ppl/spatial-apps into regression

commit d8c8817a948c65b4a385dd5650caa8195662c6d6
Merge: 8c676b2 163e970
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Mon Nov 13 18:35:58 2017 -0800

    Merge branch 'regression' of github.com:stanford-ppl/spatial-apps into regression

commit 8c676b2e30c240ad4fad0eddf61fab871ca02fa1
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Mon Nov 13 18:35:54 2017 -0800

    Banking tests

A	src/BankingTests.scala
```

# Test summary



Creation Time- 2017-11-22_09-52-02 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- syncMem | Spatial- 8971b | Argon- b2630 | Virtualized- 1a5ad | Spatial-apps- 292db
