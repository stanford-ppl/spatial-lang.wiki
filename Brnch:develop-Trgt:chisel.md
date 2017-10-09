
Time elapsed: 4 minutes, 27 seconds

Flags: --multifile=5 --synth

Results
-------



### Unit


### Dense


### Sparse


### Fixme



***



## [Pretty History Log](https://raw.githubusercontent.com/wiki/stanford-ppl/spatial-lang/Pretty_Hist_Branch_develop_Backend_chisel.csv) 


# Pass Comments:


# Commits


Spatial commit
```
commit 6f30d4dd568782be0e255abd13113bc27783c773
Author: raghu <raghup17@gmail.com>
Date:   Sun Oct 8 17:11:26 2017 -0700

    Re-introducing ideal DRAM simulation for N3XT memory experiments. The
    memory system can be configured with 3 environment variables:
    1: N3XT_LOAD_DELAY: Load latency in cycles (clock period assumed to be
    same as the design)
    2. N3XT_STORE_DELAY: Store latency in cycles
    3. N3XT_NUM_CHANNELS: Number of channels (max 128, capped arbitrarily).
    The current change implements multiple channels in software, where
    requests from a single channel from Top is spread out to multiple queues
    in software. This hides some of the benefits of multiple channels. A
    "true" multi-channel system will be here soon-ish.

M	spatial/core/resources/chiselgen/app-level/run.sh
M	spatial/core/resources/chiselgen/template-level/fringeVCS/DRAM.h
M	spatial/core/resources/chiselgen/template-level/fringeVCS/Top-harness.sv
M	spatial/core/resources/chiselgen/template-level/fringeVCS/sim.cpp
M	spatial/core/resources/cppgen/fringeVCS/FringeContextVCS.h
M	spatial/core/resources/files_list
```

Argon commit
```
commit 8d1f74a6e093d0752a4f268cf8d568c483331f52
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 15:55:33 2017 -0700

    scrubbed multifile 5 6 more

M	core/src/argon/codegen/chiselgen/ChiselGenFixPt.scala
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
commit 7473523c29c2c200b7710d059220f1e2136bbef3
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Oct 7 11:31:38 2017 -0700

    add flags thing

M	src/Regression.scala
```

# Test summary



Creation Time- 2017-10-08_17-15-51 | Status- debug | Type- chisel | tests- all | User- raghup17 | Origin- holodeck | Destination- london | Branch- develop | Spatial- 6f30d | Argon- 8d1f7 | Virtualized- 1a5ad | Spatial-apps- 74735
