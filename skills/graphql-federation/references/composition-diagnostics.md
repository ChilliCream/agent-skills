# Composition diagnostics

Find the diagnostic code in the table and repair the source coordinate that caused it. Composition errors block the merge. `LOOKUP_RETURNS_NON_NULLABLE_TYPE` is a warning. For `ENUM_VALUES_MISMATCH`, `INPUT_FIELD_DEFAULT_MISMATCH`, `INPUT_FIELD_TYPES_NOT_MERGEABLE`, `REFERENCE_TO_INACCESSIBLE_TYPE`, `REFERENCE_TO_INTERNAL_TYPE`, `NON_NULL_INPUT_FIELD_IS_INACCESSIBLE`, and `ENUM_TYPE_DEFAULT_VALUE_INACCESSIBLE`, use the severity reported by the composer. [Composition validation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Schema-Composition)

For `CONTEXT_NAME_INVALID`, `REQUIRE_CONTEXT_NOT_SET`, or a path that loses its ancestor context, see [context declarations and path diagnostics](context.md#validate-declarations-and-paths).

## Repair by cause

- **Local syntax or selection:** Fix the source schema first. For example, `@key(fields: "missing")` must select a valid local field. For `@is` or `@require`, repair the map and its result type, then recheck the selected fields against the merged schema where the post-merge rules apply.
- **Incompatible definitions:** If one source declares `price: Int` and another `price: String`, agree on a compatible field type. Nullability alone may merge, but different scalar names do not. If a required argument or input field appears in only one source, make its contract compatible across declarations before relying on the intersection.
- **Invalid ownership:** If two sources independently resolve the same object field, either arrange a valid transfer with `@override` or ensure all surviving owners meet the shareability and type rules. Do not mark an unresolved external declaration shareable as a substitute for an actual owner.
- **Projection:** When a stand-in and an implementing object both contribute a field, inspect all effective direct and projected owners. Make eligible owners shareable and compatible, or change the declarations. Check the rebuilt field against each interface contract.
- **Unreachable path:** Trace the path from its producer to each owner. Supply a reachable lookup and resolvable key inputs, or a reachable shareable owner. Resolve each `@require` from an allowed source without circular prerequisites. For an opaque stand-in result, provide one reachable interface lookup whose local possible types cover the composite set. Adding `@provides` alone cannot fix an unsatisfiable path.

## Validation index

### Source schemas

| Rule | Diagnostic | Note |
| --- | --- | --- |
| [3.1.1.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Invalid-GraphQL) | `INVALID_GRAPHQL` | |
| [3.1.1.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Disallowed-Inaccessible-Elements) | `DISALLOWED_INACCESSIBLE` | |
| [3.1.1.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-Type-Definition-Invalid) | `TYPE_DEFINITION_INVALID` | Restore the required kind and argument signature of the reserved definition. |
| [3.1.1.4](https://graphql.github.io/graphql-federation-spec/draft/#sec-Query-Root-Type-Inaccessible) | `QUERY_ROOT_TYPE_INACCESSIBLE` | |
| [3.1.1.5](https://graphql.github.io/graphql-federation-spec/draft/#sec-Root-Mutation-Used) | `ROOT_MUTATION_USED` | Inspect the mutation root name and any conflicting `Mutation` definition. |
| [3.1.1.6](https://graphql.github.io/graphql-federation-spec/draft/#sec-Root-Query-Used) | `ROOT_QUERY_USED` | Inspect the query root name and any conflicting `Query` definition. |
| [3.1.1.7](https://graphql.github.io/graphql-federation-spec/draft/#sec-Root-Subscription-Used) | `ROOT_SUBSCRIPTION_USED` | Inspect the subscription root name and any conflicting `Subscription` definition. |
| [3.1.2.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Internal-Override-Collision) | `INTERNAL_OVERRIDE_COLLISION` | |
| [3.1.3.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Unused) | `EXTERNAL_UNUSED` | Remove an unused external field or reference it from a valid key or provides selection. |
| [3.1.3.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Override-Collision) | `EXTERNAL_OVERRIDE_COLLISION` | |
| [3.1.3.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Provides-Collision) | `EXTERNAL_PROVIDES_COLLISION` | |
| [3.1.3.4](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Require-Collision) | `EXTERNAL_REQUIRE_COLLISION` | Place requirements on arguments of a locally resolved field, not an external field. |
| [3.1.3.5](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-on-Interface) | `EXTERNAL_ON_INTERFACE` | |
| [3.1.4.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Is-Invalid-Syntax) | `IS_INVALID_SYNTAX` | |
| [3.1.4.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Is-Invalid-Field-Type) | `IS_INVALID_FIELD_TYPE` | Supply the `@is` field argument as a selection-map string. |
| [3.1.4.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-Is-Invalid-Usage) | `IS_INVALID_USAGE` | Apply `@is` to an argument of a `@lookup` field. |
| [3.1.4.4](https://graphql.github.io/graphql-federation-spec/draft/#sec-Is-Fields-Has-Arguments) | `IS_FIELDS_HAS_ARGUMENTS` | Remove argument applications from fields selected in the lookup mapping. |
| [3.1.5.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Fields-Select-Invalid-Type) | `KEY_FIELDS_SELECT_INVALID_TYPE` | Check every key path for list, interface, or union selections. Choose permitted scalar or object paths. |
| [3.1.5.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Directive-in-Fields-Argument) | `KEY_DIRECTIVE_IN_FIELDS_ARGUMENT` | |
| [3.1.5.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Fields-Has-Arguments) | `KEY_FIELDS_HAS_ARGUMENTS` | |
| [3.1.5.4](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Invalid-Syntax) | `KEY_INVALID_SYNTAX` | |
| [3.1.5.5](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Invalid-Fields) | `KEY_INVALID_FIELDS` | |
| [3.1.5.6](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Invalid-Fields-Type) | `KEY_INVALID_FIELDS_TYPE` | Pass a string selection set to the key's `fields` argument. |
| [3.1.5.7](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-Key-Missing) | `INTERFACE_OBJECT_KEY_MISSING` | |
| [3.1.6.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Lookup-Must-Have-Arguments) | `LOOKUP_MUST_HAVE_ARGUMENTS` | |
| [3.1.6.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Lookup-Returns-Non-Nullable-Type) | `LOOKUP_RETURNS_NON_NULLABLE_TYPE` | Consider a nullable return so a missing entity can return null. This rule is a warning. |
| [3.1.6.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-Lookup-Returns-List) | `LOOKUP_RETURNS_LIST` | |
| [3.1.6.4](https://graphql.github.io/graphql-federation-spec/draft/#sec-Lookup-Key-Missing-For-Type) | `LOOKUP_KEY_MISSING_FOR_TYPE` | Check each lookup argument's mapping for every possible return object type. |
| [3.1.7.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Override-from-Self) | `OVERRIDE_FROM_SELF` | |
| [3.1.7.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Override-on-Interface) | `OVERRIDE_ON_INTERFACE` | |
| [3.1.8.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Directive-in-Fields-Argument) | `PROVIDES_DIRECTIVE_IN_FIELDS_ARGUMENT` | |
| [3.1.8.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Fields-Has-Arguments) | `PROVIDES_FIELDS_HAS_ARGUMENTS` | Remove supplied selection arguments. Selected fields may declare only arguments annotated `@require`. |
| [3.1.8.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Fields-Missing-External) | `PROVIDES_FIELDS_MISSING_EXTERNAL` | Mark each selected field external in the providing source as the rule requires. |
| [3.1.8.4](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Invalid-Syntax) | `PROVIDES_INVALID_SYNTAX` | |
| [3.1.8.5](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Invalid-Fields) | `PROVIDES_INVALID_FIELDS` | |
| [3.1.8.6](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Invalid-Fields-Type) | `PROVIDES_INVALID_FIELDS_TYPE` | |
| [3.1.8.7](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-on-Non-Composite-Field) | `PROVIDES_ON_NON_COMPOSITE_FIELD` | Apply `@provides` to a field returning an object or interface, not a scalar or union. |
| [3.1.9.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Require-Invalid-Syntax) | `REQUIRE_INVALID_SYNTAX` | |
| [3.1.9.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Require-Invalid-Fields-Type) | `REQUIRE_INVALID_FIELD_TYPE` | |
| [3.1.9.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-Require-Invalid-Usage) | `REQUIRE_INVALID_USAGE` | Remove `@require` from lookup arguments. Use lookup argument mapping instead. |
| [3.1.9.4](https://graphql.github.io/graphql-federation-spec/draft/#sec-Require-Inconsistent-on-Implementation) | `REQUIRE_INCONSISTENT_ON_IMPLEMENTATION` | Compare an interface argument's requirement with every implementing field's corresponding argument. |
| [3.1.10.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Invalid-Shareable-Usage) | `INVALID_SHAREABLE_USAGE` | Apply `@shareable` to an object or object field, not an interface field. |

### Pre-merge

| Rule | Diagnostic | Note |
| --- | --- | --- |
| [3.2.1.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Type-Kind-Mismatch) | `TYPE_KIND_MISMATCH` | Compare same-name type kinds across sources. Account for the interface-object exception. |
| [3.2.2.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Enum-Values-Mismatch) | `ENUM_VALUES_MISMATCH` | Compare same-name enum value sets and the rule's inaccessible-value handling. |
| [3.2.3.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Output-Field-Types-Mergeable) | `OUTPUT_FIELD_TYPES_NOT_MERGEABLE` | Compare all return types together for list shape, leaf identity, nullability, and a declared covering composite type. |
| [3.2.3.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Field-Argument-Types-Mergeable) | `FIELD_ARGUMENT_TYPES_NOT_MERGEABLE` | |
| [3.2.3.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-Field-With-Missing-Required-Arguments) | `FIELD_WITH_MISSING_REQUIRED_ARGUMENT` | |
| [3.2.4.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Input-Field-Default-Mismatch) | `INPUT_FIELD_DEFAULT_MISMATCH` | |
| [3.2.4.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Input-Field-Types-mergeable) | `INPUT_FIELD_TYPES_NOT_MERGEABLE` | |
| [3.2.4.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-Input-With-Missing-Required-Fields) | `INPUT_WITH_MISSING_REQUIRED_FIELDS` | |
| [3.2.5.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Missing-on-Base) | `EXTERNAL_MISSING_ON_BASE` | Find a non-external declaration of the external field in another source. |
| [3.2.5.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Type-Mismatch) | `EXTERNAL_TYPE_MISMATCH` | |
| [3.2.6.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Override-Source-Has-Override) | `OVERRIDE_SOURCE_HAS_OVERRIDE` | Follow the override target to see whether that source declaration itself carries `@override`. |
| [3.2.7.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Invalid-Field-Sharing) | `INVALID_FIELD_SHARING` | Count non-external owners after applicable exclusions. Ensure every shared declaration is shareable. |
| [3.2.8.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-No-Interface) | `INTERFACE_OBJECT_NO_INTERFACE` | Define the stand-in's name as a real interface in another source. |
| [3.2.8.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-Key-Mismatch) | `INTERFACE_OBJECT_KEY_MISMATCH` | Compare each stand-in key structurally with a key on a real interface definition. |
| [3.2.8.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-With-Implementation) | `INTERFACE_OBJECT_WITH_IMPLEMENTATION` | Check whether the stand-in source also defines a concrete object implementing that interface. |
| [3.2.8.4](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-Implemented-by-Interface) | `INTERFACE_OBJECT_IMPLEMENTED_BY_INTERFACE` | Check for an interface implementing the stand-in's target interface, including derived relationships. |
| [3.2.8.5](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-Overlapping-Implementations) | `INTERFACE_OBJECT_OVERLAPPING_IMPLEMENTATIONS` | Check whether two stand-ins in one source have a shared concrete implementation. |
| [3.2.8.6](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-Field-Multiple-Interfaces) | `INTERFACE_OBJECT_FIELD_MULTIPLE_INTERFACES` | Find different stand-in interfaces projecting the same non-key field onto one object. |

### Post-merge

| Rule | Diagnostic | Note |
| --- | --- | --- |
| [3.4.1.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Invalid-Merged-GraphQL) | `INVALID_MERGED_GRAPHQL` | Validate the merged type system. Independently valid sources can combine into invalid GraphQL. |
| [3.4.1.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-No-Queries) | `NO_QUERIES` | |
| [3.4.1.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-Reference-To-Inaccessible-Type) | `REFERENCE_TO_INACCESSIBLE_TYPE` | Trace exposed field or argument type references to types hidden by `@inaccessible`. |
| [3.4.1.4](https://graphql.github.io/graphql-federation-spec/draft/#sec-Reference-To-Internal-Type) | `REFERENCE_TO_INTERNAL_TYPE` | Trace public references to types removed as `@internal`. |
| [3.4.2.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Empty-Merged-Object-Type) | `EMPTY_MERGED_OBJECT_TYPE` | Find object fields removed by inaccessible or internal declarations and retain an eligible exposed field. |
| [3.4.2.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Empty-Merged-Interface-Type) | `EMPTY_MERGED_INTERFACE_TYPE` | |
| [3.4.2.3](https://graphql.github.io/graphql-federation-spec/draft/#sec-Implemented-by-Inaccessible) | `IMPLEMENTED_BY_INACCESSIBLE` | Compare visible interface fields with inaccessible declarations on implementing types. |
| [3.4.2.4](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Field-No-Implementation) | `INTERFACE_FIELD_NO_IMPLEMENTATION` | |
| [3.4.2.5](https://graphql.github.io/graphql-federation-spec/draft/#sec-Invalid-Projected-Field-Sharing) | `INVALID_PROJECTED_FIELD_SHARING` | Inspect all direct and projected owners. Make each eligible owner shareable or resolve the ownership conflict. |
| [3.4.2.6](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Field-Type-Mismatch) | `INTERFACE_FIELD_TYPE_MISMATCH` | |
| [3.4.2.7](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Field-Argument-No-Implementation) | `INTERFACE_FIELD_ARGUMENT_NO_IMPLEMENTATION` | |
| [3.4.2.8](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Field-Argument-Type-Mismatch) | `INTERFACE_FIELD_ARGUMENT_TYPE_MISMATCH` | Match interface argument types exactly and ensure additional implementation arguments are optional. |
| [3.4.3.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Empty-Merged-Input-Object-Type) | `EMPTY_MERGED_INPUT_OBJECT_TYPE` | Inspect the input-field intersection and inaccessible filtering. Retain at least one exposed field. |
| [3.4.3.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Non-Null-Input-Fields-cannot-be-inaccessible) | `NON_NULL_INPUT_FIELD_IS_INACCESSIBLE` | Find non-null input fields hidden by `@inaccessible` or removed by the intersection. |
| [3.4.4.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Empty-Merged-Enum-Type) | `EMPTY_MERGED_ENUM_TYPE` | |
| [3.4.4.2](https://graphql.github.io/graphql-federation-spec/draft/#sec-Enum-Type-Default-Value-Inaccessible) | `ENUM_TYPE_DEFAULT_VALUE_INACCESSIBLE` | Replace defaults that reference enum values hidden by `@inaccessible`. |
| [3.4.5.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Empty-Merged-Union-Type) | `EMPTY_MERGED_UNION_TYPE` | |
| [3.4.6.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Is-Invalid-Fields) | `IS_INVALID_FIELDS` | |
| [3.4.7.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Require-Invalid-Fields) | `REQUIRE_INVALID_FIELDS` | Validate each `@require` map against composed fields and the rule's cross-source requirement. |

### Satisfiability

| Rule | Diagnostic | Note |
| --- | --- | --- |
| [3.5.1](https://graphql.github.io/graphql-federation-spec/draft/#sec-Unsatisfiable-Query-Path) | `UNSATISFIABLE_QUERY_PATH` | Trace the failing path, owner contexts, lookup inputs, requirements, and abstract-type recovery coverage. |
