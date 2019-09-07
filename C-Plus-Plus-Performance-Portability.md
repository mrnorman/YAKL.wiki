# The Kernel Approach

Performance portability is a bit of a unicorn in the real world. We all want something that works optimally on all architectures with a single source, but in the real world, we have to make compromises. The goal should be to find the route with the fewest limitations. When it comes to portability, the "kernel" model has a lot of advantages. This is the model used in Nvidia's CUDA language.

The gist of the kernel approach is to give the following information:
1. A kernel that performs the work of a single thread
2. The number of threads to run

You basically just say, "Here's what I want to do for a given thread, and here's how many threads I have." With this information, a compiler and / or library can then launch those threads in whatever manner it wants. If you're on the CPU, you can wrap the kernel in a simple for loop. If you're on the GPU you can launch it as a GPU kernel, splitting the parallelism both within and between the GPU's vector units. If you're on the Intel MIC, you can tile the parallelism for caching.

As far as I can tell, this is the most portable approach we currently have for **general** computations. You can, of course, use tuned libraries for specific computations and create Domain Specific Languages for slightly less specific cases. But this approach allows you to define the "kernel" however you want for truly generic computations.

A well-coded directives-based approach like OpenACC or OpenMP offload will do this anyway, only the kernel is code inside a set of tightly nested loops, and the number of threads are the product of the loop dimensions. In the C++ kernel-based approach, though, you can explicitly launch the kernel code on different backends yourself rather than having to rely on the compiler to do the right thing or waiting on them to implement the specific backend you want. Also, compared to Fortran compilers, C++ compilers do a much better job of function inlining, making it easier to write modular code and perform many nested function calls in a kernel. 

# How To Express a Kernel in C++

To launch a kernel in the context of its expressed parallelism in multiple ways, you must be able to **pass** the kernel as a function parameter. In C++, this means it needs to be a class object. It's true that you can pass functions in C and C++, but that's an unsafe and perhaps less performant thing to do. There is no type checking for function pointers, for instance, and usually a C++ compiler can inline the kernel's function when it's a class object.

So, you're passing a class object that "does something". That essentially means a class method (a class function). The launcher you're passing your kernel to needs to know what function to call. While you could just agree on a common function name for all of your kernel class objects to use, a more convenient thing to do is to simply overload the parentheses, `()`, operator. The benefit of this is that when you use the parentheses operator on the class object, it **looks** just like a function call. A C++ class that overloads the parentheses operator is called a "[functor](https://www.geeksforgeeks.org/functors-in-cpp/)". An example of a functor that adds two arrays, `a` and `b`, and stores the result in `c` is below:

```C++
class AddKernel {
float *a, *b, *c;
public:
  AddKernel(float *aIn, float *bIn, float *cIn) {
    a = aIn;
    b = bIn;
    c = cIn;
  }
  void operator() (int const i) {
    c(i) = a(i) + b(i);
  }
};
```

For those less familiar with C++, the function with no return type and the same name as the class is called the "constructor", and in this case, it just initializes the pointers so the `operator()` function can operate on them. Notice that the `operator()` function takes a single parameter: the thread ID. You would then pass an instance of this class to a launcher that would run it with something like the following on the CPU in serial:

```C++
function launcher(int nThreads, AddKernel kernel) {
  for (int i=0; i<nThreads; i++) {
    kernel(i);
  }
}
```

Running this kernel on the GPU would look more like:

```C++
__global__ void cudaKernel(ulong const nThreads, AddKernel kernel) {
  int i = blockIdx.x*blockDim.x + threadIdx.x;
  if (i < nThreads) {
    f( i );
  }
}
int const vectorSize = 128;
function launcher(int nThreads, AddKernel kernel) {
  cudaKernel <<< (nIter-1)/vectorSize+1 , vectorSize >>> ( nThreads , kernel );
}
```

The point is that we can take this kernel in the form of a functor and run it on multiple backends pretty easily. This is the gist of C++ performance portability. From here, it's all improvements and more convenient syntax.

# C++ "Lambda"s

When your functor works on a lot of variables, it can be a real pain to have to explicitly create functors for every single operator. That's a lot of wasted lines of code. Enter the C++ "[Lambda](https://en.cppreference.com/w/cpp/language/lambda)." A Lambda is a convenient way to create a functor without all of the tedium. The real benefit of a Lambda is the "capture" clause, which automatically defines and initializes variables in the functor for you. All Lambdas are by definition "anonymous" functors because the classes are never actually named since they're only used once. As an example, the kernel you saw before could be expressed as the following as a Lambda:

