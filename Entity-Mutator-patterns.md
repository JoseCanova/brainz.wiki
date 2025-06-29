Welcome to the brainz wiki!
# Entity Mutator Patterns and JPA Nullability

This page captures the recommended patterns for implementing mutator methods in Java JPA entities, especially as used in this repository. These patterns help keep the codebase consistent and robust, and ensure correct mapping between Java objects and database schema constraints.

---

## Table of Contents
- [General Principle](#general-principle)
- [Pattern 1: Mutable Field, Nullable Column](#pattern-1-mutable-field-nullable-column)
- [Pattern 2: Mutable Field, Not Null Column](#pattern-2-mutable-field-not-null-column)
- [Decision Table](#decision-table)
- [Example Implementations](#example-implementations)
- [References](#references)

---

## General Principle

The implementation of mutator methods for entity fields should match the JPA `@Column(nullable = ...)` annotation. This ensures that the code's behavior matches the database schema's expectations regarding null values.

---

## Pattern 1: Mutable Field, Nullable Column

**When:**  
- The JPA annotation is `@Column(nullable = true)` (the default).
- The database column allows `NULL` values.

**Implementation:**
```java
@Column(name="description", nullable=true)
private String description;

@Override
public Optional<String> description(@Nullable String description) {
    return Optional.ofNullable(description).map(p -> this.description = p);
}
```
- The parameter is annotated with `@Nullable` (if available in your codebase).
- The implementation uses `Optional.ofNullable(...)` to safely allow for nulls.

---

## Pattern 2: Mutable Field, Not Null Column

**When:**  
- The JPA annotation is `@Column(nullable = false)`.
- The database column does **not** allow `NULL` values.

**Implementation:**
```java
@Column(name="description", nullable=false)
private String description;

@Override
public Optional<String> description(String description) {
    return Optional.of(description).map(p -> this.description = p);
}
```
- The parameter is **not** annotated as `@Nullable`.
- The implementation uses `Optional.of(...)`, which throws a `NullPointerException` if null is passed, enforcing the non-null contract.

---

## Decision Table

| Column Nullability     | Mutator Parameter      | Optional Usage           | Allows null?        |
|----------------------- |---------------------- |------------------------- |---------------------|
| `nullable = true`      | `@Nullable String`    | `Optional.ofNullable()`  | YES                 |
| `nullable = false`     | `String`              | `Optional.of()`          | NO                  |

---

## Example Implementations

### Example: Nullable Field

```java
@Column(name = "comment", nullable = true)
private String comment;

public Optional<String> comment(@Nullable String comment) {
    return Optional.ofNullable(comment).map(c -> this.comment = c);
}
```

### Example: Not Null Field

```java
@Column(name = "artistName", nullable = false)
private String artistName;

public Optional<String> artistName(String artistName) {
    return Optional.of(artistName).map(a -> this.artistName = a);
}
```
## Using `@NonNull` to Enforce Non-nullability

When your JPA entity field is annotated as `@Column(nullable = false)`, it must never be set to `null`. To enforce this semantic correctness at the code level, use the `@NonNull` annotation from `org.springframework.lang`. This is especially helpful for static analysis tools and makes your intent clear to other developers and IDEs.

**Example:**

```java
import org.springframework.lang.NonNull;

@Column(name = "description", nullable = false)
private String description;

/**
 * Sets the description.
 * @param description the new description, must not be null
 * @return an Optional containing the new description
 */
public Optional<String> description(@NonNull String description) {
    return Optional.of(description).map(p -> this.description = p);
}
```

**Key Points:**
- The `@NonNull` annotation on the parameter documents and enforces that `null` is not an acceptable value.
- If `null` is passed, `Optional.of(description)` will throw a `NullPointerException`, matching the database constraint.
- IDEs and static analysis tools will highlight any incorrect usage.

> **Tip:**  
> Always use `@NonNull` for parameters of mutator methods when the corresponding JPA column is `nullable = false`. This ensures your code and your database schema are aligned for null safety.
---

## References

- JPA `@Column` documentation: [Oracle JPA @Column](https://docs.oracle.com/javaee/7/api/javax/persistence/Column.html)
- Java Optional: [Java SE Documentation](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html)
- Project entity examples:  
  - [Area.java](https://github.com/JoseCanova/brainz/tree/main/brainz/src/main/java/org/nanotek/brainz/base/entity/src/main/java/org/nanotek/brainz/base/entity/Area.java)
  - [Artist.java](https://github.com/JoseCanova/brainz/tree/main/brainz/src/main/java/org/nanotek/brainz/base/entity/src/main/java/org/nanotek/brainz/base/entity/Artist.java)
  - [Genre.java](https://github.com/JoseCanova/brainz/tree/main/brainz/src/main/java/org/nanotek/brainz/base/entity/src/main/java/org/nanotek/brainz/base/entity/Genre.java)
  - [ArtistAliasType.java](https://github.com/JoseCanova/brainz/tree/main/brainz/src/main/java/org/nanotek/brainz/base/entity/src/main/java/org/nanotek/brainz/base/entity/ArtistAliasType.java)
  - [ArtistType.java](https://github.com/JoseCanova/brainz/tree/main/brainz/src/main/java/org/nanotek/brainz/base/entity/src/main/java/org/nanotek/brainz/base/entity/ArtistType.java)

---

> **Note:**  
> Always align your Java mutator methods with database schema constraints. Consistency in this pattern helps avoid runtime errors and makes code more maintainable and self-documenting.

