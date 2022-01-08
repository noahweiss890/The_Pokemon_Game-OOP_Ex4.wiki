## **The Algorithm**
***
# Allocation
Every time a Pokemon appears on the graph, the goal of the algorithm is to allocate the agents in such a way that would maximize the points collected while staying under the allotted calls to server and within the time constraint of the game.

The algorithm we crafted for this program works as follows: 

# Step 1 
Check if the the Pokemon is on the way of any of the agents call list. If it is, add it to the call list in the proper spot. If it is not on the way of any agent, refer to step two.

# Step 2
For each agent, determine the time it would take to collect the Pokemon if it were to be added to the end of its list. Which ever agent can offer the shortest time, add the Pokemon to the end of its list. 

# Step 3
Run TSP on the agent's call list in order to optimize the path it takes to collect its Pokemons.  

# Calling Move
There is also strategy in knowing exactly when to call move. When an agent arrives at a node and now must know where to go next, or when an agent arrives at a Pokemon on its list, a move needs to be made. The algorithm for calling Move is as follows: 

# Step 1
Calculate how long it takes the agent to reach the next node on its list. 

# Step 2 
Add that time to the move list. The move list is always checking if that time has passed in order to know when to call the move. 

# Step 3
Check for a Pokemon on the next edge. If a Pokemon is not on the edge, proceed to step 6.

# Step 4 
Check how long it takes for the agent to reach that Pokemon

# Step 5
Add that time to move list as well. 

# Step 6
Merge move list with existing future move calls in the main.

# Step 7
Sort the future move calls list in decreasing order (because the time of the game is counting down). 
