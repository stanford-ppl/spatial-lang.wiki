
Time elapsed: 16 minutes, 39 seconds

Flags: --sim

Results
-------



### Unit

Scala.Unit.ArbitraryLambda: **Pass**  
Scala.Unit.BasicCondFSM: **Pass**  
Scala.Unit.BasicFSM: **Pass**  
Scala.Unit.BlockReduce1D: **Pass**  
Scala.Unit.BlockReduce2D: **Pass**  
Scala.Unit.BubbledWriteTest: **Pass**  
Scala.Unit.ChangingCtrMax: **Pass**  
Scala.Unit.CompactingFifo: **Pass**  
Scala.Unit.CtrlEnable: **Pass**  
Scala.Unit.DeviceMemcpy: **Pass**  
Scala.Unit.DiagBanking: **Pass**  
Scala.Unit.DotProductFSM: **Pass**  
Scala.Unit.FifoLoadSRAMStore: **Pass**  
Scala.Unit.FifoLoadStore: **Pass**  
Scala.Unit.FifoPushPop: **Pass**  
Scala.Unit.FifoStackFSM: **Pass**  
Scala.Unit.FixPtInOutArg: **Pass**  
Scala.Unit.FixPtMem: **Pass**  
Scala.Unit.FloatBasics: **Pass**  
Scala.Unit.InOutArg: **Pass**  
Scala.Unit.LaneMaskPar: **Pass**  
Scala.Unit.LUTTest: **Pass**  
Scala.Unit.MaskedWrite: **Pass**  
Scala.Unit.Memcpy2D: **Pass**  
Scala.Unit.MemTest1D: **Pass**  
Scala.Unit.MemTest2D: **Pass**  
Scala.Unit.MixedIOTest: **Pass**  
Scala.Unit.MultiplexedWriteTest: **Pass**  
Scala.Unit.MultiWriteBuffer: **Pass**  
Scala.Unit.Niter: **Pass**  
Scala.Unit.OHM: **Pass**  
Scala.Unit.ParFifoLoad: **Pass**  
Scala.Unit.SequentialWrites: **Pass**  
Scala.Unit.SimpleFold: **Pass**  
Scala.Unit.SimpleMemReduce: **Pass**  
Scala.Unit.SimpleReduce: **Pass**  
Scala.Unit.SimpleSequential: **Pass**  
Scala.Unit.SimpleTileLoadStore: **Pass**  
Scala.Unit.SpecialMath: **Pass**  
Scala.Unit.SSV1D: **Pass**  
Scala.Unit.SSV2D: **Pass**  
Scala.Unit.StackLoadStore: **Pass**  
Scala.Unit.Tensor3D: **Pass**  
Scala.Unit.Tensor4D: **Pass**  
Scala.Unit.Tensor5D: **Pass**  
Scala.Unit.UnalignedFifoLoad: **Pass**  
Scala.Unit.UnalignedLd: **Pass**  
Scala.Unit.UniqueParallelLoad: **Pass**  

### Dense

Scala.Dense.AES: **Pass**  
Scala.Dense.BasicBLAS: **Pass**  
Scala.Dense.BTC: **Pass**  
Scala.Dense.Convolution_FPGA: **Pass**  
Scala.Dense.Convolutions: **Pass**  
Scala.Dense.Differentiator: **Pass**  
Scala.Dense.DotProduct: **Pass**  
Scala.Dense.EdgeDetector: **Pass**  
Scala.Dense.FFT_Strided: **Pass**  
Scala.Dense.FFT_Transpose: **Pass**  
Scala.Dense.GDA: **Pass**  
Scala.Dense.GEMM_Blocked: **Pass**  
Scala.Dense.GEMM_NCubed: **Pass**  
Scala.Dense.Gibbs_Ising2D: **Pass**  
Scala.Dense.JPEG_Decompress: **Pass**  
Scala.Dense.JPEG_Markers: **Pass**  
Scala.Dense.Kmeans: **Pass**  
Scala.Dense.MatMult_inner: **Pass**  
Scala.Dense.MatMult_outer: **Pass**  
Scala.Dense.MD_Grid: **Pass**  
Scala.Dense.MD_KNN: **Pass**  
Scala.Dense.NW: **Pass**  
Scala.Dense.OuterProduct: **Pass**  
Scala.Dense.SGD_minibatch: **Pass**  
Scala.Dense.SGD: **Pass**  
Scala.Dense.SHA1: **Pass**  
Scala.Dense.SimpleRowStridedConv: **Pass**  
Scala.Dense.Sobel: **Pass**  
Scala.Dense.Sort_Merge: Fail [Execution]  
↳&nbsp;&nbsp;Cause: java.io.FileNotFoundException: /home/mattfel/regression/testdir-master.2017-11-07_15-24-51.scala.all/spatial-lang/apps/data/sort/sort_gold.csv (No such file or directory)  
Scala.Dense.Sort_Radix: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Scala.Dense.Stencil2D: **Pass**  
Scala.Dense.Stencil3D: **Pass**  
Scala.Dense.SW: **Pass**  
Scala.Dense.SYRK_col: **Pass**  
Scala.Dense.TPCHQ6: **Pass**  
Scala.Dense.TRSM: **Pass**  
Scala.Dense.Viterbi: **Pass**  

