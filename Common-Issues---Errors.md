## `Missing variable is: CMAKE_CUDA_COMPILE_WHOLE_COMPILATION`
To fix this, call `enable_language(CUDA)` in your main `CMakeLists.txt` before calling `add_subdirectory(yakl)`

