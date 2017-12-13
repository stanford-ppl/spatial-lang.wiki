
Time elapsed: 14 minutes, 34 seconds

Flags: --multifile=5 --synth

Results
-------



### Unit


### Dense

Chisel.Dense.AES: **Pass**  
Chisel.Dense.Convolution_FPGA: **Pass**  
Chisel.Dense.Differentiator: **Pass**  
Chisel.Dense.EdgeDetector: **Pass**  
Chisel.Dense.FFT_Strided: **Pass**  
Chisel.Dense.FFT_Transpose: **Pass**  
Chisel.Dense.GDA: **Pass**  
Chisel.Dense.GEMM_Blocked: **Pass**  
Chisel.Dense.GEMM_NCubed: **Pass**  
Chisel.Dense.Gibbs_Ising2D: **Pass**  
Chisel.Dense.Kmeans: **Pass**  
Chisel.Dense.MD_Grid: **Pass**  
Chisel.Dense.MD_KNN: **Pass**  
Chisel.Dense.NW: **Pass**  
Chisel.Dense.SGD_minibatch: **Pass**  
Chisel.Dense.SGD: **Pass**  
Chisel.Dense.Sort_Merge: **Pass**  
Chisel.Dense.Sort_Radix: **Pass**  
Chisel.Dense.Stencil2D: **Pass**  
Chisel.Dense.Stencil3D: **Pass**  
Chisel.Dense.Viterbi: **Pass**  

### Sparse


### Fixme



***



## [Performance Results](https://docs.google.com/spreadsheets/d/1CMeHtxCU4D2u12m5UzGyKfB3WGlZy_Ycw_hBEi59XH8) 


# Pass Comments:


# Commits


Spatial commit
```
commit e169681b9fa7999cb234778d92454d97b6ce262b
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 22:22:57 2017 -0800

    fix regression again and try to debug

M	bin/regression_functions.sh
M	spatial/core/resources/chiselgen/app-level/regression_report.py
```

Argon commit
```

```

Virtualized commit
```

```

Spatial-Apps commit
```
commit d3ef4bfaeaa0be7e1fcfc0669b40e22f01298152
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Dec 12 17:54:01 2017 -0800

    make regression track performance

M	src/Regression.scala
```

# Test summary



Creation Time- 2017-12-12_22-30-54 | Status- debug | Type- chisel | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- fpga | Spatial- e1696 | Argon- 51a2f | Virtualized- 1a5ad | Spatial-apps- d3ef4
