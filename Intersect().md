**Content of this page:** `intersect()` customization point to implement user-defined ray / object intersection routines.

> **Note that the current version of Visionaray is an early preview. At this stage, the framework, including the API, are likely to undergo frequent changes.**

Description
-----------

The `intersect()` customization point allows to implement user-defined primitives by defining a routine that implements ray / object intersection. `intersect()` takes a single ray or a packet of rays and the custom primitive as arguments, and returns a user-defined `struct` that contains hit information. If `intersect()` is meant to be used with coherent ray packet traversal, special care must be taken that control flow is implemented using Visionaray's builtin [packet intrinsics](packet-intrinsics).

Interface
---------

```
HitRecord<Ray, P> intersect(Ray ray, Primitive primitive);
```
* `Ray` must be a `struct` or `class` that at least contains two public member variables `ori` and `dir` of type `visionaray::vector<3, T>`.
* `Primitive` is a user-defined `struct` or `class` that defines the custom primitive.
* `HitRecord<Ray, P>` is a user-defined `struct` or `class` containing hit information. `P` may equal type `Primitive`, or a public base class of type `Primitive`.
* `visionaray::basic_ray<T>` provides a basic implementation for type `Ray`.
* ```visionaray::hit_record<basic_ray<T>, primitive<unsigned>>``` provides a basic implementation for type `HitRecord` (see [hit_record](hit-record)).