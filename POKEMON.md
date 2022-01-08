The Pokemon class imports Edge and Point2D. 

Each Pokemon has the following: 

## Parameters:
* value - amount of points she is worth
* type - if the pokemon is sitting on an edge with a source node that is smaller than its destination node the type is 1, if the source node is greater than the destination node the type is -1
* pos - geographic position on the map
* on_edge - which edge of the map the pokemon is located

## Functions: 
* getValue - returns the Pokemon's value
* getType - returns the Pokemon's type
* getPos - returns the Pokemon's position
* getOnEdge - returns the edge the Pokemon is sitting on