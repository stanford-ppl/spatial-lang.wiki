
Time elapsed: 5 minutes, 6 seconds


Results
-------



### Unit


### Dense


### Sparse


### Fixme



***



## [Performance Results](https://docs.google.com/spreadsheets/d/1eAVNnz2170dgAiSywvYeeip6c4Yw6MrPTXxYkJYbHWo) 


# Pass Comments:


# Commits


Spatial commit
```
commit ded3b506daee742be11b1eb033b99cd1cf187f00
Merge: fac3c77 bf8c0a9
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 1 18:09:21 2018 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit bf8c0a94eacf190e7ff80b8741d1ca52b9d95569
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 1 18:08:11 2018 -0800

    point to correct branch

M	apps

commit 7fa8d03a31b53c15ddd5de8b280234856374d401
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 1 18:07:56 2018 -0800

    add hugetiletest

M	apps

commit c0e039841753bc6efc4f6f44da5c723e6f5ca76d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 1 17:18:55 2018 -0800

    fix command splitting in magcore for commands >256 bursts and add unit test for it.  Try to cut logic out of nbufctr. Add printer to copy source code into generated dir

M	apps
M	argon
M	bin/spatial
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/templates/Counter.scala
M	spatial/core/resources/chiselgen/template-level/templates/LineBuffer.scala
M	spatial/core/resources/cppgen/fringeZCU/FringeContextZCU.h
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenFixPt.scala
M	spatial/core/src/spatial/codegen/cppgen/CppGenFileIO.scala
```

Argon commit
```
commit 397a8689cd53c04e006454d759d0785d19da0b19
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 1 17:14:37 2018 -0800

    fix random float generation

M	core/src/argon/codegen/cppgen/CppGenFltPt.scala
M	core/src/argon/lang/FltPt.scala
```

Virtualized commit
```
commit 1a5adc8e9cd171f1a8c3f1f66dddbc04d89aa51f
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Fri Jul 21 17:15:08 2017 -0700

    fix mistake in Structs

M	src/org/virtualized/Structs.scala
```

Spatial-Apps commit
```
commit 3b0dcffa3d7bb438a8ee198397a85e8bd052f822
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Mar 1 18:05:27 2018 -0800

    add hugetileloadstore

M	src/Regression.scala
```

# Test summary



Creation Time- 2018-03-01_18-09-27 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- master | Spatial- ded3b | Argon- 397a8 | Virtualized- 1a5ad | Spatial-apps- 3b0dc
