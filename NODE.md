This class represents the nodes on the graph. The class imports/recognizes Edge and Point2D.

Each node has the following: 

## Parameters: 
* _id - an int representing the node
* _pos - the Point2D position of the node on the graph
* weight - initially set to zero, used in Dijskra's Shortest Path
* inEdges - a dictionary of edges entering the node
* outEdges - a dictionary of edges exiting the node

## Functions: 
* getID - returns the node's ID
* getPos - returns the node's position on the graph
* getOutEdges - returns the node's dictionary of outEdges
* getInEdges - returns the node's dictionary of inEdges
* getWeight - returns the node's weight
* setWeight - sets the node's weight to the specified weight 
* add_in_edge - adds the specified edge to the node's dictionary of inEdges
* add_out_edge - adds the specified edge to the node's dictionary of outEdges