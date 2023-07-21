## Wording

### Tree Decomposition

A Tree Decomposition of a graph $G$ is a mapping into a tree $G'$ such that each vertex (usually called a bag) $B \in V'$ of the tree $G'$ contains a set of vertices from the original graph $G$ that meets the following requirement:

$$Edge(u,v,G) : u,v \text{ are adjacent in } G$$

$$TDPath(B,B',v) : (v \in B \land v \in B') \land (B = B' \lor Edge(B,B',G') \lor \exists B'' \in G'(TDPath(B,B'',v) \land TDPath(B',B'',v)))$$

$$\forall v,u \in V : (Edge(u,v) \implies \exists B \in V': u,v \in B) \land (\forall B,B' \in V': \forall v \in B: v \in B' \implies TDPath(B,B',v))$$ 

This means, that:
- if vertices $u$ and $v$ are adjacent in $G$ there is a Bag $B$ in $G'$ containing both vertices $u$ and $v$.
- for a vertex $v \in G$ the set of bags $B_v \subseteq G'$ containing $v$ form a subtree in $G'$.

#### Tree Width

A graph $G$ has a tree width of $k$ if a Tree Decomposition of G exists that has no more than $k + 1$ vertices in each bag.

### Doubly Connected Edge List (DCEL)

### Dualgraph

The Dualgraph $DG$ of a planar Graph $G$ contains:
- a vertex for each face of $G$
- an edge between two vertices if their associated faces are neighboured in $G$

### Seperators

A Separator for a Graph $G$ is a subset of vertices $S \subset V$ such that $V \setminus S$ is split into two components $A$ and $B$ so that
$\forall u \in A : \forall v \in B : \lnot Edge(u,v,G)$. Separating graphs into disconnected components is helpful for the application of _Divide and Conquer_ algorithms.

### Planar Separators

There are multiple ways to separate planar graphs efficently. To compute an approximation using the PTAS for planar graphs we need two different types of planar separators:

### Spanning Tree
A Spanning Tree $ST$ of a planar Graph $G$ can be used to hierarchal separate $G$. This means that the sub tree $ST'$ started from a vertex $v \in ST$ contains all the vertices of a _slice_ of $G$. The outer hull of that _slice_ is a separator for $G$, separating $G$ in vertices _inside_ the slice and vertices left in $G$.

### Ring-Separator
All vertices in a planar Graph $G$ that have the same distance from a chosen vertex form a ring. Removing these vertices leaves the Graph with two disconnected components. The vertices "inside" the ring, and the vertices "outside" the ring.

### Donut
We call the set of vertices between two Ring-Separators (different distances from the same vertex) a donut.

## Computing _maximum independent set_ on donuts
In order to compute a _maximum independent set_ for a donut with the help of dynamic programming we need a tree decomposition for donut. To do so we use the spanning tree computed to separate the graph into donuts to separate the donuts in different slices. This implementation of PTAS on planar graphs uses the following algorithm to approximate a tree decomposition for a donut.

#### Approximate a tree decomposition

1. Triangulate the donut
2. Build the dual graph for the triangulated donut and remove all edges that are a result of faces being neighboured via an edge contained in the spanning tree
3. $\forall$ vertices in the dual graph: create a bag containing all the vertices in the associated face and their predecessors in the spanning tree.

Since the path from a vertex to the root of the spanning tree contained in the donut is at most $k$ vertices long and the number of vertices per face in triangulated graph is $3$ , the resulting tree decomposition has at most $3k$ vertices in each bag. Therefore it is possible to calculate a _maximum independent set_ in $\mathcal{O}(2^{3k} * k^{\mathcal{O}(1)} * n_d)=\mathcal{O}(8^k * k^{\mathcal{O}(1)} * n_d)$ where $k$ is thickness size of the donut and $n_d$ is the number of vertices in that donut.

#### Combining the solutions 

Because there cannot be an edge in between two donuts, the maximum independent set of all the donuts can be combined to an independent set for $G$. Since each vertex of $G$ can only be contained in one donut the complexity to compute this independent set is $\mathcal{O}(8^k * k^{\mathcal{O}(1)} * n)$. where $n$ is the number of vertices in $G$ and $k$ is the maximal thickness of the donuts

## Algorithm

The algorithm requires a parameter $k > 1$.
And performs multiple rounds. One for each $k_i \in \\{2,...,k\\}$. 

1. use BFS to assign each vertex of the graph a level
2. $\forall k_i \in \\{2,...,k\\}$ compute the solution (See [Round](#Round) for more information)
3. select the best solution computed in step 2


### Round

A round with param $k_i$ consists of the following phases:

1. remove each ring where $level(ring) \\; mod \\; k_i \equiv 0$ and extract donuts
2. Triangulate each donut
3. Build tree decomposition on each Donut
4. Use tree decomposition to find the maximum independent set of each tree decomposition
5. Combine solutions of each Donut
