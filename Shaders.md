This page will document any shaders and their general use.

# Translucency Shaders

These shaders all have 3 translucency parameters:
* TranslucencyScale is the colour of the translucent light.
* _TranslucencyDistortion is an offset of the translucent light from the normal. Fakes thickness of the material.
* _TranslucencyPower is the power of the dot product for the translucent light. High power gives smaller translucent effect.

## Vegetation Shaders

All of these shaders require the meshes have vertex colours to work correctly.

Features:
* Translucency
* Indirect instancing
* Wind
* Vertex colour use (Red is ambient occlusion (0 = shaded, 1 = in light) and Green channel for wind (0 = no effect, 1 = full wind effect)

### VegetationInstanced

Alpha-clipped shader for wind-effected vegetation with translucency.

### VegetationInstancedSolid

Same as above except not alpha clipped.

### GrassBillboardInstanced

Same features as VegetationInstanced however smoothness and normal vary with distance to reduce aliasing. Also takes a world space tint texture for colour variation.

This shader is designed for grass, but can most likely be repurposed for any very high density foliage.

### GrassSolidInstanced

Same as above except not alpha clipped.