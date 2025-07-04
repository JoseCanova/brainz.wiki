# Symmetry, Priorities, and Graph Visualization

## 🧩 What Does "Symmetric" Mean Here?

In the context of your priority rounds and graph representation:
- **Symmetric** usually means that if there’s an edge from A to B, there’s an edge from B to A.
- In your database/ORM domain, this is rare unless you have many-to-many relations that are equally used in both directions, or cycles.
- Most real-world relational models are **asymmetric**: Artist → Area (but not Area → Artist), Release → ArtistCredit, etc.

## 🕵️‍♂️ Interpreting Symmetry from the Rounds

Looking at your rounds, the priorities are **not symmetric**:
- Some entities (like ArtistCredit) are always high, others are always low.
- This means the graph is directed, and the "weight" flows in one direction (from roots toward leaves).
- If the graph were symmetric, you’d expect more uniform priorities across entities (everyone referencing everyone else).

## 📈 Imagining the Graph: DOT (Graphviz) Representation

Here's a plausible **directed graph** (asymmetric) based on the entities and typical MusicBrainz/MusicBrainz-like relationships.  
This is **not symmetric** (edges mostly go one way).

```dot
digraph BrainzSchema {
    // Main "hub" nodes
    ArtistCredit;
    AreaType;
    Recording;
    Area;
    Release;
    Medium;
    Label;
    ArtistType;
    Artist;
    Track;

    // Directed edges, as inferred from domain logic
    ArtistCredit -> Recording;
    ArtistCredit -> Release;
    ArtistCredit -> Medium;
    ArtistCredit -> Track;

    Artist -> Area;
    Artist -> ArtistType;
    Artist -> ArtistCredit;

    Recording -> ArtistCredit;
    Recording -> Medium;
    Recording -> Track;

    Release -> ArtistCredit;
    Release -> Label;
    Release -> Medium;
    Release -> Track;

    Medium -> Release;
    Medium -> Track;

    Track -> Recording;

    Area -> AreaType;

    // Lookups
    Artist -> Gender;
    Artist -> Area; // already shown, but emphasizing lookup
    Label -> Area;
    Release -> ReleaseStatus;
    Release -> ReleasePackaging;
    Release -> ReleaseLabel;
    Release -> Language;

    // Alias/Type tables (lookups)
    ArtistAliasType -> Artist;
    ReleaseAliasType -> Release;
    RecordingAliasType -> Recording;

    // Miscellaneous connections
    Label -> LabelType;
    ReleaseGroup -> Release;
    ReleaseGroup -> ReleaseGroupPrimaryType;
    Work -> WorkType;
    Instrument -> InstrumentType;

    // Example of a (rare) symmetric relation (e.g. ManyToMany)
    // Instrument -- Work [dir=both, style=dashed, label="possible M:N"]
}
```

> **Note:** This is a *guessed* structure. Your actual schema may have more or fewer edges, but this gives the flavor of an **asymmetric, directed dependency DAG**.

## 🦄 What Would Symmetric Look Like?

If your schema were symmetric, you’d see something like:

```dot
graph SymmetricExample {
    Artist -- Area;
    Artist -- Recording;
    Release -- Medium;
    Medium -- Track;
    // and so on...
}
```
- Here, edges go both ways (undirected), and priorities for each entity would tend to converge over repeated traversals.

## 📝 Summary

- Your schema is **asymmetric**: priorities "flow" from a few roots/hubs to many leaves.
- The graph is **directed** and (mostly) acyclic.
- "Symmetry" would mean more mutual relationships, which is not the case in your domain according to the observed priorities.
- The DOT/Graphviz representation helps you visualize this directed, hub-and-spoke model.

---

**Paste the DOT code into [Graphviz Online](https://dreampuf.github.io/GraphvizOnline/) to see the structure!**