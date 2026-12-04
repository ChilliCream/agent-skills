---
name: graphql-federation
description: Design, compose, and debug federated GraphQL source SDL using the GraphQL Federation (Composite Schemas) working draft. Use for entity lookups, field ownership, selection maps, interface objects, schema merge errors, unsatisfiable query paths, or resolver arguments supplied from ancestor context with @context and @require.
---

# GraphQL Federation

Start with a client operation and the source SDL at each crossing. Identify which source can produce the parent, which source contributes the requested field, and which values allow the executor to enter that source. Check the distinction between an entity key (identity), a lookup (entry into a source), and a field requirement (input to a resolver). [Working draft, overview](https://graphql.github.io/graphql-federation-spec/draft/#sec-Overview)

Design source fields together around the client contract. Agree on shared semantics before adding providers and keep backing-service moves transparent to existing clients. The draft’s conformance rules govern implementation claims. Its examples and notes illustrate those rules. [Design principles](https://graphql.github.io/graphql-federation-spec/draft/#sec-Overview) · [Conformance](https://graphql.github.io/graphql-federation-spec/draft/#sec-Conformance)

Choose the scope of each resolver input. For the current product’s weight, use `@require(field: "weight")`. For the currency of the user above a transaction in the query, declare `@context(name: "userContext")` on `User` and use `@require(field: "$userContext.userCurrency.isoCode")` on the transaction resolver’s argument. Trace every public entry to the transaction to check that a user is in scope. [Field requirements](https://graphql.github.io/graphql-federation-spec/draft/#sec--require) · [Ancestor context](references/context.md)

## Find the task

| When the task is to… | Open |
| --- | --- |
| Distinguish source, public, and execution schemas or trace a distributed request | [Computed field from source SDL to response](references/composite-schemas.md) |
| Choose a directive, its argument, or its valid locations | [Source directive reference](references/composite-directives.md) |
| Resolve a relationship in both directions, choose a key, or use an abstract lookup or interface object | [Entity identity and cross-source relationships](references/entities-and-relationships.md) |
| Move a field, share it, provide it on one path, or hide an execution dependency | [Field ownership and evolution](references/field-ownership.md) |
| Map a renamed argument, nested input, list, constant argument, or type-conditioned alternative | [FieldSelectionSet and FieldSelectionMap](references/selection-maps.md) |
| Predict the merged signature, project interface fields, or check satisfiability | [Composition phases and merge rules](references/composition-rules.md) |
| Fix a composition diagnostic by code, phase, or failing coordinate | [Validation index and repairs](references/composition-diagnostics.md) |
| Supply a resolver argument from an ancestor, handle shadowing, or diagnose a path with no context provider | [Ancestor context and its validation rules](references/context.md) |

## Review a field from its client path

Suppose Catalog owns a product's weight and Inventory computes its shipping estimate. A public field `shippingEstimate(weight: Int!): Int` would require the client to know the product's weight. Put that argument on Inventory's **source** field and specify where the executor obtains it.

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

Catalog contributes `product(upc: String!): Product`, `Product.upc: String!`, and `Product.weight: Int!`.

Run the client operation.

```graphql
{
  product(upc: "P1") {
    shippingEstimate
  }
}
```

One valid plan reads the UPC and weight in Catalog, calls Inventory's lookup with the UPC, and supplies the weight to the estimate resolver. Clients see `shippingEstimate: Int`. Here `@is` maps Catalog’s `upc` to Inventory’s lookup argument `code`. [Lookup](https://graphql.github.io/graphql-federation-spec/draft/#sec--lookup) · [Requirement](https://graphql.github.io/graphql-federation-spec/draft/#sec--require)

For a change, compare the source and public field signatures, compose all affected sources, then exercise the public operation and inspect the receiving resolver's input. For a failure, report the first unreachable client path, the values already available there, and the lookup, owner, or dependency that would make it executable. For abstract returns, repeat the trace for every possible type. [Satisfiability](https://graphql.github.io/graphql-federation-spec/draft/#sec-Validate-Satisfiability)
