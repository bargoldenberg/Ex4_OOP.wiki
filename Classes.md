# [MyDWG](https://github.com/bargoldenberg/Ex4_OOP/blob/main/Graph/MyDWG.java)

This is the same [graph](https://github.com/bargoldenberg/Ex2_OOP/blob/main/src/Graph/MyDWG.java) as Ex2, but with some improvements (for the sake of this game). <br/>
basically this is representation of a directed weighted graph, with two sets (HashMap) - one for nodes ([MyNode](https://github.com/bargoldenberg/Ex4_OOP/blob/main/Graph/MyNode.java)) and one for edges ([MyEdge](https://github.com/bargoldenberg/Ex4_OOP/blob/main/Graph/MyEdge.java)). <br/>

# [MyDWG_Algo](https://github.com/bargoldenberg/Ex4_OOP/blob/main/Graph/MyDWG_Algo.java)

This is the same [graph algorithems](https://github.com/bargoldenberg/Ex2_OOP/blob/main/src/Graph/MyDWG_Algo.java) as Ex2, but with some improvements (for the sake of this game). <br/>
It has algorithems such as shortest path (Dijkstra) and TCP problem implementation (with a greedy algorithm). <br/>
Specifically for this game, we added functions such as [catchThemAll, BestPath, nextPos and more](https://github.com/bargoldenberg/Ex4_OOP/wiki/Algorithms#catchthemall).

# [MyEdge](https://github.com/bargoldenberg/Ex4_OOP/blob/main/Graph/MyEdge.java)

This is the same [edge](https://github.com/bargoldenberg/Ex2_OOP/blob/main/src/Graph/MyEdge.java) implementation as Ex2. <br/>
each edge have source (int), destination (int), weight (double), info (String), tag (int), key (ArrayList<Integer>).<br/>

# [MyNode](https://github.com/bargoldenberg/Ex4_OOP/blob/main/Graph/MyNode.java)

This is the same [node](https://github.com/bargoldenberg/Ex2_OOP/blob/main/src/Graph/MyNode.java) implementation as Ex2. <br/>
each node have location ([3D Point](https://github.com/bargoldenberg/Ex2_OOP/blob/main/src/Graph/Point3D.java)), key (int), weight (double),  info (String), tag (int), and two ArrayLists<Integer> --> one for edges that goes in (their source) ,one for edges that goes out (their destination).<br/>  

# [Agents](https://github.com/bargoldenberg/Ex4_OOP/blob/main/src/Agents.java)

Agent is a **new** class (Compare to Ex2_OOP).<br/>
this class represent a list of [Agents](https://sm.ign.com/ign_ap/screenshot/default/ashwins_78um.jpg). <br/>
each [Agent](https://github.com/bargoldenberg/Ex4_OOP/blob/main/src/Agent.java) has id (int), source (int), destination (int), speed (double), Position (3D Point). <br/>

p.s. there is also a  class named 'AgentClass' for json parsing. 

# [Pokemons](https://github.com/bargoldenberg/Ex4_OOP/blob/main/src/Pokemons.java)

Pokemons is a **new** class (Compare to Ex2_OOP).<br/>
this class represent a list of [Pokemon](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRr9H59iExgTMcNCYaf5dQHSmNLvyHouosKQQ&usqp=CAU). <br/>
each Pokemon has value (double), type (int), Position (Point 3D).


# [GUI](https://github.com/bargoldenberg/Ex4_OOP/blob/main/GraphGUI/GUI.java)
this class builds a gui that displays the graph and the algorithm preforming in real-time.

![GUISCREENSHOT](https://user-images.githubusercontent.com/89586016/148658287-1cda6c44-b6f3-4b84-a8b9-7a4eec6d8150.png)

# Class Diagram

![ex4diagram](https://user-images.githubusercontent.com/89586016/148658268-7aa288ec-3cad-4ac2-935a-33f9d701f5ea.png)

# [Let's Catch Them All !](https://www.youtube.com/watch?v=1w_pJ2a5Jt0&ab_channel=%D7%90%D7%99%D7%AA%D7%99%D7%92%D7%9C-ItaiGal) 

![pic](https://tm.ibxk.com.br/2016/07/19/19183755227514.jpg?ims=1120x420)
