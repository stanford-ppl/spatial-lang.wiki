
Time elapsed: 19 minutes, 0 seconds

Flags: --sim

Results
-------



### Unit

Scala.Unit.ArbitraryLambda: **Pass**  
Scala.Unit.BasicCondFSM: **Pass**  
Scala.Unit.BasicFSM: **Pass**  
Scala.Unit.BlockReduce1D: **Pass**  
Scala.Unit.BlockReduce2D: **Pass**  
Scala.Unit.Breakpoint: **Pass**  
Scala.Unit.BubbledWriteTest: **Pass**  
Scala.Unit.ChangingCtrMax: **Pass**  
Scala.Unit.CompactingFifo: **Pass**  
Scala.Unit.CtrlEnable: **Pass**  
Scala.Unit.DeviceMemcpy: **Pass**  
Scala.Unit.DiagBanking: **Pass**  
Scala.Unit.DotProductFSM: **Pass**  
Scala.Unit.FifoLoadSRAMStore: **Pass**  
Scala.Unit.FifoLoadStore: **Pass**  
Scala.Unit.FifoPushPop: **Pass**  
Scala.Unit.FifoStackFSM: **Pass**  
Scala.Unit.FixPtInOutArg: **Pass**  
Scala.Unit.FixPtMem: **Pass**  
Scala.Unit.FloatBasics: **Pass**  
Scala.Unit.IndirectLoad: **Pass**  
Scala.Unit.InOutArg: **Pass**  
Scala.Unit.LaneMaskPar: **Pass**  
Scala.Unit.LUTTest: **Pass**  
Scala.Unit.MaskedWrite: **Pass**  
Scala.Unit.Memcpy2D: **Pass**  
Scala.Unit.MemTest1D: **Pass**  
Scala.Unit.MemTest2D: **Pass**  
Scala.Unit.MixedIOTest: **Pass**  
Scala.Unit.MultiplexedWriteTest: **Pass**  
Scala.Unit.MultiWriteBuffer: **Pass**  
Scala.Unit.Niter: **Pass**  
Scala.Unit.OHM: **Pass**  
Scala.Unit.PageBoundaryTest: **Pass**  
Scala.Unit.ParFifoLoad: **Pass**  
Scala.Unit.RetimedFifoBranch: **Pass**  
Scala.Unit.SequentialWrites: **Pass**  
Scala.Unit.SimpleFold: **Pass**  
Scala.Unit.SimpleMemReduce: **Pass**  
Scala.Unit.SimpleReduce: **Pass**  
Scala.Unit.SimpleSequential: **Pass**  
Scala.Unit.SimpleTileLoadStore: **Pass**  
Scala.Unit.SpecialMath: **Pass**  
Scala.Unit.SSV1D: **Pass**  
Scala.Unit.SSV2D: **Pass**  
Scala.Unit.StackLoadStore: **Pass**  
Scala.Unit.StridedLoad: **Pass**  
Scala.Unit.Tensor3D: **Pass**  
Scala.Unit.Tensor4D: **Pass**  
Scala.Unit.Tensor5D: **Pass**  
Scala.Unit.UnalignedFifoLoad: **Pass**  
Scala.Unit.UnalignedLd: **Pass**  
Scala.Unit.UniqueParallelLoad: **Pass**  

### Dense

