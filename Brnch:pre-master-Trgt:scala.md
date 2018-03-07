
Time elapsed: 24 minutes, 14 seconds

Flags: --sim

Results
-------



### Unit

Scala.Unit.ArbitraryLambda: **Pass**  
Scala.Unit.BasicCondFSM: **Pass**  
Scala.Unit.BasicFSM: **Pass**  
Scala.Unit.BlockReduce1D: **Pass**  
Scala.Unit.BlockReduce2D: **Pass**  
Scala.Unit.Breakpoint: **Pass**  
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
Scala.Unit.HugeTileLoadStore: **Pass**  
Scala.Unit.IndirectLoad: **Pass**  
Scala.Unit.InOutArg: **Pass**  
Scala.Unit.LaneMaskPar: **Pass**  
Scala.Unit.LittleTypeTest: **Pass**  
Scala.Unit.LUTTest: **Pass**  
Scala.Unit.MaskedWrite: **Pass**  
Scala.Unit.Memcpy2D: **Pass**  
Scala.Unit.MemTest1D: **Pass**  
Scala.Unit.MemTest2D: **Pass**  
Scala.Unit.MixedIOTest: **Pass**  
Scala.Unit.MultiWriteBuffer: **Pass**  
Scala.Unit.Niter: **Pass**  
Scala.Unit.OHM: **Pass**  
Scala.Unit.PageBoundaryTest: **Pass**  
Scala.Unit.ParFifoLoad: **Pass**  
Scala.Unit.RetimedFifoBranch: **Pass**  
Scala.Unit.SequentialWrites: **Pass**  
Scala.Unit.SimpleFold: **Pass**  
Scala.Unit.SimpleMemReduce: **Pass**  
Scala.Unit.SimpleReduce: **Pass**  
Scala.Unit.SimpleSequential: **Pass**  
Scala.Unit.SimpleTileLoadStore: **Pass**  
Scala.Unit.SmallTensorLoad: **Pass**  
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
Scala.Unit.UnalignedTileLoadStore: **Pass**  
Scala.Unit.UniqueParallelLoad: **Pass**  

### Dense

Scala.Dense.AES: **Pass**  
Scala.Dense.BlockReduce1D: **Pass**  
Scala.Dense.BTC: **Pass**  
Scala.Dense.Convolution_FPGA: **Pass**  
Scala.Dense.Differentiator: **Pass**  
Scala.Dense.DotProduct: **Pass**  
Scala.Dense.EdgeDetector: **Pass**  
Scala.Dense.FFT_Strided: **Pass**  
Scala.Dense.FFT_Transpose: **Pass**  
Scala.Dense.FixPtMem: **Pass**  
Scala.Dense.FloatBasics: **Pass**  
Scala.Dense.GDA: **Pass**  
Scala.Dense.GEMM_Blocked: **Pass**  
Scala.Dense.GEMM_NCubed: **Pass**  
Scala.Dense.Gibbs_Ising2D: **Pass**  
Scala.Dense.JPEG_Decompress: **Pass**  
Scala.Dense.JPEG_Markers: **Pass**  
Scala.Dense.Kmeans: **Pass**  
Scala.Dense.KMP: **Pass**  
Scala.Dense.LP_SVRG: **Pass**  
Scala.Dense.MatMult_inner: **Pass**  
Scala.Dense.MatMult_outer: **Pass**  
Scala.Dense.MD_Grid: **Pass**  
Scala.Dense.MD_KNN: **Pass**  
Scala.Dense.MultiplexedWriteTest: **Pass**  
Scala.Dense.Niter: **Pass**  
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
Scala.Dense.SVRG: **Pass**  
Scala.Dense.SW: **Pass**  
Scala.Dense.SYRK_col: **Pass**  
Scala.Dense.Tensor3D: **Pass**  
Scala.Dense.Tensor4D: **Pass**  
Scala.Dense.Tensor5D: **Pass**  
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


***



## [Performance Results](https://docs.google.com/spreadsheets/d/18lj4_mBza_908JU0K2II8d6jPhV57KktGaI27h_R1-s) 


# Pass Comments:


# Commits


