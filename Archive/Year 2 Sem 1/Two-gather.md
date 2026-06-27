Example of data inputs:

```
roads = [(0,1,4), (0,3,2), (2,0,3), (3,1,2), (2,4,2), (4,5,3)]
tracks = [(1,3,3), (3,4,2), (4,3,2), (4,5,4), (5,1,6)]
friends = [("Grizz", 1), ("Ice", 3)]
```

### Potential Questions/Edge cases
1. Source node is also a friend node
2. What if we needed to go to destination first and then pickup a friend. 
3. multiple friends could be picked up at the same location, 

### Current implementation
1. perform djikstra from source, from destination, and from a pooled friend nodes
2. for the friend nodes, mark every dist[i] as which friend that reached there. There could be multiple so it should be a list of lists.
3. There are 3 cases. friend to pick up is before the source node. 
4. friend to pick up is otw to the destination
5. friend to pick up is after the destination
6. every location either contains a friend or doesnt
7. If they contain a friend, we should preprocess it by including a potential pickup friend that is closest to their original location ( either 0, 1, or 2 stops away from) and has the least amount of travel time 