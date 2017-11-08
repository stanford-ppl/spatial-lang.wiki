
Time elapsed: 17 minutes, 52 seconds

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
↳&nbsp;&nbsp;Cause: java.io.FileNotFoundException: /home/mattfel/regression/testdir-fpga.2017-11-07_15-25-34.scala.all/spatial-lang/apps/data/sort/sort_gold.csv (No such file or directory)  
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



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_scala.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit c576866ddf6c69a9f7aeff2c59089f8ed42228d1
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Nov 7 15:25:16 2017 -0800

    portablify reg apps

M	apps
```

Argon commit
```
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



Creation Time- 2017-11-07_15-25-34 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- fpga | Spatial- c5768 | Argon- b7a2a | Virtualized- 1a5ad | Spatial-apps- 29bab
