# GraphQL Federation source directives

Use these signatures when writing or reviewing source SDL. The working draft defines eleven directives. PR 241 specifies the additional `@context` directive and extends `@require` to read from an ancestor. [Source schema](https://graphql.github.io/graphql-federation-spec/draft/#sec-Source-Schema) · [PR 241](https://github.com/graphql/graphql-federation-spec/pull/241)

## @lookup

`directive @lookup on FIELD_DEFINITION`. [Draft definition](https://graphql.github.io/graphql-federation-spec/draft/#sec--lookup)

A source lookup retrieves an entity by arguments corresponding to fields on its return type. Composition uses those mappings to connect entity resolution across sources. The executor calls the lookup when it needs fields from that source. A lookup can be public, or hidden locally with `@internal`.

```graphql
type Query {
  catalog: CatalogLookups! @internal
}

type CatalogLookups @internal {
  itemById(id: ID!): Item @lookup
}

type Item @key(fields: "id") {
  id: ID!
  title: String!
}
```

A lookup may return an object, interface, or union. Every possible concrete type must support every argument, either by same-name fields or an `@is` map covering the possible types. A nested lookup must be reachable from `Query` through intermediate fields without arguments. A lookup needs at least one argument and cannot return a list. A non-null return produces a draft warning because an entity may not exist.

Trace a query path to the source providing each entity field, and verify that the executor can reach a lookup with values for all its arguments. Do not assume a key alone supplies a lookup.

## @internal

`directive @internal on OBJECT | FIELD_DEFINITION`. [Draft definition](https://graphql.github.io/graphql-federation-spec/draft/#sec--internal)

Internal definitions are local to their source, omitted from ordinary merging and the public schema. Internal fields are available to the executor for lookup routing. A same-named definition from another source can still merge and be public.

```graphql
type Query {
  itemById(id: ID!): Item @lookup @internal
}

type Item @key(fields: "id") {
  id: ID!
  title: String!
}
```

Internal fields cannot be used as key fields or requirement inputs because they have no merged semantic equivalent. For a hidden field that must participate in identity or requirements, use `@inaccessible` instead.

Follow the entire hidden lookup path from `Query`, and confirm its key fields are merged fields rather than internal fields.

## @inaccessible

`directive @inaccessible on FIELD_DEFINITION | OBJECT | INTERFACE | UNION | ARGUMENT_DEFINITION | SCALAR | ENUM | ENUM_VALUE | INPUT_OBJECT | INPUT_FIELD_DEFINITION`. [Draft definition](https://graphql.github.io/graphql-federation-spec/draft/#sec--inaccessible)

This marks a merged schema member hidden from clients. A single source marking it hides the member across the composite, even when other sources omit the directive. The executor can still use such fields for identity and requirements.

```graphql
type Item @key(fields: "warehouseCode") {
  warehouseCode: ID! @inaccessible
  name: String!
}
```

Hiding a type referenced by an accessible member or hiding required input members can invalidate the resulting schema. Hiding all members of a type also creates invalid shapes. [Post-merge validation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Post-Merge-Validation)

Inspect the public schema and verify it remains valid, then verify the hidden dependency is still resolvable by the executor.

## @is

`directive @is(field: FieldSelectionMap!) on ARGUMENT_DEFINITION`. [Draft definition](https://graphql.github.io/graphql-federation-spec/draft/#sec--is)

Apply this to a lookup argument to map its input to fields of the returned entity. Composition uses the mapping for identity and execution uses it to supply the argument. Matching argument and entity field names map implicitly. The mapping itself does not hide the lookup or its argument from clients.

```graphql
type Query {
  itemByCode(code: ID! @is(field: "sku")): Item @lookup
}

type Item @key(fields: "sku") {
  sku: ID!
  name: String!
}
```

`@is` applies only to lookup arguments and its selection cannot supply field arguments. A referenced field may declare arguments only when each can be omitted or is supplied by `@require`. Abstract return types need a mapping that covers every possible concrete type.

Match each mapped value's shape and type to its lookup argument, including all possible types for an abstract result.

## @require

`directive @require(field: FieldSelectionMap!) on ARGUMENT_DEFINITION`. [Draft definition](https://graphql.github.io/graphql-federation-spec/draft/#sec--require)

A source resolver receives a hidden argument derived from fields on the object or interface declaring that resolver. Composition removes that argument from the client schema. Execution fetches the needed values and supplies them. An ordinary path starts at the declaring type. A path beginning with a named context starts at the nearest ancestor that provides it.

```graphql
type Parcel @key(fields: "id") {
  id: ID!
  shippingQuote(weight: Float! @require(field: "weight")): Float!
}
# Another source contributes Parcel.weight.
```

A lookup argument cannot use `@require`. An ordinary requirement selects fields supplied from outside the requiring source. If the same source already resolves the value, read it in the resolver. On an interface field, corresponding arguments must use `@require` consistently on the interface and its implementations. Their mappings may differ. [Worked cross-source argument](selection-maps.md#worked-mapping)

Confirm the dependency exists in the merged schema and can be fetched on every path before the resolver executes. Verify that the supplied value matches the argument type.

## @context

`directive @context(name: String!) repeatable on OBJECT | INTERFACE | UNION`. [PR 241](https://github.com/graphql/graphql-federation-spec/pull/241)

Declare the context on the ancestor that supplies the value. Consume it inside an argument’s `@require` map. For `User.transactions.amount`, the map `"$userContext.userCurrency.isoCode"` starts at the nearest ancestor providing `userContext`. Names are scoped to the source schema. Check a second route to the same field, such as a direct root lookup, because it can bypass the provider. [Worked SDL and context diagnostics](context.md)

## @key

`directive @key(fields: FieldSelectionSet!) repeatable on OBJECT | INTERFACE`. [Draft definition](https://graphql.github.io/graphql-federation-spec/draft/#sec--key)

A key declares stable identity for comparing entity instances across sources. The executor can use those values to move between sources when an appropriate lookup exists. Explicit key fields are shareable. Interface keys are inherited by implementing objects.

```graphql
interface Asset @key(fields: "id") {
  id: ID!
}

type Book implements Asset {
  id: ID!
  isbn: String!
  title: String!
}

type Item @key(fields: "sku") @key(fields: "warehouse { code }") {
  sku: ID!
  warehouse: Warehouse!
}

type Warehouse {
  code: ID!
}
```

Each repeated directive is an alternative key. Multiple fields in one selection form one compound key. A lookup's argument mapping can infer a key, but the draft recommends declaring it locally. A key can exist without a lookup. It establishes identity but does not make a source reachable.

A key cannot be placed on a union. Selected key fields cannot return lists, interfaces or unions. A key selection cannot supply arguments or apply a directive. A selected field can declare arguments if each can be omitted or is executor-supplied.

For each cross-source transition, verify both a stable key and a reachable lookup that accepts the available identity values.

## @interfaceObject

`directive @interfaceObject on OBJECT`. [Draft definition](https://graphql.github.io/graphql-federation-spec/draft/#sec--interfaceObject)

A source object stands in for an interface of the same name in another source. Composition projects its contributed fields onto the merged interface and each implementation. The executor needs a reachable lookup to fetch projected non-key fields.

```graphql
# Source Library
type Query {
  publication(id: ID!): Publication @lookup
}

interface Publication @key(fields: "id") {
  id: ID!
}

type Book implements Publication {
  id: ID!
  title: String!
}

# Source Ratings
type Publication @interfaceObject @key(fields: "id") {
  id: ID!
  rating: Float
}

type Query {
  publicationById(id: ID!): Publication @lookup @internal
}
```

Each stand-in key must structurally match an interface key. The interface may have additional keys. Its source cannot define any composite implementation of that interface, even without a local `implements` declaration. Stand-ins in one source must have disjoint implementation sets. An interface with a stand-in cannot be implemented by another interface, though it may implement one. Projecting one object field through multiple interfaces is invalid even when shareable. Where type context is needed for opaque stand-in values, an interface lookup must cover all possible composite types. See [interface object cases](entities-and-relationships.md#interface-objects).

Compare the interface and stand-in keys, inspect projected fields and sharing across all implementations, and validate reachability for every possible concrete type.

## @shareable

`directive @shareable repeatable on OBJECT | FIELD_DEFINITION`. [Draft definition](https://graphql.github.io/graphql-federation-spec/draft/#sec--shareable)

Declare that equivalent field implementations may be contributed by multiple sources. Composition permits valid overlapping contributions, and the executor may select an eligible implementation. Applying it to an object covers its fields. Explicit object key fields are shareable without the annotation.

```graphql
# Source Inventory
type Item @key(fields: "id") {
  id: ID!
  name: String! @shareable
}

# Source Catalog
type Item @key(fields: "id") {
  id: ID!
  name: String! @shareable
}
```

Without valid sharing or another applicable rule, multiple sources contributing the same object field cause a composition error. The draft also rejects `@shareable` on an interface field and on a subscription root field. Give each subscription a single stream owner. [Sharing validation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Invalid-Field-Sharing)

Sharing makes either implementation eligible, so divergent values or side effects become observable.

Mark each overlapping contributor as required and verify its type, semantics, authorization, and result agree across sources.

## @provides

`directive @provides(fields: FieldSelectionSet!) on FIELD_DEFINITION`. [Draft definition](https://graphql.github.io/graphql-federation-spec/draft/#sec--provides)

A source can provide selected external subfields along one particular returned-field path. The executor may fetch those values in the same response. Abstract return types can use inline fragments. Nested selections are supported.

```graphql
# Source Reviews
type Review {
  item: Item @provides(fields: "name")
}

type Item @key(fields: "id") {
  id: ID!
  name: String! @external
}
# Another source contributes Item.name.
```

The return type must be composite, and provided fields must meet the external-field validation rules. The path does not make `name` generally resolvable by Reviews. Composition must remain satisfiable with every `@provides` ignored.

Verify the selected external fields have matching owners and that each is resolvable through another path when this optimization is ignored.

## @external

`directive @external on FIELD_DEFINITION`. [Draft definition](https://graphql.github.io/graphql-federation-spec/draft/#sec--external)

An external field is declared in a source for identity or path-specific provision, while another source contributes its normal resolution. The declaration alone does not create a local field owner. The executor obtains it from the owner, a `@provides` path, or an already known key value.

```graphql
# Source Reviews
type Item @key(fields: "id") {
  id: ID! @external
  reviewCount: Int!
}
# Another source contributes Item.id without @external.
```

An external field must be used by `@key` or `@provides` and have a compatible non-external counterpart. An unused external declaration is a composition error. `@external` cannot annotate an interface field.

Locate both the key or provision that uses the declaration and its compatible contributing field in another source.

## @override

`directive @override(from: String!) on FIELD_DEFINITION`. [Draft definition](https://graphql.github.io/graphql-federation-spec/draft/#sec--override)

Use the old source schema's name in `from` to transfer a field's contribution to the annotated source during migration. Composition directs ownership away from the named contributor. Clients continue to select the merged field, and execution uses eligible contributors after the override.

```graphql
# Source Catalog
type Item @key(fields: "id") {
  id: ID!
  price: Float!
}

# Source Pricing
type Item @key(fields: "id") {
  id: ID! @external
  price: Float! @override(from: "Catalog")
}
```

A source cannot override itself, an interface field, or a field on an interface-object stand-in. A projected stand-in field is not a declaration that an implementing object can override. Override chains, cycles, and multiple overrides of the same field are rejected. For a stand-in migration, use sharing during the transition.

Verify the named source actually declares the field, the replacement is reachable and equivalent, and no other override targets that field. Inspect any other shareable contributors separately.
