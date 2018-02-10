
Time elapsed: 51 minutes, 6 seconds

Flags: --multifile=4 --synth

Results
-------



### Unit

Chisel.Unit.IndirectLoad: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.nio.file.FileSystemException: /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Unit: No space left on device  
↳&nbsp;&nbsp;&nbsp;&nbsp;/home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Unit: No space left on device  
Chisel.Unit.SequentialWrites: Fail [S  
Chisel.Unit.UnalignedTileLoadStore: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.nio.file.FileSystemException: /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Unit: No space left on device  
↳&nbsp;&nbsp;&nbsp;&nbsp;/home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Unit: No space left on device  

### Dense

Chisel.Dense.BlockReduce1D: **Pass**  
Chisel.Dense.BTC: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.Convolution_FPGA: **Pass**  
Chisel.Dense.Differentiator: **Pass**  
Chisel.Dense.EdgeDetector: **Pass**  
Chisel.Dense.FFT_Strided: **Pass**  
Chisel.Dense.FFT_Transpose: **Pass**  
Chisel.Dense.FixPtMem: **Pass**  
Chisel.Dense.FloatBasics: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Dense/FloatBasics/make.log  
Chisel.Dense.GEMM_NCubed: **Pass**  
Chisel.Dense.Gibbs_Ising2D: Fail [Execution]  
↳&nbsp;&nbsp;Cause: accel.bit.bin: ../DRAM.h:663: int sendWdataStrb(int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int): Assertion \`0' failed.  
Chisel.Dense.KMP: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Dense/KMP/make.log  
Chisel.Dense.MatMult_inner: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Dense/MatMult_inner/make.log  
Chisel.Dense.MD_Grid: **Pass**  
Chisel.Dense.MD_KNN: **Pass**  
Chisel.Dense.MultiplexedWriteTest: **Pass**  
Chisel.Dense.Niter: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Dense/Niter/make.log  
Chisel.Dense.NW: Fail [Execution]  
↳&nbsp;&nbsp;Cause: accel.bit.bin: ../DRAM.h:663: int sendWdataStrb(int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int): Assertion \`0' failed.  
Chisel.Dense.SGD_minibatch: **Pass**  
Chisel.Dense.SGD: **Pass**  
Chisel.Dense.SHA1: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Chisel.Dense.Sobel: **Pass**  
Chisel.Dense.Sort_Merge: **Pass**  
Chisel.Dense.SpecialMath: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Dense/SpecialMath/make.log  
Chisel.Dense.Stencil2D: **Pass**  
Chisel.Dense.Stencil3D: **Pass**  
Chisel.Dense.SW: Fail [Execution]  
↳&nbsp;&nbsp;Cause: accel.bit.bin: ../DRAM.h:663: int sendWdataStrb(int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int, int): Assertion \`0' failed.  
Chisel.Dense.Tensor3D: **Pass**  
Chisel.Dense.Tensor4D: **Pass**  
Chisel.Dense.Tensor5D: **Pass**  
Chisel.Dense.TPCHQ6: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Dense/TPCHQ6/make.log  
Chisel.Dense.TRSM: **Pass**  
Chisel.Dense.Viterbi: **Pass**  

### Sparse

Chisel.Sparse.BFS_Bulk: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.io.FileNotFoundException: /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/gen/Chisel/Sparse/BFS_Bulk/controller_tree.html (No such file or directory)  
↳&nbsp;&nbsp;&nbsp;&nbsp;/home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/gen/Chisel/Sparse/BFS_Bulk/controller_tree.html (No such file or directory)  
Chisel.Sparse.BFS_Queue: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.nio.file.FileSystemException: /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Sparse/BFS_Queue: No space left on device  
↳&nbsp;&nbsp;&nbsp;&nbsp;/home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Sparse/BFS_Queue: No space left on device  
Chisel.Sparse.GatherStore: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.nio.file.FileSystemException: /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Sparse/GatherStore: No space left on device  
↳&nbsp;&nbsp;&nbsp;&nbsp;/home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Sparse/GatherStore: No space left on device  
Chisel.Sparse.PageRank: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.nio.file.FileSystemException: /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Sparse/PageRank: No space left on device  
↳&nbsp;&nbsp;&nbsp;&nbsp;/home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Sparse/PageRank: No space left on device  
Chisel.Sparse.ScatterGather: Fail [Spatial Compile]  
↳&nbsp;&nbsp;Cause: java.nio.file.FileSystemException: /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Sparse/ScatterGather: No space left on device  
↳&nbsp;&nbsp;&nbsp;&nbsp;/home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Sparse/ScatterGather: No space left on device  
Chisel.Sparse.SPMV_CRS: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Sparse/SPMV_CRS/make.log  
Chisel.Sparse.SPMV_ELL: Fail [Execution]  
↳&nbsp;&nbsp;Cause: Non-zero exit code  
↳&nbsp;&nbsp;&nbsp;&nbsp;See /home/mattfel/regression/testdir-develop.2018-02-10_13-05-40.chisel.all/spatial-lang/logs/Chisel/Sparse/SPMV_ELL/make.log  

### Fixme



***



## [Performance Results](https://docs.google.com/spreadsheets/d/13GW9IDtg0EFLYEERnAVMq4cGM7EKg2NXF4VsQrUp0iw) 


# Pass Comments:


# Commits


Spatial commit
```
commit fff75913c501ea2abb599cd2a6ead3b5751f78e9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Feb 10 13:03:33 2018 -0800

    connect accel strobe to fringe strobe to dram strobe

M	apps
M	spatial/core/resources/chiselgen/template-level/fringeHW/FIFOArbiter.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FIFOWidthConvert.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGToAXI4Bridge.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MuxN.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala
M	spatial/core/resources/chiselgen/template-level/fringeVCS/DRAM.h
A	spatial/core/resources/chiselgen/template-level/fringeZynq/build/AXI4LiteToRFBridgeZCUVerilog.v
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
```

Argon commit
```
commit 8f3add17239dd109edaa56d3f0b85e6a8228c712
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 9 20:10:48 2018 -0800

    update w width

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

```

# Test summary




