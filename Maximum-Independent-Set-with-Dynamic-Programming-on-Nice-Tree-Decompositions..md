## Theory

Main source: [Parameterized Algorithms](https://link.springer.com/book/10.1007/978-3-319-21275-3), page 162-167 by Cygan, M. and others from 2015.

Let $G = (V, E)$ be the input graph and $N = (\chi, T)$ a nice tree decomposition over $G$ according to [these definitions](https://github.com/manuEbg/thm-ptas/wiki/Tree-Decomposition#nice-tree-decomposition).
We define the dynamic programming table $\mathcal{M}$ as follows ($\mathcal{P}(V)$ is the power set of $V$):

$$
\begin{array}{rcl}
  \mathcal{M} : \mathbb{N} \times \mathcal{P}(V) & \longrightarrow & \mathbb{Z}\\
  (i, S) & \longmapsto & s\\
  \mathcal{M}[i, S] & \overset{\text{def}}{=} & M(i, S)
\end{array}
$$

The table maps a tuple of a bag ID and subset of said bag to its maximum independent set size.
For convenience, we define that $\mathcal{M}[i, S]$ means the same as the application $\mathcal{M}(i, S)$ to treat it more like a table than a function.
Consider the bag with ID $5$ and $B(5) = \\{v_0, v_1\\}$.
The subsets of $B(5)$ are $\\{ \emptyset, \\{v_0\\}, \\{v_1\\}, \\{v_0, v_1\\} \\}$.
The table maps $\mathcal{M}[5, \emptyset] = s_1$, $\mathcal{M}[5, \\{v_0\\}] = s_2$, $\mathcal{M}[5, \\{v_1\\}] = s_3$ and $\mathcal{M}[5, \\{v_0, v_1\\}] = s_4$ where $s_1, s_2, s_3, s_4$ are the sizes of the maximum independent set.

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
\forall S \in \mathcal{P}(B(i)): \mathcal{M}[i, S] = \left \\{ \begin{array}{ll}
    \mathcal{M}[c, S] & \text{if} \\; v \notin S\\
    \mathcal{M}[c, S \setminus \\{ v \\}] + 1 & \text{if} \\; v \in S \land S \cup \\{ v\\} \\; \text{is independent},\\
    -\infty & \text{otherwise}.
\end{array} \right.\\
$$

__Forget nodes__ with bag $i$, child $c$ and vertex $v$ where $v \notin B(i) \land B(i) \cup \\{v\\} = B(c):$

$$
\forall S \in \mathcal{P}(B(i)): \mathcal{M}[i, S] = max \textbraceleft \mathcal{M}[c, S], \mathcal{M}[c, S \cup \\{v\\}] \textbraceright
$$

__Join nodes__ with bag $i$, left child $c_l$ and right child $c_r$ where $B(i) = B(c_l) = B(c_r):$

$$
\forall S \in \mathcal{P}(B(i)): \mathcal{M}[i, S] = \mathcal{M}[c_l, S] + \mathcal{M}[c_r, S] - |S|
$$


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
