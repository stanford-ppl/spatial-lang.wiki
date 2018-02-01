
Time elapsed: 88 minutes, 33 seconds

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
Chisel.Unit.PageBoundaryTest: **Pass**  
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
commit 48a653bb1b5d2d088d4827fb2e6f83cd56105388
Merge: 53913e1 163b8fd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 23:22:21 2018 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit 163b8fd77809ee043117915b4107935a4003f3ec
Merge: f446282 2acd0e6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 23:06:13 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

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

commit f446282db0689ce60bae1b3069f599b510a7412e
Merge: b5ddb19 5bfa6a2
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 16:47:29 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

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

commit b5ddb19fb9730a7fb4c77e6e3303e3527eefff07
Merge: bc20996 2960201
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 16:30:47 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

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

commit bc20996cf1c08b4650d248a510d98dcb39376ba8
Merge: 5c32df4 1e03a4b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 14:57:53 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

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

commit 5c32df4ddebfb68bade9046069e063ff19cad2f6
Merge: 33d7fa0 466848b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 14:53:19 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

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

commit 8db862068daea708a2d32ed73a987d30c420dbae
Merge: 55d92ed efad09d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 31 10:47:59 2018 -0800

    Merge remote-tracking branch 'origin/develop' into fpga
```

Argon commit
```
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

commit ce91373df000c88b96f3cdaacd13825f02161683
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 22 19:52:20 2018 -0800

    add asic back in

M	core/src/argon/codegen/chiselgen/ChiselCodegen.scala

commit c1e6932c7f1dcc943f58a876402a3ba534f94f6e
Merge: f8911cb 27f3e3c
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Jan 22 19:48:19 2018 -0800

    Merge remote-tracking branch 'origin/arria10' into fpga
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



Creation Time- 2018-01-31_23-22-27 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- master | Spatial- 48a65 | Argon- dfdda | Virtualized- 1a5ad | Spatial-apps- 482cf
