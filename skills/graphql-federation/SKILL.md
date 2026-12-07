---
name: graphql-federation
description: Design, review, and debug GraphQL Federation (Composite Schemas) source SDL. Use for entity keys and lookups, field ownership, selection maps, ancestor context, interface objects, or composition errors such as UNSATISFIABLE_QUERY_PATH and INVALID_FIELD_SHARING.
---

# GraphQL Federation

Design from the client operation. For each field, name the source that resolves it. At each crossing, identify the **key** both sources use for the same entity and the **lookup** the executor calls to enter the next source. Declare the values a resolver needs on its arguments with `@require`. Use `@context` when a value comes from an ancestor on the query path. [GraphQL Federation overview](https://graphql.github.io/graphql-federation-spec/draft/#sec-Overview) · [Ancestor context](references/context.md)

Identify the resolver contract when reading existing SDL. GraphQL Federation uses typed `@lookup` fields and argument-level `@require`. Apollo Federation resolves entity references through reference resolvers and declares field dependencies with `@requires`.

## Trace a field from its client path

1. Write down the client operation and the source SDL of every source it crosses. Design source fields around that client contract, so that moving a field between backing services stays invisible to existing clients.
2. For each selected field, name its owner: the one source that resolves it, or every source that shares it. See [field ownership](references/field-ownership.md).
3. For each crossing into another source, name the identity values the executor already holds and the lookup in the target source that accepts them.
4. For each resolver input that comes from elsewhere, put `@require` on the **argument** and choose its scope. A value from the parent entity uses an ordinary path such as `@require(field: "weight")`. A value that depends on how the client reached the field uses a context path such as `@require(field: "$userContext.userCurrency.isoCode")`, with `@context(name: "userContext")` on the ancestor. See [ancestor context](references/context.md).
5. Compare the source signature with the public signature. Lookup fields marked `@internal` and arguments marked `@require` are absent from the public schema.
6. Compose all affected sources, run the public operation, and inspect the input the receiving resolver gets.

The trace is complete when every selected field on every client path to it has an owner and a reachable entry. For an abstract return type, repeat the trace for every possible type. A second route to the same field, such as a direct root lookup, is a separate path and needs its own trace.

For a failure, report the first unreachable client path, the values available at that point, and the lookup, owner, or dependency that would make it executable. [Satisfiability](https://graphql.github.io/graphql-federation-spec/draft/#sec-Validate-Satisfiability)

## Worked example

Catalog owns a product's weight. Inventory computes its shipping estimate from that weight.

Catalog contributes `product(upc: String!): Product`, `Product.upc: String!`, and `Product.weight: Int!`.

```graphql
# Inventory source
type Query {
  inventoryProduct(code: String! @is(field: "upc")): Product @lookup @internal
}

type Product @key(fields: "upc") {
  upc: String!
  shippingEstimate(weight: Int! @require(field: "weight")): Int
}
```

Run the client operation.

```graphql
{
  product(upc: "P1") {
    shippingEstimate
  }
}
```

One valid plan reads the UPC and weight in Catalog, calls Inventory's lookup with the UPC, and supplies the weight to the estimate resolver. `@is` maps Catalog's `upc` to Inventory's lookup argument `code`. Clients see `shippingEstimate: Int`. [Lookup](https://graphql.github.io/graphql-federation-spec/draft/#sec--lookup) · [Requirement](https://graphql.github.io/graphql-federation-spec/draft/#sec--require)

## Wrong and right

**A resolver input owned by another source.** Without `@require` the argument is public, so the client has to know the weight.

```graphql
# Wrong: public field is shippingEstimate(weight: Int!): Int
shippingEstimate(weight: Int!): Int

# Right: public field is shippingEstimate: Int, the executor supplies the weight
shippingEstimate(weight: Int! @require(field: "weight")): Int
```

**A source that contributes a field to an entity.** Matching keys in two sources do not create a route. The contributing source needs a lookup that accepts the identity available at that point.

```graphql
# Wrong: Reviews declares the key but offers no entry, so book { reviews } is unsatisfiable
type Book @key(fields: "id") {
  id: ID!
  reviews: [Review!]!
}

# Right: add an entry for the executor and keep it out of the public schema
type Query {
  bookForReviews(id: ID!): Book @lookup @internal
}

type Book @key(fields: "id") {
  id: ID!
  reviews: [Review!]!
}
```

**A hidden field that serves as a key or a requirement input.** `@internal` removes a field from the merge, so it has no merged equivalent to key on. `@inaccessible` keeps the field in the merge and hides it from clients only.

```graphql
# Wrong: an internal field cannot be a key field
type Item @key(fields: "warehouseCode") {
  warehouseCode: ID! @internal
  name: String!
}

# Right
type Item @key(fields: "warehouseCode") {
  warehouseCode: ID! @inaccessible
  name: String!
}
```

## Gotchas

- `@provides` is an optimization for one path. Composition checks satisfiability with every `@provides` ignored, so adding one cannot repair an unreachable field.
- An ordinary `@require` path reads fields that another source supplies. When the requiring source already owns the value, read it in the resolver. Requiring it fails validation. A context path may read from the requiring source.
- `@shareable` lets the executor pick any provider. Share a field only when every provider returns the same value for the same entity and arguments, because a difference becomes visible to clients.
- A lookup returns one nullable entity. A list return is an error, and a non-null return draws a warning because the entity may not exist.
- One source marking a member `@inaccessible` hides it across the whole composite. Recheck public type references, required inputs, and enum defaults after hiding anything.
- `@override(from:)` takes the old source schema's name, and the named source must still declare the field while the transition composes.
- Trace every public route to a context-dependent field. A direct root lookup can bypass its context provider and make the field unsatisfiable. [Context-dependent routes](references/context.md#composition-and-execution)

## References

| Task | Reference |
| --- | --- |
| Distinguish source, public, and execution schemas, or trace a distributed request end to end | [Computed field from source SDL to response](references/composite-schemas.md) |
| Choose a directive, its arguments, or its valid locations | [Source directive reference](references/composite-directives.md) |
| Resolve a relationship in both directions, choose a key, or use an abstract lookup or interface object | [Entity identity and cross-source relationships](references/entities-and-relationships.md) |
| Move a field, share it, provide it on one path, or hide an execution dependency | [Field ownership and evolution](references/field-ownership.md) |
| Map a renamed argument, nested input, list, constant argument, or type-conditioned alternative | [FieldSelectionSet and FieldSelectionMap](references/selection-maps.md) |
| Predict the merged signature, project interface fields, or check satisfiability | [Composition phases and merge rules](references/composition-rules.md) |
| Fix a composition diagnostic by code, phase, or failing coordinate | [Validation index and repairs](references/composition-diagnostics.md) |
| Supply a resolver argument from an ancestor, handle shadowing, or diagnose a path with no context provider | [Ancestor context and its validation rules](references/context.md) |

## Related skills

- `graphql-schema-design` covers the shape of the client-facing schema: naming, nullability, mutations, and connections.
