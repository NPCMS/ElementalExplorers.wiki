## Overview

Implementing procedural destruction aims to allow the buildings pipeline to modify the meshes of buildings parameterised by values for quantity of destruction and scale of destruction. It will be implemented by creating a new node for the xNode procedural pipeline. Fundamentally, it will use a Constructive Solid Geometry (CSG) library to perform boolean mesh subtraction between the building and a comparison object. 

## Method

1. Load in a comparison object created in Blender.
2. Automatically place the comparison object(s) at a point(s) along the building.
3. Use a CSG library to perform Boolean mesh subtraction.

## Issues

The main issue with using CSG in Unity is that there are no robust libraries for it that can handle complex geometry. There are only three libraries which come close to the robustness needed:

- [Realtime CSG](https://realtimecsg.com/)
- [Parabox CSG](https://github.com/karl-/pb_CSG)
- [Unity ProBuilder](https://unity.com/features/probuilder)

Firstly, Realtime CSG does have a scripting API but it has not been updated since 31 Jan 2020 and the documentation is incomplete. It also appears to only allow Boolean mesh operations between primitives and has therefore been ruled out. Secondly, Parabox CSG is comparatively lightweight as it only implements exactly what we need and not much more. It also has enough documentation to use it easily. However, it struggles to handle more complex geometries and has poor error handling, frequently throwing stack overflow bugs at runtime. Finally, there is Unity ProBuilder which should be expected to be the most robust and reliable option as it is a part of Unity's Pro subscription, however, this is not the case as it [implements CSG by calling Parabox CSG](https://forum.unity.com/threads/pro-builder-boolean-removed.800160/#:~:text=The%20ProBuilder%20interface%20to%20these%20functions%20is%20private%2C%20but%20you%20could%20simply%20use%20the%20CSG%20library%20directly.%20See%20https%3A//github.com/karl%2D/pb_CSG). Even if ProBuilder did have a good CSG algorithm it would not matter as it does not expose the methods for scripting and only offers a GUI tool. Overall this makes Parabox CSG as the only viable option and the current route of development. 

After additional testing it has been found that Parabox CSG has too many issues and unhandled exceptions, i.e. causing stack overflow over 50% of the time, to be robust enough for this project. An alternative could be to use a C++ library which may provide the robustness needed but would mean we would have to convert meshes into the data type they use then back again.