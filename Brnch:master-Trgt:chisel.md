
Time elapsed: 0 minutes, 7 seconds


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
commit c02a2ae3ad13e0e06aa4e370b5be25e0ba06d782
Merge: cace4d3 e7b9c0d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 10:59:08 2018 -0800

    Merge remote-tracking branch 'origin/pre-master'

commit e7b9c0df2fead8d56544b537de7752061b18bb70
Merge: c33b8ce 2f8f092
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 10:54:29 2018 -0800

    Merge remote-tracking branch 'origin/retime' into syncMem

commit 2f8f092928915a7d0ebda69757a6ab93a1c4bed4
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 10:53:32 2018 -0800

    refactor to make bin directory less cluttered and add zcu reg

M	README.md
M	apps
D	bin/aws.sh
D	bin/aws_scraper.py
D	bin/clean_backlog.sh
D	bin/converter.py
D	bin/ezgit.sh
D	bin/gspread_key.json.aes-128-cbc
D	bin/matmult.py
D	bin/pir_regression.sh
D	bin/pygsheets_key.json.aes-128-cbc
D	bin/receive.sh
D	bin/regression
D	bin/regression_functions.sh
D	bin/run_backlog.sh
D	bin/run_regression.sh
D	bin/synth_launcher.sh
D	bin/synth_regression.sh
D	bin/tid.py
D	bin/vulture.sh
D	bin/window.sh
D	bin/zynq.sh
D	bin/zynq_scrape.sh
M	spatial/core/resources/chiselgen/app-level/scripts/report.py
M	spatial/core/resources/chiselgen/app-level/scripts/scrape.py
A	utilities/aws_scraper.py
A	utilities/converter.py
A	utilities/ezgit.sh
A	utilities/gspread_key.json.aes-128-cbc
A	utilities/matmult.py
A	utilities/pygsheets_key.json.aes-128-cbc
A	utilities/receive.sh
A	utilities/regression_functions.sh
A	utilities/run_regression.sh
A	utilities/synth_launcher.sh
A	utilities/synth_regression.sh
A	utilities/tid.py
A	utilities/vulture.sh
A	utilities/window.sh
A	utilities/zynq_scrape.sh
```

Argon commit
```
commit 1aa7430c6218e833d3e135f7045be1a140c9c87b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Wed Jan 3 15:46:20 2018 -0800

    remove antiDepsOf because there is already depsOf

M	core/src/argon/core/Effects.scala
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
commit 6d422ff698c480774b5576a7cbc9fca9eea7186b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 9 09:49:12 2018 -0800

    add zcu support

M	src/MatMults.scala
M	src/Regression.scala
M	src/UnitTests.scala
```

# Test summary



Creation Time- 2018-01-09_10-59-13 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- london | Branch- master | Spatial- c02a2 | Argon- 1aa74 | Virtualized- 1a5ad | Spatial-apps- 6d422
