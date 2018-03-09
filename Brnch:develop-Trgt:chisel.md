
Time elapsed: 0 minutes, 26 seconds


Results
-------



### Unit


### Dense


### Sparse


### Fixme



***



## [Performance Results](https://docs.google.com/spreadsheets/d/13GW9IDtg0EFLYEERnAVMq4cGM7EKg2NXF4VsQrUp0iw) 


# Pass Comments:


# Commits


Spatial commit
```
commit 6b970c21391d360c9be603eea86d52ee7ec39d8e
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 8 16:08:20 2018 -0800

    add partial tile store and load. update build sbts

M	apps
M	build.sbt
M	scala-virtualized
M	spatial/build.sbt
M	spatial/core/src/spatial/analysis/MemoryAnalyzer.scala
M	spatial/core/src/spatial/lang/DRAMTransfers.scala
M	spatial/core/src/spatial/lang/DRAMTransfersInternal.scala
M	spatial/core/src/spatial/lang/DRAMs.scala
M	spatial/core/src/spatial/lang/SRAMs.scala
M	spatial/core/src/spatial/nodes/DRAMTransfers.scala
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
commit 9bc7bcb1b434bd260c91b860af52a3e2ab2b00e5
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 8 16:06:42 2018 -0800

    update fixes after refactor

M	build.sbt
M	src/edu/stanford/dawn/virtualized/EmbeddedControls.scala
M	src/edu/stanford/dawn/virtualized/LanguageVirtualization.scala
M	src/edu/stanford/dawn/virtualized/Records.scala
M	test/edu/stanford/dawn/test/RecordsTest.scala
M	test/edu/stanford/dawn/test/VirtualizeTest.scala
```

Spatial-Apps commit
```
commit 3f32f1670bc38539ade4884f828468bd74e40677
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 8 16:07:33 2018 -0800

    update halp and add test for partial store

M	src/Regression.scala
M	src/Training.scala
M	src/UnitTests.scala
```

# Test summary



Creation Time- 2018-03-08_16-08-44 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- develop | Spatial- 6b970 | Argon- 4e354 | Virtualized- 9bc7b | Spatial-apps- 3f32f
