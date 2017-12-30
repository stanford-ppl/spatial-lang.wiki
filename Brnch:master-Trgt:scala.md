
Time elapsed: 16 minutes, 48 seconds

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
Scala.Unit.IndirectLoad: **Pass**  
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
Scala.Unit.RetimedFifoBranch: **Pass**  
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
Scala.Unit.StridedLoad: **Pass**  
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
Scala.Dense.KMP: **Pass**  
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
Scala.Dense.Sort_Merge: **Pass**  
Scala.Dense.Sort_Radix: **Pass**  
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
Scala.Sparse.GatherStore: **Pass**  
Scala.Sparse.PageRank_Bulk: **Pass**  
Scala.Sparse.PageRank: **Pass**  
Scala.Sparse.ScatterGather: **Pass**  
Scala.Sparse.SPMV_CRS: **Pass**  
Scala.Sparse.SPMV_ELL: **Pass**  

### Fixme

Scala.Fixme.Backprop: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Scala.Fixme.SPMV_DumbPack: **Pass**  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/1eAVNnz2170dgAiSywvYeeip6c4Yw6MrPTXxYkJYbHWo) 


# Pass Comments:


# Commits


Spatial commit
```
commit 38fa5e4c8d477792c10f495d84562cc552101d99
Merge: 535fa2d 3be2858
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 29 20:08:38 2017 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit 3be28581a0a3a84247026eaa7345d05bc32f8433
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 29 18:10:26 2017 -0800

    auto merge

M	apps

commit aba8f1bbff0fd0be27f0b1b8ff247cf1c72419b4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 29 10:40:07 2017 -0800

    fix kmp

M	apps

commit 8f2ade8dcb4471da25a1fd3ea1306a6c7af1c9bf
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 28 17:45:10 2017 -0800

    fix goofs with reporting perf

M	spatial/core/resources/chiselgen/app-level/regression_report.py
M	spatial/core/resources/chiselgen/app-level/regression_run.sh

commit df31a2d2974206e70d65b38c3b61664278f82d49
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 28 17:29:25 2017 -0800

    mess with latency models and fix bug with RequiresRegs for some reason not being defined on every node even though LatencyOf was defined for each one. Added some WRITE_rowctr pipeline regs in modulo math in linebuffer. Hopefully this will fix Sobel?

M	spatial/core/resources/chiselgen/template-level/templates/LineBuffer.scala
M	spatial/core/resources/models/StratixVLatency.csv
M	spatial/core/resources/models/UltraScalePlusLatency.csv
M	spatial/core/resources/models/ZynqLatency.csv
M	spatial/core/src/spatial/models/LatencyModel.scala
M	spatial/core/src/spatial/transform/PipeRetimer.scala

commit 4f6be9411a3c4904a36f27e66a93f354e43eb9c7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 28 17:26:05 2017 -0800

    safely compute tid instead of trusting 3 each time

M	bin/regression_functions.sh
M	bin/synth_regression.sh
M	spatial/core/resources/chiselgen/app-level/regression_report.py
M	spatial/core/resources/chiselgen/app-level/regression_run.sh
M	spatial/core/resources/chiselgen/app-level/report.py
M	spatial/core/resources/chiselgen/app-level/scrape.py
M	spatial/core/resources/chiselgen/app-level/scrape.sh

commit 7837bbd3139031b20ed97feb91839ab5f7525035
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 28 16:08:39 2017 -0800

    my fat fingers typed a random l in one line in tid.py..... -_-

M	bin/tid.py

commit 4d8d8b3399309c703a4336e972101d6cef84009a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 28 16:05:11 2017 -0800

    silly me forgot to change gspread to pygsheets

M	bin/tid.py
M	spatial/core/resources/chiselgen/app-level/regression_report.py
M	spatial/core/resources/chiselgen/app-level/report.py
M	spatial/core/resources/chiselgen/app-level/scrape.py

commit 8c094b59833f6bc17d66ce8b4de404bfc55033cd
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 28 15:20:55 2017 -0800

    fix reg

M	bin/tid.py
M	spatial/core/resources/chiselgen/app-level/regression_report.py
M	spatial/core/resources/chiselgen/app-level/report.py
M	spatial/core/resources/chiselgen/app-level/scrape.py

commit 0ce9b8168573a36b1be45079f2cdec94c8d50c1a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Dec 28 13:09:59 2017 -0800

    newest at top instead of newest at bottom for regression updates

M	bin/tid.py
M	spatial/core/resources/chiselgen/app-level/regression_report.py
M	spatial/core/resources/chiselgen/app-level/report.py
M	spatial/core/resources/chiselgen/app-level/scrape.py

commit 6add16d44ea1ff4bc81e48ef2715bf70d8d74fbe
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 26 18:37:56 2017 -0800

    MI and SI regs added to axi slices to break timing fully, instead of default options

M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
```

Argon commit
```
commit 37628a7eb82262f74ad1678e7b1b6300671132bb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Dec 16 18:52:16 2017 -0800

    fix multifile

M	core/src/argon/codegen/Codegen.scala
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
commit 8e751703086da6a32c90bb1badfd00bfd8a8efcf
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Dec 29 14:18:23 2017 -0800

    make mixediotest stress the arg api header

M	src/UnitTests.scala
```

# Test summary



Creation Time- 2017-12-29_21-52-59 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- master | Spatial- 38fa5 | Argon- 37628 | Virtualized- 1a5ad | Spatial-apps- 8e751
