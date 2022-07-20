A REST API application to simulate a p2p network with a tree topology. Following are the endpoints to interact with the program using HTTP calls

The first one is where a node can request to join the p2p network. In this step we just assign the node to the best-fitting parent (the node with the most free capacity).
With the second endpoint, the node can communicate to the service that it is leaving the network. In this case, we want to reorder the current node tree (not all the network) to build the solution where the tree has the fewest number of depth levels.
The last endpoint will reflect the status of the network, returning a list of encoded strings.
