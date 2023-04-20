For YAKL current main branch testing status, please see the CDash:

https://my.cdash.org/index.php?project=YAKL

* The AMD AOCC 3.2 compiler has a bug in the `yakl::intrinsics::matinv` routine for `FSArray` objects when the optimization is higher than `-O1`. Please use AMD AOCC 4.0 or newer when using this routine, or use `-O1` optimizations or lower when using AOCC3.2 with this routine.
* When using the `nvhpc` compiler suite with `YAKL_ARCH="CUDA"`, please set the `YAKL_CUDA_FLAGS` CMake variable to flags that are valid for `nvc++` (e.g., `-gpu=cc86`) rather than flags that are valid for `nvcc` (e.g., `-arch sm_86`). YAKL detects the `CMAKE_CXX_COMPILER` ID, and if it is `NVHPC` or `PGI`, it compiles the CUDA code with that compiler rather than `nvcc`.