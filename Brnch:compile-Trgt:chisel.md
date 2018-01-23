
Time elapsed: 10 minutes, 47 seconds


Results
-------



### Unit


### Dense


### Sparse


### Fixme



***



## [Performance Results](https://docs.google.com/spreadsheets/d/18swzCk2i7u1pqA5RaeLaEE62nEZI7JhM0Y2D3WnUiBQ) 


# Pass Comments:


# Commits


Spatial commit
```
commit 5c6d5390007932a316d9debbad848c525ae6ac5f
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Mon Jan 22 14:39:20 2018 -0800

    Banking bug fixes galore

M	apps
M	isl
M	isl-bin/emptiness.c
M	spatial/core/src/spatial/banking/AccessVectors.scala
M	spatial/core/src/spatial/banking/BankingMetadata.scala
M	spatial/core/src/spatial/banking/ExhaustiveBanking.scala
M	spatial/core/src/spatial/banking/LineBufferConfigurer.scala
M	spatial/core/src/spatial/banking/MemoryConfigurer.scala
M	spatial/core/src/spatial/banking/RegConfigurer.scala
M	spatial/core/src/spatial/codegen/scalagen/ScalaGenMemories.scala
M	spatial/core/src/spatial/lang/BitOps.scala
M	spatial/core/src/spatial/lang/static/BitOpsApi.scala
M	spatial/core/src/spatial/transform/unrolling/MemoryUnrolling.scala
```

Argon commit
```
commit 2279a440f69bdbbd7b3f63e02fb3882e91d2083b
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Sun Jan 21 23:47:32 2018 -0800

    Allow random accesses as offsets, as long as they're loop invariant to all indices in the pattern

M	core/src/argon/analysis/AccessPatternAnalyzer.scala
M	core/src/argon/transform/Transformer.scala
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
commit fdb1a61c48c1b88cce774785bc66ac2794392d61
Author: David Koeplinger <dkoeplinger@gmail.com>
Date:   Sun Oct 22 00:30:07 2017 -0700

    Create LICENSE

A	LICENSE
```

# Test summary



Creation Time- 2018-01-23_11-14-22 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- tucson | Destination- tucson | Branch- compile | Spatial- 5c6d5 | Argon- 2279a | Virtualized- 1a5ad | Spatial-apps- 7404f
