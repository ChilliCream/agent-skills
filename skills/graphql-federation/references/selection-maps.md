# Selection sets and maps

Choose the map’s starting value before shaping the resolver input. A lookup starts from the entity being identified. A field requirement can read from its parent or a named ancestor. [Selection-map scope](https://graphql.github.io/graphql-federation-spec/draft/#sec-Scope) · [Context paths in PR 241](https://github.com/graphql/graphql-federation-spec/pull/241)

## Pick the language and scope

| Directive argument | Language | Output scope |
| --- | --- | --- |
| `@key(fields:)` | `FieldSelectionSet` | Annotated object or interface |
| `@provides(fields:)` | `FieldSelectionSet` | Annotated field's return type |
| `@is(field:)` | `FieldSelectionMap` | Lookup field's entity return type |
| `@require(field:)` with an ordinary path | `FieldSelectionMap` | Object or interface defining the field |
| `@require(field:)` with a `$name` path | `FieldSelectionMap` | Nearest ancestor providing that context in the consuming source schema |

A selection set selects output fields. A selection map builds one argument value from output fields. Its object labels are **input** field names. `@is` establishes the correspondence for a lookup argument. If its name already matches the entity field, the correspondence is implicit. `@require` supplies an argument from the mapped values and removes it from the composite client schema. The source resolver still receives it.

## FieldSelectionSet

Use GraphQL selection-set syntax, with optional outer braces: `id`, `id sku`, or `id organization { code }`. On an abstract scope, use inline fragments such as `... on Book { isbn }`. Each selection must exist in its current scope. Composite fields need subselections and scalar or enum fields cannot have them. Directive applications, named fragments and variables are forbidden.

Although the general syntax admits constant field arguments, neither `@key` nor `@provides` may supply them. A selected field must be resolvable without supplied arguments. `@provides` additionally requires selected fields to be `@external` and to declare no arguments except those annotated `@require`. `@key` excludes list, interface and union field types. [Selection-set grammar and validation](https://graphql.github.io/graphql-federation-spec/draft/#sec-FieldSelectionSet)

## FieldSelectionMap

A map is a string parsed as a selected value. Trace each output path from the directive's scope and construct the input shape independently:

- `dimensions.weight` follows output fields to a leaf. A path terminates at a scalar or enum, not an object. A leaf cannot have a further segment.
- `{ mass: dimensions.weight, count: units }` constructs an input object. The left side names its input fields. The right side selects output fields. `{ count }` is shorthand for `{ count: count }`.
- `dimensions.{ width, height }` changes the output scope to `dimensions` without adding an input nesting level. `{ size: dimensions.{ width, height } }` adds an input field `size`. A standalone nested object such as `{ size: { width, height } }` instead selects both leaves from the current output scope.
- `parts[id]` projects each list element to its `id`. `parts[{ id, name }]` projects each to an input object. The brackets contain **one** selected value, not separate values: `parts[id, name]` is invalid. Nested lists retain their shape, for example `parts[[{ id, name }]]` for `[[PartInput]]`.
- `<Book>.isbn | <Movie>.upc` selects alternatives based on type. A condition can also follow a field, as in `related<Book>.isbn`. A leading pipe is allowed, and alternatives can occur within an object field. A referenced type must overlap the possible types at that position. Alternatives can construct different `@oneOf` input objects, for example `{ isbn: <Book>.isbn } | { upc: <Movie>.upc }`.

Match the expected argument's input structure: use explicit object selections for input objects even when output and input fields have identical names. Input fields must exist and be unique. Include every non-null input field without a default. Optional and defaulted fields may be omitted. Values must be coercible to their expected types. GraphQL commas are optional in object selections. [Selection-map grammar](https://graphql.github.io/graphql-federation-spec/draft/#sec-FieldSelectionMap) · [Map validation](https://graphql.github.io/graphql-federation-spec/draft/#sec-FieldSelectionMap.Validation)

For a map such as `{ currency: $userContext.userCurrency.isoCode, rate: exchange.rate }`, resolve `currency` from the ancestor and `rate` from the parent. The two paths construct one input object. Context paths are specific to `@require`. [Ancestor context and typed alternatives](context.md)

### Worked mapping

Catalog owns the two source values. Packing owns the quote and the resolver argument. Export these as separate source schemas.

```graphql
# Catalog
type Query {
  product(id: ID!): Product @lookup
}

type Product @key(fields: "id") {
  id: ID!
  dimensions: Dimensions!
  parts: [Part!]!
}

type Dimensions {
  width: Int!
  height: Int!
}

type Part {
  id: ID!
}
```

```graphql
# Packing
type Query {
  productToPack(id: ID!): Product @lookup @internal
}

type Product @key(fields: "id") {
  id: ID!
  quote(
    package: PackageInput!
      @require(field: "{ size: dimensions.{ width, height }, partIds: parts[id] }")
  ): Int!
}

input SizeInput {
  width: Int!
  height: Int!
}

input PackageInput {
  size: SizeInput!
  partIds: [ID!]!
}
```

For `{ product(id: "P1") { quote } }`, suppose Catalog supplies these values.

```json
{
  "dimensions": {
    "width": 4,
    "height": 7
  },
  "parts": [
    { "id": "a" },
    { "id": "b" }
  ]
}
```

Packing should receive this value for `package`.

```json
{
  "size": {
    "width": 4,
    "height": 7
  },
  "partIds": ["a", "b"]
}
```

The client sees `quote: Int!`. Inspect both the public signature and the argument received by Packing. Moving `dimensions` and `parts` into Packing and requiring them there fails validation. A field already owned locally can be read directly in the resolver.

### Field arguments and restrictions

`@require` paths may supply constant GraphQL arguments to a selected field, including an intermediate segment: `packaging(material: BOX).weight` or `{ width(unit: IMPERIAL) }`. Each supplied argument must exist and coerce to its declared type. Supply every required selected-field argument unless it has a default or is annotated `@require`. The executor supplies the latter. Variables are not allowed.

`@is` maps stable identity and must not supply field arguments, even constants. A referenced field may declare arguments if each is nullable, defaulted, or `@require`-supplied. The draft illustrates list projection inside an `@is` input map, but explicit `@key` selections cannot contain list-valued fields. Do not infer support for list-valued keys from the map grammar. Validate the actual schema and implementation.

For an abstract lookup return, **each lookup argument** must map for every possible concrete return type. A type-conditioned alternative for only two of three possible types is incomplete. Narrow the return type only if the resolver really supports that narrower type. Also check that the selected fields are reachable for every applicable runtime case. A nullable argument cannot turn an unavailable field owner into a null value. That is a planning failure. [Lookup argument mapping](https://graphql.github.io/graphql-federation-spec/draft/#sec--is) · [Selection cases](https://graphql.github.io/graphql-federation-spec/draft/#sec-Resolve-Selection-Cases)

## Nulls and verification

Check source field, list element, input field and argument nullability separately. The draft requires mapped values to be coercible to the expected input type. Its examples even show a nullable output field mapped to a non-null lookup argument. A runtime null cannot be coerced to a non-null input. The draft does not specify a complete algorithm here for null encountered midway through a path, conditional fallback, or distributed error propagation. Do not assume an alternative is a general null-coalescing operator. Test those cases against the chosen executor.

Before relying on a map, compose the complete source schemas, then execute representative operations and inspect the source resolver's actual arguments. Cover renamed and nested members, empty and populated lists, each abstract runtime type, nullable intermediates and elements, and missing entities. For negative checks, reject an object-valued `dimensions` path used without an object selection, `parts[id, name]`, a missing required input member, a supplied `@is` field argument, and a non-exhaustive abstract lookup map.