Scala.Dense.AES: **Pass**  
Scala.Dense.BasicBLAS: **Pass**  
Scala.Dense.BTC: **Pass**  
Scala.Dense.Convolution_FPGA: **Pass**  
Scala.Dense.Convolutions: **Pass**  
Scala.Dense.Differentiator: **Pass**  
Scala.Dense.DotProduct: **Pass**  
Scala.Dense.EdgeDetector: **Pass**  
Scala.Dense.FFT_Strided: **Pass**  
Scala.Dense.FFT_Transpose: **Pass**  
Scala.Dense.GDA: **Pass**  
Scala.Dense.GEMM_Blocked: **Pass**  
Scala.Dense.GEMM_NCubed: **Pass**  
Scala.Dense.Gibbs_Ising2D: **Pass**  
Scala.Dense.JPEG_Decompress: **Pass**  
Scala.Dense.JPEG_Markers: **Pass**  
Scala.Dense.Kmeans: **Pass**  
Scala.Dense.KMP: **Pass**  
Scala.Dense.MatMult_inner: **Pass**  
Scala.Dense.MatMult_outer: **Pass**  
Scala.Dense.MD_Grid: **Pass**  
Scala.Dense.MD_KNN: **Pass**  
Scala.Dense.NW: **Pass**  
Scala.Dense.OuterProduct: **Pass**  
Scala.Dense.SGD_minibatch: **Pass**  
Scala.Dense.SGD: **Pass**  
Scala.Dense.SHA1: **Pass**  
Scala.Dense.SimpleRowStridedConv: **Pass**  
Scala.Dense.Sobel: **Pass**  
Scala.Dense.Sort_Merge: **Pass**  
Scala.Dense.Sort_Radix: **Pass**  
Scala.Dense.Stencil2D: **Pass**  
Scala.Dense.Stencil3D: **Pass**  
Scala.Dense.SW: **Pass**  
Scala.Dense.SYRK_col: **Pass**  
Scala.Dense.TPCHQ6: **Pass**  
Scala.Dense.TRSM: **Pass**  
Scala.Dense.Viterbi: **Pass**  

### Sparse

Scala.Sparse.BFS_Bulk: **Pass**  
Scala.Sparse.BFS_Queue: **Pass**  
Scala.Sparse.GatherStore: **Pass**  
Scala.Sparse.PageRank_Bulk: **Pass**  
Scala.Sparse.PageRank: **Pass**  
Scala.Sparse.ScatterGather: **Pass**  
Scala.Sparse.SPMV_CRS: **Pass**  
Scala.Sparse.SPMV_ELL: **Pass**  

### Fixme

Scala.Fixme.Backprop: Fail [Validation]  
↳&nbsp;&nbsp;Cause: Application reported that it did not pass validation.  
Scala.Fixme.SPMV_DumbPack: **Pass**  


***



## [Performance Results](https://docs.google.com/spreadsheets/d/18lj4_mBza_908JU0K2II8d6jPhV57KktGaI27h_R1-s) 


# Pass Comments:


# Commits


