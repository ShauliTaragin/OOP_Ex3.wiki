## _Node_

### Parameters:

* key - id of the node
* weight - weight of the node
* geolocation - location of the node by tuple
* tag - used in the BFS algorithm 
* outEdges - the edges that comes out from the node
* inEdges - the edges that get to the node

### Functions:

* add_out_edge(self, weight: float, dest: int) - add edge to the out edges dict
* add_in_edge(self, weight: float, src: int) - add edge to the in edges dict

## _DiGraph_

### Parameters:

* nodes - the nodes of the graph
* numOfEdges - number of edges in the graph
* mc - number of modified changes in the graph

### Functions:


