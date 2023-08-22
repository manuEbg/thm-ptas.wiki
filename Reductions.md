# Reductions of the input graph

## The idea

Due to the fact that the maximum independence set is an NP-hard problem, it is particularly advantageous if the underlying graph is as small as possible. However, it is not possible to limit the input size. However, if the graph is made smaller, this may have an impact on the solution. Therefore, there are **reduction rules**. 

These rules reduce the solution of the problem for a large graph to the solution for a smaller graph. This is done by performing various operations to reduce the size of the graph, of which the effects on the solution are known. Then, the problem is solved for the reduced graph. The solution for the original graph is then reconstructed from the solution using the knowledge of the reductions. The reductions should also be used for the donuts after the ring decomposition. 

## The reduce operations

The reduction rules applied in this project use the following two reduction operations: First, it is possible to **remove** nodes. This deletes the node itself and all its adjacent edges. On the other hand, it is possible to **merge** two nodes. In this case, one of the two nodes is deleted. From the other node, edges are added to all nodes with which the deleted node is adjacent. 

## Reduction rules 

### Nodal fold reduction

In the **node fold reduction**, nodes with exactly two neighbors that are not adjacent to each other are considered. This node is merged with one of its neighbors and the remaining node is merged with the other neighbor. 

If the leftover node is in the solution, then the two neighbors of the inner node are added to the solution and otherwise the inner node itself. 

### Isolated clique reduction

In **isolated clique reduction***, cliques are considered. These are groups of nodes whose members are all adjacent to each other. If a node is found that is part of a clique but has no neighbors outside the clique, then all members of the clique can be removed. In the end, the isolated node must be added to the solution. 

### Twin reductions

In **twin reduction**, pairs of nodes are considered that are not adjacent to each other, but both have exactly three neighbors that are identical to each other. 

In this reduction, two cases must be distinguished: If the three neighbors of the two twins are not adjacent to each other, then two of the three neighbors must be merged with each other and the resulting node must be merged with the third neighbor. The twins themselves must be removed. If the node resulting from the merge is in the solution for the small graph, then the three neighbors are added to the solution. Otherwise, the two twins are added to the solution. 

However, if there are at least two nodes among the three neighbors of the twins that are adjacent to each other, then all five nodes must be removed. In the end, the two twins must be added to the solution. 


### Implementation

Merging all five nodes in the twin reduction produces the same result as deleting the twins and merging the three neighbors. So only neighboring nodes are always merged, which simplifies the implementation of the merge. To determine the reduction possibilities, a fast data structure is used for the graph into which it is transferred. The found reductions are executed on the DCEL builder before the surfaces are built. This way they cannot be destroyed during the reductions. To be able to apply the reductions also for donuts, it must be possible to convert a DCEL into the faster data structure. 