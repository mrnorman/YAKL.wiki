YAKL contains a limited library of Fortran intrinsic functions. Currently, they include the following:
* **size**: `template <class T> YAKL_INLINE int size(T const &arr)`
  * Valid for `Array`, `SArray`, and `FSArray`
* **size**: `template <class T> YAKL_INLINE int size(T const &arr, int dim)`
  * Valid for `Array`, `SArray`, and `FSArray`
* **shape**: `template <class T> YAKL_INLINE auto shape(T const &arr)`
  * Valid for `Array`, `SArray`, and `FSArray`
  * Returns an `SArray` object when called on a C-style `Array` object or an `SArray` object
  * Returns an `FSArray` object when called on a C-style `Array` object or an `SArray` object
* **lbound**: `template <class T> YAKL_INLINE auto lbound(T const &arr)`
  * Valid for `Array`, `SArray`, and `FSArray`
  * Returns an `SArray` object when called on a C-style `Array` object or an `SArray` object
  * Returns an `FSArray` object when called on a C-style `Array` object or an `SArray` object
* **lbound**: `template <class T> YAKL_INLINE int lbound(T const &arr, int dim)`
  * Valid for `Array`, `SArray`, and `FSArray`
* **ubound**: `template <class T> YAKL_INLINE auto ubound(T const &arr)`
  * Valid for `Array`, `SArray`, and `FSArray`
  * Returns an `SArray` object when called on a C-style `Array` object or an `SArray` object
  * Returns an `FSArray` object when called on a C-style `Array` object or an `SArray` object
* **ubound**: `template <class T> YAKL_INLINE int ubound(T const &arr, int dim)`
  * Valid for `Array`, `SArray`, and `FSArray`
* **allocated**: `template <class T> YAKL_INLINE bool allocated(T const &arr)`
  * Only appropriate for `Array` objects
* **associated**: `template <class T> YAKL_INLINE bool associated(T const &arr)`
  * Only appropriate for `Array` objects
* **epsilon**: `template <class T> YAKL_INLINE T constexpr epsilon(T const &arr)`
  * Valid for `Array`, `SArray`, and `FSArray`
* **tiny**: `template <class T> YAKL_INLINE T constexpr tiny(T const &arr)`
  * Valid for `Array`, `SArray`, and `FSArray`
* **huge**: `template <class T> YAKL_INLINE T constexpr huge(T const &arr)`
  * Valid for `Array`, `SArray`, and `FSArray`
* **sign**: `template <class T> YAKL_INLINE T sign(T val)`
* **mod**: `template <class T> YAKL_INLINE T mod(T a, T b)`
* **merge**: `template <class T> YAKL_INLINE T merge(T t, T f, bool cond)`
* **minval**: `template <class T> YAKL_INLINE T minval(T const &arr)`
  * Valid for `Array`, `SArray`, and `FSArray`
  * For `Array` objects, this invokes a kernel to do a parallel reductio
  * For `SArray` and `FSArray` objects, this is done inline (no kernel invocation) and can be performed inside a kernel or on the host
* **maxval**: `template <class T> YAKL_INLINE T maxval(T const &arr)`
  * Valid for `Array`, `SArray`, and `FSArray`
  * For `Array` objects, this invokes a kernel to do a parallel reductio
  * For `SArray` and `FSArray` objects, this is done inline (no kernel invocation) and can be performed inside a kernel or on the host
* **sum**: `template <class T> YAKL_INLINE T sum(T const &arr)`
  * Valid for `Array`, `SArray`, and `FSArray`
  * For `Array` objects, this invokes a kernel to do a parallel reductio
  * For `SArray` and `FSArray` objects, this is done inline (no kernel invocation) and can be performed inside a kernel or on the host
* **minloc**: `template <class T> YAKL_INLINE T minloc(T const &arr)`
  * Currently only valid for `SArray` and `FSArray` objects and can be called inside a kernel or on the host. No kernel invocation involved
* **maxloc**: `template <class T> YAKL_INLINE T maxloc(T const &arr)`
  * Currently only valid for `SArray` and `FSArray` objects and can be called inside a kernel or on the host. No kernel invocation involved
* **product**: `template <class T> YAKL_INLINE T product(T const &arr)`
  * Currently only valid for `SArray` and `FSArray` objects and can be called inside a kernel or on the host. No kernel invocation involved
* **any**: `template <class T> YAKL_INLINE T any*(T const &arr, TVAL val)`
  * Valid for `Array`, `SArray`, and `FSArray`
  * Functions include `anyLT` (any less than), `anyLTE` (any less than or equal to), `anyGT` (any greater than), `anyGTE` (any greater than or equal to), `anyEQ` (any equal to), `anyNE` (any not equal to)
* **any**: `template <class T, class BoolArray> YAKL_INLINE T any*(T const &arr, BoolArray const &mask, TVAL val)`
  * Valid for `Array`, `SArray`, and `FSArray`
  * Functions include `anyLT` (any less than), `anyLTE` (any less than or equal to), `anyGT` (any greater than), `anyGTE` (any greater than or equal to), `anyEQ` (any equal to), `anyNE` (any not equal to)
  * BoolArray is an object of the same class as `T` except with an underlying type of `bool`
* **matmul**: `template <class MAT1, class MAT2> YAKL_INLINE auto matmul_rc(MAT1 const &mat, MAT2 const &vec)`
  * Matrix-Matrix and Matrix-vector multiply, assuming row,column matrix format
  * Currently only valid for `SArray` and `FSArray` objects and can be called inside a kernel or on the host. No kernel invocation involved.
* **matmul**: `template <class MAT1, class MAT2> YAKL_INLINE auto matmul_cr(MAT1 const &mat, MAT2 const &vec)`
  * Matrix-Matrix and Matrix-vector multiply, assuming column,row matrix format
  * Currently only valid for `SArray` and `FSArray` objects and can be called inside a kernel or on the host. No kernel invocation involved.
* **matinv**: `template <class T> YAKL_INLINE auto matinv_ge(T const &mat)`
  * Matrix inverse using Gaussian elimination with no pivoting. Not suitable for ill-conditions matrices, and should only be used for small matrices.
  * Currently only valid for `SArray` and `FSArray` objects and can be called inside a kernel or on the host. No kernel invocation involved.
* **transpose**: `template <class T> YAKL_INLINE auto transpose(T const &mat)`
  * Transpose a matrix.
  * Currently only valid for `SArray` and `FSArray` objects and can be called inside a kernel or on the host. No kernel invocation involved.
* **count**: `template <class T> YAKL_INLINE auto count(T const &mask)`
  * Valid for `Array`, `SArray`, and `FSArray` objects.
  * For `Array` objects, it launches a kernel, so it should not be done inside `parallel_for`
  * For `SArray` and `FSArray` objects, it is done inline inside kernels or on the host
* **pack**: `template <class T> YAKL_INLINE auto pack(T const &mat)`
  * Currently only valid for `SArray` and `FSArray` objects and can be called inside a kernel or on the host. No kernel invocation involved.
