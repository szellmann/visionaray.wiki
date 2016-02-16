**Content of this page:** This page describes the interplay of schedulers and kernels.

> **Note that the current version of Visionaray is an early preview. At this stage, the framework, including the API, are likely to undergo frequent changes.**

_Kernels_ and _schedulers_ are the basic building blocks of a Visionaray application. The nomenclature is borrowed from parallel computing. In parallel compute, schedulers generate threads e.g on one of several multi-processor cores, and kernels are code snippets that are executed by a single thread. Taking this metaphor to the realm of ray tracing algorithms, schedulers generate batches of _rays_ e.g. on a compute core or on a cluster, while kernels determine the way that _ray traversal_ is performed.

<img src="https://github.com/szellmann/visionaray/wiki/img/scheduler_kernel.png" alt="Scheduler and kernel concept" width="600" />

Schedulers describe the interface to the hardware, while kernels describe the ray tracing user code that is executed on the hardware. While schedulers are meant to be reused for different algorithms, kernels optimally are written once and executed on every hardware.

Schedulers implement a generic interface that exposes a member function ```frame()``` taking parameters as well as a kernel instance. Kernels may be C-style functions with a fixed interface, but typically are implemented as functors or C++11 lambda functions so they have access to (non-global) data that is used during ray traversal.

The minimal kernel interface takes a single ray as a parameter and returns an RGBA color. The following code snippets shows three version of this same kernel.

```C++

using visionaray::ray;
using visionaray::vec4;

//---------------------------------------------------------

// Kernel as free function.

vec4 kernel1(ray r)
{
    return vec4(0.0f);
}

//---------------------------------------------------------

// Kernel as C++03 functor.

struct kernel2
{
    vec4 operator()(ray r)
    {
        return vec4(0.0f);
    }
};

//---------------------------------------------------------

// Kernel as C++11 lambda (at function scope).

auto kernel3 = [](ray r) -> visionaray::vec4
{
    return vec4(0.0f);
};
```