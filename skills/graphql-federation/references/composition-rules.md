# Composition rules

Compose the source schemas into one execution schema. Validate each source, check compatibility across sources, merge the definitions, validate the result, and prove each public path is satisfiable. Implementations can combine these steps while preserving the result. [Composition rules](https://graphql.github.io/graphql-federation-spec/draft/#sec-Schema-Composition) · [Diagnostic codes and repairs](composition-diagnostics.md)

## Validate before and after merge

- [Source validation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Validate-Source-Schemas) examines each source in isolation: valid GraphQL, reserved definitions and root types, and local directive rules. Key and selection maps must parse and select permitted fields and types. Lookup, external, provides, require, override, internal, and shareable usages have their own constraints. A source validation error prevents composition.
- [Pre-merge validation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Pre-Merge-Validation) compares sources: compatible type kinds and enums, mergeable output and argument types, compatible input fields and defaults, required input availability, valid external declarations, overrides, sharing, and interface-object relationships. Check each rule's formal scope and exceptions before deciding a mismatch is invalid.
- [Post-merge validation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Post-Merge-Validation) checks the result: valid GraphQL and a query root, no invalid references to hidden types, nonempty exposed types, interface implementation contracts and projected sharing, accessible required inputs and enum defaults, and valid `@is` and `@require` selections.
- [Satisfiability](https://graphql.github.io/graphql-federation-spec/draft/#sec-Validate-Satisfiability) verifies every client-executable path has an executable resolution route. A structurally valid merge alone does not guarantee reachability.

## Merge definitions

[Merge](https://graphql.github.io/graphql-federation-spec/draft/#sec-Merge) groups source definitions by name, computes and transitively closes interface implementation edges, collects override targets before merging, merges each kind, attaches implementation relationships, then projects stand-in fields. Stand-in references become references to the real interface.

| Definition | Merge behavior |
| --- | --- |
| [Scalar](https://graphql.github.io/graphql-federation-spec/draft/#sec-Merge-Scalar-Types) | Same-name scalars become one. An `@inaccessible` scalar excludes the merged scalar. |
| [Interface](https://graphql.github.io/graphql-federation-spec/draft/#sec-Merge-Interface-Types) | Remove `@internal` definitions. An inaccessible remaining definition excludes the type. Union eligible field names from interfaces and stand-ins. |
| [Enum](https://graphql.github.io/graphql-federation-spec/draft/#sec-Merge-Enum-Types) | After excluding values marked inaccessible by any source, each definition must have the same set of values. An inaccessible enum type disappears as a whole. [Enum validation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Enum-Values-Mismatch) |
| [Union](https://graphql.github.io/graphql-federation-spec/draft/#sec-Merge-Union-Types) | Combine eligible possible types across sources, excluding inaccessible or internal members. Inaccessible union definitions exclude the union. An exposed union must remain nonempty. |
| [Input object](https://graphql.github.io/graphql-federation-spec/draft/#sec-Merge-Input-Types) | Use the intersection of source field names, excluding inaccessible fields, and merge eligible fields. Required fields absent in another definition are a pre-merge error. |
| [Object](https://graphql.github.io/graphql-federation-spec/draft/#sec-Merge-Object-Types) | Remove internal definitions and fields. Combine field names, exclude override targets before merging, and omit a field when any relevant declaration is inaccessible, including an override target. |
| [Output field](https://graphql.github.io/graphql-federation-spec/draft/#sec-Merge-Output-Fields) | Merge remaining declarations with the least restrictive output type. Include only arguments present on every declaration and not excluded by `@inaccessible` or `@require`. Merge eligible arguments. |
| [Input field](https://graphql.github.io/graphql-federation-spec/draft/#sec-Merge-Input-Fields) or [argument](https://graphql.github.io/graphql-federation-spec/draft/#sec-Merge-Argument-Definitions) | Use the most restrictive compatible input type. Check compatible defaults before merging the surviving input definitions. |

For example, output `String!` plus `String` becomes `String`: any owner may return null. Input `[Int!]` plus `[Int]!` becomes `[Int!]!`: supplied values must satisfy both sources. The least restrictive output type recursively handles list nullability. For composite named types it selects a declared supertype covering every declared type, choosing the most specific by possible-type set and breaking ties by name. It does not invent a common supertype. Input merging requires compatible list shape and named type. See [least restrictive](https://graphql.github.io/graphql-federation-spec/draft/#sec-Least-Restrictive-Type) and [most restrictive](https://graphql.github.io/graphql-federation-spec/draft/#sec-Most-Restrictive-Type).

## Sharing, overrides, and projection

A same-name field with multiple effective owners needs compatible signatures and shareable declarations, including implicit key-field sharing and object-level `@shareable` where applicable. `@external` is not an unconditional owner. Collect all direct override targets before merging. Remove those owners together so source order cannot change the result. An inaccessible overridden declaration can still hide the resulting field.

An `@interfaceObject` stand-in contributes non-key, non-external fields to its real interface and projects eligible implementations onto each implementing object, including implementations derived through transitive interface edges. Internal or inaccessible contract fields are not projected. A projected declaration is not an override target. Combine direct and projected effective owners, apply the sharing rule to all of them, and rebuild the projected field signature from the surviving set. Check the result against every implemented interface. See [projection](https://graphql.github.io/graphql-federation-spec/draft/#sec-Project-Interface-Object-Fields).

## Satisfiability and abstract paths

Every client-reachable path must be executable. A selected field needs an eligible owner in the source the executor is already in. Otherwise a compatible lookup must be reachable using values available from the current entity. For an ordinary requirement, the input must be resolvable from owners outside the requiring source.

For a context-dependent argument, the nearest provider of each named context must lie on every client path to the field. A field selected from that ancestor can come from any source, including the requiring source. The resolver's source must be enterable again after the ancestor value is available. A public lookup that bypasses the ancestor may expose an unsatisfiable path. [Context-aware satisfiability](context.md#composition-and-execution)

Consider every possible runtime type and every type-conditioned selection-map alternative. An unavailable owner is a planning failure, not a null value. `@provides` may optimize execution but is ignored when establishing satisfiability. Inaccessible fields and types remain available as executor inputs without becoming client selections. Internal lookup fields may support transitions.

A value newly produced by a stand-in is opaque: the stand-in does not establish its concrete type. When a client can select `__typename` or a type-conditioned fragment at that position, a single interface-returning lookup must cover all possible types and have inputs reachable from the current value. Separate partial lookups cannot jointly establish coverage. Entering a stand-in by lookup with a known concrete type preserves that type. A projected owner need only be reachable if no alternative shareable owner can satisfy that path. See [unsatisfiable paths](https://graphql.github.io/graphql-federation-spec/draft/#sec-Unsatisfiable-Query-Path) and [selection cases](https://graphql.github.io/graphql-federation-spec/draft/#sec-Resolve-Selection-Cases).

For a composition failure, report the first unreachable client field and the missing lookup, key, or resolver input. For an incorrect response after composition succeeds, run the operation and inspect the values each source returns.
