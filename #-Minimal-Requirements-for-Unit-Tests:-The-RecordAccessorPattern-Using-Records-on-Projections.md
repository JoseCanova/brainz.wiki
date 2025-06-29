# Minimal Requirements for Unit Tests: The RecordAccessorPattern Using Records on Projections

This guide describes the minimal requirements for writing unit tests using the **RecordAccessorPattern** in the context of the MusicBrainz-based project. The pattern leverages Java records as projection interfaces for repository queries, resulting in concise, type-safe, and immutable data retrieval.

## Overview

The pattern uses:
- **Repository accessors** that return projections as Java records.
- **Unit tests** that validate repository methods using these projections.
- **Record interfaces** that define the structure of the projections.

This approach is exemplified in the `GenreServiceTest.java`, which tests the repository's `findByGenreName` and `findByGenreId` methods using the `GenreRecord` projection and the `GenreNameAccessor` interface.

---

## Key Components

### 1. Record Projection (`GenreRecord.java`)

A Java record that implements the desired entity interface and is used as a projection for repository methods.

```java
// src/main/java/org/nanotek/brainz/base/record/GenreRecord.java
@JsonIgnoreProperties(ignoreUnknown = true)
public record GenreRecord(
    @NotNull Long genreId,
    @NotNull UUID gid,
    @NotEmpty String genreName
) implements GenreEntity {
    @JsonCreator
    public GenreRecord(@JsonProperty("genreId") Long genreId,
                       @JsonProperty("gid") UUID gid,
                       @JsonProperty("genreName") String genreName) {
        this.genreId = genreId;
        this.gid = gid;
        this.genreName = genreName;
    }
}
```

### 2. Accessor Interface (`GenreNameAccessor.java`)

Defines the accessor method used on the repository, returning the projection (`GenreRecord`):

```java
// src/main/java/org/nanotek/brainz/base/repository/accessor/GenreNameAccessor.java
public interface GenreNameAccessor<T> {
    Optional<T> findByGenreName(@NotNull String genreName);
}
```

### 3. Repository Interface (`GenreRepository.java`)

Extends the accessor and returns the projection type:

```java
// src/main/java/org/nanotek/brainz/base/repository/GenreRepository.java
public interface GenreRepository
    extends SequenceLongBaseRepository<Genre>,
            GenreIdAccessor<GenreRecord>,
            GenreNameAccessor<GenreRecord> {
}
```

---

## Example: Unit Test using the RecordAccessorPattern

Below is an excerpt from `GenreServiceTest.java`, demonstrating minimal requirements for unit tests using this pattern:

```java
// src/test/java/org/nanotek/brainz/service/GenreServiceTest.java
@SpringBootTest
class GenreServiceTest {

    @Autowired
    GenreService service;
    
    @BeforeEach
    void loadGenre() {
        assertNotNull(service);
        service.loadGenre();
    }

    @Test
    void verifyFindByMethods() {
        String genreName = "mantra";
        service.findByGenreName(genreName)
            .ifPresentOrElse(
                n -> {
                    assertTrue(n.getClass()::isRecord, 
                        () -> "Expected a record but got: " + n.getClass());
                    System.err.println(n.toString());
                },
                () -> { throw new RuntimeException(); }
            );
        Long genreId = 2140L;
        service.findByGenreId(genreId)
            .ifPresentOrElse(
                n -> {
                    assertTrue(n.getClass()::isRecord, 
                        () -> "Expected a record but got: " + n.getClass());
                    System.err.println(n.toString());
                },
                () -> { throw new RuntimeException(); }
            );
    }
}
```

---

## Minimal Requirements Checklist

- Repository accessor interface (e.g., `GenreNameAccessor`) must be defined and used in the repository.
- The accessor interface must return a Java record projection (e.g., `GenreRecord`).
- The repository interface must extend the accessor interface with the correct projection type.
- The unit test should:
  - Assert that the service and repository are injected (`@Autowired`).
  - Call the accessor method(s) and assert the returned projection is a record.
  - Use `assertTrue(result.getClass()::isRecord)` to ensure projections are records.
  - Optionally log or print the record for debugging.
  - Cover both positive and negative cases for the accessor.

---

## Benefits

- **Type safety**: Projections using records are immutable and concise.
- **Testability**: Unit tests can assert projection structure directly.
- **Consistency**: All repository accessors use the same pattern, making tests easier to write and maintain.

---

## References

- [`GenreRecord.java`](../src/main/java/org/nanotek/brainz/base/record/GenreRecord.java)
- [`GenreNameAccessor.java`](../src/main/java/org/nanotek/brainz/base/repository/accessor/GenreNameAccessor.java)
- [`GenreRepository.java`](../src/main/java/org/nanotek/brainz/base/repository/GenreRepository.java)
- [`GenreServiceTest.java`](../src/test/java/org/nanotek/brainz/service/GenreServiceTest.java)

---

For more details, see the existing unit tests and the pattern’s usage across other entities in the repository.