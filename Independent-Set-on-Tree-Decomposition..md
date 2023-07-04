This is for a normal tree decomposition. Do new research with [this paper](https://studenttheses.uu.nl/bitstream/handle/20.500.12932/19547/thesis_lwgraaff_v2.pdf).

When we want to find the independent set on a tree decomposition, we traverse the tree in post-order.
To remember computations, we save the size of every set in a table $M$.
$M$ is of type $\text{Node} \times U \to \mathbb{N}_0$.
For each node $n$ with bag $b$ two cases are considered:

1. Node $n$ is a leaf node:
  For each $U \subseteq b$ that is an independent set:
    $M(n, U) = |U|$

2. Node $n$ is no leaf node:
  For each $U \subseteq b$ that is an independent set:
    $M(n, U) = |U| + best$ where $best$ is the sum of the best independent sets of all children that intersect with the current bag:
     
$\sum_{i = 1} (max \{  \})$