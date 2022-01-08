This class represents the graph/map of the game.

This class imports/recognizes Edge and Node.
 
Each graph has the following functions:

## Functions: 
* build_graph - deserializes a json object (dictionary) and creates a list of nodes and edges that represent the graph. 
* v_size - returns the number of nodes in the graph
* e_size - returns the number of edges in the graph
* get_node - returns the node on the graph with the specified ID
* get_edge - returns the edge on the graph with the specified source and destination
* get_all_v - returns a dictionary of all the nodes on the graph
* get_all_e - returns a dictionary of all the edges on the graph
* get_all_in_edges_of_node - returns a dictionary of all the inEdges of the specified node
* all_out_edges_of_node - returns a dictionary of all the outEdges of the specified node
