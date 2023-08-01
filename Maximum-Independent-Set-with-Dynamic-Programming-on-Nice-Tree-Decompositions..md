## Theory

Let $G = (V, E)$ be the input graph and $N = (\chi, T)$ a nice tree decomposition over $G$ according to [these definitions](https://github.com/manuEbg/thm-ptas/wiki/Tree-Decomposition#nice-tree-decomposition).
We define the dynamic programming table $\mathcal{M}$ as follows ($\mathcal{P}(V)$ is the power set $V$):

$$
\begin{array}{lcl}
    \mathcal{M} : \mathbb{N} \longrightarrow \\{ f: \mathcal{P}(V) \longrightarrow \mathbb{Z} \\} & \Longleftrightarrow & \mathcal{M} : \mathbb{N} \times \mathcal{P}(V) \longrightarrow \mathbb{Z}.\\
    \mathcal{M} = i \longmapsto S \longmapsto s & & (i, S) \longmapsto \mathcal{M}[i, S]
\end{array}
$$

The table is a function that maps a specific bag ID $i$ to a set of possible maximum independent sets of vertices in the graph $G$.
Each of these sets $S$ is mapped to the size of the possible maximum independent set $s$ which can be different from the size of $S$.
For convenience, we define that $\mathcal{M}[i, S]$ means the same as the relation $(i, S)$ in $\mathcal{M}$ and $\mathcal{M}[i]$ means the same as the application $M(i)$.
The first returns the size of a given bag and possible MIS, the latter returns the all possible MIS for the given bag.

To compute the maximum independent set, we traverse the Nice Tree Decomposition $N$ in post-order.
Depending on the type of bag we perform the following calculations:

__Leaf bags__ with bag $i$ and vertex $v$ where $B(i) = \\{v\\}:$

$$
\begin{array}{lcl}
    \mathcal{M}[i, \\{ v \\}]     & = & 1\\
    \mathcal{M}[i, \emptyset] & = & 0\\
\end{array}
$$

__Introduce nodes__ with bag $i$, child $c$ and vertex $v$ where $v \notin B(c) \land B(i) = B(c) \cup \\{v\\}:$

$$
\begin{array}{rl}
    \forall S \in \mathcal{M}[c]:\\
    1. & \mathcal{M}[i, S] = \mathcal{M}[c, S]\\
    2. & \mathcal{M}[i, S \cup \\{ v \\}] = \left \\{ \begin{array}{ll}
         \mathcal{M}[c, S] + 1 & \text{if} \\; S \cup \\{ u\\} \\; \text{is independent},\\
        -\infty & \text{otherwise}.
    \end{array} \right.\\
\end{array}
$$

__Forget nodes__ with bag $i$, child $c$ and vertex $v$ where $v \notin B(i) \land B(i) \cup \\{v\\} = B(c):$

$$
\forall S \in \mathcal{M}[c]: \mathcal{M}[i, S] = max \textbraceleft \mathcal{M}[c, S], \mathcal{M}[c, S \cup \\{v\\}] \textbraceright
$$

((Maybe just $v \notin S \implies \mathcal{M}[i, S] = max\\{ \dots \\}$?))

__Join nodes__ with bag $i$, left child $c_l$ and right child $c_r$ where $B(i) = B(c_l) = B(c_r):$

$$
\forall S_l \in \mathcal{M}[c_l]: \forall S_r \in \mathcal{M}[c_r]: S_l = S_r \implies \mathcal{M}[i, S_l] = \mathcal{M}[c_l, S_l] + \mathcal{M}[c_r, S_r] - |S_l|
$$

((Only if $S_l = S_r$?))


## Implementation

The dynamic table is of the following type:
```rust
type DynTable = HashMap<usize, DynTableValue>;

struct DynTableValue {
    sets: Vec<DynTableValueItem>,
}

struct DynTableValueItem {
    mis: HashSet<usize>,
    size: isize,
}
```

A rough overview of the algorithm is as follows:
```rust
let mut dyn_table: DynTable = HashMap::new();

for bag in PostOrderIter::new(&ntd) {
    let children = &node_relations.children[&bag.id];
    let mut entry = DynTableValue::default();

    // Fill the entry.
    match children.len() {
        0 => { ... }, // Leaf node.
        1 => { ... }, // Introduce or forget node.
        2 => { ... }, // Join node.
        _ => assert!(false, "Unreachable"),
    }

    dyn_table.insert(bag.id.clone(), entry);
}
```
