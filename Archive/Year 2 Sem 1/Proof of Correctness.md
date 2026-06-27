#cs/dsa/graphs #cs/dsa/correctness #cs/dsa 

Djikstra:
Claim - for every vertex v which has been removed from the queue, dist[v] is correct

pseudocode

	function djikstra(G=(V,E) s):
		dist[1...n] = inf
		pred[1...n] = 0
		dist[s] = 0
		Q = priority_queue(V[1...n], key(v) = dist[v])
		
		while Q is not empty:
			u = q.pop()
			for each edge adjacent to u:
				relax(u)
	function relax(u):
		if 

prims:
if T is a subset of some MST at the start of some iteration, it is still a subset of some mst at the start of the next iteration

