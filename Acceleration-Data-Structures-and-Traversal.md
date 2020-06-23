> **The documentation on this page does no longer match the way that acceleration data structures are built with Visionaray and is subject to being updated in the future. In the meantime, refer to the file src/viewer/viewer.cpp in the main repository for examples on building BVHs.**

**Content of this page:** This page describes the purpose of, how to generate, and how to traverse ray tracing acceleration data structures.

> **Note that the current version of Visionaray is an early preview. At this stage, the framework, including the API, are likely to undergo frequent changes.**

Rationale
---------

Ray tracing and similar algorithms have complexity _O(nm)_, where _n_ relates to the screen resolution rendered for, and _m_ relates to the number of geometric primitives that constitute the virtual scene. Ray tracing algorithms are recursive by nature, and ray vs. geometric object intersection is the dominant operation with ray tracing. Because of that, it is customary to arrange the geometric primitives based on spatial proximity, and to test for a compound object that is cheap to intersect with a ray (e.g. an axis-aligned bounding box), before testing for all primitives the compound object contains. By building a hierarchy over compound objects, the complexity of the ray tracing algorithm can be reduced to _O(nlog(m))_, because rather than testing against the whole list of geometric primitives, the intersection of a ray with all primitives is reduced to a few down-traversals through the hierarchy, and some leaf node traversals, with nodes typically storing only a handful of geometric primitives, even if the scene consists of millions of primitives.

Acceleration Data Structures Implemented in Visionaray
------------------------------------------------------

The ray tracing literature traditionally refers to these hierarchies, which are most often implemented as binary trees, as _acceleration data structures_. The choice of acceleration data structure is influenced by several decision criteria:

* Data variance: is the scene static or dynamic?
* Construction time for the acceleration data structure.
* Time to image once the acceleration data structure is constructed.
* Memory requirements of the acceleration data structure.
* Target hardware, support for dynamic branching, caches etc.