```C++
float *a, *b, *c;
// Allocate a, b, and c
auto myKernel = [a,b,c] (int i) { c[i] = a[i] + b[i]; };
```

The `auto` keyword, by the way, is just a convenience, where the compiler will assign the type based on compile-time deduction. 

That's one line of code instead of twelve for this simple case. It becomes more drastic the more variables you use in the capture clause. Lambdas are also nice because they allow you to keep the kernel's code within the context it was originally in, grabbing variables from that context and creating a functor on the fly. If you have five successive kernels (i.e., five separate loops) in a given function, they can all __stay__ in that function together like they originally were. This often makes the code easier to read and follow.

# Templating

To be honest, I'm not a fan of "meta"-templating because eventually the code becomes too hard to follow. But judicious use of single-level or at most two-level templating can be quite nice. A C++ template allows the compiler to generate a function on the fly based on how it is called. The example launchers above are not very useful because they only work with __one__ kernel. We can change them to use templates to then work with __any__ kernel functor as follows:

```C++
template <class F> void parallel_for( int const nIter , F f ) { 
  for (int i=0; i<nIter; i++) {
    f(i);
  }
}
```

When you call parallel_for with the AddKernel functor, the compiler will generate a version of this function with that object type. When you next call it with another functor (say from a Lambda), the compiler will generate yet another version. It's a convenience that allows you to write the launcher code only once for any kernel.

# An Example

Consider the following CPU code:

```C++
inline void applyTendencies(realArr &state2, real const c0, realArr const &state0,
                                             real const c1, realArr const &state1,
                                             real const ct, realArr const &tend,
                                             Domain const &dom) {
  for (int l=0; l<numState; l++) {
    for (int k=0; k<dom.nz; k++) {
      for (int j=0; j<dom.ny; j++) {
        for (int i=0; i<dom.nx; i++) {
          state2(l,hs+k,hs+j,hs+i) = c0 * state0(l,hs+k,hs+j,hs+i) +
                                     c1 * state1(l,hs+k,hs+j,hs+i) +
                                     ct * dom.dt * tend(l,k,j,i);
        }
      }
    }
  }
}
```

Once this is transformed into a Lambda-based kernel launcher using the YAKL library, this code becomes:

```C++
inline void applyTendencies(realArr &state2, real const c0, realArr const &state0,
                                             real const c1, realArr const &state1,
                                             real const ct, realArr const &tend,
                                             Domain const &dom) {
  // for (int l=0; l<numState; l++) {
  //   for (int k=0; k<dom.nz; k++) {
  //     for (int j=0; j<dom.ny; j++) {
  //       for (int i=0; i<dom.nx; i++) {
  yakl::parallel_for( numState*dom.nz*dom.ny*dom.nx , YAKL_LAMBDA (int iGlob) {
    int l, k, j, i;
    unpackIndices(iGlob,numState,dom.nz,dom.ny,dom.nx,l,k,j,i);
    state2(l,hs+k,hs+j,hs+i) = c0 * state0(l,hs+k,hs+j,hs+i) +
                               c1 * state1(l,hs+k,hs+j,hs+i) +
                               ct * dom.dt * tend(l,k,j,i);
  }); 
}
```

I like to leave the `for` loops commented to better describe what's going on in the kernel launch. This code works both on the CPU and the GPU with a single source, and yes, it shamelessly copies the Kokkos syntax with the exception of the index unpacking for tightly nested loops.

# GPU Limitations and the Pains They Cause

This point on is going to get a little more into the weeds. From a user's perspective, the most important thing to get from this section is that when running on the GPU, you cannot use just any class in your functors and Lambdas. You need to use an array / data class provided to you by the C++ library you're using (Kokkos, Raja, YAKL, etc.) unless you know what you're doing.

Everything is fine when you're running on the CPU, but things get uglier when you try to run on the GPU. The crux of the problem is that you have two separate memory address spaces: (1) main memory and (2) GPU memory. Pointers in CPU memory are not valid on the GPU, and vice versa. So, if you create an object on the CPU and then try to use it on the GPU, you'll get an invalid memory address error. Because of this, we have to introduce something new that works on single and multiple memory address spaces. 

