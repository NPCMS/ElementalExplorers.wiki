# Road Network

The road for each chunk is represented as a undirected graph. Nodes are intersections / junctions and edges are the roads.

Node: 
* ulong of OSM node
* location (lat long)

Edge:
* road type
* road length
* points a long edge (point list from source to target)

## Creating the network

The network is made from only the ways fetched from the server. (Nodes only contain traffic lights / crossings etc, Relations only contain large pedestrian areas). All the nodes inhabiting the ways are collected into a set and requested from the server in batches. A graph is then made by connecting the nodes in the way together with edges. As junctions have shared nodes this forms the entire network between the ways.

( -- TODO maybe -- nodes could be connected with nearby nodes with "ghost" roads to make route planning better. This should be computed at precompute as it's likely to be expensive)

To reduce the number of nodes in this network nodes with degree 2 are merged into the surrounding edges. The two neighbouring nodes point lists area merged with the merged node's location in the middle.

## Loading road chunks (WIP)

The graph is serialised and stored with the rest of the chunk data. As the loaded graph expands over the edge of the chunk, merging two chunks is done by adding all nodes and vertices from one chunk to another. As there will be a overlap in the two graphs this will join them together and the entire road network is maintained.

## Planning routes

A path overview is created, this is a list of locations of points (POIs) of interest which the players will race path. This is done using a greedy algorithm picking the next closest point of interest which hasn't been visited yet. This continues until at least 50% of the POIs have been passed and the final location is the end. This assumes that the POIs are distributed between the start and end points on the race otherwise the route might be in a weird direction.

The route is then formed from running the A star algorithm between the points and a list of locations are extracted from the nodes and edges in the graph.

### Placing Checkpoints

To space the checkpoints evenly their locations are placed growing from the start and end of the race with minimum spacing intervals. This stops when the next placed checkpoint must be within the minimum spacing of the surrounding checkpoints

-- WIP --