As of now, Visionaray implements a binary _bounding volume hierarchy_ (BVH) acceleration data structure, as this is currently the state of the art acceleration data structure for ray tracing algorithms. BVH nodes are either _inner nodes_ or _leaf nodes_. Inner nodes store the axis-aligned bounding box (AABB) surrounding their two children, while leaf nodes store the AABB surrounding the contained geometric primitives, and (optionally) indices pointing into the list of primitives. Visionaray uses the _binned surface area heuristic_ (SAH) BVH construction algorithm described in [Wal07](References#Wal07), which is reasonably fast and generates BVHs which are of high enough quality so that high framerates can be achieved once the acceleration data structure was constructed. For moderately sized scenes, it is possible to completely rebuild the BVH in real-time, thus enabling interactive ray tracing for dynamic scenes.

Visionaray currently implements BVHs with two different memory layouts that the user can choose from at compile time:

* ```bvh<P>```: Stores a list of primitives ```P``` in the order dictated by the tree layout, i.e. primitives that the user passes to the construction algorithm are reordered.
* ```index_bvh<P>```: Stores a list of primitives ```P``` in the order provided by the user, and a list of indices that is used to determine the relative position in the the tree by means of an indirection.

> **NOTE:** The internal memory layout of ```bvh``` and ```index_bvh``` limits the maximum primitive count to 2,147,483,647 (the maximum integer provided two's complement representation). If more primitives need to be processed, it is recommended to split the workload into separate chunks and [distribute it to multiple BVHs](#ref_list).

The user in general does not need to worry about implementation details such as indices and indirection, but should choose the most appropriate memory layout based on her specific needs: ```index_bvh``` does do not alter the original list of primitives and its order. ```index_bvh``` stores an additional list of indices, resulting in higher memory consumption, and implies an additional indirection which may be expensive in terms of rendering performance on certain hardware. ```index_bvh``` is however compatible with the ```array_ref``` data structure, which can be used to refer to an existing list of primitives maintained by the user, rather than having to store a deep copy in the acceleration data structure. ```bvh``` does not store extra indices, but necessarily needs to reorder primitives, so that a deep copy from user-maintained primitive lists to the acceleration data structure is mandatory.

```bvh``` and ```index_bvh``` are constructed by calling the function template ```build()```, that requires the type of BVH to be constructed as (explicit) template parameter, as well as a pointer to the primitives and the number of primitives as function arguments. The [spatial splits feature](#spatial-splits) can be activated by setting the function argument ```use_spatial_splits``` to ```true``` (default: ```false```).

```cuda_bvh``` and ```cuda_index_bvh``` are the NVIDIA CUDA-compatible versions of the two acceleration data structures described above. The two types only differ from ```bvh``` and ```index_bvh``` by the container type they use, i.e. they internally rely on ```thrust::device_vector<T>``` while ```bvh``` and ```index_bvh``` use  ```std::vector<T>``` to maintain the same data. As of yet, BVH construction on the GPU is not supported, so that ```cuda_bvh``` and ```cuda_index_bvh``` are only constructible via copy construction from a ```bvh``` or ```index_bvh``` instance.

BVHs provide access to their internally stored lists by means of the following member functions:

```
primitive_vector [cuda_][index_]bvh<P>::primivites()
node_vector      [cuda_][index_]bvh<P>::nodes()
node_type        [cuda_][index_]bvh<P>::node(index)
```


The following member functions apply only to ```[cuda_]bvh<P>```.
```
primitive_type   [cuda_]bvh<P>::primitive(index)
```

The following member functions apply only to ```[cuda_]index_bvh<P>```.
```
index_vector     [cuda_]index_bvh<P>::indices()
primitive_type   [cuda_]index_bvh<P>::primitve(indirect_index)
```

> **NOTE:** Accessing the internal data structures is in general only necessary if the user wants to implement custom BVH functionality. If the user only desires to intersect rays with the BVH, knowledge of the internal data layout of the acceleration data structure is not necessary.

Acceleration Data Structure References
--------------------------------------

Sometimes it is necessary to access acceleration data structures from different contexts: e.g. construct a BVH on the CPU, and access the BVH from a kernel that runs on the GPU. For such a configuration and for static scenes, the acceleration data structure is typically constructed once per application run, while the compute kernel that triggers GPU rendering is called once per frame. Then, the BVH is constructed on the CPU and initially copied to the GPU once. In order to refer to the correct BVH on the GPU without having to copy it over and over again for each frame, a light weight reference is copied to the device, that stores only pointers rather than deep copies of lists containing primitives, nodes, or indices, and that is obtained via the BVH's ```ref()``` function. The following pseudo code snippet demonstrates this idiom.

```C++

//---------------------------------------------------------

// Some typedefs for convenience.
typedef index_bvh<my_primitive>      host_bvh_type;
typedef cuda_index_bvh<my_primitive> device_bvh_type;

// BVH instances, possibly members of some struct.
host_bvh_type   host_bvh;
device_bvh_type device_bvh;


//---------------------------------------------------------

// Initially, e.g. in main():
// Generate BVH on the CPU...
host_bvh = build<host_bvh_type>(
    my_primitive_vector.data(),
    my_primitive_vector.size()
    );

// ...and copy to the GPU
device_bvh = device_bvh_type(host_bvh);


//---------------------------------------------------------

// In the display method, only copy light weight references
// to the GPU. device_scheduler may e.g. be a cuda_sched<R>.

// bvh_ref, instead of storing lists with primitives,
// nodes and indices, stores pointers to the lists
// maintained by the instance device_bvh.
auto bvh_reference = device_bvh.ref();

// Render a frame.
device_scheduler.frame(
    [=] VSNRAY_GPU_FUNC (R ray) // Context switch from CPU to GPU.
    {
        // Use the bvh reference.
        intersect(ray, bvh_reference);
    },
    other_scheduler_parameters
    );

```

<a name="ref_list"></a>
Another common use case for acceleration data structure references is traversing a list of acceleration data structures, where the list contains references rather than full data copies. This can e.g. be useful if the number of primitives exceeds the maximum primitive count and must be split and distributed to multiple acceleration data structures:

```C++

//---------------------------------------------------------

// Class scope.

public:
    host_bvh bvh1, bvh2;


//---------------------------------------------------------

// Display function.

std::vector<host_bvh::bvh_ref> bvhs;
bvhs.push_back(bvh1.ref());
bvhs.push_back(bvh2.ref());

host_sched.frame(
    [&](R ray)
    {
        // Use the list with bvh references.
        auto hit_rec = closest_hit(
                ray,
                bhvs.begin(),
                bvhs.end()
                );
    },
    other_scheduler_parameters
    );
```

BVH Nodes
---------

BVH nodes may either be inner nodes or leaf nodes. The functions ```is_inner(n)``` and ```is_leaf(n)``` can be used to determine if a node is an inner node or a leaf. Both node types provide the member function ```get_bounds()``` that returns their surrounding AABB. Leaf nodes provide the member functions ```get_index_range()``` and ```get_num_primitives()```, that provide indices to the primitive list stored by the BVH.

<a name="spatial-splits"></a> BVHs with Spatial Splits
------------------------------------------------------

In contrast e.g. to _k_-d trees, which hierarchically subdivide space rather than objects, with BVHs it is possible that nodes spatially overlap. The amount of overlap present for an acceleration data structure may influence the rendering performance negatively. Certain types of scenes however incur a high amount of overlap for traditional BVHs. In such cases, it may be beneficial to allow for so called _spatial splits_ as described in [Sti09](References#Sti09). During construction, if spatial splits are activated and the overlap ratio of two adjacent nodes exceeds a certain threshold, large primitives may be assigned to _both_ BVH nodes. In order to decide for the correct node(s) to insert the primitives into, it is necessary to clip the primitives against the sides of BVH node candidates.

If the user wants to use spatial split BVHs with a custom primitive type other than the built-in triangle or sphere types, she needs to implement the split_primitive() [customization point](Customization-points).

Spatial splits can be activated by setting ```use_spatial_splits``` to ```true``` when calling ```build()```.

> **NOTE:** With the spatial splits feature activated, the size of the primitive list stored by the BVH is not known before construction and may in general differ from the number of primitives supplied by the user. This should be taken into consideration if memory consumption is of importance.

Acceleration Data Structure Traversal
-------------------------------------

### Traversal to find the intersection with rays

Acceleration data structures are internally treated as compound geometric objects and are compatible with the ```intersect()``` function (see [intersect customization point](intersect())) as well as with custom intersectors (see basic_intersector). When intersect() is called for an acceleration data structure, the ```hit_record``` type that is returned by the ```intersect()``` function contains all data fields that the ```hit_record``` for the primitive type ```P``` managed by the acceleration data structure would return (the ```hit_record``` associated with the accelerator contains some extra information for internal data handling and extends ```P```'s ```hit_record``` using C++ inheritance).

```intersect()``` for acceleration data structures internally uses the ```update_if()``` and ```is_closer()``` functions to determine if the result should be updated or not when traversing the primitives of a leaf node. ```update_if()``` and ```is_closer()``` are customization points that can be overwritten by the user (see [update_if() and is_closer()](update_if()-and-is_closer())).

### General traversal

In certain cases, the user may desire to traverse acceleration data structures without rays or intersection tests being involved, e.g. to gather statistics like the leaf count or maximum tree depth. The functions ```traverse_depth_first()``` and ```traverse_leaves()``` can be used to implement this type of traversal. Both functions require the BVH itself as well as a C++ functor as arguments. The functor must be callable with a BVH node argument and may be implemented as a free or static function, a struct with an implemented function call operator(), or a C++ lambda function.

Using the function ```traverse_leaves()``` is semantically equivalent to calling ```traverse_depth_first()```, and immediately rejecting any node for which ```is_leaf(node_type)``` returns ```false```.

The following pseudo code snippet illustrates how to generally traverse acceleration data structures.

```C++
// Typedef this for convenience.
typedef host_bvh_type::node_type node_type;


//---------------------------------------------------------

// Traversal to count the number of leaves.
int leave_count = 0;

traverse_leaves(
    my_bvh,
    [&](node_type n)
    {
        leave_count += 1;
    }
    );


//---------------------------------------------------------

// Traversal to count the overall number of nodes.
int node_count = 0;

traverse_depth_first(
    my_bvh,
    [&](node_type n)
    {
        node_count += 1;
    }
    );


//---------------------------------------------------------

// Traversal to update both counters at once.
leave_count = 0;
node_count  = 0;

traverse_depth_first(
    my_bvh,
    [&](node_type n)
    {
        node_count += 1;

        if (is_leaf(n))
        {
            leave_count += 1;
        }
    }
    );


//---------------------------------------------------------

// Traversal to access the BVH data.
traverse_leaves(
    my_bvh,
    [&](node_type n)
    {
        // Assume index_bvh.
        auto first_index = n.index_range().first;
        auto last_index  = n.index_range().last;

        for (auto i = first_index; i != last_index; ++i)
        {
            auto prim = my_bvh.primitive(my_bvh.indices()[i]);
            do_something_with(prim);
        }
    }
    );
    
```