For YAKL current main branch testing status, please see the CDash:

https://my.cdash.org/index.php?project=YAKL

* The AMD AOCC 3.2 compiler has a bug in the yakl::intrinsics::matinv routine for `FSArray` objects when the optimization is higher than `-O1`. Please use AMD AOCC 4.0 or newer when using this routine, or use `-O1` optimizations or lower when using AOCC3.2 with this routine.
* The IBM xlc++ 16.1.1-10 compiler is not capable of properly compiling C++17 code and will likely not work properly with YAKL. Please use a different vendor for the C++ compiler.
