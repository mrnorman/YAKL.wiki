When you refactor codes to run efficiently on GPUs, you often find that your performance on CPUs goes down. This is not always the case if the CPU code was not written efficiently, but if the CPU code has been well tuned for performance, it is nearly always the case. There are two main reasons that happens:

1. GPU-optimized code often touches DRAM more frequently than CPU-optimized code and uses cache less efficiently
2. GPU-optimized code often vectorizes poorly on CPU code


# DRAM memory traffic and cache efficiency
- Pushing looping down callstack leads to promotion of variables to global size and more touches to DRAM.
- Dangers of fixing a dimension size like vertical levels.
- Give and take of kernel sizes: large enough to reduce launch overheads, small enough to avoid register pressure.
- Passing flexible looping down callstack, small on CPU, large on GPU
- Splitting work into chunks, even if you end up looping over the chunks serially (examples in different contexts, HOMME, CRM).


# Vectorization
- If you're on the GPU, you're **already** vectorized. The problem with CPU is **getting onto** the vector unit.
- if statements
- non-inlined function calls
- Splitting kernels at if-statements
  - kernel launch overheads for small kernels from fissioning
  - caching problems associated with kernel fissioning on the CPU
- Manual tiling + pushing inner tile loop inside if-statements, challenge of loop leftovers

## C++ Concerns
- Alignment in allocations (aligned_alloc)
- With no if-statements, allow template parameter for #pragma ivdep at CPU for loop
- Enforcing mandatory aligned chunk datatype (HOMMEXX)




