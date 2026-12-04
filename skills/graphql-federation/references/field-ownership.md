# Field ownership and evolution

Decide whether a source can compute a field every time the executor reaches its parent, only along a particular field, or only after another source supplies an input. Write down the client path where that promise holds.

| What the source knows | Source contract | What to verify |
| --- | --- | --- |
| A field's authoritative value | Ordinary field on the entity | A lookup or producing path can reach this source with the parent identity. |
| The same value as another unconditional owner | `@shareable` on the contributing declarations, explicitly or by a key | Each eligible provider returns equivalent values for the same entity and arguments. A type-level annotation applies to its fields. |
| A field of its return value only on this path | `@provides(fields: …)` on the returning field and `@external` on the supplied member in this source | The resolver supplies the selected value on this path. A different path can still reach an unconditional owner. |
| A field after another source supplies an input | `@require(field: …)` on the resolver argument | Check the input shape, whether the other source is reachable, and that the argument disappears from the public signature. |
| A field whose input depends on the ancestor through which it was reached | `@context` on the provider and `@require(field: "$name.path")` on the consuming argument | Trace every client entry to the consumer, including public lookups. [Ancestor context](context.md) |
| An implementation that is taking over from a named source | `@override(from: …)` on the receiving source's field | The named source declares the field, the replacement can be reached, and the merged field keeps its expected signature. |

[Shareable](https://graphql.github.io/graphql-federation-spec/draft/#sec--shareable) · [Provides](https://graphql.github.io/graphql-federation-spec/draft/#sec--provides) · [External](https://graphql.github.io/graphql-federation-spec/draft/#sec--external) · [Require](https://graphql.github.io/graphql-federation-spec/draft/#sec--require)

## Provide a field on one relationship

Accounts can resolve any user's display name. Reviews stores a copy alongside each review and can supply it when resolving the author.

```graphql
# Accounts source
type Query {
  user(id: ID!): User @lookup
}

type User @key(fields: "id") {
  id: ID!
  displayName: String!
}
```

```graphql
# Reviews source
type Query {
  review(id: ID!): Review
}

type Review {
  author: User! @provides(fields: "displayName")
}

type User @key(fields: "id") {
  id: ID!
  displayName: String! @external
}
```

For `{ review(id: "R1") { author { displayName } } }`, the executor can use the copy returned on `Review.author`. For a `User` reached elsewhere it can call Accounts. If the copy means “name at the time of review”, expose a separately named review field. Substituting a historical name changes the first operation's meaning. Composition checks satisfiability without counting fields available only through `@provides`. [Provides](https://graphql.github.io/graphql-federation-spec/draft/#sec--provides) · [Satisfiability](https://graphql.github.io/graphql-federation-spec/draft/#sec-Validate-Satisfiability)

## Transfer one field

Suppose Accounts owns `User.displayName` and Profiles will take over. Implement a reachable lookup in Profiles and declare `displayName: String! @override(from: "Accounts")` there. Keep the original field available while composing the transition. Compare the public field, lookup inputs, and the returned name on a user reached from Reviews. After retiring the original contribution, remove the obsolete override and compose again. Supply the exact source name in `from`. Self-overrides, chains, several replacements for the same field, and overrides of interface fields or projected interface-object contributions are invalid. [Override](https://graphql.github.io/graphql-federation-spec/draft/#sec--override) · [Merge](https://graphql.github.io/graphql-federation-spec/draft/#sec-Merge)

## Keep execution-only data usable

Choose `@internal` when a field or object should stay local to one source, such as a private lookup. Use `@inaccessible` when the field must merge across sources to supply identity or a requirement while remaining hidden from clients. One inaccessible contribution can hide the merged coordinate. Recheck public type references, required inputs, enum defaults, and interfaces after hiding a member. [Internal](https://graphql.github.io/graphql-federation-spec/draft/#sec--internal) · [Inaccessible](https://graphql.github.io/graphql-federation-spec/draft/#sec--inaccessible) · [Post-merge validation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Post-Merge-Validation)
