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

Firstly, Realtime CSG does have a scripting API but it has not been updated since 31 Jan 2020 and the documentation is incomplete. It also appears to only allow Boolean mesh operations between primitives and has therefore been ruled out. Secondly, Parabox CSG is comparatively lightweight as it only implements exactly what we need and not much more. It also has enough documentation to use it easily. However, it struggles to handle more complex geometries and has poor error handling, frequently throwing stack overflow bugs at runtime. Finally, there is Unity ProBuilder...