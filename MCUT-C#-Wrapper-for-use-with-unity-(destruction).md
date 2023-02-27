# Overview
[MCUT](https://cutdigital.github.io/mcut.site/) is a robust C++ mesh cutting library, the below documentation describes the bare minimum to safely use the C# wrapper created. The wrapper is a single .dll file that can be accessed in unity by following these reasources:
- https://docs.unity3d.com/Manual/NativePlugins.html
- https://www.youtube.com/watch?v=qljLhXfVt78
MCUT has detailed documentation on their website but this page should give an overview of how to perform basic operations from the unity runtime (most of the work is providing the MCUT instance with mesh data in the correct format).

## Meshes (taken from https://cutdigital.github.io/mcut.site/tutorials/helloWorld)
MCUT has an internal representation of meshes that can be seen on their website, but it fundamentally requires:
* a list of vertices
* a list faces (indices)
* a list of face sizes (a value for each face)
* the number of vertices
* the number of faces

An example cube is:
```C++
float cubeVertices[] = {
    -5, -5, 5, // 0
    5, -5, 5, // 1
    5, 5, 5, //2
    -5, 5, 5, //3
    -5, -5, -5, //4
    5, -5, -5, //5
    5, 5, -5, //6
    -5, 5, -5 //7
};
uint32_t cubeFaces[] = {
    0, 1, 2, 3, //0
    7, 6, 5, 4, //1
    1, 5, 6, 2, //2
    0, 3, 7, 4, //3
    3, 2, 6, 7, //4
    4, 5, 1, 0 //5
};
uint32_t cubeFaceSizes[] = {
    4, 4, 4, 4, 4, 4
};
uint32_t numCubeVertices = 8;
uint32_t numCubeFaces = 6;

```