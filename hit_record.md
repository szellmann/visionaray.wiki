**Content of this page:** Built-in versions of the `hit_record` `struct` that store the result of one or more ray / object intersection tests.

> **Note that the current version of Visionaray is an early preview. At this stage, the framework, including the API, are likely to undergo frequent changes.**

Description
-----------

Routines like the customization point [intersect()](intersect()) or functions that are derived from it return an instance of `struct` `hit_record` storing information that is associated with the ray / object intersection. The data returned from a ray / object intersection typically varies among primitive types. Visionaray provides a few `hit_record` implementations that may serve as a common base; the user is expected to return custom a `hit_record` from his or her custon ray / object intersection test if the built-in `hit_record`s provide insufficient data members.

Derived built-in operations, such as the intersection of a ray and a bounding-volume hierarchy or the result from [custom intersectors](basic_intersector), return instances of the `hit_record` `struct` pertaining to the contained primitive. This is also true if the bounding-volume hierarchy contains custom primitives.

Visionaray provides a built-in `hit_record` `struct`s that is used for `ray / triangle` and `ray / sphere` intersections, as well as a `hit_record` struct for `ray / axis-aligned bounding box` intersections.

Data Fields
-----------

```
hit_record - Ray, Triangle/Sphere
    hit:        mask_type       // was an object hit (true/false)?
    prim_id:    int_type        // id of the primitive (32-bit signed)
    geom_id:    int_type        // id of the parent geometry (32-bit signed)
    t:          scalar_type     // distance between ray origin and isect pos, FLT_MAX if no hit
```