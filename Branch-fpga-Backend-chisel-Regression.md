
Edited at Wed Feb  8 20:21:13 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



**pass.9_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleReduce.png)  
**pass.8_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_FifoLoadStore.png)  
**pass.7_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_ParFifoLoad.png)  
**pass.5_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleSequential.png)  
**pass.4_FifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_FifoLoad.png)  
**pass.3_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MemTest2D.png)  
**pass.2_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_MemTest1D.png)  
**pass.1_Niter**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_Niter.png)  
**pass.10_SimpleFold**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleFold.png)  
**pass.0_InOutArg**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_InOutArg.png)  
<--------------------failed_compile_backend_crash.6_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/fpga_SimpleTileLoadStore.png)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Branch_fpga_Backend_chisel_Regression_History.csv) 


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



Creation Time- 2017-02-08_19-46-05 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- fpga | Spatial- 018a8 | Argon- bfeff | Virtualized- d9263
