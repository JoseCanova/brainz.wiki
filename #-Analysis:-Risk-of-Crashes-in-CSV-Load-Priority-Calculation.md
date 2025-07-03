# Analysis: Risk of Crashes in CSV Load Priority Calculation

## Context

- Each CSV file represents a table/entity in the database.
- Entities (tables) are related via foreign keys, forming a directed graph of dependencies.
- The algorithm (in `CsvFileProcessingPriority.processGraphByBreadthFirst`) traverses this graph to generate a "priority queue" for loading CSVs.
- Observed result: Different runs of the algorithm may generate different priority orders.

## Key Question

> If the algorithm is non-deterministic and produces different load orders each round, could some rounds generate a load order that crashes the CSV-to-database process?

---

## 1. Correctness Requirement

For safe loading:
- **Parent tables** (referenced by foreign keys) must be loaded **before** child tables (which reference them).
- This requirement is equivalent to finding a **valid topological sort** of the dependency graph.

---

## 2. Breadth-First Traversal is NOT a Topological Sort

- **Breadth-first traversal** can produce different orders depending on traversal start and graph structure.
- It **does not guarantee** that all parents precede their children in the resulting order.
- Non-determinism (e.g., unordered sets/maps in the graph) increases the risk that a child will be scheduled before its parent.

---

## 3. Scientific Literature

- **Topological sort** is the canonical algorithm for scheduling tasks with dependencies in a Directed Acyclic Graph (DAG).
  - References: 
    - [Wikipedia: Topological sorting](https://en.wikipedia.org/wiki/Topological_sorting)
    - Aho, Hopcroft, Ullman, "Data Structures and Algorithms"
    - Knuth, "The Art of Computer Programming"
- Non-topological order can lead to:
  - Deadlocks
  - Referential integrity (foreign key) violations
  - Transaction failures

---

## 4. What Could Cause a Crash?

- If a child table is loaded before its parent table, any rows with foreign key references will fail to insert, causing **referential integrity errors**.
- If the dependency graph has **cycles** (not a DAG), no valid order exists, and loading will always fail.

---

## 5. Practical Risk Assessment

- **If the algorithm is non-deterministic and not a true topological sort, there is a real risk that some rounds will produce an invalid load order leading to database errors.**
- The risk increases with:
  - More complex dependency graphs
  - Unordered data structures in graph representation/traversal

---

## 6. Recommendations

- **Switch to a standard topological sort algorithm** for ordering CSV loads based on the directed dependency graph.
- Ensure the dependency graph is a DAG (no cycles).
- Use ordered/deterministic collections for graph representation and traversal.
- Add tests to verify that, for any generated order, all parent tables precede their children.

---

## 7. Conclusion

> The current approach, which relies on breadth-first traversal and is affected by possible non-determinism, risks generating a load order that could crash due to referential integrity errors. A topological sort is the scientifically proven and industry-standard method to guarantee a safe load order.

---

**Further reading:**  
- [Topological sorting (Wikipedia)](https://en.wikipedia.org/wiki/Topological_sorting)
- "Data Structures and Algorithms", Aho, Hopcroft, Ullman
- "The Art of Computer Programming", Donald Knuth