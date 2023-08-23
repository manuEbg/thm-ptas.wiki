A planar graph is a graph that can be drawn on a plane without intersecting edges.

A planar embedding of a planar graph can be seen as a recipe for creating a planar drawing of the graph.

An often-used data structure for planar embeddings is the [Doubly Connected Edge List (DCEL)](https://de.wikipedia.org/wiki/Doubly-connected_edge_list).

### Vertex merging in the DCEL

Let $u, v, w \in V$ and $a_1, ..., a_6$ be arcs of the DCEL.
Let $a_4, a_5$ and $a_6$ form the inner face of this triangle and $a_1, a_2$ and $a_3$ form other faces.
We now want to merge the vertex $v$ into the vertex $u$.

<img src="https://github.com/manuEbg/thm-ptas/assets/67498772/e49e3f30-c0ee-47d4-bedb-84d9353c906e" width="300">

We remove the arcs $a_1$ and $a_4$ as they are between $u$ and $v$.
That lets the inner face remain with only two edges, making the face invalid.
We then have to remove the arcs $a_5$ and $a_6$.
Since $v$ gets merged into $u$, the source of $a_2$ now has to be $u$.
These actions give the following result.

<img src="https://github.com/manuEbg/thm-ptas/assets/67498772/fd6b5fa6-48bc-4817-801f-7f93d2687c9f" width="200">

We can do it in a similar way with other polygons.
In other cases than triangles, the face is not discarded.

Another case is two triangles next to each other.
Then it is important to merge two arcs when a shared vertex is removed.

## Dualgraph

The Dualgraph $DG$ of a planar Graph $G$ contains:
- a vertex for each face of $G$
- an edge between two vertices if their associated faces are neighboured in $G$