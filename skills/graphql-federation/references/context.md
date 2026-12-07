# Ancestor context in GraphQL Federation

Use context when the value a field needs depends on how the client reached it. For example, a transaction can be shown in the currency of the user whose transaction list the client opened. The resolver receives the currency through a hidden argument.

## Declare and consume context

Declare `directive @context(name: String!) repeatable on OBJECT | INTERFACE | UNION`. An object supplies the contexts declared on its type, its interfaces, and its unions. Each source schema has its own context names. [Context declarations and path resolution](https://github.com/graphql/graphql-federation-spec/pull/241/files)

```graphql
type Query {
  me: User
  transactionById(id: ID!): Transaction @lookup @internal
}

type User @key(fields: "id") @context(name: "userContext") {
  id: ID!
  userCurrency: Currency!
  transactions: [Transaction!]!
}

type Currency {
  isoCode: String!
}

type Transaction @key(fields: "id") {
  id: ID!
  amount(currency: String! @require(field: "$userContext.userCurrency.isoCode")): Int!
}
```

In `query { me { transactions { amount } } }`, the executor supplies each transaction's `currency` from the corresponding user's currency. The `@require` argument is removed from the composite schema, leaving `amount: Int!`. The client need not select the context fields. The executor finds the nearest matching value by walking toward the query root, starting above the value on which the consuming field is selected. Thus the transaction itself cannot provide context for its own `amount`, and a nearer matching ancestor shadows a farther one.

Context paths are permitted only inside `@require` selection maps. They use `$` followed by the context name, optionally an object type condition, then a dot and a path segment: `$userContext.userCurrency.isoCode` or `$account<User>.locale`. For a resolver that also consumes a sibling source's exchange rate, combine both paths in one input mapping.

```graphql
extend type Transaction {
  convertedAmount(
    conversion: ConversionInput!
      @require(
        field: "{ currency: $userContext.userCurrency.isoCode, rate: exchange.rate }"
      )
  ): Int!
}
```

The context path starts at the ancestor. `exchange.rate` starts at the field's declaring type. A selection map can contain alternatives such as `$account<User>.locale | $account<Organization>.defaultLocale`.

## Validate declarations and paths

Use the diagnostic to locate the declaration or path that needs to change.

| Error | Condition |
| --- | --- |
| `CONTEXT_NAME_INVALID` | A name does not match `[A-Za-z][A-Za-z0-9]*`. Underscores are reserved for schema qualification. |
| `CONTEXT_ON_INTERFACE_OBJECT` | An `@interfaceObject` stand-in declares `@context`. Annotate the interface in its defining source schema instead. |
| `IS_FIELDS_HAS_CONTEXT_PATH` | An `@is` selection map contains a context path. Lookup inputs map from the entity, not an ancestor. |
| `REQUIRE_CONTEXT_NOT_SET` | A context named in `@require` has no `@context` declaration in that same source schema. |
| `REQUIRE_CONTEXT_ON_INTERFACE` | A context requirement appears on an interface field or on an object field implementing an interface field, even if the interface omits the argument. A requirement without a context path is not subject to this restriction. |
| `REQUIRE_CONTEXT_DEFAULT_VALUE` | An argument whose requirement contains a context path has a default. The executor supplies it. A default does not provide a missing-context fallback. |

For example, `@context(name: "user_context")`, `@context(name: "1user")`, `@is(field: "$tenant.id")`, and `locale: String! = "en" @require(field: "$userContext.locale")` each violate the corresponding rule. Existing rules also prohibit `@require` on lookup arguments.

Validate the selected fields against the combined schema, excluding `@internal` fields, including fields declared by the source schema with the requirement. Ordinary paths in the same map retain their existing source-exclusion rules. With no type condition, a context path must be valid for every type that declares that name in the requiring source schema. For example, if `User` and `Organization` both set `account`, and only `User` has `locale`, `$account.locale` fails `REQUIRE_INVALID_FIELDS`. Use alternatives when the paths differ:

`@require(field: "$account<User>.locale | $account<Organization>.defaultLocale")`

A condition immediately after the context reference must name an object that itself declares the context, implements an interface that declares it, or belongs to a union that declares it. The remaining path must be valid on that object. `$account<Invoice>.locale` is invalid when `Invoice` has no such relationship. Ensure the alternatives cover the applicable runtime cases. A valid individual alternative does not establish that every case can be executed.

## Composition and execution

A context-dependent field is usable from a source schema only when all of these hold:

- Every named context is in scope for that source schema on the client path. A nearer ancestor that sets the same context replaces a farther one.
- Every selected context path can be resolved from the ancestor. Its fields may be supplied by any source schema, including the requiring one.
- The parent can be entered in the field's source schema for a later request. Already being in that schema does not suffice. A lookup must re-enter the local type, with resolvable lookup inputs, because the executor fetches the context value first and resolves the field in a further request.

Context-dependent fields cannot supply lookup inputs or other requirement dependencies.

If all candidate owners fail for a reachable field path, composition reports `UNSATISFIABLE_QUERY_PATH`. For example, adding `latest: [Transaction!]!` to the example query root permits `latest { amount }` without passing through `User`. That path has no `userContext`. Removing the `Transaction` lookup likewise prevents the required later entry when the parent was produced by the requiring source schema. Check each path and owner, not just the existence of a declaration somewhere in the graph.
