# Buildings Pipeline

## Diagram

# Terrain Pipeline

## Diagram

# Roads Pipeline

## Explanation
The roads pipeline starts off with the terrain pipeline. It sends of queries to the overpass kumi API to get the roads data. This includes nodes, ways and relations. Unfortunately you have to obtain all nodes in the bbox for each way to have enough nodes to generate a path. We will optimise this by batching the building and road calls to the api into one node eventually. Then in the generate roads classes node, we generate data objects :
public List<Vector2> footprint;
    public Vector2[][] holes;
    public Vector2 center;
    public RoadType roadType;
    public string name;
    public float elevation;

## Diagram