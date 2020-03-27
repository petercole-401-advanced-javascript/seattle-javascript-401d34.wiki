[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 35 Reading: Graphs ([src](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/graphs.html))

## What are Graphs?
- A graph is a non-linear data structure that can be looked at as a collection of `vertices` (or `nodes`) potentially connected by line segments named `edges`

## Directed v Undirected
### Undirected Graphs
- DEF: each edge is undirected or bi-directional and the graph doesn't move in any direction
- EX: Below, Node C is connected to Node A, Node E and Node B
  - There are no “directions” given to point to specific vertices
  - The connection is bi-directional
  - Vertices/Nodes = `{a,b,c,d,e,f}`
  - Edges = `{(a,c),(a,d),(b,c),(b,f),(c,e),(d,e),(e,f)}`

![undirected-graph](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/UndirectedGraph.PNG "undirected graph")

### Directed Graphs, aka Digraph, but I digress
- DEF: a graph where every edge is directed
- EX: Each node is directed at another node with a specific requirement of what node should be referenced next
  - Vertices = {a,b,c,d,e,f}
  - Edges = {(a,c),(b,c),(b,f),(c,e),(d,a),(d,e)(e,c)(e,f)}

![digraph](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/assets/DirectedGraph.PNG "digraph")

