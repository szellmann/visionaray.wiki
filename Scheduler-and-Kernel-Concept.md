**Content of this page:** This page describes the interplay of schedulers and kernels.

> **Note that the current version of Visionaray is an early preview. At this stage, the framework, including the API, are likely to undergo frequent changes.**

Rationale
---------

_Schedulers_ and _kernels_ are the basic building blocks of a Visionaray application. The nomenclature is borrowed from parallel computing. In parallel compute, schedulers generate threads e.g on one of several multi-processor cores, and kernels are code snippets that are executed by a single thread. Taking this metaphor to the realm of ray tracing algorithms, schedulers generate batches of _rays_ e.g. on a compute core or on a cluster, while kernels determine the way that _ray traversal_ is performed.

<img src="https://github.com/szellmann/visionaray/wiki/img/scheduler_kernel.png" alt="Scheduler and kernel concept" width="600" />

Schedulers describe the interface to the hardware, while kernels describe the ray tracing user code that is executed on the hardware. While schedulers are meant to be reused for different algorithms, kernels optimally are written once and executed on any hardware.

Interface
---------

Schedulers implement a generic interface that exposes a member function ```frame()``` taking parameters as well as a kernel instance. Kernels may be C-style functions with a fixed interface, but typically are implemented as functors or C++11 lambda functions so they have access to (non-global) data that is used during ray traversal.

The minimal kernel interface takes a single ray as a parameter and returns an RGBA color. The following code snippet shows three versions of this same kernel.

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

struct kernel2_t
{
    vec4 operator()(ray r)
    {
        return vec4(0.0f);
    }
};

kernel2_t kernel2;


//---------------------------------------------------------

// Kernel as C++11 lambda (at function scope).

auto kernel3 = [](ray r) -> visionaray::vec4
{
    return vec4(0.0f);
};
```

Before the programmer may call ```frame()```, the scheduler must be initialized with a few simple parameters so that it can generate primary rays (i.e. rays that originate at a virtual camera position and are headed towards the location of the image plane in world space) and store the traversal result (e.g. colors, normals, or depth information) in a virtual or hardware buffer (cf. [the documentation for the render target concept](Render-Target-Concept)).

```C++
//---------------------------------------------------------

// We can choose from several built-in schedulers, e.g.:

cuda_sched<ray>  gpu_sched; // NVIDIA-CUDA scheduler
tiled_sched<ray> cpu_sched; // x86-compatible multi-threaded
                            // scheduler

//---------------------------------------------------------

// Parameters to generate primary rays and
// store ray traversal result

auto gpu_params = make_sched_params(
        cam,              // the virtual camera
        gpu_render_target // storage for the ray
                          // tracing result
        );

auto cpu_params = make_sched_params(
        cam,              // the virtual camera
        cpu_render_target // storage for the ray
                          // tracing result
        );


//---------------------------------------------------------

// Call kernels in frame().
// Those are the kernels from above.

cpu_sched.frame(kernel1, cpu_params);
gpu_sched.frame(kernel2, gpu_params);


//---------------------------------------------------------

// The render targets can now e.g. be displayed,
// or processed further
```

Note that different hardware typically also requires dedicated [render targets](Render-Target-Concept). Render targets encapsulate storage e.g. for colors or depth values, and are optimized for the specific target hardware. They also provide access to their underlying data using pixel access. When rendering with NVIDIA CUDA, it may e.g. be desirable that the color obtained from ray tracing is not copied to CPU memory, and then immediately back to GPU memory to display it with OpenGL, but rather remains on the GPU for display. This can efficiently be achieved with a dedicated render target that implements CUDA / OpenGL interoperability, the built-in ```pixel_unpack_buffer_rt``` render target.

This overall concept allows for ray tracing algorithms to be written _once_ rather than _once per target hardware_. While the wide majority of users is generally expected to write kernels, and only a few users will potentially implement new schedulers for some dedicated hardware, by writing new schedulers, the new hardware is  immediately available for executing existing kernels.