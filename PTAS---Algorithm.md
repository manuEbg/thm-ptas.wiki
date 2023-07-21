## Wording

### Tree Decomposition

A Tree Decomposition of a graph $G$ is a mapping into a tree $G'$ such that each vertex (usually called a bag) $B \in V'$ of the tree $G'$ contains a set of vertices from the original graph $G$ that meets the following requirement:

$$Edge(u,v,G) : u,v \text{ are adjacent in } G$$

$$TDPath(B,B',v) : (v \in B \land v \in B') \land (B = B' \lor Edge(B,B',G') \lor \exists B'' \in G'(TDPath(B,B'',v) \land TDPath(B',B'',v)))$$

$$\forall v \forall u \in V (Edge(u,v) \implies (\exists B \in V'(u,v \in B))\forall B \in V'(\forall v \in B \forall B' in V' (v \in B' \implies TDPath(B,B',v)$$ 

This means, that:
- if vertices $u$ and $v$ are adjacent in $G$ there is a Bag $B$ in $G'$ containing both vertices $u$ and $v$
- all Bags $B$ that contain the same vertex $v$ form a path in $G'$. All bags in this path contain vertex v.

#### Tree Width

A graph $G$ has a tree width of $k$ if a Tree Decomposition of G exists that has no more than $k + 1$ vertices in each bag.

### Doubly Connected Edge List (DCEL)

### Dualgraph

The Dualgraph $DG$ of a planar Graph $G$ contains:
- a vertex for each face of $G$
- an edge between two vertices if their asoziated faces are neighboured in $G$

### Seperators

A Separator for a Graph $G$ is a subset of vertices $S \subset V$ so that $V \setminus C$ is split into two components $A$ and $B$ so that
$\forall u \in A \forall v \in B (\lnot Edge(u,v,G))$. Separating graphs into disconnected components is helpful for the application of _Divide and Conquer_ algorithms.

### Planar Separators

There are multiple ways to separate planar graphs efficently. To compute an approximation using the PTAS for planar graphs we need two different types of planar separators:

### Spanning Tree
A Spanning Tree $ST$ of a planar Graph $G$ can be used to hierarchal separate $G$. This means that the sub tree $ST'$ started from a vertex $v \in ST$ contains all the vertices of a _slice_ of $G$. The outer Hull of that _slice_ is a separator for $G$, separating G in vertices _inside_ the slice and vertices left in $G$.

### Ring-Separator
All vertices in a planar Graph $G$ that have the same distance from a chosen vertex form a ring. Removing these vertices leaves the Graph with two disconnected components. The vertices "inside" the ring, and the vertices "outside" the ring.

### Donut
We call the set of vertices between two Ring-Separators (different distances from the same vertex) a donut.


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
