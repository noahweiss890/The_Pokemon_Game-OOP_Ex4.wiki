## **Agents**
***
The agent class imports/recognizes Pokemon and Point2D.

Each agent has the following: 

## Parameters: 
* ID 
* value (how many points she has collected at any point)
* src (where she is/was)
* dest (where she is going or -1)
* speed 
* pos (on the map)
* future_calls (a list of the next nodes she will be visiting)
* pokemons (a list of pokemons she is in charge of catching)

## Functions:
* update_agent - updates the agents info throughout the game
* getId - returns the agent's id 
* getValue - returns the amount of points the agent has collected so far
* setValue - updates the agent's value to the value specified (based on the server's information)
* getSrc - returns the where the agent is/was
* setSrc - sets where the agent is/was (based on the server's information)
* getDest - returns where the agent is heading or -1 
* setDest - sets where the agent is going (based on the server's information)
* getSpeed - returns the current speed of the agent
* setSpeed - sets the agent speed (based on the server's information)
* getPos - returns the geographic location of the agent
* setPos - sets the position of the agent (based on the server's information)
* getFuture_calls - returns the agent's future nodes to visit
* setFuture_calls - sets the agent's nodes to visit to specified path 
* delete_pokemon - deletes the specified pokemon from the agent's list of pokemon she is responsible for (because said pokemon was already caught)
* getPokemons - returns the agent's list of pokemon she is responsible for
* add_pokemon - receives a pokemon that was allocated to this agent and a path to that pokemon from the last node on the agents current path and adds it to its future path and to its list of pokemons
*add_pokemon_on_the_way - inserts the pokemon to the agent's list in the proper place since it is already on the way