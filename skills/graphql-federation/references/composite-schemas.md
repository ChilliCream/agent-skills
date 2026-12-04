# GraphQL Federation (Composite Schemas)

A source schema describes the fields served by one service. Composition produces a client schema and preserves routing information for execution. A key describes identity. A lookup describes how the executor can fetch an instance from a particular source. Declare the key locally for clarity even when the lookup argument mapping implies it. [Entities and identity](https://graphql.github.io/graphql-federation-spec/draft/#sec-Entities-and-Identity)

## Catalog and Inventory

For a relationship that clients can traverse in both directions, use [the book and review lookup example](entities-and-relationships.md#resolve-a-relationship-in-both-directions). Here the Inventory resolver needs two facts owned by Catalog.

Catalog exposes the client entry point and owns the inputs.

```graphql
type Query {
  product(upc: String!): Product @lookup
}

type Product @key(fields: "upc") {
  upc: String!
  price: Int!
  weight: Int!
}
```

Inventory exposes a lookup to the executor. Keep it out of the public root with `@internal`. Declare each value the shipping resolver consumes as a mapped argument. Composition omits those arguments from the public field.

```graphql
type Query {
  productByUpc(upc: String!): Product @lookup @internal
}

type Product @key(fields: "upc") {
  upc: String!
  shippingEstimate(
    price: Int! @require(field: "price")
    weight: Int! @require(field: "weight")
  ): Int
}
```

## Trace the operation

For `{ product(upc: "P1") { shippingEstimate } }`, one valid execution fetches `{ product(upc: "P1") { upc price weight } }` from Catalog. Suppose it returns UPC `P1`, price `800`, and weight `12`. The executor can issue this ordinary GraphQL operation to Inventory:

```graphql
query Estimate($upc: String!, $price: Int!, $weight: Int!) {
  productByUpc(upc: $upc) {
    shippingEstimate(price: $price, weight: $weight)
  }
}
```

Pass these variables to Inventory.

```json
{
  "upc": "P1",
  "price": 800,
  "weight": 12
}
```

Implement `productByUpc` to return the matching product or null. The shipping resolver reads its two **arguments**. For an illustrative rule that offers free shipping above 1000 and otherwise charges half the weight, the client receives this response.

```json
{
  "data": {
    "product": {
      "shippingEstimate": 6
    }
  }
}
```

The executor can vary the operation shape. [Lookup](https://graphql.github.io/graphql-federation-spec/draft/#sec--lookup) · [Required arguments](https://graphql.github.io/graphql-federation-spec/draft/#sec--require)

## Choose the mapping

Use the [directive signatures](composite-directives.md) to check where the annotation goes and the [selection language](selection-maps.md) to construct the exact argument value.

- Match a lookup argument to an entity field by name. If Inventory calls the argument `code`, declare `productByUpc(code: String! @is(field: "upc")): Product @lookup @internal`. The lookup resolver still receives `code`. [Argument mapping](https://graphql.github.io/graphql-federation-spec/draft/#sec--is)
- Use a nullable single-entity return for a lookup. For a compound key, make every component available and map it to the corresponding argument or input field. The draft lookup returns one entity per invocation. [Lookup validation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Validate-Lookup-Directives)
- Put a dependency on the argument of the field that needs it. Use the draft's field selection map when a nested value must be reshaped to match an input object. Confirm that its selected paths are reachable from the parent and that their nullability fits the receiving argument. [Field selection maps](https://graphql.github.io/graphql-federation-spec/draft/#sec-Shared-Types)

## Executor and configuration

Trace three artifacts separately. The **source SDL** includes local lookup fields and resolver arguments. The **public schema** exposes the merged client contract. The **supergraph** is a GraphQL IDL document containing metadata that maps its type-system members to the corresponding source members. The executor uses this information to turn the operation into a plan, request data from the sources, and coerce the collected values into the result. The draft leaves the concrete plan representation open. In this example, inspect the public signature for a missing argument, the routing metadata for a missing lookup, and the request to Inventory for an incorrect weight. [Executor and configuration](https://graphql.github.io/graphql-federation-spec/draft/#sec-Executor)
