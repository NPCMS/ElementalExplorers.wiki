# Precompute Architecture (Scale out by design)
The pipelines will be split into 2 categories, precomputed and runtime. 
Runtime pipelines will be processed in the game after the player has selected a location, this will in general involve nature.
Precomputed pipelines will be run and saved to a database (Firestore most likely) and requested when needed from the server. The data will hopefully be processed into chunks then serialized and stored in the firestore. Then when a user selects a level, the relevant chunks will be requested from the server and sent to the game.

## potential architecture diagram
![Architecture Diagram](https://user-images.githubusercontent.com/43220609/218887278-281e9d78-0662-4a8b-8573-29deaaf38a6a.png)


# Buildings Pipeline

## Explanation
The buildings pipeline starts off with the terrain pipeline. It sends of queries to the overpass kumi API to get the building data. This includes nodes, ways and relations. Then in the generate roads classes node, we generate data objects with the following info :

- public List<Vector2> footprint;
- public Vector2[][] holes;
- public Vector2 center;
- public string name;
- public float elevation;

## Diagram

![Building Pipelines](https://james-millan.github.io/assets/BuildingPipeline.png)

# Terrain Pipeline

## Explanation
The terrain pipeline fetches a bounding box given long/lat coordinates and a width. It then finds the elevation data of this bounding box from OpenTopography. Also uses Bing water mask and satellite to generate a nice looking texture on the terrain. The elevation is then normalised an upsampled.

## Diagram

![Terrain Pipelines](https://james-millan.github.io/assets/TerrainPipeline.png)


# Roads Pipeline

## Explanation
The roads pipeline starts off with the terrain pipeline. It sends of queries to the overpass kumi API to get the roads data. This includes nodes, ways and relations. Unfortunately you have to obtain all nodes in the bbox for each way to have enough nodes to generate a path. We will optimise this by batching the building and road calls to the api into one node eventually. Then in the generate roads classes node, we generate data objects with the following info :
- public List<Vector2> footprint;
- public Vector2[][] holes;
- public Vector2 center;
- public RoadType roadType;
- public string name;
- public float elevation;

Generate game objects are completed, it's created using an assets library path creator made by Sebastian Lague. They are not all connected and I still have to snap each individual node to the terrain rather than having the same elevation for the entire road.
## Diagram

![Roads Pipelines](https://james-millan.github.io/assets/RoadsPipeline.png)