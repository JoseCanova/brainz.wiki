```
In graph theory, specifically concerning **plane graphs** (a planar graph drawn on a plane without any edge crossings), Proposition 6.1.13 from Douglas B. West's "Introduction to Graph Theory" states a fundamental relationship between the number of edges and the lengths of the faces.

The proposition is: `if l(Fi) denotes the length of Face Fi in a plane graph, then 2e(G) = Sum l(Fi)`.

Let's break down the terms and then conceptualize the proof:

* **`e(G)`**: This represents the **number of edges** in the graph G.
* **`Fi`**: Refers to a specific **face** (or region) in the plane graph. A plane graph partitions the plane into regions, known as faces. There is always one unbounded (outer) face and one or more bounded (inner) faces.
* **`l(Fi)`**: This denotes the **length of Face Fi**. The "length" of a face is defined as the number of edges in its boundary walk. If an edge is a bridge (meaning its removal increases the number of connected components of the graph), it will appear twice in the boundary walk of a single face, effectively contributing 2 to that face's length. For non-bridge edges, each edge typically forms a boundary between two distinct faces.
* **`Sum l(Fi)`**: This is the sum of the lengths of all faces in the plane graph.

---

### Conceptual Proof: The "Double Counting" Argument

The proof of this proposition is elegant and relies on a simple, yet powerful, **double-counting argument**:

1.  **Consider the Left Side (`2e(G)`):**
    * This expression counts each edge in the graph exactly **twice**. Imagine you have a list of all edges, and for each edge, you tally it twice. So, if you have 5 edges, `2e(G)` equals 10.

2.  **Consider the Right Side (`Sum l(Fi)`):**
    * Now, imagine you go around the boundary of *every single face* in the plane graph and count the edges you encounter.
    * **The Key Insight:** Every edge in a plane graph lies on the boundary of **exactly two faces**.
        * For a typical edge that is part of a cycle (not a bridge), it forms the shared boundary between two *distinct* faces. When you sum the lengths of all faces, this edge will be counted once as part of the boundary of Face 1 and once as part of the boundary of Face 2.
        * For an edge that is a **bridge** (an edge whose removal disconnects a component), it lies on the boundary of only one face. However, when you trace the *boundary walk* of that single face, you will traverse the bridge edge once in one direction and then again in the opposite direction as you complete the boundary walk. Thus, a bridge effectively contributes **twice** to the length of that single face.

3.  **The Conclusion:**
    * Since every edge in the graph contributes exactly `2` to the total `Sum l(Fi)` (either by bordering two distinct faces, or by being traversed twice as part of a single face's boundary), summing the lengths of all faces is equivalent to counting each edge twice.
    * Therefore, `Sum l(Fi)` must equal `2e(G)`.

This proposition is fundamental for understanding Euler's Formula for planar graphs (`v - e + f = 2`, where `v` is vertices, `e` is edges, `f` is faces), as it provides a crucial link between the number of edges and the structure of the faces. It highlights how the topological embedding of a graph dictates these numerical relationships.
```