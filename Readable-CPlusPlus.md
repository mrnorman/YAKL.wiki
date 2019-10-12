# What does readability mean for scientific codes?

C++ performance portable codes ([Kokkos](https://github.com/kokkos/kokkos), [RAJA](https://github.com/LLNL/RAJA), [SYCL](https://www.khronos.org/sycl), [HC](https://rocm-documentation.readthedocs.io/en/latest/Programming_Guides/Programming-Guides.html#hc-programming-guide)) have a reputation for being "unreadable." In some cases, this reputation is justifiable, but I think there is a lot of sociology wrapped up in this statement. I also think that C++ portable codes **can** be written in a way that is easily read by traditional scientific code developers. A seasoned C++ programmer (which I certainly am not) will probably look at some of these codes and say they are trivially readable. Then again, C++ seems to have at least three main flavors:

1. C with ampersands, basic type templating, and non-inheriting classes
2. Complex inheritance
3. Complex templates

Readability constraints only apply to code that is actively being developed by scientists. In some cases, projects can abstract these constructs away from the users. In many cases, though, the code cannot be easily abstracted away in a library because it is highly custom to the process being modeled. I'm talking about code that scientific developers have to be able to develop, read, and modify directly.

While readability is not an objective metric, for many science and engineering code developers, we are used to relatively simple looping structures and abstractions. The code is usually located in a set of adjacent loops inside simple functions. The call tree is straightforward, if a bit deep at times. If inheritance is used, it is straightforward, shallow, and clear. I would argue the first flavor of C++ in the previous numbered list is the style best suited for these kinds of developers. Departures from this style should be minimized and decorated with clear comments. The following seems to be a good starting list for constraints on readability for domain scientist developers:

1. I need to be able to **find** the code easily
2. I need to be able to recognize a **loop body** when I see one
3. I need to know what the **effective looping** is doing
4. I need to have recognizable data structures

# Everyone Needs Training

There's a natural tendency for each camp to point the finger at another and say, "they need training." A C++ metaprogramming expert will probably say, "scientists just need to study C++ and become more modern." Scientists will, in turn, say, "No, you need to write more readable code." As with most things, I think it makes most sense for the two to meet in the middle. C++ experts need to better understand what a domain scientists considers readable. Domain scientists need to take a few steps to understanding how to map what they're used to seeing onto a new context. It might be a difficult task, but it's not impossible.

For instance, C++ portability approaches tend to look like CUDA in the sense that they expose the code as a kernel that operates on a single thread. Domain scientists will find this confusing until we show them that it's actually identical to the code you find inside a set of loop nests. The goal for domain scientists is to take what they find confusing and express it in terms they're familiar with. The goal for C++ experts is to help them frame their code in simpler expressions that come closer to what a domain scientist is used to seeing.

# Some simple steps for C++ experts writing domain science code

## Only use iterators when absolutely necessary

C++ iterators are powerful, but they are rarely necessary in most scientific codes. Typically, we don't loop in arbitrarily complex ways, and `for` loops are easier to understand. 

## Hide templates when possible

Template syntax gets pretty ugly to a domain scientist. When it's nested, it gets even uglier. We should hide it from domain scientists when we can. This can be done through `typedef`s:

```C++
typedef Kokkos::View<real***,Kokkos::LayoutRight,Kokkos::Device<Kokkos::Cuda,Kokkos::CudaUVMSpace>> real3d;
```

First off, if github had to add a horizontal scrollbar to that `typedef`, then it's just too much. Let's shield that from the user.

Using this `typedef`, the user only sees `real3d` in the code to represent a 3-dimensional array. Nasty templated types can be shielded through the `auto` keyword as well when functions are returning them. We can also shield some of this from users through simple function and class wrappers. The template decisions, being made at compile-time anyway, can be hidden by a single-level abstraction that developers can easily find if they want to or ignore if they don't want to know about it.

## Limit abstraction as much as possible

Abstraction can reduce redundant code and significantly improve flexibility, but when taken past a single level of abstraction, it quickly makes the code you want to find hard to find. I've looked at C++ codes where I've had to duck through as many as 7 or 8 levels of abstraction either through wrappers, templates, or inheritance to find what I want to file, floating through several different files in the code. I've had times when I literally could not find the code unless I knew what some of the code was ahead of time and did a project-wide `grep`. This practice is clearly unacceptable for domain scientists and code readability. Whenever possible, indirection should be kept to a single level at most. 

## Keep loops together when possible

Typical domain science codes have loops that appear together inside functions. There is a habit in many C++ codes to over-modularize the code, making every infinitesimal operation its own function. This habit is formed to reduce redundant code, but this is not what domain scientists are used to. Modularization should be a compromise, not a hard and fast rule. If you end up with 50 lines of redundant code, I don't think that's always a bad idea.

There is a conflict between maintainability and readability. Ideally, if you make a small change in an algorithm, you should only have to make it once. Modularity affords you that option. However, if successive loops are more together inside functions and make the code more readable, yet you have to make that minor change 5 times, I think that's a good compromise. It's not easy to determine what the optimal place is for this, but I think it's safe to say that neither completely fine-grained modular codes and completely redundant codes are optimal.

## Use Lambdas whenever possible

Continuing the theme of the previous point, I think readable code needs to use C++ Lambdas because it's the only mechanism in C++ to allow the code to be given in-place. The alternative is to create a separate functor manually outside the current function, meaning the code is no loner in-line. 

## Make the looping as clear as possible

Most of the time, we're going to expose kernels as tightly-nested loops in science codes because it's much easier to expose tightly-nested loops on the GPU, which only has two levels of parallelism. Given this, I think it makes sense to launch the library's equivalent of `parallel_for` in-place with a lambda and to **leave the equivalent loops commented above the `parallel_for`**. An example of this in Kokkos is below:

```C++
// Compute x-direction tendencies as the flux divergence plus the source term
void computeTend_X(real3d &flux, real3d &tend, Domain &dom) {
  // for (int l=0; l<numState; l++) {
  //   for (int j=0; j<dom.ny; j++) {
  //     for (int i=0; i<dom.nx; i++) {
  Kokkos::parallel_for( numState*dom.ny*dom.nx , KOKKOS_LAMBDA (int iGlob) {
    int i, j, l;
    unpackIndices(iGlob,numState,dom.ny,dom.nx,l,j,i);
    // LOOP BODY BEGINS HERE
    tend(l,j,i) = - ( flux(l,j,i+1) - flux(l,j,i) ) / dom.dx + src(l,j,i);
  });
}
```

This could also be done using Kokkos's `MDRange` policy for tightly nested loops, but I found it easier to unpack the indices myself with a utility function. Regardless, it's very obvious to a domain scientist in this case where the loop body begins and what the equivalent `for` loops are.

## Keep [SFINAE](https://en.cppreference.com/w/cpp/language/sfinae) stuff far away from scientific developers

Substitution Failure Is Not An Error [SFINAE](https://en.cppreference.com/w/cpp/language/sfinae) is a pretty wild concept domain scientists and should be hidden from any code you plan on them touching. I still don't know what's going on with `enable_if` and related capabilities. I only know generally what to do for the result I want (e.g., https://xkcd.com/1597) 


