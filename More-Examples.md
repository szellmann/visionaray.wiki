**Content of this page:** List of example programs that come with Visionaray. 

> **Note that the current version of Visionaray is an early preview. At this stage, the framework, including the API, are likely to undergo frequent changes.**


<table border="0">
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
<img src="https://github.com/szellmann/visionaray/wiki/img/volume-example.png" alt="Volume rendering example" width="256" height="256" />
    </td>
    <td valign="top">
      <b>Volume Rendering Example</b>
      <ul>
        <li><a href="https://github.com/szellmann/visionaray/tree/master/src/examples/volume">Source Code</a></li>
        <li><a href="https://medium.com/@stefanzellmann/writing-a-volume-renderer-with-c-11-and-visionaray-2e8f94cd4492">Tutorial on medium.com</a></li>
        <li>Shows how to write a custom ray marching kernel.</li>
        <li>Demonstrates the use of the built-in 1-D and 3-D texture types.</li>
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
        <li>Demonstrates the use of Visionaray's "generic primitive" helper type to accomplishes memory efficient handling of multiple primitive types.</li>
        <li>A simple dynamic scene example.</li>
        <li>Uses the built-in "Whitted" ray tracing kernel.</li>
       </ul>
    </td>
  </tr>
</table>