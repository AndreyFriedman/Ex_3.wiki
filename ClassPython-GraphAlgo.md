## init Summary

* self.graph = g # creating the graph tha can use the algorithms

## Methods Summary

* get_graph(self): # returning the graph
* load_from_json(self, file_name: str): # loading a json file
* save_to_json(self, file_name: str): # saving a file to json format
* shortest_path(self, id1: int, id2: int): # returning the shortest distance between id1 and id2 and the path as a list
* transpose(self): # This function is taking the graph and returning the transpose graph
* connected_component(self, id1: int): # Determine the scc of a certain node
* dfs(v:int,graph:DiGraph): # DFS algorithm implementation inside the scc function since it's used only here
* connected_components(self): # return list of all connected components in the graph
* plot_graph(self): # drawing the graph, the nodes and arrows between them
* checkGoodRandomSpawning(self, dic: dict, pos: float, bol: bool): # making sure that the random position that we got dont too close to another node that we already have or that they dont stay at the same place