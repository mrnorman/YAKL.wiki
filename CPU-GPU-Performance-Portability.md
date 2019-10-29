When you refactor codes to run efficiently on GPUs, you often find that your performance on CPUs goes down. This is not always the case if the CPU code was not written efficiently, but if the CPU code has been well tuned for performance, it is nearly always the case. There are three main reasons that happens:

1. GPU-optimized code often touches DRAM more frequently than CPU-optimized code
2. GPU-optimized code often caches more poorly on the CPU
3. GPU-optimized code often vectorizes poorly on CPU code

# DRAM memory traffic



# Caching efficiency



# Vectorization

## C++ Concerns



