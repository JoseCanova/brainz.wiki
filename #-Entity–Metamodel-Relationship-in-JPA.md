![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjWfvT0xMvgXxuOf_bUU8GFxUgmU1EwVmQA0P0RT5rxvhtDdEgHwVw21zE6MZCOUX44uUh5kOcy_xDq75LCgH1-MmKcn_bmY1eI4K4NYfkhCAcRbZI1EkV3JCU7CXgVllo2aUTYX8MDEW5wExEpbtcCEHCwaU63kIAbAM91HSQYBQAGrOFQzh1hpI7AFTE/w438-h291/entityy_metamodel.png)

# Entity–Metamodel Relationship in JPA

## Defining the Domains X and Y

* Domain X: the set of Java classes annotated with `@Entity`.
* Domain Y: the set of Java classes annotated with `@StaticMetamodel`.

JPA’s Metamodel API (via [`EntityManager.getMetamodel`](https://EntityManager.getMetamodel)`()`) ties these together at runtime, letting you navigate from an `EntityType<X>` to its corresponding generated metamodel class, and vice versa.

---

## Bidirectional Functions: f and g

We introduce two pure functions to formalize the “direct relation”:

### Function $$f: X \\to Y$$

### In Computational Terms














We treat the mapping between entity and metamodel classes as a pair of inverse functions:

$$f: X \\to Y$$ assigns each @Entity class a unique generated @StaticMetamodel class.

$$g: Y \\to X$$ recovers the original @Entity from its metamodel.

These functions satisfy the bijection properties:

* For each entity class (x \\in X),\
  (f(x)) is the static metamodel (y \\in Y) that JPA generated for `x`.

* In code, this is akin to:

  ```java
  metamodel.entity(x).getJavaType();

  ```
