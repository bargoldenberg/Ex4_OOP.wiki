In fact, most of the algorithms are the same as the [Ex2_OOP algorithms](https://github.com/bargoldenberg/Ex2_OOP/blob/main/README.md) (same project with improvements) ,  here we will elaborate about those improvements. <br/>

# catchThemAll
`public void catchThemAll(Pokemons p,ArrayList<Integer> headNodes,int sourceNode){...}`

This function gets list of Pokemons, ArrayList of nodes and source node (as Int).<br/>
The function is go through the path and retag the Caught argument in each Pokemon on the way to True (indicate he is about to be catch).  

# BestPath
`public ArrayList<Integer> BestPath(Pokemons p, Agent a){...}`

This function's input is set of pokemons, and one agent. and return ArrayList of Integers that represent the nodes of the best path for the agent.<br/>
For each pokemon in the set,  it first check if the pokemon is about to be cough by another agent (each pokemon have a 'Caught' value that indicate it's state). If the Pokemon is 'not caught' it's checks the shortest path to the agent using shortestPathMap function that returns the total path of the shortest path. Then it check how many Pokemons will be catch in this path - the path with the most pokemons in its way will be return. 

# nextPos
`public ArrayList<ArrayList<Integer>> nextPos(Pokemons p, Agents a){...}`

this function returns ArrayList of ArrayLists (yes it is weird). for each Agent it check if he is moving,  if it does - do nothing, if it doesn't it will send him to `BestPath` and add the path (ArrayList) to the allPaths list (ArrayList as well).<br/>
In the end it returns the best path for each Agent that isn't moving. 


![pic](https://i.pinimg.com/originals/85/72/4d/85724d7e6b57ce2ec2c5b842136c4a13.png)
