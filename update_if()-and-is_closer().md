> **OUTDATED. To be replaced by `select()`, and a hardcoded update condition.**

**Content of this page:** `update_if()` and `is_closer()` customization points to control behavior of traversal routines.

> **Note that the current version of Visionaray is an early preview. At this stage, the framework, including the API, are likely to undergo frequent changes.**

Description
-----------

Ray / object traversal is a basic routine that is performed by the builtin and by user-defined kernels. Intrinsics such as `closest_hit()`, `any_hit()`, or the `intersect()` routine of accelerators such as the builtin bounding volume hierarchies execute routines that perform ray / object traversal. During ray / object traversal, state is assembled that eventually determines the content of the `hit_record` struct that is returned as a result. When the user defines custom primitives, he or she can control the way that this state is updated when a ray / object interaction occurs.

When a ray / object interaction occurs, the user can control success or failure of this operation by implementing the `update_if()` customization point. `update_if()` takes the `hit_record` with the current state from traversal (destination hit_record), the `hit_record` resulting from the ray / object interaction (source hit_record), and a conditional as parameters. The conditional can be used to determine if the current state requires update or not. If so, the user is expected to update the destination hit_record with content from the source hit_record.

Builtin traversal routines will call `update_if()` with the conditional `is_closer()`, which compares two `hit_record` instances, query and reference, and returns which one of them is associated with the object that is closer to the origin of the ray.

The user is expected to implement `update_if()`, if he or she implements a custom primitive that does not reuse a default `hit_record`. The user is expected to implement `is_closer()`, if he or she implements a custom primitive with a `hit_record` that does not contain a parameter `t` to determine the length of the segment from the ray origin to the position of ray / object interaction. If `upate_if()` or `is_closer()` are meant to be used with coherent ray packet traversal, special care must be taken that control flow is implemented using Visionaray's builtin [packet intrinsics](packet-intrinsics).

Interface
---------

```
void update_if(HitRecord& destination, HitRecord source, Conditional cond);
```
* `HitRecord` is a user-defined `struct` or `class` containing hit information.
* `Conditional` is a routine taking two HitRecord instances, and returning a mask type (see [packet intrinsics](packet-intrinsics)).
* `destination` is a modifiable reference.
* ```visionaray::hit_record<basic_ray<T>, primitive<unsigned>>``` provides a basic implementation for type `HitRecord` (see [hit_record](hit_record)).
* A mask type may e.g. be one of `bool`, `visionaray::simd::mask4`, or `visionaray::simd::mask8`.

```
Mask is_closer(HitRecord query, HitRecord reference);
```
* `HitRecord` is a user-defined `struct` or `class` containing hit information.
*  `Mask` may e.g. be one of `bool`, `visionaray::simd::mask4`, or `visionaray::simd::mask8` (see [packet intrinsics](packet-intrinsics)).
* The return value indicates if the object associated with `query` is closer than the object associated with `reference`