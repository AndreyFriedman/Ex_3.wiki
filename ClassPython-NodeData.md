## init Summary

* self.key = key # store key 
* self.tag = tag # store tag
* self.in_neighbors = {} # dictionary of int(id) and float(weight)
* self.out_neighbors = {} # dictionary of int(id) and float(weight)

## Method Summary

* getKey(self): # get the key back 
* getInNeighbors(self,id: int, dic: dict): # checking if the given node exist in out_neighbors dictionary of every element in the given dictionary
* setOutNeighbors(self,id: int, weight: float): # adding a neighbor to out_neighbors dictionary
* clearOutNeighbors(self): # clearing out_neighbors dictionary