Spatial commit
```
commit 755e3b80aba22d6b1677eaa0209a478d4fb6f1ad
Merge: 90e11c6 b57ee51
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Feb 10 09:12:32 2018 -0800

    Merge remote-tracking branch 'origin/develop' into retime

commit b57ee5142739832a38590b81f654eb3f3ba1c807
Merge: d839c5c 2cecbf6
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Sat Feb 10 09:12:01 2018 -0800

    develop automerge

commit 2cecbf6ff12066e831e5c622fbf3fd07c3708aeb
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 9 20:12:23 2018 -0800

    update argon too

M	argon

commit 76ccdaa36ce9b3ae91f4866926c2d8f345a3798d
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 9 20:12:09 2018 -0800

    fix zcu to the best of my ability and start support for unaligned stores

M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FIFOWidthConvert.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Fringe.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeBundles.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala
M	spatial/core/resources/chiselgen/template-level/fringeVCS/DRAM.h
M	spatial/core/resources/chiselgen/template-level/fringeVCS/Top-harness.sv
M	spatial/core/resources/chiselgen/template-level/fringeZynq/build/bdproject.tcl
M	spatial/core/resources/cppgen/fringeZCU/FringeContextZCU.h
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenDRAM.scala
M	utilities/synth_regression.sh

commit d839c5cdeb420e1df83126f7903a615e51e450ad
Author: Matthew Vilim <mvilim@stanford.edu>
Date:   Tue Jan 30 14:42:29 2018 -0800

    retime Fringe

M	spatial/core/resources/chiselgen/template-level/fringeHW/Counter.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/Depulser.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FF.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FIFOArbiter.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FIFOCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MAGCore.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/MuxN.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/UpDownCtr.scala
M	spatial/core/resources/chiselgen/template-level/templates/SRAM.scala
M	spatial/core/resources/chiselgen/template-level/templates/Utils.scala
M	spatial/core/src/spatial/codegen/chiselgen/ChiselGenSRAM.scala

commit 20a19c4a0c6d585970bc762dbdd4d18701e4305a
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Thu Feb 8 11:39:55 2018 -0800

    fix viterbi segfault on zynq

M	spatial/core/resources/cppgen/fringeZynq/FringeContextZynq.h

commit bcce1e574aa03930bc9f6657b75d4c0c2f238caa
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Feb 6 23:02:57 2018 -0800

    change # cores for synth regression, split zcu into its own sw

M	argon
M	spatial/core/resources/chiselgen/app-level/Top.scala
M	spatial/core/resources/chiselgen/app-level/scripts/zcu.mk
M	spatial/core/resources/chiselgen/template-level/fringeHW/AXI4LiteToRFBridge.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/FringeZynq.scala
M	spatial/core/resources/chiselgen/template-level/fringeHW/RegFile.scala
M	spatial/core/resources/cppgen/fringeZCU/FringeContextZCU.h
M	spatial/core/resources/cppgen/fringeZCU/ZCUAddressMap.h
M	spatial/core/resources/cppgen/fringeZCU/ZCUUtils.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/bspconfig.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/diskio.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/ff.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/ffconf.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/integer.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/libxil.a
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/pm_api_sys.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/pm_apu.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/pm_callbacks.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/pm_cfg_obj.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/pm_client.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/pm_common.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/pm_defs.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/psu_init.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/sleep.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/vectors.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xbasic_types.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xcanps.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xcanps_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xcoresightpsdcc.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xcpu_cortexa53.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xcsudma.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xcsudma_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xddr_xmpu0_cfg.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xddr_xmpu1_cfg.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xddr_xmpu2_cfg.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xddr_xmpu3_cfg.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xddr_xmpu4_cfg.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xddr_xmpu5_cfg.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xddrcpsu.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xdebug.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xemacps.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xemacps_bd.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xemacps_bdring.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xemacps_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xenv.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xenv_standalone.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfpd_slcr.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfpd_slcr_secure.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfpd_xmpu_cfg.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfpd_xmpu_sink.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_authentication.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_board.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_bs.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_config.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_csu_dma.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_debug.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_dfu_util.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_error.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_hooks.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_image_header.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_main.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_misc.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_misc_drivers.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_plpartition_valid.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_qspi.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xfsbl_usb.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xgpiops.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xgpiops_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xiicps.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xiicps_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_assert.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_cache.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_cache_vxworks.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_errata.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_exception.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_hal.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_io.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_macroback.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_mem.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_mmu.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_printf.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_smc.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_testcache.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_testio.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_testmem.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xil_types.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xiou_secure_slcr.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xiou_slcr.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xipipsu.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xipipsu_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xlpd_slcr.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xlpd_slcr_secure.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xlpd_xppu.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xlpd_xppu_sink.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xocm_xmpu_cfg.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xparameters.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xparameters_ps.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xplatform_info.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xpseudo_asm.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xpseudo_asm_gcc.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xqspipsu.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xqspipsu_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xreg_cortexa53.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xrtcpsu.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xrtcpsu_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xscugic.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xscugic_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xsdps.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xsdps_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xsecure.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xsecure_aes.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xsecure_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xsecure_rsa.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xsecure_sha.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xsecure_sha2.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xstatus.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xsysmonpsu.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xsysmonpsu_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xtime_l.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xttcps.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xttcps_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xuartps.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xuartps_hw.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xwdtps.h
A	spatial/core/resources/cppgen/fringeZCU/xil_libs/xwdtps_hw.h
M	spatial/core/resources/files_list
M	utilities/synth_regression.sh
```

Argon commit
```
commit 8f3add17239dd109edaa56d3f0b85e6a8228c712
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Fri Feb 9 20:10:48 2018 -0800

    update w width

M	core/src/argon/codegen/chiselgen/ChiselFileGen.scala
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
commit 482cf7e8d89c3a9fac3de93eb698e0f1246a1ff0
Author: Matthew Feldman <mattfel@stanford.edu>
Date:   Tue Jan 30 15:55:41 2018 -0800

    multiplexed lb testing

M	src/UnitTests.scala
```

# Test summary



Creation Time- 2018-02-10_09-14-18 | Status- debug | Type- scala | tests- all | User- mattfel | Origin- london | Destination- tucson | Branch- pre-master | Spatial- 755e3 | Argon- 8f3ad | Virtualized- 1a5ad | Spatial-apps- 482cf
