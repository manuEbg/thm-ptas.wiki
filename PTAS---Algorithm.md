## Wording
### Doubly Connected Edge List (DCEL)

### Dualgraph

### Ring

All vertices with the same level belong to the same ring.

### Donut

A donut is the part of the graph which is left between two rings after removing them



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
