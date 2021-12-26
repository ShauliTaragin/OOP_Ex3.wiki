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

* v_size(self) - get the number of nodes
* e_size(self) - get the number of edges
* get_all_v(self) - get all the nodes in dict
* all_in_edges_of_node(self, id1: int) - get all the in edges of certain node
* all_out_edges_of_node(self, id1: int) - get all the out edges of certain node
* get_mc(self) - get the modified changes of the graph
* add_edge(self, id1: int, id2: int, weight: float) - add edge to the graph
* add_node(self, node_id: int, pos: tuple) - add node to the graph
* remove_node(self, node_id: int) - remove node from the graph
* remove_edge(self, node_id1: int, node_id2: int) - remove edge from the graph
* set_location(self) - set the location of node if needed 
* caclulate_minmax(self) - calculating the maximum and minimum coordinates 


## _GraphAlgo_

### Parameters:

* graph:DiGraph

### Functions:

* get_graph() - get the graph
* load_from_json(self, file_name: str) - load graph from json file
* save_to_json(self, file_name: str) - convert the graph to json file
* shortest_path(self, id1: int, id2: int) - computes the shortest path between the nodes
* TSP(self, node_lst: List[int]) - the TSP algorithm return the path and the distance
* centerPoint(self) - give the center point
* plot_graph(self) - plotting the graph
* is_connected(self) - check if the graph is connected 
* reverse(self, graph: DiGraph) - reversing every edge in the graph and make new graph
* bfs(self, graph: DiGraph) - runs the BFS algorithm
* find_path(self, nodes: List[Node], graph: DiGraph) - return rather or not there is path between all the nodes


## _MinHeapDijkstra_

### Parameters:

* graph: DiGraph 
* max - the longest distance from the given node
* parents - list of every node closest parent
* heap_nodes - holds the minimum distance from the source to every other node
* extracted - only to ask if already visited

### Functions:

dijkstra_Getmin_distances(self, source_vertex: int, dest: int) - the Djkstras algorithm 
decreaseKey(self, minHeap: MinHeap, newKey, vertex: int) - decrease the key in the heap


## _minHeap_

### Parameters:

* index_of_nodes1 - hold the index of the node in the node_holder list
* node_holder1 - save the nodes in the heap
* heap_size - number of nodes in the heap

### Functions:

* insert(self, node: Node) - insert node to the heap
* heapfyUp(self, pos: int) - compute the node position in the heap
* extractMin(self) - gives the min node
* sinkDown(self, k: int) - pull down the node to the place it should be in
* swap(self, a: int, b: int) - swap to nodes in placement
* isEmpty(self) - ask if the heap is empty
* heapSize(self) - gives the number of node in the heap
