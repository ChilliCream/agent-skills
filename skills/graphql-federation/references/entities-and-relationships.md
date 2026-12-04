# Entities, relationships and abstract types

An entity has stable identity across source schemas. A key supports comparison. A lookup supports recall. A declared key may have no lookup, while a lookup can imply a key without an explicit `@key`. Prefer explicit keys so identity is visible on the type. A source can return an entity without offering a lookup for it. [Entities and identity](https://graphql.github.io/graphql-federation-spec/draft/#sec-Entities-and-Identity) For directive details see [source directives](composite-directives.md). For selection syntax see [selection maps](selection-maps.md).

## Design identity and paths

Choose fields that identify the same entity across sources, including tenant or other scope when needed. A shared type name alone cannot establish shared identity. A key with multiple fields is compound. Repeated `@key` directives declare alternatives. Nested object selections are possible, but list, interface and union fields cannot be key components.

```graphql
type Product @key(fields: "id") @key(fields: "tenantId sku") {
  id: ID!
  tenantId: ID!
  sku: String!
}

type Query {
  productById(id: ID!): Product @lookup
  productBySku(tenantId: ID!, sku: String!): Product @lookup
}
```

Both lookups must retrieve the same entity for matching values. A key with no lookup still supports comparison, but does not provide a route into a source. An `@is` mapping can translate an argument name or input shape. It does not translate unrelated identifiers by itself. If one source has a barcode and another only accepts an ID, trace a reachable source that can look up by barcode and return the ID before entering the latter source.

Trace each client path from the source that produces an object to the sources that contribute selected fields. A value without identity or another route must be fulfillable from its producing path. Compose the full set of sources and check satisfiability for every public selection. Matching keys alone do not prove a route exists.

## Resolve a relationship in both directions

Start with two client paths. A reader opening a book wants its reviews. A reader opening a review wants the book's title. Library owns titles. Reviews owns review text and the relationship from review to book. Both sources identify the same book by its ID. [Entities and identity](https://graphql.github.io/graphql-federation-spec/draft/#sec-Entities-and-Identity)

### Source contracts

Library exposes a public lookup that can also retrieve the title when Reviews supplies a book ID.

```graphql
type Query {
  book(id: ID!): Book @lookup
}

type Book @key(fields: "id") {
  id: ID!
  title: String!
}
```

Reviews exposes a client entry point for a review. Its second root field lets the executor enter Reviews by book ID. The public graph already has an entry point for a book, so mark this local lookup internal. The declared keys make the repeated ID field shareable. [Lookup](https://graphql.github.io/graphql-federation-spec/draft/#sec--lookup) · [Internal](https://graphql.github.io/graphql-federation-spec/draft/#sec--internal)

```graphql
type Query {
  review(id: ID!): Review
  bookForReviews(id: ID!): Book @lookup @internal
}

type Review {
  id: ID!
  text: String!
  book: Book!
}

type Book @key(fields: "id") {
  id: ID!
  reviews: [Review!]!
}
```

### Check both crossings

| Public operation | Source work | Expected result for book B1 and review R1 |
| --- | --- | --- |
| `{ book(id: "B1") { title reviews { text } } }` | Library returns the title and book ID. Reviews receives B1 in its lookup and resolves the reviews for that book. | The book's title and R1's text appear on the same response object. |
| `{ review(id: "R1") { text book { title } } }` | Reviews returns the text and its referenced book's ID. Library receives B1 in its lookup and returns the title. | The title appears under `review.book`. |
| `{ bookForReviews(id: "B1") { id } }` | Validate against the public schema. | Validation rejects the internal root field. |

Test a known book with no reviews and a missing book separately. The former can return an empty list. The nullable Library lookup can return null for the latter. A missing lookup in Reviews leaves `book { reviews }` unreachable even if both sources declare exactly the same key. Add an entry that accepts the identity available at that point. Adding more keys alone cannot fix the missing route. [Unsatisfiable query path](https://graphql.github.io/graphql-federation-spec/draft/#sec-Unsatisfiable-Query-Path)

## Abstract lookups

A lookup may return an object, interface or union. Every possible concrete type of an abstract return is treated as an entity. Every lookup argument must correspond to a field on every possible type, either by its name or by an exhaustive `@is` selection map. The field may come from another source. A lookup has at least one argument, is reachable from `Query` through argument-free intermediate fields, and cannot return a list. A non-null return triggers a warning because a lookup may not find an entity. [Lookup](https://graphql.github.io/graphql-federation-spec/draft/#sec--lookup)

```graphql
type Query {
  media(id: ID!): Media @lookup
}

union Media = Book | Film

type Book {
  id: ID!
  isbn: String!
}

type Film {
  id: ID!
  title: String!
}
```

This excerpt maps `id` for both members. Adding `locale: String` to `media` without a corresponding `locale` field on *both* concrete types makes the lookup invalid. If a map branches by type, cover every possible runtime type for each argument and ensure the selected fields are reachable for each case.

## Interface objects

A source may declare an object with `@interfaceObject` to contribute fields for an interface defined elsewhere. Composition projects eligible non-key fields onto the merged interface and its implementing objects. A lookup can fetch the stand-in's fields. When an opaque stand-in result needs concrete type information, trace an interface lookup that recovers the concrete type for every possible case.

```graphql
# Library source
interface Publication @key(fields: "id") {
  id: ID!
}

type Book implements Publication {
  id: ID!
  title: String!
}

type Journal implements Publication {
  id: ID!
  issue: Int!
}

type Query {
  featured: [Publication!]!
  publication(id: ID!): Publication @lookup
}

# Ratings source
type Publication @interfaceObject @key(fields: "id") {
  id: ID!
  rating: Float
}

type Query {
  rated(id: ID!): Publication @lookup @internal
}
```

The source excerpts contribute `rating` to `Publication`, `Book` and `Journal`. Check a mixed result with `__typename`, `rating`, and fragments for each implementation. Ensure the key identifies entities unambiguously across concrete types.

Check the stand-in against all participating source definitions. [Interface object](https://graphql.github.io/graphql-federation-spec/draft/#sec--interfaceObject) · [Projection](https://graphql.github.io/graphql-federation-spec/draft/#sec-Project-Interface-Object-Fields)

- A same-named interface must exist and declare at least one key. Every stand-in key must structurally match one interface key. A stand-in may use a subset of the interface's alternative keys. Field order and formatting do not matter.
- The stand-in's source cannot define any type that implements the interface in the composite, even if that local definition omits `implements`.
- No interface may implement the interface with a stand-in, directly or transitively. The interface with the stand-in may itself implement another interface.
- Stand-ins in the same source must have disjoint sets of implementing types, even when they contribute different fields. Stand-ins in different sources may cover overlapping implementations.
- An object field cannot be contributed by stand-ins of two different interfaces that the object implements, even if identical or shareable. Key, external, internal and inaccessible fields do not count as projected contributions. Neither does a stand-in for an inaccessible interface. Stand-ins for the same interface can contribute the same field subject to projected-field sharing validation.
- A projected field must satisfy interface implementation type and argument rules. If it overlaps a direct implementation or another stand-in for the same interface, validate sharing and the projected contract.

For example, if `Book` implements both `Media` and `Sellable`, one source cannot contain stand-ins for both interfaces. Separate sources can contribute `Media.rating` and `Sellable.price`. Contributing `name` through both interfaces remains invalid even when both declarations are shareable.
