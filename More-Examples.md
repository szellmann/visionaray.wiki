**Content of this page:** List of example programs that come with Visionaray. 

> **Note that the current version of Visionaray is an early preview. At this stage, the framework, including the API, are likely to undergo frequent changes.**

The example programs are intended to demonstrate how to use the Visionaray API. When compiling Visionaray from source, building the example programs is disabled by default. In order to build the examples along with Visionaray, from the build directory, pass ```-DVSNRAY_ENABLE_EXAMPLES=ON``` as an additional parameter to the cmake command. Alternatively, edit the variable ```VSNRAY_ENABLE_EXAMPLES``` in the file ```CMakeCache.txt``` with a text editor, or via ccmake or the CMake GUI. Now, when compiling Visionaray, the examples are built along with the rest of the library.


<table border="0">
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/texture3d-example.png" alt="3D texture example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>3D Texture Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/texture3d">Source Code</a></li>
        <li>Shows how to use the builtin path tracing kernel with 3D textures.</li>
        <li>Detailed comments that document recurring Visionaray principles.</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/ao-example.png" alt="Ambient occlusion example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Ambient Occlusion Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/ao">Source Code</a></li>
        <li>Demonstrates how to write custom kernels.</li>
        <li>Shows how to use SIMD, samplers and closest/any hit intrinsics.</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/multi-hit-example.png" alt="Multi-hit example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Multi-Hit Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/multi_hit">Source Code</a></li>
        <li><a href="https://youtu.be/wv8ZkVoHtDw">Screen Cast on YouTube</a></li>
        <li>Custom kernel using multi-hit traversal to obtain the (up to) N=16 first ray / object intersections.</li>
        <li>Shows how to write a simple Visionaray kernel with CUDA.</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/volume-example.png" alt="Volume rendering example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Volume Rendering Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/volume">Source Code</a></li>
        <li><a href="https://medium.com/@stefanzellmann/writing-a-volume-renderer-with-c-11-and-visionaray-2e8f94cd4492">Tutorial on medium.com</a></li>
        <li>Shows how to write a custom ray marching kernel.</li>
        <li>Demonstrates using the built-in 1-D and 3-D texture types.</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/multi-volume-example.png" alt="Multi-volume rendering example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Multi-Volume Rendering Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/multi_volume">Source Code</a></li>
        <li><a href="https://youtu.be/aMRb3LJzgXs">Screen Cast on YouTube</a></li>
        <li>Shows a more complex kernel that is also callable from CUDA.</li>
        <li>Demonstrates using the built-in 1-D and 3-D texture types with CUDA.</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/intersector-example.png" alt="Custom intersector example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Custom Intersector Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/intersector">Source Code</a></li>
        <li><a href="https://medium.com/@stefanzellmann/custom-ray-intersectors-with-visionaray-b8754a9153e3">Tutorial on medium.com</a></li>
        <li>Shows how to customize built-in intersect() functions with "intersectors".</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/generic-primitive-example.png" alt="Generic primitive example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Generic Primitive Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/generic_primitive">Source Code</a></li>
        <li>Demonstrates the use of Visionaray's "generic primitive" helper type to accomplish memory efficient handling of multiple primitive types.</li>
        <li>A simple dynamic scene example.</li>
        <li>Uses the built-in "Whitted" ray tracing kernel.</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/phantom-example.png" alt="Phantom ray-hair intersector example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Phantom Ray-Hair Intersector Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/phantom">Source Code</a></li>
        <li>Demonstrates how to extend Visionaray with custom primitives that can be used with BVHs.</li>
        <li>Based on the paper "Phantom Ray-Hair Intersector" by Reshetov and Luebke (HGP'18).</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/raytracinginoneweekend-example.png" alt="Ray tracing in one weekend example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Ray Tracing in One Weekend Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/raytracinginoneweekend">Source Code</a></li>
        <li>Based on Peter Shirley's book "Ray Tracing in One Weekend".</li>
        <li>Shows how to use a BVH of random spheres, and generic materials.</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/smallpt-example.png" alt="Smallpt example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Smallpt Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/smallpt">Source Code</a></li>
        <li><a href="https://medium.com/@stefanzellmann/porting-smallpt-with-visionaray-b1e2a755e6f8">Tutorial on medium.com</a></li>
        <li>Shows how to use compile time polymorphism to support multiple materials.</li>
        <li>Can be compiled to render with either single precision or double precision support.</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/juggler-example.png" alt="Juggler example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Juggler Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/juggler">Source Code</a></li>
        <li>Demonstrates the use of dynamic BVHs and BVH refit.</li>
        <li>Demonstrates how to extend the API with procedural textures.</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/volumetric-pathtracer-example.png" alt="Volumetric pathtracer example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Volumetric Pathtracer Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/volumetric_pathtracer">Source Code</a></li>
        <li>Based on the "Ray Tracing Inhomogeneous Volumes" RtGem by Matthias Raab.</li>
        <li>Demonstrates a more complex kernel that uses an RNG and window coordinates to display a background gradiant.</li>
       </ul>
    </td>
  </tr>
  <tr>
    <td width=280>
<img src="https://github.com/szellmann/visionaray/wiki/img/cuda-unified-memory-example.png" alt="CUDA unified memory example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>CUDA Unified Memory Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/cuda_unified_memory">Source Code</a></li>
        <li>Shows how to use cuda_managed_vector&lt;T&gt; to store data in CUDA unified memory.</li>
       </ul>
    </td>
  </tr>
</table>
