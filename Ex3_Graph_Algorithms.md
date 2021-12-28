### The Algorithms 

Shortest path: we used the Dijkstra algorithem

## TSP:  
we should find the shortest path that visits all the nodes in an given list . <br>
We took the first node in the list, and checked what is the next node on the list for which he has the shortest path.  <br>
and then for thos node we will check what is the next node on what's left of the list for which he has the shortest path.  <br>
we compute the path in a greedy way to have reasonable running times.  <br>
We did it like this: <br>
For each node in the list: if there is an edge between the two nodes, then calculate the path to be the edge's weight,  <br>
otherwise: do a Dijkstra  <br>

## Center:
for every node we passes all the other nodes and check which node has the minimum distance with this node by the shortest path algorithm.  <br>
from all this distances we choose the biggest distance, and this node is the center  <br>

## Shortest Path:
Returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm  <br>