Spatial commit
```
commit 520ac854491989bf42a039b1847f3fc1fb3944da
Merge: 756ee09 330a8d8
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 6 18:50:30 2018 -0800

    Merge remote-tracking branch 'origin/syncMem' into pre-master

commit 330a8d848f6a4cfe7278be47fb360fe5ae647c11
Merge: 092f2b6 382f4de
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 6 18:42:32 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit 382f4deba003ca6455ff9a07918f59bd8c71af21
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 6 14:51:21 2018 -0800

    repackaged virtualized

M	apps
M	argon
M	build.sbt
M	scala-virtualized
M	spatial/build.sbt
M	spatial/core/src/spatial/analysis/AreaAnalyzer.scala
M	spatial/core/src/spatial/analysis/ContentionAnalyzer.scala
M	spatial/core/src/spatial/analysis/ControlSignalAnalyzer.scala
M	spatial/core/src/spatial/analysis/DimensionAnalyzer.scala
M	spatial/core/src/spatial/analysis/LatencyAnalyzer.scala
M	spatial/core/src/spatial/analysis/MemoryAnalyzer.scala
M	spatial/core/src/spatial/analysis/SpatialAccessAnalyzer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRAllocation.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRHackyLatencyAnalyzer.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRHackyModelingTraversal.scala
M	spatial/core/src/spatial/codegen/pirgen/PIRMemoryAnalyzer.scala
M	spatial/core/src/spatial/codegen/pirgen/package.scala
M	spatial/core/src/spatial/codegen/scalagen/ScalaGenDRAM.scala
M	spatial/core/src/spatial/codegen/scalagen/ScalaGenFIFO.scala
M	spatial/core/src/spatial/codegen/scalagen/ScalaGenFILO.scala
M	spatial/core/src/spatial/codegen/scalagen/ScalaGenLUTs.scala
M	spatial/core/src/spatial/codegen/scalagen/ScalaGenRegFile.scala
M	spatial/core/src/spatial/dse/DSE.scala
M	spatial/core/src/spatial/dse/ParameterAnalyzer.scala
M	spatial/core/src/spatial/interpreter/StreamInterpreter.scala
M	spatial/core/src/spatial/lang/DRAMTransfers.scala
M	spatial/core/src/spatial/lang/DRAMTransfersInternal.scala
M	spatial/core/src/spatial/lang/Matrix.scala
M	spatial/core/src/spatial/lang/SRAMViews.scala
M	spatial/core/src/spatial/lang/static/FileIOApi.scala
M	spatial/core/src/spatial/lang/static/MatrixApi.scala
M	spatial/core/src/spatial/lang/static/PrintingApi.scala
M	spatial/core/src/spatial/models/characterization/FIFOs.scala
M	spatial/core/src/spatial/models/characterization/Fringe.scala
M	spatial/core/src/spatial/models/characterization/Primitives.scala
M	spatial/core/src/spatial/models/characterization/RegFiles.scala
M	spatial/core/src/spatial/models/characterization/Regs.scala
M	spatial/core/src/spatial/models/characterization/SRAMs.scala
M	spatial/core/src/spatial/nodes/NodeClasses.scala
M	spatial/core/src/spatial/stdlib/BLAS.scala
M	spatial/core/src/spatial/stdlib/Convolution.scala
M	spatial/core/src/spatial/stdlib/Matrix.scala
M	spatial/core/src/spatial/stdlib/PilotAI.scala
M	spatial/core/src/spatial/transform/UnrollingBase.scala
M	spatial/core/src/spatial/transform/UnrollingTransformer.scala
M	spatial/core/test/spatial/tests/BankingTests.scala
M	spatial/core/test/spatial/tests/BitTwiddlingTests.scala
M	spatial/core/test/spatial/tests/FSMTests.scala
M	spatial/core/test/spatial/tests/FileIOTests.scala
M	spatial/core/test/spatial/tests/MiscTests.scala
M	spatial/core/test/spatial/tests/RetimingTests.scala
M	spatial/core/test/spatial/tests/ScatterGatherTests.scala
M	spatial/core/test/spatial/tests/SpatialTests.scala
M	spatial/core/test/spatial/tests/SwitchTests.scala
M	spatial/core/test/spatial/tests/UnitTests.scala
M	spatial/core/test/spatial/tests/UnitTests2.scala

commit 7914768047529bf968ad37c478b8f7a2a1029520
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 6 10:03:21 2018 -0800

    update status timestamp to regression

M	apps
M	utilities/gdocs.py
```

