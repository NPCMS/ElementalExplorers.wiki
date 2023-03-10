# Road Network

The road for each chunk is represented as a undirected graph. Nodes are intersections / junctions and edges are the roads.

Node: 
* ulong of OSM node
* location (lat long)

Edge:
* road type
* road length
* points along edge (from source to target)

## Creating the network

The network is made from only the ways fetched from the server. (Nodes only contain traffic lights / crossings etc, Relations only contain large pedestrian areas). All the nodes inhabiting the ways are collected into a set and requested from the server in batches. A graph is then made by connecting the nodes in the way together with edges. As junctions have shared nodes this forms the entire network between the ways.

To reduce the number of nodes in this network nodes with degree 2 are merged into the surrounding edges.

-- WIP --