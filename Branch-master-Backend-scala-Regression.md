
Edited at Sun Feb 12 17:16:56 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# DENSE:



<--------failed_execution_nonexistent_validation.4_TPCHQ6[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_TPCHQ6.png)  
<--------failed_execution_nonexistent_validation.3_OuterProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_OuterProduct.png)  
<--------failed_execution_nonexistent_validation.2_MatMult_outer[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MatMult_outer.png)  
<--------failed_execution_nonexistent_validation.1_MatMult_inner[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MatMult_inner.png)  
<--------failed_execution_nonexistent_validation.0_DotProduct[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_DotProduct.png)  


# UNIT:



<--------failed_execution_nonexistent_validation.9_SimpleReduce[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleReduce.png)  
<--------failed_execution_nonexistent_validation.8_FifoLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoadStore.png)  
<--------failed_execution_nonexistent_validation.7_ParFifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ParFifoLoad.png)  
<--------failed_execution_nonexistent_validation.5_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleSequential.png)  
<--------failed_execution_nonexistent_validation.4_FifoLoad[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoLoad.png)  
<--------failed_execution_nonexistent_validation.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest2D.png)  
<--------failed_execution_nonexistent_validation.2_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest1D.png)  
<--------failed_execution_nonexistent_validation.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_Niter.png)  
<--------failed_execution_nonexistent_validation.19_FifoPushPop[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_FifoPushPop.png)  
<--------failed_execution_nonexistent_validation.18_ChangingCtrMax[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ChangingCtrMax.png)  
<--------failed_execution_nonexistent_validation.17_SequentialWrites[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SequentialWrites.png)  
<--------failed_execution_nonexistent_validation.16_BubbledWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_BubbledWriteTest.png)  
<--------failed_execution_nonexistent_validation.15_MultiplexedWriteTest[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MultiplexedWriteTest.png)  
<--------failed_execution_nonexistent_validation.14_BlockReduce2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_BlockReduce2D.png)  
<--------failed_execution_nonexistent_validation.13_UnalignedLd[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_UnalignedLd.png)  
<--------failed_execution_nonexistent_validation.12_BlockReduce1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_BlockReduce1D.png)  
<--------failed_execution_nonexistent_validation.11_Memcpy2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_Memcpy2D.png)  
<--------failed_execution_nonexistent_validation.10_SimpleFold[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleFold.png)  
<--------failed_execution_nonexistent_validation.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_InOutArg.png)  
<----------------------------failed_app_initialized.6_SimpleTileLoadStore[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleTileLoadStore.png)  


# SPARSE:



<--------failed_execution_nonexistent_validation.0_ScatterGather[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_ScatterGather.png)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Branch_master_Backend_scala_Regression_History.csv) 


# COMMENTS:



# Commits


Spatial commit: 
```
commit e162de666527eeeeaa764ad3b4ad2bec190924aa
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 16:35:37 2017 -0800

    clean readme and fix travis

M	.travis.yml
M	README.md
```

Argon commit: 
```
commit 567b7ffc0fe2f10f4c11875ea49b02ff9d1c9713
Author: mattfel1 <mattfel@stanford.edu>
Date:   Sun Feb 12 11:05:50 2017 -0800

    fix bug in array apply

M	src/argon/codegen/cppgen/CppGenArray.scala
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



Creation Time- 2017-02-12_16-35-41 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- max-2 | Branch- master | Spatial- e162d | Argon- 567b7 | Virtualized- d9263