Argon commit
```
commit 4e3540049017fc9a5908e0428e4610ac6016b936
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 6 14:47:33 2018 -0800

    refactored virtualized

M	core/src/argon/ArgonApp.scala
M	core/src/argon/core/Defs.scala
M	core/src/argon/core/cake/ArgonCake.scala
M	core/src/argon/core/cake/LayerSymbols.scala
M	core/src/argon/lang/Functions.scala
M	core/src/argon/lang/direct/ArgonApi.scala
M	core/src/argon/lang/direct/EqualMacros.scala
M	core/src/argon/lang/direct/IfThenElseExp.scala
M	core/src/argon/lang/direct/MetaAnyApi.scala
M	core/src/argon/lang/direct/typeclasses/OrderExp.scala
M	core/src/argon/nodes/Array.scala
M	core/src/argon/util/Report.scala
M	core/test/argon/test/ArrayTests.scala
M	core/test/argon/test/AtomicWriteTests.scala
M	core/test/argon/test/CSETests.scala
M	core/test/argon/test/FunctionTests.scala
M	core/test/argon/test/HashMapTests.scala
M	core/test/argon/test/IfThenElseTest.scala
M	core/test/argon/test/LambdaTest.scala
M	core/test/argon/test/MirroringTest.scala
M	core/test/argon/test/SimpleTests.scala
M	core/test/argon/test/StructTests.scala
M	core/test/argon/test/TextVirtualization.scala
M	core/test/argon/test/VariableTests.scala
M	forge/src/forge/api.scala
```

Virtualized commit
```
commit 4fec96d29d26c498fdc0bc9f897425a4b98d68a7
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 6 14:45:02 2018 -0800

    refactor so we use stanford packaging

M	build.sbt
A	src/edu/stanford/dawn/virtualized/ArithsTypeclassMacro.scala
A	src/edu/stanford/dawn/virtualized/BitsTypeclassMacro.scala
A	src/edu/stanford/dawn/virtualized/CurriedUpdate.scala
A	src/edu/stanford/dawn/virtualized/EmbeddedControls.scala
A	src/edu/stanford/dawn/virtualized/LanguageVirtualization.scala
A	src/edu/stanford/dawn/virtualized/RecordAnnotation.scala
A	src/edu/stanford/dawn/virtualized/Records.scala
A	src/edu/stanford/dawn/virtualized/RefinedManifest.scala
A	src/edu/stanford/dawn/virtualized/SourceContext.scala
A	src/edu/stanford/dawn/virtualized/Structs.scala
A	src/edu/stanford/dawn/virtualized/Utils.scala
A	src/edu/stanford/dawn/virtualized/Virtualize.scala
D	src/org/virtualized/ArithsTypeclassMacro.scala
D	src/org/virtualized/BitsTypeclassMacro.scala
D	src/org/virtualized/CurriedUpdate.scala
D	src/org/virtualized/EmbeddedControls.scala
D	src/org/virtualized/LanguageVirtualization.scala
D	src/org/virtualized/RecordAnnotation.scala
D	src/org/virtualized/Records.scala
D	src/org/virtualized/RefinedManifest.scala
D	src/org/virtualized/SourceContext.scala
D	src/org/virtualized/Structs.scala
D	src/org/virtualized/Utils.scala
D	src/org/virtualized/Virtualize.scala
A	test/edu/stanford/dawn/test/RecordsTest.scala
A	test/edu/stanford/dawn/test/SourceContextTests.scala
A	test/edu/stanford/dawn/test/VirtualizeTest.scala
D	test/org/virtualized/test/RecordsTest.scala
D	test/org/virtualized/test/SourceContextTests.scala
D	test/org/virtualized/test/VirtualizeTest.scala
```

Spatial-Apps commit
```
commit f919c1ebc31a5ccda59f861c9b7091b1cec08cf5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Mar 6 14:49:01 2018 -0800

    repackaged virtualized

M	src/BLAS3.scala
M	src/BandwidthTests.scala
M	src/BankingTests.scala
M	src/CHStone.scala
M	src/Classics.scala
M	src/MachSuite.scala
M	src/MatMults.scala
M	src/Products.scala
M	src/Rasters.scala
M	src/Training.scala
M	src/UnitTests.scala
M	src/Videos.scala
```

# Test summary



Creation Time- 2018-03-06_18-50-36 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- pre-master | Spatial- 520ac | Argon- 4e354 | Virtualized- 4fec9 | Spatial-apps- f919c
