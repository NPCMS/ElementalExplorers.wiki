# Rendering

The grass is rendered currently using alpha clipped billboards. As the grass is short and below the player's height, there is little overdraw and results in denser grass than the single strand method for the same performance.
The grass shader has custom translucent lighting and takes in a texture to tint the grass different colours depending on it's view position and another dynamic texture for vertex displacement in respect to the wind.

# Merged Mesh System

The current grass system places the grass on the terrain and masks it using a Compute shader in the node pipeline. Grass is then split into chunks of a small size and all the meshes are merged into one mesh renderer (or multiple if LODs are used).
This is performant however has a massive memory overhead. A scene with grass at a density of 3 and no LODs will be around 4GB large at 500x500, and 14GB at 1000x1000. This would be even larger in non-urban areas.

Therefore, a different system may need to be utilised if memory overhead becomes a problem.

# Performance tests

A standardised scene is created to test the grass. There is a 1000/1000 plane with a density of 1 and the grass has a random position and rotation to mimic player conditions. This results in a total of 1000000 instances which will be less than the total density of the terrain (so higher memory) but less than would be rendered on screen at once (possibly lower CPU/GPU time). All randomness will be deterministic with a constant seed to reduce and performance differences between specific layouts. The code will be run in editor and analysed in the profiler, with the 'Other' tab removed to ignore possible editor overhead.

To reduce editor overhead further, all lighting/rendering options in editor window will be disabled and no object will be selected, as sometimes selecting particular objects reduces performance.

The player will also be run maximised on the 1920x1080 monitor on the lab machines.

The camera will be above the grass to reduce overdraw and make sure all of the grass is contained within the frustum as no culling should be a part of the optimisation.

Other possibilities (e.g. using StaticBatchingUtility or CommandBuffer.DrawMeshInstanced) are too inefficient in this situation and are not worth the write up.

I will attempt to profile:
* Batching all grass into one large mesh using combinations
* Batching grass into multiple meshes using combinations
* Using Graphics.DrawMeshInstanced to batch 1023 instances into a single call
* Using Graphics.DrawMeshInstancedIndirect

I will record CPU and GPU time, FPS and memory.
Although some methods may perform better, they may be more difficult to cull effectively these tests are not absolute.

# Indirect Instancing System
I have currently opted for a system using Graphics.DrawMeshInstancedIndirect. It has similar performance to batching grass into meshes with a much lower memory overhead. Only one mesh is stored and some textures for masking/clumping which can be optimised for size. The only performance downsides is current positions have to be calculated every frame via compute shader and culling has to be written ourselves.

The benefit of this system over other instancing is that all data is kept within the GPU as shown in the system diagram below:

![GrassInstancing](https://user-images.githubusercontent.com/78446917/219977023-faa58b20-c56a-49bf-bc76-6329cd7757b0.jpg)

The only data sent from CPU to GPU is the initial parameters, updates of the camera orientation for culling and positioning and the mesh/material. The rest is contained by the GPU and not accessed directly by the CPU, only through command calls like Dispatch.

The initial parameters are set on the compute shader at the start (e.g. grass size, mask/clumping textures etc.). On each frame, the MeshPropertiesBuffer append buffer's counter is set to 0, effectively clearing the buffer. Then, camera orientation is sent and the compute shader is dispatched to update the buffer containing the orientation of the grass instances. As the number of instances could be variable (depending on the number culled), the CopyCount function is called and the gpu copies the number of instances in the counter to the ArguementBuffer. This avoids the CPU having to read the data to get the count as moving data from CPU <-> GPU is inefficient.

The CPU then calls for the meshes to be drawn, providing a mesh and a material. The GPU takes the argument buffer and the property buffer and draws all of the grass in one draw call.

## Optimisations

The current optimisations being considered are as follows:
* LODs. Not sure most efficient way to do this, could be by having buffers and sending another DrawMeshInstancedIndirect call for each LOD, not sure if you can specify sub-mesh per instance.
* Variable density. Right now the density is constant, however as long as the positions are constant you could decrease the density with distance without it being very visible to the player due to occlusion from grass in-front. This could be done simply by skipping every other position after a certain distance, halving the density.
* Efficient frustum culling. 

### Frustum Culling
Currently, all grass in a square grid around the camera is considered. Each cell in that grid is tested whether or not it is in the frustum (dot product with the camera forward) and is discarded if not. This means over half of the cells end up being discarded. Although I believe the compute shader is not the bottleneck of the of the system, this could make other optimisations like variable density easier to implement.

The difficulty with this algorithm is that each calculation is stateless and independent.

Pseudocode for a culling function. Camera orientation is given as a 4x4 matrix to simplify, however in practice this would most likely be the camera position, forward vector and right vector independently.
```
float2 GetCellPosition(uint index, float4x4 cameraOrientation, float fov, float cellSize)
{
    cellPosition = position of cell at given index within the frustum (possibly with density depending on distance)
}
```

The diagram below shows a visual for frustum culling:
![FrustumCulling](https://user-images.githubusercontent.com/78446917/219977013-2ffb49fb-83a6-4f5e-92c9-8dc58acd3bb8.jpg)

