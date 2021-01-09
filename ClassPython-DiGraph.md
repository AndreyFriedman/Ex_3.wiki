## init Summary

* self.nodes = 0 # number of nodes in the graph
* self.edges = 0 # number of edges in the graph
* self.MC = 0 # number of made acctions
* self.nodesdict = {} # dictionary of the nodes in the graph
* self.posdict = {} # the position of every node in the graph

## Methods Summary

* v_size(self): # Returns the number of vertices in this graph
* e_size(self): # Returns the number of edges in this graph
* get_all_v(self): # return a dictionary of all the nodes in the Graph, each node is represented using a pair (node_id, node_data)
* all_in_edges_of_node(self, id1: int): # return a dictionary of all the nodes connected to (into) node_id, each node is represented using a pair (other_node_id, weight)
* all_out_edges_of_node(self, id1: int): # return a dictionary of all the nodes connected from node_id , each node is represented using a pair (other_node_id, weight)
* get_mc(self): # Returns the current version of this graph, on every change in the graph state - the MC should be increased
* add_edge(self, id1: int, id2: int, weight: float): # Adds an edge to the graph.
* add_node(self, node_id: int, pos: tuple = None): # Adds a node to the graph.
* remove_node(self, node_id: int): # Removes a node from the graph.
* remove_edge(self, node_id1: int, node_id2: int): # Removes an edge from the graph.