# Entity–Metamodel Relationship in JPA

## Defining the Domains X and Y

* Domain X: the set of Java classes annotated with `@Entity`.
* Domain Y: the set of Java classes annotated with `@StaticMetamodel`.

JPA’s Metamodel API (via [`EntityManager.getMetamodel`](https://EntityManager.getMetamodel)`()`) ties these together at runtime, letting you navigate from an `EntityType<X>` to its corresponding generated metamodel class, and vice versa.

---

## Bidirectional Functions: f and g

We introduce two pure functions to formalize the “direct relation”:

### Function $$f: X \\to Y$$

* For each entity class (x \\in X),\
  (f(x)) is the static metamodel (y \\in Y) that JPA generated for `x`.

* In code, this is akin to:

  ```java
  metamodel.entity(x).getJavaType();
