## 1. To push looping down the callstack or not?

### 1.1 It's a massive effort, so is it worth it?

### 1.2 Is there a middle ground?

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

