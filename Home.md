### **Introduction:**
This project has two parts.
The first part that present a directed weighted graph is located in src->api folders. 
The second part that present a pokemon game is located in src->gameClient folders. 

**### Part one:**

**## The first class: **
**## Node_Data_DS**
This is a node class.
this class purpose is to define a node in a graph and implement different function.
each node has key ,weight, info ,tag, and location.
We can see in this class following functions:
getKey, getLocation, setLocation, getWeight, setWeight, getInfo, setInfo, getTag, setTag, toString, equals.

This class contains an inner class called geoLocation.
GeoLocation class has 3 points: x, y, z that present the location on 3D.
We can see in this class function of equals, toString and distance function that return distance between two objects.

**## The second class:**
**##  WGraph_DS**
this class purpose is to present directed weighted graph that contains several nodes with edges between them.
In this class we used 2 hashMaps, one for all the nodes in the graph, and other to the neighbors and the weight.
We can see that the class contains following functions:
adding and removing a node, connecting and removing an edge between two nodes, returning a collection of all the nodes in the graph, returning a collection of one node's edges, returning a collection of all the node's neighbors, counts the number of changes in the graph, getNode, getEdge, nodeSize, edgeSize, getMc, equals, toString.
This is a graph class that contains inner classes called neighbors, edgeData.
The role of the neighbors class is to represent and save each node's neighbors.
In this class I chose to use data structure type HashMap.
 because it can perform actions by o(1).

The role of the edgeData class represents an edge between two nodes in a graph.
All the edges have a weight that present the distance between two src node to dest node.
Each edge is one-way edge.
each edge has src, dest, weight, Info, tag.
 The functions of this class are getSrc, getDest, getWeight, getInfo, setInfo, getTag, setTag, equals and toString.

**## The third class:**
**##  WGraph_Algo** 
This class purpose is to implement a number of algorithms on a graph.
 I want to give a brief explanation of each algorithm ability:
isConnected -Check if the graph is linkable (This function uses the BFS algorithm), shortestPathDist -counts the length of shortest path between two given nodes (this function uses Dijkstra algorithm), shortestPath- return a list of nodes that represents the shortest path between two given nodes (this function uses Dijkstra algorithm), graph deep copying, saving a graph to a file, restoring the graph from the file (load).

is an algorithm graph class that contains inner class called nodes_GA.
The role of the nodes_GA  class is to represents the set of operations applicable on directional edges in a directional weighted graph, and present his father.
Each node has key, info, weight and node_data father.
 The functions of this class are getKey2 , getInfo2, getWeight2, getFather2, setWeight2, setInfo2,  setFather2, compareTo- comper between 2 Nodes_GA by their weight.
This class was created in order we can save the father in Dijkstra algorithm.

**## The four class:**
**##  GraphJson**
we add this class in order to save and load the graph in a json format.

**### Data Structures:**
**### HashMap:**
HashMap is a Data Structures that store keys and values.
I choose to use hashMap because it can perform actions by o(1).
**### Linked List:**
The LinkedList class is a collection which can contain many objects of the same type, The list has a link to the first container and each container has a link to the next container in the list. To add an element to the list, the element is placed into a new container and that container is linked to one of the other containers in the list.

**### Algorithms:**
**### Dijkstra:**
This algorithm goes through the graph.
It starts with the node he gets (the start node) and find for each node the shortest distance from the start.
It used a priority queue in order to find the father to each node.
It returns a hashmap of nodes that their fathers are update.

**### BFS:**
BFS is a traversing algorithm. 
This algorithm traverses a graph in a breadth motion and uses a queue to remember to get the next node to start a search.
this class check if the graph is connected from src to all the nodes.
This algorithm uses a queue in order to store the nodes and go over the graph.
The algorithm changes the nodes tags from 0 to 1, and in this way check if there is a path from src to all nodes.
If there is a node with tag=0 the graph is not connect.


**### Part Two:**
First of all, the user needs to enter his ID number and level number.
then the game is starting!
The game loads a directed weighted graph and put agents and pokemons on him.
The goal of the game: that the agents catch all the pokemons.
The game rule:  agent can't do more than 10 moves in a one second.

This part has the following classes:
**## Ex2 class: **
this class includes the main function that starts the game.
In the beginning of the game, we use function putAgents.
In this function we locate each agent near the pokemon with the higher value.
We do this in order to try to catch points as much as possible.
The game continues by use the function MoveAgents that choose for the agents where to go.
In order to do this, we use the function nextNode that decides to move each agent toward his closet pokemon.   
This method also prevents from different agents go to the same Pokemon.
Plus, different agents will not go to the same edge if it has some pokemons on it.
nextNode function is calculating the shortest way between the pokemons. 

**## Arena class:** 
This class is the play ground of the game. 
the fields of this class are:
 __gg= directed_weightet_graph,_agents,_pokemons, _info, MIN, MAX. 
the functions of this class are:
 setPokemons, setAgents, setGraph, getAgents ,getPokemons ,getGraph ,getAgents , json2Pokemons, updateEdge, 3 isOnEdge, graphRange, w2f. 

**## CL_Pokemont:**
this class represents a pokemon in the game.
the fields of this class are:
 _edge- edge that the Pokemon is on it, _value, _type, _pos- Pokemon location, min_dist, min_ro.
the functions of this class are:
toString, get_edge, set_edge, getLocation, get type, get value, compareTo.

**## CL_Agent:**
this class represents an agent in the game.
the fields of this class are:
myPokemeon- represents the pokemon the agent need to go to it, _value- values of all the Pokemon the agent ate, _speed and more.
 the functions of this class are:
update, getSrcNode, setNextNode, getLocation, getNextNode, setMyPokemon and more.

**## GameFrame, GamePanel, Label:**
GameFrame class extends JFrame Class and creates the frame for the game. GamePanel class extends JPanel Class and creates the panel for the game on the frame.
With this 2 classes we created the game board, drow in it the graph, the pokemons and the agents.
Lable class extends JFrame and design the opening window of the game.


