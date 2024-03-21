# YAKL (Yet Another Kernel Launcher)
## A Simple C++ Framework for Performance Portability and Fortran Code Porting
Author: Matt Norman (Oak Ridge National Laboratory) - [mrnorman.github.io](https://mrnorman.github.io)

## Contributors
* Matt Norman (Oak Ridge National Laboratory)
* Abhishek Bagusetty (Argonne National Laboratory)
* Isaac Lyngaas (Oak Ridge National Laboratory)
* Sarat Sreepathi (Oak Ridge National Laboratory)
* Mark Berrill (Oak Ridge National Laboratory)
* Pierre Kestener (Institut de Recherche sur les lois Fondamentales de l'Univers)


## [Full YAKL API documentation](https://mrnorman.github.io/yakl_api/html/index.html)

## [Known issues](https://github.com/mrnorman/YAKL/wiki/Known-Issues)

## CDash: https://my.cdash.org/index.php?project=YAKL

## Example YAKL Usage
For a self-contained example of how to use YAKL, please checkout the `cpp/` folder of the miniWeather repo
* https://github.com/mrnorman/miniWeather
* Particularly [miniWeather/cpp/miniWeather_mpi_parallelfor.cpp](https://github.com/mrnorman/miniWeather/blob/main/cpp/miniWeather_mpi_parallelfor.cpp)

## YAKL Documentation:
* [Introduction and Overview](https://github.com/mrnorman/YAKL/wiki/Introduction-and-Overview)
* [Using and Compiling with YAKL](https://github.com/mrnorman/YAKL/wiki/Using-and-Compiling-with-YAKL)
* [Common Issues and Errors](https://github.com/mrnorman/YAKL/wiki/Common-Issues-and-Errors)
* [`parallel_for`, `Bounds`, C-style and Fortran-style, `YAKL_INLINE`, `YAKL_LAMBDA`, `fence()`](https://github.com/mrnorman/YAKL/wiki/parallel_for-and-Bounds-(C-and-Fortran-Styles),-and-synchronization)
* [`Array` Multi-Dimensional Dynamically-Allocated Arrays, C-style and Fortran-style, Shallow and Deep Copy, Deallocation, Reshaping, Host / Device Management, Slicing, `const` Data Types, Index Checking](https://github.com/mrnorman/YAKL/wiki/Multi-Dimensional-Dynamically-Allocated-Arrays)
* [`SArray` and `FSArray` Statically-sized Arrays, C-style and Fortran-style, ](https://github.com/mrnorman/YAKL/wiki/Multi-Dimensional-Statically-Sized-Arrays)
* [Parallel Reductions (`minval`, `maxval`, `sum`, and `product`)](https://github.com/mrnorman/YAKL/wiki/Parallel-Reductions)
* [Atomics (`atomicAdd`, `atomicMin`, `atomicMax`)](https://github.com/mrnorman/YAKL/wiki/Atomics)
* [Using Multiple GPUs with YAKL](https://github.com/mrnorman/YAKL/wiki/Using-Multiple-GPUs-with-YAKL)
* [Scalar Live-Out](https://github.com/mrnorman/YAKL/wiki/ScalarLiveOut)
* [YAKL's Fortran Intrinsics Library](https://github.com/mrnorman/YAKL/wiki/Limited-Fortran-Intrinsics-Library)
* [`YAKL_INLINE` and Calling Class Methods from Kernels](https://github.com/mrnorman/YAKL/wiki/YAKL_INLINE-and-Calling-Class-Methods-from-Kernels)
* [`YAKL_SCOPE` and lambda captures from non-local scope](https://github.com/mrnorman/YAKL/wiki/YAKL_SCOPE)
* [`const` Correctness and `intent(in/out/inout)`](https://github.com/mrnorman/YAKL/wiki/Const-correctness-in-YAKL---intent(in),-intent(inout))
* [Fortran - C++ Interoperability with YAKL](https://github.com/mrnorman/YAKL/wiki/Fortran-and-C-Plus-Plus-Interoperability-with-YAKL)
* [`Gator`: YAKL's pool allocator](https://github.com/mrnorman/YAKL/wiki/Pool-Allocator)
* [YAKL Timers](https://github.com/mrnorman/YAKL/wiki/YAKL-Timers)
* [Using Multiple Streams in YAKL](https://github.com/mrnorman/YAKL/wiki/Using-Multiple-Streams)
* [Thread-Private Data](https://github.com/mrnorman/YAKL/wiki/Thread-Private-Data)
* [YAKL FFTs](https://github.com/mrnorman/YAKL/wiki/YAKL-FFTs)
* [Asynchronicity in YAKL](https://github.com/mrnorman/YAKL/wiki/Asynchronicity-in-YAKL)
* [Floating point determinism / bitwise reproducibility with YAKL](https://github.com/mrnorman/YAKL/wiki/Floating-point-determinism---bitwise-reproducibility)
* [Hierarchical Parallelism](https://github.com/mrnorman/YAKL/wiki/Hierarchical-Parallelism)
* [Improving Readability with `typedef`, `using`, and `auto`](https://github.com/mrnorman/YAKL/wiki/Readability-with-%22auto%22,-%22typedef%22,-and-%22using%22)
* [The ArrayIR class and YAKL Interoperation with Kokkos and other portability libraries](https://github.com/mrnorman/YAKL/wiki/The-ArrayIR-class-and-YAKL-Interoperation-with-Kokkos-and-other-portability-libraries)
* [Moving Data Between Host and Device Memory](https://github.com/mrnorman/YAKL/wiki/Moving-Data-Between-Host-and-Device-Memory)
* [Can I Use Runtime-Sized Arrays on the Stack Inside Kernels?](https://github.com/mrnorman/YAKL/wiki/Can-I-use-runtime-sized-stack-arrays-inside-kernels%3F)
* [YAKL Debugging Tips](https://github.com/mrnorman/YAKL/wiki/YAKL-Debugging-Tips)
* [How To Investigate a Suspected Device Memory Leak](https://github.com/mrnorman/YAKL/wiki/How-To-Investigate-Memory-Leaks)
* [More Information About YAKL's Multi-Dimensional `Array` Classes](https://github.com/mrnorman/YAKL/wiki/YAKL-Multi-Dimensional-Array-Classes)
* [How Do I Hide Host Code from the Device Compiler Pass?](https://github.com/mrnorman/YAKL/wiki/How-do-I-shield-host-code-from-the-device-compiler%3F)

### Other Articles
* [C++ Portability for OpenACC and OpenMP Folks](https://github.com/mrnorman/YAKL/wiki/CPlusPlus-Performance-Portability-For-OpenACC-and-OpenMP-Folks)