There are many cases where you will have a `YAKL_INLINE` function with both host and device code. However, you will get compile-time warnings with CUDA and HIP and even errors with SYCL when the device compiler pass sees host code. To avoid this, you need to shield the host code from the device compiler pass.

This is frequent, for instance, in classes that manage allocation, deallocation and optionally reference counting in copy and move constructors. When copying or moving the class on the host and destroying an object of the class, you often increment and decrement a reference counter. Also, you allocate on the host in the constructor and deallocate on the host in the destructor.

To hide allocation, deallocation, and reference counting code from the device compiler, please use the `YAKL_CURRENTLY_ON_HOST()` and `YAKL_CURRENTLY_ON_DEVICE()` macro functions. E.g.,

```C++
template <class T>
class Myclass {
  int num;
  T * data;
public:
  YAKL_INLINE Myclass(int num) {
    #if YAKL_CURRENTLY_ON_HOST()
      cudaMalloc( &data , num*sizeof(T) );
    #endif
  }
  YAKL_INLINE ~Myclass() {
    #if YAKL_CURRENTLY_ON_HOST()
      cudaFree( data );
    #endif
  }
};
```