## P2P Network Simulator

A REST API application to simulate a **p2p network** with a tree topology. Following are the endpoints to interact with the program using HTTP calls

1. The first one is where a node can request to join the p2p network. 
2. In this step we just assign the node to the best-fitting parent (the node with the most free capacity). With the second endpoint, the node can communicate to the service that it is leaving the network. In this case, we want to reorder the current node tree (not all the network) to build the solution where the tree has the fewest number of depth levels.
3. The last endpoint will reflect the status of the network, returning a list of encoded strings.

***

### How a new node join to the network?

Add the new node to a node which contains most capacity in the network.

case 1: have a node with enough capacity

```
             1(1)
	      | 
	     2(2)
	    /   
	  3(0)  

4 is new node, joint to node 2
	    
             1(1)
	      | 
	     2(2)
	    /   \
	  3(0)  4(0)
```

case 2: there are no capacity to join. so new node will form a new tree

```
             1(1)             
	      | 
	     2(2)
	    /   \
	  3(0)  4(0)

5 is new node, will form a new tree
	    
             1(1)              5(3)
	      | 
	     2(2)
	    /   \
	  3(0)  4(0)
```

case 3: have more nodes with enough capacity. so new node will join to the node which has more capacity

```
             1(1)              5(3)
	      |                 
	     2(2)              
	    /   
	  3(1)  

6 is new node, have enough capacity in node 2, 3, & 5. but 5 has more capacity(3). 6 will join to 5.
	    
             1(1)              5(3)
	      |                 |
	     2(2)              6(2)
	    /   
	  3(1)  
```

### How new node leave from the network?
