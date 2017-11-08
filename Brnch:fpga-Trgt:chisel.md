
Time elapsed: 37 minutes, 32 seconds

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
Chisel.Dense.NW: **Pass**  
Chisel.Dense.OuterProduct: **Pass**  
Chisel.Dense.SGD_minibatch: **Pass**  
Chisel.Dense.SGD: **Pass**  
Chisel.Dense.SHA1: **Pass**  
Chisel.Dense.SimpleRowStridedConv: **Pass**  
Chisel.Dense.Sobel: **Pass**  
Chisel.Dense.Sort_Merge: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Top: TopHost.cpp:82: void Application(int, std::vector<std::basic_string<char> >*): Assertion \`x2408_file.good() && "File filename does not exist"' failed.  
Chisel.Dense.Sort_Radix: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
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
↳&nbsp;&nbsp;Cause: Top: ./fringeVCS/FringeContextVCS.h:154: uint64_t FringeContextVCS::getCycles(): Assertion \`0' failed.  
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



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_fpga_Backend_chisel.csv) 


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



Creation Time- 2017-11-07_15-25-34 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- fpga | Spatial- c5768 | Argon- b7a2a | Virtualized- 1a5ad | Spatial-apps- 29bab
