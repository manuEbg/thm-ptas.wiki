A Tree Decomposition of a graph $G$ is a mapping into a tree $G'$ such that each vertex (usually called a bag) $B \in V'$ of the tree $G'$ contains a set of vertices from the original graph $G$ that meets the following requirement:

$$Edge(u,v,G) : u,v \text{ are adjacent in } G$$

$$TDPath(B,B',v) : (v \in B \land v \in B') \land (B = B' \lor Edge(B,B',G') \lor \exists B'' \in G'(TDPath(B,B'',v) \land TDPath(B',B'',v)))$$

$$\forall v,u \in V : (Edge(u,v) \implies \exists B \in V': u,v \in B) \land (\forall B,B' \in V': \forall v \in B: v \in B' \implies TDPath(B,B',v))$$ 

This means, that:
- if vertices $u$ and $v$ are adjacent in $G$ there is a Bag $B$ in $G'$ containing both vertices $u$ and $v$.
- for a vertex $v \in G$ the set of bags $B_v \subseteq G'$ containing $v$ form a subtree in $G'$.

## Tree Width

A graph $G$ has a tree width of $k$ if a Tree Decomposition of G exists that has no more than $k + 1$ vertices in each bag.

## Nice Tree Decomposition

Let $G = (V, E)$ be a graph.
A _nice_ tree decomposition $N = (\chi, T)$ where $\chi$ is the set of bags and $T$ is the tree over $G$, is a tree decomposition with additionals constraints.
The function $B : \chi \to \mathcal{P}(V)$ assigns each bag its vertices. Each bag falls in one of the following four categories:

|   | Kind | Definition |
|---|------|------------|
| 1. | __Leaf node__ | $\forall x \in X : leaf(x) \implies \textbar children(x) \textbar = 0 \land \textbar B(x) \textbar = 1$
| 2. | __Introduce node__ | $\forall x \in X : intro(x) \implies \textbar children(x) \textbar = 1 \land (root(T) = x \lor \exists ! v \in V : B(parent(x)) = B(x) \cup \textbraceleft v \textbraceright$) |
| 3. | __Forget node__ | $\forall x \in X : forget(x) \implies \textbar children(x) \textbar = 1 \land (root(T) = x \lor \exists ! v \in V : B(parent(x)) \cup \textbraceleft v \textbraceright = B(x))$ |
| 4. |  __Join node__ | $\forall x \in X : join(x) \implies \textbar children(x) \textbar = 2 \land \forall x' \in X : E_T(x, x') \implies B(x) = B(x')$ |

These constraints ensure that the tree decomposition is a binary tree and every bag's vertex set difference to any of its neighbors is at most 1.
