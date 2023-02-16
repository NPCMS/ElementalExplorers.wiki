## Overview

Implementing procedural destruction aims to allow the buildings pipeline to modify the meshes of buildings parameterised by values for quantity of destruction and scale of destruction. It will be implemented by creating a new node for the xNode procedural pipeline. Fundamentally, it will use a Constructive Solid Geometry (CSG) library to perform boolean mesh subtraction between the building and a comparison object. 

## Method

1. Load in a comparison object created in Blender.
2. Automatically place the comparison object(s) at a point(s) along the building.
3. Use a CSG library to perform Boolean mesh subtraction.