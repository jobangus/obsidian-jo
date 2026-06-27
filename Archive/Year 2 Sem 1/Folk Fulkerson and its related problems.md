### Problems from Applied 9

Problem 1. Let G be a flow network and let f be a valid flow on G . Prove that the net outflow out of s is equal to the net inflow into t .

Property of a min cut is a way to formally show this. Its properties are:
1. The net flow of edges connecting from S to T are the same from any cut we do. 
2. the minimum capacity of a cut is the maximum flow of the graph.

The first property is what helps us prove this. We can create a cut such that $$ s \in S,\sum u \in T$$
This cut has an outgoing flow of f since it is only f.
and $$t \in T, \sum u \in S$$
has incoming flow f since only flow is going into t. Both have flow f, hence

Problem 2. Consider a variant of the maximum network flow problem in which we allow for multiple source vertices and multiple sink vertices. We retain all of the capacity and flow conservation constraints of the original maximum flow problem. As in the original problem, all of the sources and sinks are excluded from the flow conservation constraint. Describe a simple method for solving this problem.

Create a super source and a super sink. An edge connecting from the super source to a source would have capacity equal to the sum of that source's outgoing edges' capacity.

Similar logic with super sink.


Problem 5. Consider a variant of the maximum network flow problem in which vertices also have capacities. That is for each vertex except s and t , there is a maximum amount of flow that can enter and leave it. Describe a simple transformation that can be made to such a flow network so that this problem can be solved using an ordinary maximum flow algorithm1 .

For every vertex, create two vertices and connect them with a capacity of what the vertex's original capacity is.

Problem 6. Two paths in a graph are edge disjoint if they have no edges in common. Given a directed graph, we would like to determine the maximum number of edge-disjoint paths from vertex s to vertex t . 
(a) Describe how to determine the maximum number of edge-disjoint s − t paths.
1. set all edges with capacity 1.

(b) What is the time complexity of this approach? 

(c) How could we modify this approach to find vertex-disjoint paths (i.e. paths with no vertices in common)?