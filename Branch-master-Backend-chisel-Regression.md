
Edited at Wed Feb  8 02:18:58 PST 2017
* <---- indicates relative amount of work needed before app will **pass**


# UNIT:



<----.4_SimpleSequential[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_SimpleSequential.png)  
<----.3_MemTest2D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest2D.png)  
<----.2_MemTest1D[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_MemTest1D.png)  
<----.1_Niter[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_Niter.png)  
<----.0_InOutArg[🗠](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/master_InOutArg.png)  


***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Branch_master_Backend_chisel_Regression_History.csv) 


# COMMENTS:



# Commits


Spatial commit: 
```
commit e13d6b4fe4e9e25f712e9b07e54b38191072cfd1
Author: mattfel1 <mattfel@stanford.edu>
Date:   Wed Feb 8 01:43:49 2017 -0800

    fix reg test again and again.  Cpp codegen progress

M	README.md
M	bin/receive.sh
M	bin/regression_functions.sh
M	src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenSRAM.scala
M	src/spatial/codegen/chiselgen/ChiselGenUnrolled.scala
M	src/spatial/codegen/chiselgen/resources/template-level/templates/Innerpipe.scala
M	src/spatial/codegen/cppgen/CppGenDRAM.scala
M	src/spatial/codegen/cppgen/CppGenHostTransfer.scala
M	src/spatial/codegen/cppgen/CppGenReg.scala
A	src/spatial/codegen/cppgen/resources/cppDeliteArraybool.h
A	src/spatial/codegen/cppgen/resources/cppDeliteArrayint32_t.h
M	src/spatial/codegen/cppgen/resources/cppDeliteArrays.h
M	src/spatial/codegen/cppgen/resources/cppDeliteVariables.h
A	src/spatial/codegen/cppgen/resources/cppRefbool.h
A	src/spatial/codegen/cppgen/resources/cppRefcppDeliteArraybool.h
A	src/spatial/codegen/cppgen/resources/cppRefcppDeliteArrayint32_t.h
```

Argon commit: 
```

```

Virtualized commit: 
```
commit cecdb12de5d385aab193d4bcbbea5e7b6677f9aa
Author: dkoeplin <dkoeplinger@gmail.com>
Date:   Tue Jan 31 17:04:13 2017 -0800

    Removed unused macros for +=, -=, *=, and /=

M	src/org/virtualized/EmbeddedControls.scala
```

# Test summary



Creation Time- 2017-02-08_01-43-52 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- mattfel-Inspiron-13-7359 | Destination- portland | Branch- master | Spatial- e13d6 | Argon- 96906 | Virtualized- cecdb