## Shallow Copy Arrays

This, to me, is the crux of getting things working in a generic kernel launching approach in C++. If you want things to work on the GPU, and you cannot address an object created on the CPU, then you need to **copy** the object to the GPU. To accommodate this, it's easiest to create your own Array class, preferably a multi-dimensional Array class since most science uses arrays with multiple dimensions. This Array class needs Array metadata that is stored in simple compile-time known arrays (not pointers). Only the Array class's __data__ should be a pointer that is allocated. If you want to use this Array on the GPU, allocate it with `cudaMalloc()`. If you want to use it on the CPU, just use `malloc()`. If you want to use it on both without having to copy explicitly, use `cudaMallocManaged()`.

In this copy, you have to explicitly override the class's "move and copy constructors" to copy the metadata explicitly but simply move the data pointer itself. However, you must be careful to only allow the last used copy of the object to deallocate that data pointer. This can be done either by keeping track of a reference count shared by all objects (more complicated, but always works) or by keeping track of the original object's pointer (simpler, but sometimes fails).

Further, you need to pass these Array classes by **value**, not by **reference**, and you're relying on the cheap and dirty shallow copy for efficiency in the pass by value. If you want to do a so-called "deep" copy, which copies the data from one object to another rather than sharing the same pointer, you'll need to create an explicit routine for this. 

## Function Inlining

If you call a function from a GPU pointer, unless the called function does a *lot* of work over most of the GPU's thread indices, it's not worth the performance hit. In the case of relatively small function calls, you'll want to define that function upon definition rather than waiting so that the compiler can inline it.

## Private Variables

To define private variables that every thread on the GPU has a copy of, you must define an array with a size that is known at compile time because the GPU cannot handle variable length arrays on the stack. It must know the size of the stack frame for any GPU kernel at compile time. On the CPU, most compilers have extensions for putting Variable Length Arrays on the function's stack frame, but this will give a compile-time warning when using `nvcc`. 

## Class Data Members

In C++, the whole point of a class is that the object has its own data to operate on, so it should be no surprise that you will often access your own class data in a GPU kernel. However, again, you cannot access your class's `this` pointer because it is pointing to CPU data. Therefore, when you're creating C++ Lambda kernels to pass to a launcher, you need to avoid using the `this` pointer. While in C++17, you're allowed to create Labmdas that capture the `*this` object by value, this can be very inefficient when you have a lot of data. The best thing to do in this case is to create a local reference in the class function containing the Lambda. An example of doing this with YAKL is below:

```C++
class Exchange {
...
  int nPack;
  real *haloSendBufW_cpu;
  real *haloSendBufE_cpu;
...
  inline void haloPackN_x(Domain const &dom, realArr const &a, int const n) {
    auto &haloSendBufW = this->haloSendBufW;
    auto &haloSendBufE = this->haloSendBufE;
    auto &nPack        = this->nPack       ;
    yakl::parallel_for( n*dom.nz*dom.ny*hs , YAKL_LAMBDA (int iGlob) {
      int v, k, j, ii;
      unpackIndices(iGlob,n,dom.nz,dom.ny,hs,v,k,j,ii);
      int nGlob = dom.nz*dom.ny*hs;
      haloSendBufW(nPack*nGlob+iGlob) = a(v,hs+k,hs+j,hs    +ii);
      haloSendBufE(nPack*nGlob+iGlob) = a(v,hs+k,hs+j,dom.nx+ii);
    });
    nPack = nPack + n;
  }
...
};
```

The lines starting with `auto` are the ones that create the local references that allow this code to work on the GPU. `YAKL_LAMBDA` is a macro that expands to `[=] __host__ __device__` just like the `KOKKOS_LAMBDA` does. The `nvcc` compiler uses this code to create an anonymous C++ functor whose `operator()` method has the `__host__ __device__` attribute, meaning it can be run on either the host or the device.

## Nested Loops

This is true whether you choose a kernel-based approach or a directives-based approach, but often it's not wise to try to assign different loops to different levels of parallelism on the GPU (i.e., within an SM versus among multiple SMs). In a directives-based approach, it's best to collapse the parallelism and let the compiler split it how it wants. For kernel-based approaches, it is the same. It's often best to give the launcher a single index and then split that index into multiple dimensions inside the kernel. An example of this is in the code above using YAKL's index unpacking utility. 
