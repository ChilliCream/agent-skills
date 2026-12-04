# Authoring a Fusion source schema

Use this reference for code-first Hot Chocolate subgraphs and native GraphQL Federation source-schema contracts. These patterns follow the current Fusion manual. Check the project's installed version before applying them. The current getting-started tutorial uses .NET 10 or later. A subgraph is a normal GraphQL server. A schema annotation does not supply a missing runtime resolver. [Adding a Subgraph](https://chillicream.com/docs/fusion/adding-a-subgraph), [Getting Started](https://chillicream.com/docs/fusion/getting-started).

## Add a source

1. Start from `dotnet new graphql -n Shipping`, remove template sample types, and reference `HotChocolate.AspNetCore`, `HotChocolate.AspNetCore.CommandLine`, and the private analyzer package `HotChocolate.Types.Analyzers`. Align Hot Chocolate package versions with the repository's existing versions.
2. Set a unique name and register generated types:

   ```csharp
   var builder = WebApplication.CreateBuilder(args);

   builder
       .AddGraphQL("Shipping")
       .AddTypes();

   var app = builder.Build();

   app.MapGraphQL();
   app.RunWithGraphQLCommands(args);
   ```

3. Implement local fields and the entity lookups needed to enter this source. Run `dotnet run --project ./Shipping -- schema export`. This generates `schema.graphqls` and `schema-settings.json`. Edit the latter's HTTP transport URL to the actual source endpoint. Do not hand-edit the generated schema.
4. Add the source to the existing composition workflow, compose, and run an operation that crosses the new boundary. Check the resulting client schema and runtime response. The `name` in settings identifies the source in ownership overrides. It must be unique.

## Entities and lookups

