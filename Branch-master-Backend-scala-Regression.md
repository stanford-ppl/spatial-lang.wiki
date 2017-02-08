
Edited at Wed Feb  8 13:19:59 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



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
commit 351a04fe4e6dabf10d376974aeea1d355e24c147
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 8 12:39:05 2017 -0800

    add GenRange codegen and fix fifo load

M	apps/src/UnitTests.scala
M	src/spatial/Spatial.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Innerpipe.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala
A	src/spatial/codegen/cppgen/CppGenRange.scala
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



Creation Time- 2017-02-08_12-39-07 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- max-2 | Branch- master | Spatial- 351a0 | Argon- d345e | Virtualized- d9263
