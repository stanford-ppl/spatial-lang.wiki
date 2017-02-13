
Edited at Mon Feb 13 11:35:13 PST 2017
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


Spatial commit
```
commit 655ac9f05f2077297904035c441758510200e7b7
Merge: c60e995 293c7a1
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 13 10:25:43 2017 -0800

    fix readme

commit 293c7a11d0551672b359549eb63e0a432ae89670
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 13 10:21:40 2017 -0800

    b

M	README.md

commit 424ab48b0965b04fd5094bdbf5b4d4b5a4da79d8
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 13 01:26:52 2017 -0800

    a

M	bin/regression_functions.sh

commit 61d9f42f3dacfe5d8b396e58576b5efea57d2c96
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 13 01:23:14 2017 -0800

    fix reg finally

M	bin/regression_functions.sh
```

Argon commit
```
commit 5349684b5ec961f496ef3dc37023c7f443d64cca
Author: mattfel1 <mattfel@stanford.edu>
Date:   Mon Feb 13 00:00:31 2017 -0800

    fix block reduce in cpp

M	src/argon/codegen/cppgen/CppGenArray.scala
M	src/argon/codegen/cppgen/CppGenArrayExt.scala
M	src/argon/codegen/cppgen/CppGenIfThenElse.scala
```

Virtualized commit
```
commit d92637b16d3889be76a5358c091846493c6ef82d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 1 23:18:58 2017 -0800

    Old versions of sbt don't like lack of linebreaks between lines in build.sbt

M	build.sbt
```

# Test summary



Creation Time- 2017-02-13_10-25-46 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- master | Spatial- 655ac | Argon- 53496 | Virtualized- d9263
