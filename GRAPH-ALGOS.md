This class holds all of the functions and algorithms that will be used for graphs and imports/recognizes Pokemon, Agent, Graph, Edge, and Node. 

distance is a static function that calculates the distance between two points. 

GraphAlgos has the following: 

## Parameters: 
* _graph - the graph to perform the functions on
* _agents - a dictionary of agents in the game
* _pokemons - a list of pokemons that have been in the game
* _current_pokemons - a list of pokemons that the server tells us are currently on the map, used to paint in the GUI

## Functions: 
* find_edge_with_pokemon - finds the edge the pokemon is located on using an epsilon and the triangle inequality. 
* getGraph - returns the graph 
* getAgents - returns a dictionary of the agents of the game
* getPokemons - returns a list of pokemons in the game
* get_current_pokemons - returns a list of current pokemons 
* add_agent - adds the specified agent to the dictionary of agents
* add_current_pokemon - adds a pokemon to the current pokemon list 
* reset_current_pokemons - empties the current pokemon list
* other functions are explained in their own sections below. 

## time_to_call_move 
This static function calculates how long it takes to get to a Pokemon that is sitting on an edge in milliseconds. This function is important because it is used to determine the timing of when to call move in order to catch the Pokemon at the exact time the agent is passing over it. 

## shortest_path 
This function returns the cost of the shortest path from node id1 to node id2 using Dijkstra's Algorithm and the path itself. 
Click [here](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm) for an explanation on Dijkstra's Algorithm. Or [here](https://github.com/noahweiss890/OOP_Ex3/wiki/Shortest-Path) for further explanation of our function.

## TSP
TSP finds the shortest path that visits all the nodes in the list. It uses helper function closestNodeFinder to locate which node in the list is closest to the current node. run_tsp runs TSP on an agents current calls list.

More information on our TSP function can be found [here](https://github.com/noahweiss890/OOP_Ex3/wiki/TSP#tsp-and-closestnodefinder)

## centerPoint
 This function finds the node that has the shortest distance to it's farthest node. This function uses a helper function eccentricity.

More information on our centerPoint function can be found [here](https://github.com/noahweiss890/OOP_Ex3/wiki/CenterPoint). However, in this project, the function only returns the center node and not the cost as well.

## time_to_complete_calls 
This function calculates how long it will take for the given agent to catch all of the Pokemon on its call list. This function calls shortest_path to determine the quickest way to catch all the Pokemons in the list. The time is divided by the agent's speed and then returned along with the last node in the call list. 

## time_to_complete_calls_with_new_pokemon 
This function calculates how long it will take the given agent to catch the given Pokemon if the Pokemon is added to the end of the agent's call list. The function calls time_to_complete_calls. With the position returned, it then calls shortest_path from the position to the source node of the edge the Pokemon is on. The function returns a tuple of the time it takes to catch this Pokemon, and the path to get there. 

## fastest_agent 
This function is similar to the fastest_elevator function we created for assignments 0 and 1. It checks which agent can catch this Pokemon in the shortest time and returns a tuple of the id of the agent, the path it will take to get there, and the amount of time it will take to catch him. The function iterates through the agents of the game  and calculate how long it will take this agent to complete this call by calling time_to_complete_calls_with_new_pokemon. If this agent offers a shorter time to catch this Pokemon, the min time and path are updated. 

## on_the_way 
This function checks if the specified Pokemon is on the way of any of the agents and returns the id of an agent that has this Pokemon on its way or returns -1 if there is no agent with this Pokemon on its way. The function iterates through the agents of the graph and first checks if the Pokemon is on the agent's next edge to travel. If not, the function then iterates through the agent's future call list and checks if the Pokemon is on this edge. 

## allocate_agent_to_pokemon 
This function allocates the Pokemon to an agent who can catch the Pokemon. First the function checks if there is an agent that has this Pokemon on its way using on_the_way and adds the Pokemon to that agent's call list. If not, the function calculates which agent can catch the Pokemon with the shortest amount of time using fastest_agent and adds the Pokemon to that agent's call list. Then call TSP on the agent's future call list to optimize the route. Finally the function adds the Pokemon to the graph's bank of current Pokemons. 

## call_move 
This function checks when the next move needs to be called and returns a list of all the times of when to call move. Whenever an agent arrives at a node, this function is called in order to determine either when the agent will arrive at the next node to call move or when it will arrive at the Pokemon if there is a Pokemon sitting on the edge the agent is about to cross. 

## choosing_next_edge 
This function determines which agents need to choose their next edge and returns a list of tuples of their choices. This function builds a list of agents that are currently at a node and need to choose which node they will go to next. The choice will be the first spot on the agent's call list.   
 