### Sparse

Scala.Sparse.BFS_Bulk: **Pass**  
Scala.Sparse.BFS_Queue: **Pass**  
Scala.Sparse.PageRank_Bulk: **Pass**  

### Fixme

Scala.Fixme.Backprop: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Scala.Fixme.GatherStore: **Pass**  
Scala.Fixme.KMP: **Pass**  
Scala.Fixme.PageRank: **Pass**  
Scala.Fixme.ScatterGather: **Pass**  
Scala.Fixme.SPMV_CRS: **Pass**  
Scala.Fixme.SPMV_DumbPack: **Pass**  
Scala.Fixme.SPMV_ELL: **Pass**  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_master_Backend_scala.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit f75cf50cb5d93be780af4f58aacbcbdd1995a971
Merge: 2d6ed37 f584a27
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 15:24:46 2017 -0800

    manual merge

commit f584a274e4e01d10bbab86956362d4f32ec0a076
Merge: cf2afd8 a66efa5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 6 19:15:45 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit a66efa5b508eb06532bf93ccce7b5718327649c1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 6 19:14:33 2017 -0800

    fix dumb makefile typo

M	spatial/core/resources/chiselgen/app-level/Makefile

commit cf2afd8e768946dad6e232382a8a41a40e4d84b4
Merge: 4f11626 c935f06
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 6 18:37:29 2017 -0800

    Merge remote-tracking branch 'origin/fpga' into develop

commit c935f068e7dcb83f2f43b04b582eb2fe975109b0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 6 18:37:08 2017 -0800

    add mem stream to stream info

M	argon
M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeBundles.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeGlobals.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala

commit 08a5888bfdb69bb2dbc9ba4887ea8c380dee7f2c
Author: Matt Feldman <matt@pilot.ai>
Date:   Mon Nov 6 16:59:37 2017 -0800

    working towards dram channel allocation

M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeBundles.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeGlobals.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala

commit d8489833798c134929f42d7731ba31cdbd55263b
Author: Matt Feldman <matt@pilot.ai>
Date:   Mon Nov 6 14:17:04 2017 -0800

    fix memory channel and args for zcu

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h

commit b30c0132a3e2f4da37dbd7bc0a5b3f676b921c70
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sun Nov 5 18:43:09 2017 -0800

    fix zcu inoutarg

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala

commit d546b0827fefd6d8fd650ea5f46c52b843d15368
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Nov 4 18:07:16 2017 -0700

    bus interface width changes

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala

commit 141717e137aadb6c402decaa26ff5e6b66c074d3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Nov 3 16:49:31 2017 -0700

    swap params for bridge..

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/AXI4LiteToRFBridgeVerilog.v

commit ae800d5ef26cefae55a222cf2e790334be311a53
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Nov 3 16:21:00 2017 -0700

    fix bd auto bug

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl

commit 6684d6605b17d7ce9bb26ec6e41846ddce0d4e22
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Nov 3 16:18:43 2017 -0700

    make 64b zcu

M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala

commit ee1722f640570494e72cb4c9db71ff006ca54f72
Merge: 4d6e717 835f518
Author: Matt Feldman <matt@pilot.ai>
Date:   Fri Nov 3 16:14:00 2017 -0700

    Merge branch 'fpga' of github.com:stanford-ppl/spatial-lang into fpga

