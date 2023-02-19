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