An entity needs stable identity and a compatible lookup path in each source that contributes fields. Lookup arguments matching entity fields infer the mapping and usually the key. Use `[Is(nameof(Product.Id))]` if the argument name differs. Explicit `[EntityKey("id")]` or `@key(fields: "id")` declares identity independently of a lookup. It does not create a lookup. Prefer nullable lookup returns so a missing entity can be represented. [Entities and Lookups](https://chillicream.com/docs/fusion/entities-and-lookups).

For example, Products owns the entity and validates existence. Shipping contributes a field and constructs a stub only when the gateway already has a product reference:

```csharp
// Products source
[QueryType]
public static partial class ProductQueries
{
    [Lookup]
    public static Product? GetProductById(int id)
        => ProductRepository.GetById(id);
}

// Shipping source
public sealed record Product(int Id)
{
    public List<Shipment> GetShipments()
        => ShipmentRepository.GetByProductId(Id);
}

[QueryType]
public static partial class ShippingQueries
{
    [Internal, Lookup]
    public static Product? GetProductById(int id)
        => new(id);
}
```

The expected source SDL has `productById(id: Int!): Product @lookup @internal` in Shipping, and `Product` with `id` and `shipments`. Composition merges matching `Product` types. The internal lookup is absent from the public schema. A gateway query such as `products { id name shipments { trackingNumber } }` fetches products first and uses their IDs to enter Shipping. Match actual scalar and nullability types to the existing source schema. Annotate IDs consistently if using GraphQL `ID`.

A source that owns `Shipment.ProductId` can expose the entity reference instead of the foreign key:

```csharp
[ObjectType<Shipment>]
public static partial class ShipmentNode
{
    [BindMember(nameof(Shipment.ProductId))]
    public static Product GetProduct([Parent] Shipment shipment)
        => new(shipment.ProductId);
}
```

`[BindMember]` replaces the bound GraphQL field with `product`. The returned reference must contain a key accepted by a reachable Product lookup. See [Adding a Subgraph](https://chillicream.com/docs/fusion/adding-a-subgraph).

For a composite key, every key component must be available on the transition path. For multiple unique keys, expose separate lookups or map a one-of finder. `@is` maps to entity fields, including nested paths and input objects:

```graphql
type Query {
  product(key: ProductKeyInput! @is(field: "{ tenantId: tenant.id, sku }")): Product @lookup
  user(by: UserByInput! @is(field: "{ id } | { username }")): User @lookup
}

input ProductKeyInput {
  tenantId: ID!
  sku: String!
}

input UserByInput @oneOf {
  id: ID
  username: String
}
```

The current Fusion directive reference also documents scoped key selections such as `@key(fields: "id(scope: LOCAL)")`. The argument must be a constant literal, match the field's argument definitions, and supply every required argument. Invalid arguments produce `KEY_INVALID_ARGUMENTS`. Fusion also accepts constant arguments in `@is(field: "id(scope: LOCAL)")`. It reports invalid arguments there as `IS_INVALID_FIELDS`. Verify the installed Fusion version when using either mapping. [Directive Reference](https://chillicream.com/docs/fusion/directives-reference).

An internal object under an internal Query field may group nested lookups. For Relay global IDs, call `.AddGlobalObjectIdentification(o => o.MarkNodeFieldAsLookup = true)` on the subgraph builder to mark the generated `Query.node` as a lookup. `.ModifyOptions(o => o.ApplyInaccessibleToNodeFields = true)` hides the generated source fields while keeping routing available. If composition enables global object identification, the gateway still exposes its own `node` entry. Use a private typed lookup for an entity that should have only a private entry. See [Entities and Lookups](https://chillicream.com/docs/fusion/entities-and-lookups) and [Composition](https://chillicream.com/docs/fusion/composition).

## Cross-source requirements

Annotate the consuming **argument**, not the field. The gateway selects the data, passes it to the resolver, and removes that argument from the client schema:

```csharp
[ObjectType<Product>]
public static partial class ProductNode
{
    public static int GetShippingEstimate(
        [Parent] Product product,
        string zip,
        [Require("weight")] float packageWeight)
        => ShippingCalculator.Estimate(zip, packageWeight);
}
```

Given a reachable Product `weight`, the source SDL is `shippingEstimate(zip: String!, packageWeight: Float! @require(field: "weight")): Int!`. The composite field is `shippingEstimate(zip: String!): Int!`. `[Require]` can infer a matching argument name. A client query `products { shippingEstimate(zip: "8000") }` causes the gateway to fetch the weight before invoking Shipping. Required fields may themselves be `@inaccessible`.

For a shaped input, `[Require("{ weight, length: dimensions.length }")] ProductDimensionInput dimension` maps the named fields into an input object. Multiple required arguments are allowed. Selection maps support nested paths, object mappings, list aggregation (`seller.addresses[countryCode]`), list projection (`dimensions[{ weight, height }]`), and constant arguments (`dimension(unit: METRIC)`). Constants must satisfy the field's argument definitions. Variables are not allowed. Every first-level required field must be served by another source. Nested fields may come from the requiring source. Use GraphQL field names in maps. Check `REQUIRE_INVALID_FIELDS` and `UNSATISFIABLE_QUERY_PATH` for missing, locally served, or unreachable dependencies. [Data Requirements](https://chillicream.com/docs/fusion/data-requirements-and-mapping).

## Ownership and contextual fields

A non-key field has one owner by default. Mark **all** participating definitions `[Shareable]` / `@shareable` only when their value semantics, freshness, authorization and behavior agree. The planner can select any provider. Key fields can occur in multiple sources without a separate shareability annotation.

`@provides` is conditional on a specific return path, not global ownership. For example, Accounts owns `User.username`, but Reviews can return its locally synchronized copy with an author:

```graphql
# Reviews source
type Review {
  author: User @provides(fields: "username")
}

type User {
  id: ID!
  username: String! @external
}
```

```csharp
[ObjectType<Review>]
public static partial class ReviewNode
{
    [Provides("username")]
    public static User GetAuthor(
        [Parent(requires: nameof(Review.AuthorId))] Review review)
        => new User(review.AuthorId, review.AuthorUsername);
}
```

The local `User.username` declaration must also be `[External]`. It is available only through this `Review.author` path. `[Parent(requires: ...)]` selects local parent data and is not a substitute for `[Provides]` or cross-source `[Require]`. `@provides` selections can include multiple or nested fields, but no field arguments or directives. Use each external declaration in a provision or an entity key. Compose and execute `reviewById(id: ...) { author { username } }` to verify the annotated path. Do not assume availability via another path. [Field Ownership](https://chillicream.com/docs/fusion/field-ownership-and-sharing), [Data Requirements](https://chillicream.com/docs/fusion/data-requirements-and-mapping).

## Interface objects

Use an interface object only when a source contributes a common field to an interface whose concrete implementations it does not own. This is a documented SDL contract. Verify the C# attribute/API for the installed version before emitting code-first annotations. [Interface Objects](https://chillicream.com/docs/fusion/interface-objects).

```graphql
# Catalog source
interface Media @key(fields: "id") {
  id: ID!
  title: String!
}

type Book implements Media @key(fields: "id") {
  id: ID!
  title: String!
  isbn: String!
}

type Movie implements Media @key(fields: "id") {
  id: ID!
  title: String!
  runtime: Int!
}

type Query {
  mediaById(id: ID!): Media @lookup
}

# Analytics source
type Media @interfaceObject @key(fields: "id") {
  id: ID!
  views: Int!
}

type Query {
  trendingMedia: [Media!]!
  mediaByKey(id: ID!): Media @lookup @internal
}
```

The stand-in must have the interface's name and an explicit matching key, and a lookup in its own source if it contributes non-key fields. Composition projects `views` onto `Media`, `Book`, and `Movie`. A query requesting only `id views` can stay in Analytics. Requesting `__typename` or a concrete fragment requires a covering lookup returning the interface, accepting the key, in one source that covers every implementation. Multiple concrete lookups spread across sources do not satisfy that condition. A projected field inside a concrete fragment can require Analytics → Catalog → Analytics.

A concrete `Book.views` that deliberately replaces the projected default needs `@implement`. Otherwise composition reports `INTERFACE_OBJECT_FIELD_REQUIRES_IMPLEMENT`. `@implement` without a projected default fails. Same-name defaults from unrelated interfaces need compatible contracts and `@shareable` on each contributing definition.

## Visibility and evolution

- `[Internal]` / `@internal` hides routing objects or fields from clients **and** the merge, allowing internal lookups with different signatures. `[Inaccessible]` / `@inaccessible` hides an element from the composite client schema while it still participates in merging and can supply keys or requirements. Neither directive is an authorization boundary. Do not make required input fields inaccessible.
- Deprecate before removing client fields. The manual merges deprecation across sources: one source can deprecate a shared field for the composite. Remove a shared field from one source without deprecation only if remaining providers continue to serve it.
- `[RequiresOptIn("experimentalPricing")]` marks preview metadata. Enable `.ModifyOptions(o => o.EnableOptInFeatures = true)` separately on participating subgraphs and the gateway. Clients discover it with `fields(includeOptIn: ["experimentalPricing"])`. This affects introspection only: opt-in fields remain executable. Opt-in merges by union, and differing stability declarations for a feature fail composition. Do not mark required input positions without defaults opt-in.
- To move a field, add it to the new source with `[Override(from: "products-api")]`, where the value is the old source's settings name. Export and compose, deploy the new resolver and gateway configuration, then remove the old resolver when ready. The new field must be compatible and reachable. Validate a cross-source query after rollout. [Schema Exposure and Evolution](https://chillicream.com/docs/fusion/schema-exposure-and-evolution).

## Source directive registry

Consult the [Directive Reference](https://chillicream.com/docs/fusion/directives-reference) for exact locations, argument definitions, repeatability, and version support. Registry of directives in that reference:

| Directive | Purpose / Hot Chocolate mapping where documented |
| --- | --- |
| `@key` | Entity identity. `[EntityKey]` |
| `@lookup` | Lookup field. `[Lookup]` |
| `@is` | Maps lookup argument to entity fields. `[Is]` |
| `@interfaceObject`, `@implement` | Interface stand-in and concrete default replacement |
| `@context` | Named ancestor for a [context-dependent resolver argument](context.md). Use `[Context]` on the provider. |
| `@require` | Hidden cross-source resolver argument. `[Require]` |
| `@shareable` | Equivalent providers. `[Shareable]` |
| `@provides`, `@external` | Path-specific provided fields and external declarations. `[Provides]`, `[External]` |
| `@override` | Field ownership migration. `[Override]` |
| `@internal`, `@inaccessible` | Merge-excluded and client-hidden elements. `[Internal]`, `[Inaccessible]` |
| `@eventStream`, `@eventCursor` | Message-broker subscription and resume cursor. Consult the [Subscriptions guide](https://chillicream.com/docs/fusion/subscriptions) for transport and runtime setup |

The exposure guide also documents `@requiresOptIn` / `[RequiresOptIn]`. `@deprecated` and `@oneOf` are GraphQL directives rather than Fusion-specific routing directives. Check the source schema and manual for other metadata such as cost and cache directives before changing them.
