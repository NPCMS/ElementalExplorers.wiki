# Buildings Pipeline

## Diagram

# Terrain Pipeline

## Diagram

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