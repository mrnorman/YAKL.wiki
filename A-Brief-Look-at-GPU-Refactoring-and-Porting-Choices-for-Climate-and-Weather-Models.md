## 1. To push looping down the callstack or not?

Most existing physics packages and many dynamics packages are structured so that a loop over columns wraps around a number of subroutine calls, e.g.:

```Fortran
do icol = 1 , ncol
  call microphysics(rho_d(:,icol),temp(:,icol),rho_v(:,icol),...)
  call gravity_wave_drag(...)
  call radiation(...)
  ! ...
enddo
! ...
subroutine microphysics(rho_d,temp,rho_v,...)
  real(rp), intent(in   ) :: rho_d(nlev)
  real(rp), intent(inout) :: temp(nlev), rho_v(nlev), ...
  do ilev = 1 , nlev
    ! ...
  enddo
endsubroutine
```

There are a number of potential issues with this that will be discussed in the next section. It creates one giant kernel that may suffer register spillage, may have performance issues with arbitrary `nlev`, and may be quite hard to debug and profile. To improve this behavior, you can "push the looping down the callstack", resulting in the following:

```Fortran
call microphysics(rho_d,temp,rho_v,...)
call gravity_wave_drag(...)
call radiation(...)
! ...
subroutine microphysics(rho_d,temp,rho_v,...)
  real(rp), intent(in   ) :: rho_d(nlev,ncol)
  real(rp), intent(inout) :: temp(nlev,ncol), rho_v(nlev,ncol), ...
  do icol = 1 , ncol
    do ilev = 1 , nlev
      ! ...
    enddo
  enddo
endsubroutine
```

Once the looping is pushed down the callstack:
* You can split the work into as many or as few kernels as you wish.
* You are no longer at the mercy of the number of vertical levels having to be a GPU-friendly number (e.g., multiple of 32) because you can collapse the parallelism into a single dimension.
* You can control register spillage by fissioning kernels however you wish.
* You can easily debug and profile, determining which section of code is failing or performing poorly
* You can isolate vertically dependent work (loop carried dependencies) and handle it separately from other kernels

### 1.1 It's a massive effort

There are some potential advantages to pushing looping down the callstack, *but*, it is a lot of effort.
* You have to promote all variables inside subroutines (parameters and most internal variables) to include an extra `ncol` dimension. This is by far the most labor-intensive operation.
* It can be done incrementally, but you need a solid and fast-running testing framework to catch bugs.
* This can increase local memory requirements since temporary arrays dimensioned as `nlev` are now dimensioned as `nlev x ncol`.

### 1.2 What about CPU caching?

One potential issue with this approach on CPUs is that you may overflow cache where you might have fit in cache before.

### 1.3 Mitigations for CPU caching

The mitigation for this is to allow the user to pass as many or few columns as they wish into the physics routines in a flexible way. The code is very similar to pushing all looping down the callstack. This way, on CPUs, you can pass few columns down, and on GPUs, you can pass many columns down. 

## 2. One big kernel, or many small kernels?

### 2.1 Pros and Cons of Hierarchical Parallelism

### 2.2 Register pressure

### 2.3 Launch Latencies

### 2.4 Debugging and Profiling

## 3. Fortran + "X" or Portable C++?

### 3.1 Different C++ libraries

### 3.2 Ability to handle complex data structures

### 3.3 Array indexing safety

### 3.4 Allocating frequently during runtime and pool allocation

### 3.5 C++ subtleties

### 3.6 Fortran directives compiler support

### 3.7 In-language parallelism (e.g., "do concurrent")

#### 3.7.1 Unified Memory Pros and Cons

#### 3.7.2 Asynchronous Execution and Launch Latencies

## 4. Expose Vertical Looping or not?

### 4.1 Throughput requirements and strong scaling 

### 4.2 Encountering and handling loop-caried dependencies