commit 4d6e7179bf329ac27dcf83c5c74b3109e3843c5f
Author: Matt Feldman <matt@pilot.ai>
Date:   Fri Nov 3 16:13:47 2017 -0700

    updates

M	spatial/core/resources/chiselgen/app-level/Makefile
M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala

commit 835f518897bfb08ef382de9a2f4e7dac1c373229
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Nov 3 10:41:40 2017 -0700

    add pipe merger initial file and fix frozen chisel verison

M	spatial/core/resources/chiselgen/app-level/build.sbt
M	spatial/core/src/spatial/Spatial.scala
A	spatial/core/src/spatial/transform/PipeMergerTransformer.scala

commit 49fe39714ee4acef3ab53bcd79f6026386e65f58
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Nov 2 18:04:15 2017 -0700

    lock chisel version and fix mag bridge issue causing hang

M	spatial/core/resources/chiselgen/app-level/build.sbt
M	spatial/core/resources/chiselgen/template-level/build.sbt
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGToAXI4Bridge.scala
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
```

Argon commit
```
commit d65dab0e556f90d6c2c8897e6c8b641434cbdca6
Merge: 0cd8d8d b7a2a81
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 15:12:02 2017 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit b7a2a81dd07bcafc2ae1f0c23ceaffe1cb6a5ec1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Mon Nov 6 18:36:41 2017 -0800

    add mem channel to streaminfo

M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala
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
commit 29bab2bb3313d291315926454e3a4a07aa0dac88
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 15:23:57 2017 -0800

    move data to apps repo

A	data/MD/grid_dvec.csv
A	data/MD/grid_gold.csv
A	data/MD/knn_gold.csv
A	data/MD/knn_interactions.csv
A	data/MD/knn_x.csv
A	data/MD/knn_x_gold.csv
A	data/MD/knn_y.csv
A	data/MD/knn_y_gold.csv
A	data/MD/knn_z.csv
A	data/MD/knn_z_gold.csv
A	data/SPMV/crs_cols.csv
A	data/SPMV/crs_gold.csv
A	data/SPMV/crs_rowid.csv
A	data/SPMV/crs_values.csv
A	data/SPMV/crs_vec.csv
A	data/SPMV/ell_cols.csv
A	data/SPMV/ell_gold.csv
A	data/SPMV/ell_values.csv
A	data/SPMV/ell_vec.csv
A	data/backprop/backprop_bias1.csv
A	data/backprop/backprop_bias1_gold.csv
A	data/backprop/backprop_bias2.csv
A	data/backprop/backprop_bias2_gold.csv
A	data/backprop/backprop_bias3_gold.csv
A	data/backprop/backprop_dir
A	data/backprop/backprop_training_data.csv
A	data/backprop/backprop_training_targets.csv
A	data/backprop/backprop_weights1.csv
A	data/backprop/backprop_weights1_gold.csv
A	data/backprop/backprop_weights2.csv
A	data/backprop/backprop_weights2_gold.csv
A	data/backprop/backprop_weights3.csv
A	data/backprop/backprop_weights3_gold.csv
A	data/bfs/bfs_edges.csv
A	data/bfs/bfs_nodes.csv
A	data/fft/fft_strided_img.csv
A	data/fft/fft_strided_img_gold.csv
A	data/fft/fft_strided_real.csv
A	data/fft/fft_strided_real_gold.csv
A	data/fft/fft_strided_twidimg.csv
A	data/fft/fft_strided_twidreal.csv
A	data/fft/fft_transpose_x.csv
A	data/fft/fft_transpose_x_gold.csv
A	data/fft/fft_transpose_y.csv
A	data/fft/fft_transpose_y_gold.csv
A	data/gemm/gemm_a.csv
A	data/gemm/gemm_b.csv
A	data/gemm/gemm_gold.csv
A	data/sort/sort_data.csv
M	src/MachSuite.scala
M	src/UnitTests.scala
```

# Test summary



Creation Time- 2017-11-07_15-24-51 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- master | Spatial- f75cf | Argon- d65da | Virtualized- 1a5ad | Spatial-apps- 29bab
