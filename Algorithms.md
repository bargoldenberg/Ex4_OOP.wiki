In fact, most of the algorithms are the same as the [Ex2_OOP algorithms](https://github.com/bargoldenberg/Ex2_OOP/blob/main/README.md) (same project with improvements) ,  here we will elaborate about those improvements. <br/>

# catchThemAll
`public void catchThemAll(Pokemons p,ArrayList<Integer> headNodes,int sourceNode){...}`




# BestPath
`public ArrayList<Integer> BestPath(Pokemons p, Agent a){...}`

This function's input is set of pokemons, and one agent. and return ArrayList of Integers that represent the nodes of the best path for the agent.<br/>
For each pokemon in the set,  it first check if the pokemon is about to be cough by another agent (each pokemon have a 'Caught' value that indicate it's state). If the Pokemon is 'not caught' it's checks the shortest path to the agent using shortestPathMap function that returns the total path of the shortest path. Then it check how many Pokemons will be catch in this path - the path with the most pokemons in its way will be return. 

# nextPos
`public ArrayList<ArrayList<Integer>> nextPos(Pokemons p, Agents a){...}`
