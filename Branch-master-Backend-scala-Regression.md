
Edited at Wed Feb  8 15:50:53 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



<----failed_compile_backend_hanging.9_SimpleReduce[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleReduce.png)  
<----failed_compile_backend_hanging.8_FifoLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoadStore.png)  
<----failed_compile_backend_hanging.7_ParFifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ParFifoLoad.png)  
<----failed_compile_backend_hanging.6_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleTileLoadStore.png)  
<----failed_compile_backend_hanging.5_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleSequential.png)  
<----failed_compile_backend_hanging.4_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoad.png)  
<----failed_compile_backend_hanging.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest2D.png)  
<----failed_compile_backend_hanging.2_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest1D.png)  
<----failed_compile_backend_hanging.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_Niter.png)  
<----failed_compile_backend_hanging.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_InOutArg.png)  
<----.9_SimpleReduce[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleReduce.png)  
<----.8_FifoLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoadStore.png)  
<----.7_ParFifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ParFifoLoad.png)  
<----.6_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleTileLoadStore.png)  
<----.5_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleSequential.png)  
<----.4_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoad.png)  
<----.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest2D.png)  
<----.2_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest1D.png)  
<----.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_Niter.png)  
<----.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_InOutArg.png)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Branch_master_Backend_scala_Regression_History.csv) 


# COMMENTS:



# Commits


Spatial commit: 
```
commit 81c6a07e467e77836481e7d53c82ccb7824f77f5
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 8 15:10:16 2017 -0800

    fixes to arrayext generation

M	apps/src/UnitTests.scala
M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
```

Argon commit: 
```
commit d345e58e2caccff46ab58ed97c3fc3618ede6838
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 8 12:38:48 2017 -0800

    fix reduce

M	src/argon/codegen/cppgen/CppGenArrayExt.scala
```

Virtualized commit: 
```
commit d92637b16d3889be76a5358c091846493c6ef82d
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Wed Feb 1 23:18:58 2017 -0800

    Old versions of sbt don't like lack of linebreaks between lines in build.sbt

M	build.sbt
```

# Test summary



Creation Time- 2017-02-08_15-10-18 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- max-2 | Branch- master | Spatial- 81c6a | Argon- d345e | Virtualized- d9263
