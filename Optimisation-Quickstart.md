# Overview
Due to the number of meshes and effects rendered in the game, we need to implement some serious optimisations, there are several common methods in unity with differing use cases.
The main number to reduce to improve performance is **Batches**. These can be seen in play mode and are revealed by clicking the stats button. A batch abstractly means a draw call which is data sent to the GPU, the biggest bottleneck we will face is getting data to the GPU hence why reducing draw calls improves performance.

# Methods
## [Static Batching](https://docs.unity3d.com/Manual/static-batching.html)
This means combining several meshes into a single mesh that is sent to the GPU as a whole. This reduces draw calls significantly but can have a lot of overhead and not all meshes can be static batched.

### How to use
- In the editor (pre-runtime) you can tick the static option at the top right in the inspector, this will allow unity to automatically batch the mesh
- At runtime, make all meshes to be batched children of a single parent then call [StaticBatchingUtility.Combine(parent)](https://docs.unity3d.com/ScriptReference/StaticBatchingUtility.Combine.html)

## [GPU Instancing](https://docs.unity3d.com/Manual/GPUInstancing.html)
GPU instancing renders duplicates of a specific mesh using a specific material on the GPU and in essence bypasses the gameObject system entirely. As mentioned above the CPU is the largest bottleneck for optimisation and so using the GPU more is ideal.

### How to use
- In the editor for materials, open a material and tick Enable GPU Instancing.
- For script created meshes, the process is more complicated and involves creating compute buffers and MAT4's to represent the transforms for each of the meshes (unity has a lot of functions built in to help with this process). In code there is also Direct and Indirect instancing methods, they fundamentally do the same thing but indirect requires more work and removes the limit of 1023 instances per call to the function (per draw call). The reason for this is that direct does all the work with compute buffers and GPU communication for you, but as a trade off it uses specific buffer sizes hence the limit on instances.

# Performance comparisons for foliage objects



