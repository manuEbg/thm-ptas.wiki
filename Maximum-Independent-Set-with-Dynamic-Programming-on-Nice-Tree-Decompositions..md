## Theory

### Dynamic table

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
    \mathcal{M}[c, S \setminus \\{ v \\}] + 1 & \text{if} \\; v \in S \text{ and } S \\; \text{is independent},\\
    -\infty & \text{otherwise}.
\end{array} \right.\\
$$

__Forget nodes__ with bag $i$, child $c$ and vertex $v$ where $v \notin B(i) \land B(i) \cup \\{v\\} = B(c):$

$$
\forall S \in \mathcal{P}(B(i)): \mathcal{M}[i, S] = max \\{ \mathcal{M}[c, S], \mathcal{M}[c, S \cup \\{v\\}] \\}
$$

__Join nodes__ with bag $i$, left child $c_l$ and right child $c_r$ where $B(i) = B(c_l) = B(c_r):$

$$
\forall S \in \mathcal{P}(B(i)): \mathcal{M}[i, S] = \mathcal{M}[c_l, S] + \mathcal{M}[c_r, S] - |S|
$$

### Reconstruction

For every entry in the table, we save from which child bag and which of the subsets the current set was created.
Consider the following expression as an example.

$$\mathcal{M}[i, S] = max \\{ \mathcal{M}[c, S], \mathcal{M}[c, S \cup \\{v\\}] \\}$$

When $\mathcal{M}[c, S] > \mathcal{M}[c, S \cup \\{v\\}]$, then we save $R[i, S] = (c, S)$, otherwise $R[i, S] = (c, S \cup \\{v\\})$.

We start the reconstruction by finding the maximum value in the entries for the root bag, giving us a bag ID $i$ (the root bag ID) and the best subset $S$.
From any bag ID $i$ and subset $S$ of the dynamic table, we recursively evaluate $R[i, S]$ which yields $(i', S')$ and continue with $R[i', S']$ until we reach a leaf node.
Additionally, we start with an empty set $S_{res}$ and in each step, we add the vertices from $S$: $S_{res} := S_{res} \cup S$.

The algorithm looks like this:

$$
\begin{array}{rcl}
    f : \mathbb{N} \times \mathcal{P}(V) \times \mathcal{P}(V) & \longrightarrow & \mathbb{N} \times \mathcal{P}(V)\\
    f(i, S, S_{res}) & \longmapsto & \left \\{ \begin{array}{ll}
        S_{res} & \text{if} \\; i \\; \text{is the ID of a leaf bag},\\
        f(i', S', S_{res} \cup S) & \text{otherwise, where} \\; R[i, S] = (i', S').
    \end{array} \right.
\end{array}
$$

## Implementation

The implementation is contained in the following files:

```
└───graph
    │   mis_finder.rs
    ├───dyn_table
    │       dt_fast.rs
    │       dt_normal.rs
    ├───iterators
    │       post_order.rs
    │       subset.rs
```

The dynamic table has a simple and an optimized implementation that share a common trait: (location: `src/graph/mis_finder.rs`)

```rust
pub trait DynTable<'a, Set>
where
    Set: ...,
{
    fn get(&self, bag_id: usize, subset: &Set) -> (usize, MisSize);
    fn get_by_index(&self, bag_id: usize, subset_index: usize) -> (&Set, MisSize);
    fn get_max_root_set_index(&self, root_id: usize) -> usize;
    fn put<'b: 'a>(&'a mut self, bag_id: usize, subset: Set, size: MisSize);
    fn add_to_mis(&self, bag_id: usize, subset_index: usize, mis: &mut HashSet<usize>);
}
```

The `MisSize` enum contains a valid and an invalid size.
The latter is used to represent the negative infinity used in the algorithm.

A rough overview of the algorithm is as follows:
```rust
for bag in PostOrderIter::new(&ntd) {
    let children = &node_relations.children[&bag.id];
    let mut entry = DynTableValue::default();

    // Fill the entry.
    match children.len() {
        0 => { // Leaf node.
            table.put(bag.id, BitSet::new(), MisSize::Valid(0));
            table.put(
                bag.id,
                BitSet::from_iter(bag.vertex_set.iter().copied()),
                MisSize::Valid(1),
            );
        },
        1 => { ... }, // Introduce or forget node.
        2 => { ... }, // Join node.
        _ => assert!(false, "Unreachable"),
    }
}
```

The reconstruction table is of the following type:

```rust
type ConstructionTable = Vec<Vec<(Option<usize>, Option<usize>)>>;
```

It is used as a two dimensional table where we index by the bag ID and the i-th set.
We recursively reconstruct the maximum independent set as described in the theory section.
The values of the table are tuples with two optional set indices.
- When both are `None`, the set was not independent and we do not care about it in the reconstruction.
- When the left is `Some(i)` and the right is `None`, we have a forget or introduce node and continue with the child and its i-th set.
- When the left and the right are `Some(i)` and `Some(j)`, we are at a join node and take the maximum from the children i-th and j-th sets.
