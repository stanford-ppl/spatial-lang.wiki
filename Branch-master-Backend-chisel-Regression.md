
Edited at Sun Feb 12 19:00:47 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



**pass.4_TPCHQ6**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_TPCHQ6.png)  
**pass.2_DotProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_DotProduct.png)  
**pass.1_OuterProduct**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_OuterProduct.png)  
<----failed_execution_validation.3_MatMult_inner[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MatMult_inner.png)  
<----failed_execution_validation.0_MatMult_outer[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MatMult_outer.png)  
<--------failed_execution_nonexistent_validation.5_GDA[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_GDA.png)  


# UNIT:



**pass.9_SimpleReduce**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleReduce.png)  
**pass.8_FifoLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoadStore.png)  
**pass.7_ParFifoLoad**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ParFifoLoad.png)  
**pass.6_SimpleTileLoadStore**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleTileLoadStore.png)  
**pass.5_SimpleSequential**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleSequential.png)  
**pass.3_MemTest2D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest2D.png)  
**pass.2_MemTest1D**[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest1D.png)  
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
<----failed_execution_validation.4_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoad.png)  
<----failed_execution_validation.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_Niter.png)  


# SPARSE:



<--------failed_execution_nonexistent_validation.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ScatterGather.png)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Branch_master_Backend_chisel_Regression_History.csv) 


# COMMENTS:

 (SimpleFold)  Here is an example for how to leave regression comments

# Commits


Spatial commit (branch ): 
```
commit dfabda5ad00805ca2e2fdbdba43b6ace1a174673
Merge: 889b014 4d6bfa1
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 17:48:49 2017 -0800

    fix the reg source bug

commit 4d6bfa1f1b8a8a02ba67dc351ba76303c82aeadd
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 17:47:14 2017 -0800

    fix reg bug

M	bin/regression_functions.sh

commit 8c989f8b92bcff7b2c8c54e7542b0f883ab46a72
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 17:46:09 2017 -0800

    fix readem buttons

M	README.md
```

Argon commit (branch ): 
```
commit cb847f372680f6b69614ad85fb36d4e6166acba1
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 17:35:39 2017 -0800

    add sbt

M	src/argon/codegen/scalagen/ScalaCodegen.scala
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



Creation Time- 2017-02-12_17-49-07 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- master | Spatial- dfabd | Argon- cb847 | Virtualized- d9263
