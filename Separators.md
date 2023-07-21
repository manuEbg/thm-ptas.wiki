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