**Content of this page:** Description of the Visionaray file format used by ```vsnray-viewer```.

> **Note that the current version of Visionaray is an early preview. At this stage, the framework, including the API, are likely to undergo frequent changes.**

Visionaray's viewer application supports a rudimentary scene graph file format that is based on JSON and is under active development.

This is a minimal example that renders a triangle to the screen: (hello_triangle.vsnray)

```
{
    "type": "node",
    "name": "root",
    "children": [
        {   
            "type": "transform",
            "name": "transform1",
            "matrix": [
                1.0, 0.0, 0.0, 0.0,
                0.0, 1.0, 0.0, 0.0,
                0.0, 0.0, 1.0, 0.0,
                0.0, 0.0, 0.0, 1.0 
            ],  
            "children": [
                {   
                    "type": "triangle_mesh",
                    "name": "mesh1",
                    "vertices": [
                        0.0, 0.0, 0.0,
                        1.0, 0.0, 0.0,
                        1.0, 1.0, 0.0 
                    ],  
                    "colors": [
                        1.0, 0.0, 0.0,
                        0.0, 1.0, 0.0,
                        0.0, 0.0, 1.0 
                    ]   
                }   
            ]   
        }   
    ]   
}
```