
Question 18 Two paths in a graph are edge disjoint if they have no edges in common. Given a directed graphG with E edges and V vertices, we would like to determine the maximum number of edge-disjoint paths from vertex s to vertex t with an algorithm that runs in time complexity O(E*V). Describe how to determine the maximum number of edge-disjoints−t paths; justify why it works and why your solution is within the time complexity.

1. For every pair of vertices (u, v), give them capacity of 1.  
2. run folk-fulkerson starting at S and ending at t. 
3. the maximum number of edge-disjoints is exactly the min cut of the graph. the total outgoing flow of s/ incoming flow of t.
4. the maximum number of paths is bounded by min(total capacity of outgoing edges of s, total capacity of incoming edges of t)
5. the algorithm is designed to to find all augmenting paths of the graph.
6. the flow only ever increases by 1 whenever we find a new augmenting path that has a bottleneck flow of 1. since the incoming edges of t all have flow 1, the only way to increase flow is if it finds another augmenting path that uses one of the incoming edges of t that hasnt had flow, and one of the outgoing edges of s that hans had flow. 
7. O(maxflow * E) It is possible for it to increase a flow by 1 for every augmenting path found. it is possible that there is a path s - v - t for all v. Hence the max flow is v . 
8

Question 21 You are running a tennis tournament for your local community. There are a total of N participants. Each participants have their own Elo rating in the range of 0 to 3000. The Elo rating for each of the participants are stored in a list [P , P , P , ..., P ] where P is the Elo rating for participant i. This list is not sorted. You want to break the tournament down into 2 categories: The professional level where the top-20% in Elo ratings would participate in. The amateur level where the remaining bottom-80% in Elo ratings would participate in. For each of the categories: The top-16 highest rated participants will automatically be qualified to the double-elimination playoff brackets. The remaining participants will need to participate in the group stage to qualify for the playoff. Describe an efficient algorithm to group the participants into their respective categories and tournament stages.
1. run quickselect(list, 0.8n). this partitions the list into the bottom 80 and the top 20 and returns the index that is the 80th percentile. 
2. run quickselect(list, 0, index i, len(list(0)))


Problem 2. Recall the concept of a directed acyclic graph (DAG). A path cover of a DAG is a set of paths that include every vertex exactly once (multiple paths can not touch the same vertex). Note that path covers can include paths of length 0 (i.e., paths that contain a single vertex but no edge at all). A minimum path cover is a path cover consisting of as few paths as possible. Devise an efficient algorithm for finding a minimum path cover of a DAG. [Hint: Use bipartite matching]

create a bipartite matching with a copy of every vertex on both sides. for every pair (u,v) that has an edge in the original graph, make an edge with capacity 1. when we run the max flow, all vertices with a flow indicates that it is in a path. if the vertices that dont have flow, it either means that they are on their own, ie their path is just themselves, or they are in a path. so the number of paths = |V| - 