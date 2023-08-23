A Tree Decomposition $(\chi, T)$ of a graph $G = (V, E)$ is a mapping into a tree $T$ such that each vertex (usually called a _bag_) $\chi \subset V$ of the tree $T$ contains a set of vertices from the original graph $G$ that meets the following requirement:

- if vertices $u$ and $v$ are adjacent in $G$ there is a Bag $\chi_i$ in $T$ containing both vertices $u$ and $v$.
- for a vertex $v \in G$ the set of bags $\\{\chi_v \\; \textbar \\; \forall \chi_i \in T: v \in \chi_i\\}$ form a subtree in $T$.

## Tree Width

A graph $G$ has a tree width of $k$ if a Tree Decomposition of G exists that has no more than $k + 1$ vertices in each bag.

## Nice Tree Decomposition

Let $G = (V, E)$ be a graph.
A _nice_ tree decomposition $N = (\chi, T)$ where $\chi$ is the set of bags and $T$ is the tree over $G$, is a tree decomposition with additionals constraints.
We also define $\chi$ as $\chi: \mathbb{N}_0 \longrightarrow \mathcal{P}(V)$ where $\chi_i$ yields the vertices of the $i$-th bag.
Each bag falls in one of the following four categories:

|   | Kind | Definition |
|---|------|------------|
| 1. | __Leaf node__ | $\forall i \in \chi : leaf(i) \Longleftrightarrow \textbar children(i) \textbar = 0 \land \textbar \chi_i \textbar = 1$
| 2. | __Introduce node__ | $\forall i \in \chi : intro(i) \Longleftrightarrow \textbar children(i) \textbar = 1 \land (root(T) = i \lor \exists ! v \in V : v \notin \chi_i \land \chi_{parent(i)} = \chi_i \cup \textbraceleft v \textbraceright$) |
| 3. | __Forget node__ | $\forall i \in \chi : forget(i) \Longleftrightarrow \textbar children(i) \textbar = 1 \land (root(T) = x \lor \exists ! v \in V : v \notin \chi_{parent(i)} \land \chi_{parent(i)} \cup \textbraceleft v \textbraceright = \chi_i)$ |
| 4. |  __Join node__ | $\forall i \in \chi : join(i) \Longleftrightarrow \textbar children(i) \textbar = 2 \land \forall j \in \chi : E_T(i, j) \implies \chi_i = \chi_j$ |

These constraints ensure that the tree decomposition is a binary tree and every bag's vertex set difference to any of its neighbors is at most 1.
