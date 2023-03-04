# Overview

# Serialisation

## Serialise steps:

1. Tiling
2. terrain heights
3. buildings
4. roads

## Tiling

The map is split into [multiple tiles](https://en.wikipedia.org/wiki/Tiled_web_map). This is done at a zoom level of 15, giving a tile width of ~750m. X is positive going east and Y is positive going south.

## terrain height

The terrain data is serialisable from the pipeline. Take height data and flatten from 2 dimensions into 1. Also need to pass in terrain width. All values are floats which are serialisable.

## building data

* array of meshes (vertices, triangles, uvs, normals etc)
* material data 
* local position of each building

## roads
* outputs OSMRoadData classes

# Saving/Loading tiles
1. Load into the scene OSMData. This should already be set up to work for a subset of Bristol. 
2. Look at the ProceduralPipeline component on the DataTest gameobject. The list of tiles under tile queue will be popped as run, for the number of iterations stated. **Always run the pipeline in playmode to avoid having to reset the tile queue each time**.
3. Change the pipeline to TiledPipeline and press play to save the tiles to disk. This will take a while. You will know it's finished when the iterations reach 0.
4. Now you can load the tiles as many times as you like on that computer. Change the pipeline to LoadPipeline and press play to load every tile in the queue.

## Example

Parameters for saving:


<img width="452" alt="Screenshot 2023-03-04 180601" src="https://user-images.githubusercontent.com/78446917/222921829-7872f250-064b-4af2-baff-f612fe8ae438.png">

After pressing play, parameters for loading:


<img width="451" alt="Screenshot 2023-03-04 180709" src="https://user-images.githubusercontent.com/78446917/222921864-9bdd8121-5047-4b91-ac60-b8931daa099c.png">

Pressing play should then load in the tiles from file.

No more than 16 tiles should be used for the grass to work and should make a larger square/rectangle (e.g. 3x3).