# The Kernel Approach

Performance portability is a bit of a unicorn in the real world. We all want something that works optimally on all architectures with a single source, but in the real world, we have to make compromises. The goal should be to find the route with the fewest limitations. When it comes to portability, the "kernel" model has a lot of advantages. This is the model used in Nvidia's CUDA language.

The gist of the kernel approach is to give the following information:
1. A kernel that performs the work of a single thread
2. The number of threads to run

You basically just say, "Here's what I want to do for a given thread, and here's how many threads I have." With this information, a compiler and / or library can then launch those threads in whatever manner it wants. If you're on the CPU, you can wrap the kernel in a simple for loop. If you're on the GPU you can launch it as a GPU kernel, splitting the parallelism both within and between the GPU's vector units. If you're on the Intel MIC, you can tile the parallelism for caching.

As far as I can tell, this is the most portable approach we currently have for **general** computations. You can, of course, use tuned libraries for specific computations and create Domain Specific Languages for slightly less specific cases. But this approach allows you to define the "kernel" however you want.

# How To Express a Kernel in C++

To launch a kernel in the context of its expressed parallelism in multiple ways, you must be able to **pass** the kernel as a function parameter. In C++, this means it needs to be a class object. It's true that you can pass functions in C and C++, but that's an unsafe and perhaps less performant thing to do. There is no type checking for function pointers, for instance, and usually a C++ compiler can inline the kernel's function when it's a class object.

So, you're passing a class object that "does something". That essentially means a class method (a class function). The launcher you're passing your kernel to needs to know what function to call. While you could just agree on a common function name for all of your kernel class objects to use, a more convenient thing to do is to simply overload the parentheses, `()`, operator. The benefit of this is that when you use the parentheses operator on the class object, it **looks** just like a function call. A C++ class that overloads the parentheses operator is called a "[functor](https://www.geeksforgeeks.org/functors-in-cpp/)". An example of a functor that adds two arrays, `a` and `b`, and stores the result in `c` is below:

```C++
class AddKernel {
float *a, *b, *c;
public:
  addKernel(float *aIn, float *bIn, float *cIn) {
    a = aIn;
    b = bIn;
    c = cIn;
  }
  void operator() (int const i) {
    c(i) = a(i) + b(i);
  }
};
```

Notice that the `operator()` function takes a single parameter: the thread ID. You would then pass an instance of this class to a launcher that would run it with something like the following on the CPU in serial:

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

# GPU Limitations and the Pains They Cause

Everything is fine when you're running on the CPU, but things get uglier when you try to run on the GPU. The crux of the problem is that you have two separate memory address spaces: (1) main memory and (2) GPU memory. Pointers in CPU memory are not valid on the GPU, and vice versa. So, if you create an object on the CPU and then try to use it on the GPU, you'll get an invalid memory address error. Because of this, we have to introduce something new that works on single and multiple memory address spaces. 

## Shallow Copy Arrays

This, to me, is the crux of getting things working in a generic kernel launching approach in C++. If you want things to work on the GPU, and you cannot address an object created on the CPU, then you need to **copy** the object to the GPU. To accommodate this, it's easiest to create your own Array class, preferably a multi-dimensional Array class since most science uses arrays with multiple dimensions. This Array class needs Array metadata that is stored in simple compile-time known arrays (not pointers). Only the Array class's __data__ should be a pointer that is allocated. If you want to use this Array on the GPU, allocate it with `cudaMalloc()`. If you want to use it on the CPU, just use `malloc()`. If you want to use it on both without having to copy explicitly, use `cudaMallocManaged()`.

In this copy, you have to explicitly override the class's "move and copy constructors" to copy the metadata explicitly but simply move the data pointer itself. However, you must be careful to only allow the last used copy of the object to deallocate that data pointer. This can be done either by keeping track of a reference count shared by all objects or by keeping track of the original object's pointer.
