**Content of this page:** This page describes how to use the built-in functions for ray / object traversal.

> **Note that the current version of Visionaray is an early preview. At this stage, the framework, including the API, are likely to undergo frequent changes.**

In order to test a single ray or a packet of rays for intersection with a single geometric primitive, the [intersect()](intersect()) function is used, which is a [customization point](Customization-points) and as such can be overloaded for custom user primitives.

In most real world applications, the user will however need to test rays for intersection with a set of geometric primitives rather than a single one. When intersecting rays with a set of geometric primitives, several types of queries may be of interest:
* Closest-Hit: determines the intersection with the geometric primitive that is closest to the ray origin in the ray direction. Closest-Hit testing in general requires testing the ray against all geometric primitives in the set with complexity _O(n)_. The complexity of this operation can be reduced to _O(log(n))_ with special [acceleration data structures](Acceleration-data-structures-and-traversal).