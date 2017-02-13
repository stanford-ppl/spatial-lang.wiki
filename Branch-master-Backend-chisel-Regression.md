
Edited at Mon Feb 13 02:40:32 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



**pass.4_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_TPCHQ6.png)  
**pass.3_MatMult_inner**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MatMult_inner.png)  
**pass.2_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_DotProduct.png)  
**pass.1_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_OuterProduct.png)  
**pass.0_MatMult_outer**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MatMult_outer.png)  
<----failed_execution_validation.5_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_GDA.png)  


# UNIT:



**pass.9_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleReduce.png)  
**pass.8_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoadStore.png)  
**pass.7_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ParFifoLoad.png)  
**pass.6_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleTileLoadStore.png)  
**pass.5_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleSequential.png)  
**pass.4_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoad.png)  
**pass.3_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest2D.png)  
**pass.2_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest1D.png)  
**pass.1_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_Niter.png)  
**pass.19_FifoPushPop**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoPushPop.png)  
**pass.18_ChangingCtrMax**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ChangingCtrMax.png)  
**pass.17_SequentialWrites**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SequentialWrites.png)  
**pass.16_BubbledWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_BubbledWriteTest.png)  
**pass.15_MultiplexedWriteTest**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MultiplexedWriteTest.png)  
**pass.14_BlockReduce2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_BlockReduce2D.png)  
**pass.13_UnalignedLd**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_UnalignedLd.png)  
**pass.12_BlockReduce1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_BlockReduce1D.png)  
**pass.11_Memcpy2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_Memcpy2D.png)  
**pass.10_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleFold.png)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_InOutArg.png)  


# SPARSE:



<----------------failed_compile_backend_crash.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ScatterGather.png)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Branch_master_Backend_chisel_Regression_History.csv) 


# COMMENTS:

 (MatMult_outer)  Set the first bound to something greater than 4 once accumulator reset-ification exists in IR

# Commits


Spatial commit (branch ): 
```
commit c60e995999f6c9cac24c125f5e8dfbd4db2144da
Merge: dfabda5 de70c8c
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 13 01:23:34 2017 -0800

    Merge remote-tracking branch 'origin/fpga'

commit de70c8c6fcddb025c12025bd8dc1100f726dcd24
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 13 00:00:15 2017 -0800

    fix reg tracker again

M	apps/src/GDA.scala
M	bin/regression_functions.sh

commit acb8287227d17b6d33f5c0ac251376f9984b3e7c
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 21:50:58 2017 -0800

    change multifile to 3

M	bin/regression_functions.sh

commit 7989e59266872c4eb2e62ac952b144fd8e2dcc13
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 20:16:29 2017 -0800

    fix matmult

M	apps/src/MatMult_outer.scala
M	bin/regression_functions.sh
M	bin/spatial

commit 56127b1897f55ea0cb8185a22b0ee6aeaff6390d
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 19:22:16 2017 -0800

    fix regression travis trackers thing and fix matmult

M	apps/src/MatMult_inner.scala
M	apps/src/MatMult_outer.scala
M	bin/regression_functions.sh
```

Argon commit (branch ): 
```
commit 5349684b5ec961f496ef3dc37023c7f443d64cca
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 13 00:00:31 2017 -0800

    fix block reduce in cpp

M	src/argon/codegen/cppgen/CppGenArray.scala
M	src/argon/codegen/cppgen/CppGenArrayExt.scala
M	src/argon/codegen/cppgen/CppGenIfThenElse.scala
```

Virtualized commit (branch ): 
```
commit d92637b16d3889be76a5358c091846493c6ef82d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 1 23:18:58 2017 -0800

    Old versions of sbt don't like lack of linebreaks between lines in build.sbt

M	build.sbt
```

# Test summary



Creation Time- 2017-02-13_01-27-30 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- master | Spatial- c60e9 | Argon- 53496 | Virtualized- d9263
