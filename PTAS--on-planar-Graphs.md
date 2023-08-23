The following algorithm is a parameterized polynomial time approximation scheme (PTAS) to approximate solutions for problems such as _maximum independent set_ on [planar graphs](https://github.com/manuEbg/thm-ptas/wiki/Planar-Graphs). The result solutions have an approximation ratio of $\frac{k}{k+1}$ and the overall complexity of PTAS is $\mathcal{O}(8^k * k^{\mathcal{O}(1)} * n)$.

## Algorithm

The algorithm requires a parameter $k > 1$.
And performs multiple rounds. One for each $i \in \\{0,...,k\\}$. 

1. use BFS to assign each vertex of the graph a level
2. $\forall i : 0 \leq i \leq k$ compute an independent set with params $k$ and $i$
3. select the best solution computed in step 2

### Round

A round with param $k$ and $i$ consists of the following phases:

1. remove each ring where $level(ring) \\; mod \\; k + 1 \equiv i$ and extract donuts
   - we call the removed rings a ring-module
2. Triangulate each donut
3. Approximate tree decomposition for each donut
4. Use tree decomposition to solve problem for each donut
5. Combine solutions of each donut

## Computing _maximum independent set_ on donuts
In order to compute a _maximum independent set_ for a donut with the help of dynamic programming we need a tree decomposition for donut. To do so we use the spanning tree computed to separate the graph into donuts to separate the donuts in different slices. This implementation of PTAS on planar graphs uses the following algorithm to approximate a tree decomposition for a donut.

#### Approximate a tree decomposition

1. Triangulate the donut
2. Build the dual graph for the triangulated donut and remove all edges that are a result of faces being neighboured via an edge contained in the spanning tree
3. $\forall$ vertices in the dual graph: create a bag containing all the vertices in the associated face and their predecessors in the spanning tree.

Since the path from a vertex to the root of the spanning tree contained in the donut is at most $k$ vertices long and the number of vertices per face in triangulated graph is $3$ , the resulting tree decomposition has at most $3k$ vertices in each bag. Therefore it is possible to calculate a _maximum independent set_ in $\mathcal{O}(2^{3k} * k^{\mathcal{O}(1)} * n_d)=\mathcal{O}(8^k * k^{\mathcal{O}(1)} * n_d)$ where $k$ is thickness of the donut and $n_d$ is the number of vertices in that donut.

#### Combining the solutions 

Because there cannot be an edge in between two donuts, the maximum independent set of all the donuts can be combined to an independent set for $G$. Since each vertex of $G$ can only be contained in one donut the complexity to compute this independent set is $\mathcal{O}(8^k * k^{\mathcal{O}(1)} * n)$. where $n$ is the number of vertices in $G$ and $k$ is the maximal thickness of the donuts.


#### Approximation Ratio

The Algorithm finds an independent set with at least the size of $\frac{k}{k+1} \cdot |S_{opt}|$ where $S_{opt}$ is the maximum independent set of the given graph.
 
Assuming each ring-module of the graph contains exactly $\frac{1}{k+1}$ vertices of $S_{opt}$ and we remove one ring-module ($\frac{1}{k + 1} \cdot |S_{opt}|$ vertices of $S_{opt}$) the resulting independent set is at least $\frac{k}{k+1} \cdot |S_{opt}|$.
 
Assuming there is at least one ring-module with more than $\frac{1}{k+1}$ vertices of $S_{opt}$, then there is at least one ring-module with less than $\frac{1}{k+1}$ vertices of $S_{opt}$. 

Since we iterate over all possible $i$'s we will leave this ring-module and compute a independent set with the earlier mentionen approximation ratio.