
Edited at Wed Feb  8 20:27:49 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



<--------failed_execution_nonexistent_validation.9_SimpleReduce[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleReduce.png)  
<--------failed_execution_nonexistent_validation.8_FifoLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_FifoLoadStore.png)  
<--------failed_execution_nonexistent_validation.7_ParFifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_ParFifoLoad.png)  
<--------failed_execution_nonexistent_validation.6_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleTileLoadStore.png)  
<--------failed_execution_nonexistent_validation.5_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleSequential.png)  
<--------failed_execution_nonexistent_validation.4_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_FifoLoad.png)  
<--------failed_execution_nonexistent_validation.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MemTest2D.png)  
<--------failed_execution_nonexistent_validation.2_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MemTest1D.png)  
<--------failed_execution_nonexistent_validation.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_Niter.png)  
<--------failed_execution_nonexistent_validation.10_SimpleFold[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleFold.png)  
<--------failed_execution_nonexistent_validation.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_InOutArg.png)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Branch_fpga_Backend_scala_Regression_History.csv) 


# COMMENTS:



# Commits


Spatial commit: 
```
commit 018a848859b2125be61cc42e25d8aede2fe0ac67
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 8 19:45:08 2017 -0800

    fix simplefold

M	apps/src/UnitTests.scala
M	src/spatial/codegen/chiselgen/ChiselGenController.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
```

Argon commit: 
```
commit bfeffe44cfd22f75b102a8149189ebdbfe198ef0
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 8 19:45:36 2017 -0800

    make fpga branch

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



Creation Time- 2017-02-08_19-46-05 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- max-2 | Branch- fpga | Spatial- 018a8 | Argon- bfeff | Virtualized- d9263
