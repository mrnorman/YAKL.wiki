```C++
// All YAKL Array classes have the following template parameters
// Default memory space depends on whether YAKL_ARCH is defined or not
// Default style is always C-style
template <class T, int rank, int myMem=memDefault, int myStyle=stylec>

// C-style Arrays
Array();
Array(const char *label, int d0 [, int d1,...]); // Owned Array object (reference counted)
Array(const char *label, T *data, int d0 [, int d1,...]); // Non-owned Array object (not ref counted)

// Fortran-style Arrays
Array(const char *label, int d0 [, int d1,...]); // Owned Array object (reference counted)
Array(const char *label, std::vector d0 [, std::vector d1,...]); // Owned Array object (reference counted)
Array(const char *label, T *data, std::vector d0 [, std::vector d1,...]); // Owned Array object (reference counted)

// Fortran-style Arrays with non-1 lower bounds typically use initializer lists
// real(8) :: arr(-1:nx+2)
Array<double,1,memDevice,styleFortran>("arr",{-1,nx+2});
```

# `Array`
YAKL's multi-dimensional `Array` class provides a convenient way to manage multi-dimensional data (up to 8 dimensions). `memDevice` `Array` objects support any C++ type that is `std::is_arithmetic<T>`. `memHost` `Array` objects support any type, since a constructor can be called on the host. `Array` objects come in C-style or Fortran-style. `Array` objects can be "owned" (meaning allocation and free is managed by the `Array` object, and references are counted); or they can be "non-owned", meaning no allocation, free, or reference counting is handled by the `Array` object. Reference counting means keeping track of how many `Array` objects are aliasing the same data pointer, to avoid deallocating the data while it's still being used.

## Shallow and Deep Copy
YAKL `Array` objects use what is called "shallow copy" by default. What this means is that the copy and move constructors / assignment operators only copy the metadata of the Array and the pointer address, **not** the data itself. To copy the data itself is called a "deep copy". Therefore, you can performantly pass `Array` objects by value because only a small amount of data is actually copied.
```C++
Array<float,2,memDevice,styleC> a, b, c, d;
// This allocates an owned Array object "a"
a = Array<float,2,memDevice,styleC>("a",100);
yakl::memset(a,0.f);
// This causes b to share the data pointer of A, and it's *very cheap* to perform
b = a; // This is cheap
// The reference counter shared by a and b is now "2"
// Also note that b's label is "a" because a's metadata was copied over
// Because b shared a's data pointer, the following changes a's data as well
memset(b,1.f);
std::cout << a; // this will print all "1"s

// This creates a non-owned Array object that uses the data pointer from a and b
c = Array<float,2,memDevice,styleC>("c",b.data(),100); // This is cheap
// Note that c is *not* reference counted, and no metadata is copied into c.
// Therefore, if you said c is 101 elements, you'll get a memory error
// Also, if you deallocate a's and b's shared data pointer while still using c,
//    you'll get a memory error.
// non-owned constructors should be used with significant caution.
// Frankly, they should only be used when converting another language's / framework's
// contiguous data into a YAKL Array object (e.g., from Fortran or Kokkos).

memset(c,2.f);
std::cout << a; // This will be all 2's
std::cout << b; // This will be all 2's

memset(b,3.f);
std::cout << c; // This will be all 3's

// d is its own separate Array object of size 100
// It does not share the data pointer of a, b, and c
d = Array<float,2,memDevice,styleC>("d",100);
// Copy the data from the pointer shared by a, b, and c to d's pointer
c.deep_copy_to(d); // This is expensive
// d has a separate data pointer from a, b, and c.
// Therefore, changes to a, b, and c do not affect d and vice versa

memset(d,4.f);
std::cout << d; // This will be all 4's
std::cout << a; // This will be all 3's

// This creates e as an Array<float,1,memDevice,styleC> object of size 100,
// and it deep copies d's data to e's data pointer
auto e = d.createDeviceCopy(); // This is expensive

memset(e,5.f);
std::cout << e; // This will be all 5's
std::cout << d; // This will be all 4's
std::cout << b; // This will be all 3's
```

## How do I deallocate an Array object?

## In what circumstances can memory leaks happen?




