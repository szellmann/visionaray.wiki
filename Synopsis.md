Visionaray is a cross-platform ray tracing framework.

The basic building blocks of a Visionaray application are _kernels_ and _schedulers_.

Kernels describe the control flow of a single ray or a _packet_ of rays (i.e. a group of rays that form a logical group to exploit memory coherence).

Schedulers let you describe the way that a kernel is executed on a device. Visionaray comes with a set of kernels for targeting various types of compute architectures. However, by using C++ templates, Visionaray is easily extensible with custom schedulers.