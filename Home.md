Welcome to the travelling-salesman-problem wiki!
# What is Traveling Salesman Problem?
imagine that a salesman needs to deliver some products to 10 cities including the one that one that he is in, but as you must know today he and his wife are celebrating their anniversary and he wants to spend as much time as possible with her so he needs to take the roads that will save him time he looked into a map to decide which roads to take and the problem is how can he determine the tour that will take minimal time to pass which we call the optimal tour.
## An abstract description to the problem.
The reader need to be familiar with the following definitions: 

**Graph:** for a set of vertices(points) ![v] and a set of edges(lines) ![e] such that every edge connects two vertices, a graph ![g] is the ordered pair ![ve].   
  
* **Weighted Graph:** It is a graph where each edge is given a numeric value(weight).

* **Directed Graph:** Is a Graph or Weighted Graph in which each edge is associated with a direction

* **Path:** Is a sequence of vertices and their connecting edges such that the edges are distinct. 
 
* **Cycle:** Is a path that its sequence of vertices starts and ends with the same vertex. 

* **Hamiltonian Cycle:** Is a cycle in which each vertex is visited once except the first one.

so what we need to do to help the salesman is to consider each city as a node and the roads between them to be the edges and the time it takes to pass a road will be the weight of its corresponding edge so we will have a weighted directed graph and the problem is how to find the Hamiltonian cycle that have the minimum sum of edge weights(optimal Hamiltonian cycle).  
# A Dynamic Programing Approach To Solve The Problem 
_content not added yet_


[v]: http://chart.apis.google.com/chart?cht=tx&chl=V 
[e]: http://chart.apis.google.com/chart?cht=tx&chl=E
[g]: http://chart.apis.google.com/chart?cht=tx&chl=G
[ve]: http://chart.apis.google.com/chart?cht=tx&chl=(V,E)