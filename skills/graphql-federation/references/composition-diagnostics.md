# Composition diagnostics

Use this index to find the exact formal rule, scope, examples, and severity in the [Foundation working draft](https://graphql.github.io/graphql-federation-spec/draft/#sec-Schema-Composition). The table transcribes every diagnostic-bearing validation section in section 3. Severity is **Not stated** when that section has no severity subsection. Do not infer one from prose. An error blocks composition. The draft marks `LOOKUP_RETURNS_NON_NULLABLE_TYPE` as a warning. A warning is not proof of path satisfiability.

For `CONTEXT_NAME_INVALID`, `REQUIRE_CONTEXT_NOT_SET`, or a path that loses its ancestor context, see [context declarations and path diagnostics](context.md#validate-declarations-and-paths).

## Repair by cause

- **Local syntax or selection:** Fix the source schema first. For example, `@key(fields: "missing")` must select a valid local field. For `@is` or `@require`, repair the map and its result type, then recheck the selected fields against the merged schema where the post-merge rules apply.
- **Incompatible definitions:** If one source declares `price: Int` and another `price: String`, agree on a compatible field type. Nullability alone may merge, but different scalar names do not. If a required argument or input field appears in only one source, make its contract compatible across declarations before relying on the intersection.
- **Invalid ownership:** If two sources independently resolve the same object field, either arrange a valid transfer with `@override` or ensure all surviving owners meet the shareability and type rules. Do not mark an unresolved external declaration shareable as a substitute for an actual owner.
- **Projection:** When a stand-in and an implementing object both contribute a field, inspect all effective direct and projected owners. Make eligible owners shareable and compatible, or change the declarations. Check the rebuilt field against each interface contract.
- **Unreachable path:** Trace the path from its producer to each owner. Supply a reachable lookup and resolvable key inputs, or a reachable shareable owner. Resolve each `@require` from an allowed source without circular prerequisites. For an opaque stand-in result, provide one reachable interface lookup whose local possible types cover the composite set. Adding `@provides` alone cannot fix an unsatisfiable path.

## Validation index

### Source schemas

| Section and rule | Diagnostic | Severity | What to inspect |
| --- | --- | --- | --- |
| [3.1.1.1 Invalid GraphQL](https://graphql.github.io/graphql-federation-spec/draft/#sec-Invalid-GraphQL) | `INVALID_GRAPHQL` | ERROR | Check source syntax, referenced types, directive locations and arguments, and default values. |
| [3.1.1.2 Disallowed Inaccessible Elements](https://graphql.github.io/graphql-federation-spec/draft/#sec-Disallowed-Inaccessible-Elements) | `DISALLOWED_INACCESSIBLE` | ERROR | Remove `@inaccessible` from protected built-ins, introspection types, or directive arguments. |
| [3.1.1.3 Type Definition Invalid](https://graphql.github.io/graphql-federation-spec/draft/#sec-Type-Definition-Invalid) | `TYPE_DEFINITION_INVALID` | ERROR | Compare reserved scalar and directive definitions with the draft. Restore required kinds and arguments. |
| [3.1.1.4 Query Root Type Inaccessible](https://graphql.github.io/graphql-federation-spec/draft/#sec-Query-Root-Type-Inaccessible) | `QUERY_ROOT_TYPE_INACCESSIBLE` | ERROR | Remove `@inaccessible` from the source query root. |
| [3.1.1.5 Root Mutation Used](https://graphql.github.io/graphql-federation-spec/draft/#sec-Root-Mutation-Used) | `ROOT_MUTATION_USED` | ERROR | Inspect the mutation root name and any conflicting `Mutation` definition. |
| [3.1.1.6 Root Query Used](https://graphql.github.io/graphql-federation-spec/draft/#sec-Root-Query-Used) | `ROOT_QUERY_USED` | ERROR | Inspect the query root name and any conflicting `Query` definition. |
| [3.1.1.7 Root Subscription Used](https://graphql.github.io/graphql-federation-spec/draft/#sec-Root-Subscription-Used) | `ROOT_SUBSCRIPTION_USED` | ERROR | Inspect the subscription root name and any conflicting `Subscription` definition. |
| [3.1.2.1 Internal Override Collision](https://graphql.github.io/graphql-federation-spec/draft/#sec-Internal-Override-Collision) | `INTERNAL_OVERRIDE_COLLISION` | ERROR | Remove the conflicting `@internal` or `@override` from the same declaration. |
| [3.1.3.1 External Unused](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Unused) | `EXTERNAL_UNUSED` | ERROR | Remove an unused external field or reference it from a valid key or provides selection. |
| [3.1.3.2 External Override Collision](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Override-Collision) | `EXTERNAL_OVERRIDE_COLLISION` | ERROR | Move ownership transfer to a locally resolved field. An external field cannot also carry `@override`. |
| [3.1.3.3 External Provides Collision](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Provides-Collision) | `EXTERNAL_PROVIDES_COLLISION` | ERROR | Place `@provides` on the resolving field instead of an external declaration. |
| [3.1.3.4 External Require Collision](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Require-Collision) | `EXTERNAL_REQUIRE_COLLISION` | ERROR | Place requirements on arguments of a locally resolved field, not an external field. |
| [3.1.3.5 External on Interface](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-on-Interface) | `EXTERNAL_ON_INTERFACE` | ERROR | Declare the external field on an appropriate object rather than an interface. |
| [3.1.4.1 Is Invalid Syntax](https://graphql.github.io/graphql-federation-spec/draft/#sec-Is-Invalid-Syntax) | `IS_INVALID_SYNTAX` | ERROR | Parse the `@is(field:)` selection map and repair malformed syntax. |
| [3.1.4.2 Is Invalid Field Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Is-Invalid-Field-Type) | `IS_INVALID_FIELD_TYPE` | ERROR | Supply the `@is` field argument as a selection-map string. |
| [3.1.4.3 Is Invalid Usage](https://graphql.github.io/graphql-federation-spec/draft/#sec-Is-Invalid-Usage) | `IS_INVALID_USAGE` | ERROR | Apply `@is` to an argument of a `@lookup` field. |
| [3.1.4.4 Is Fields Has Arguments](https://graphql.github.io/graphql-federation-spec/draft/#sec-Is-Fields-Has-Arguments) | `IS_FIELDS_HAS_ARGUMENTS` | ERROR | Remove argument applications from fields selected in the lookup mapping. |
| [3.1.5.1 Key Fields Select Invalid Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Fields-Select-Invalid-Type) | `KEY_FIELDS_SELECT_INVALID_TYPE` | ERROR | Check every key path for list, interface, or union selections. Choose permitted scalar or object paths. |
| [3.1.5.2 Key Directive in Fields Argument](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Directive-in-Fields-Argument) | `KEY_DIRECTIVE_IN_FIELDS_ARGUMENT` | ERROR | Remove directives from the `@key` selection set. |
| [3.1.5.3 Key Fields Has Arguments](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Fields-Has-Arguments) | `KEY_FIELDS_HAS_ARGUMENTS` | ERROR | Remove argument applications from key selections. |
| [3.1.5.4 Key Invalid Syntax](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Invalid-Syntax) | `KEY_INVALID_SYNTAX` | ERROR | Parse the `@key(fields:)` selection set and repair syntax. |
| [3.1.5.5 Key Invalid Fields](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Invalid-Fields) | `KEY_INVALID_FIELDS` | ERROR | Verify each key field and nested selection against the annotated source type. |
| [3.1.5.6 Key Invalid Fields Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Key-Invalid-Fields-Type) | `KEY_INVALID_FIELDS_TYPE` | ERROR | Pass a string selection set to the key's `fields` argument. |
| [3.1.5.7 Interface Object Key Missing](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-Key-Missing) | `INTERFACE_OBJECT_KEY_MISSING` | ERROR | Add at least one `@key` to the interface-object stand-in. |
| [3.1.6.1 Lookup Must Have Arguments](https://graphql.github.io/graphql-federation-spec/draft/#sec-Lookup-Must-Have-Arguments) | `LOOKUP_MUST_HAVE_ARGUMENTS` | ERROR | Give the lookup at least one argument that identifies the entity. |
| [3.1.6.2 Lookup Returns Non-Nullable Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Lookup-Returns-Non-Nullable-Type) | `LOOKUP_RETURNS_NON_NULLABLE_TYPE` | WARNING | Consider a nullable return so a missing entity can return null. This rule is a warning. |
| [3.1.6.3 Lookup Returns List](https://graphql.github.io/graphql-federation-spec/draft/#sec-Lookup-Returns-List) | `LOOKUP_RETURNS_LIST` | ERROR | Return a single entity instead of a list. |
| [3.1.6.4 Lookup Key Missing For Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Lookup-Key-Missing-For-Type) | `LOOKUP_KEY_MISSING_FOR_TYPE` | ERROR | Check each lookup argument's mapping for every possible return object type. |
| [3.1.7.1 Override from Self](https://graphql.github.io/graphql-federation-spec/draft/#sec-Override-from-Self) | `OVERRIDE_FROM_SELF` | ERROR | Set `from` to a different source schema that owns the field. |
| [3.1.7.2 Override on Interface](https://graphql.github.io/graphql-federation-spec/draft/#sec-Override-on-Interface) | `OVERRIDE_ON_INTERFACE` | ERROR | Move the override to an object field. Interface fields cannot carry it. |
| [3.1.8.1 Provides Directive in Fields Argument](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Directive-in-Fields-Argument) | `PROVIDES_DIRECTIVE_IN_FIELDS_ARGUMENT` | ERROR | Remove directives from the `@provides` selection set. |
| [3.1.8.2 Provides Fields Has Arguments](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Fields-Has-Arguments) | `PROVIDES_FIELDS_HAS_ARGUMENTS` | ERROR | Remove supplied selection arguments. Selected fields may declare only arguments annotated `@require`. |
| [3.1.8.3 Provides Fields Missing External](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Fields-Missing-External) | `PROVIDES_FIELDS_MISSING_EXTERNAL` | ERROR | Mark each selected field external in the providing source as the rule requires. |
| [3.1.8.4 Provides Invalid Syntax](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Invalid-Syntax) | `PROVIDES_INVALID_SYNTAX` | ERROR | Parse the `@provides(fields:)` selection set and repair syntax. |
| [3.1.8.5 Provides Invalid Fields](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Invalid-Fields) | `PROVIDES_INVALID_FIELDS` | ERROR | Check selected fields and nested selections against the annotated field's return type. |
| [3.1.8.6 Provides Invalid Fields Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-Invalid-Fields-Type) | `PROVIDES_INVALID_FIELDS_TYPE` | ERROR | Pass a string selection set to the provides `fields` argument. |
| [3.1.8.7 Provides on Non-Composite Field](https://graphql.github.io/graphql-federation-spec/draft/#sec-Provides-on-Non-Composite-Field) | `PROVIDES_ON_NON_COMPOSITE_FIELD` | ERROR | Apply `@provides` to a field returning an object or interface, not a scalar or union. |
| [3.1.9.1 Require Invalid Syntax](https://graphql.github.io/graphql-federation-spec/draft/#sec-Require-Invalid-Syntax) | `REQUIRE_INVALID_SYNTAX` | ERROR | Parse the `@require(field:)` selection map and repair syntax. |
| [3.1.9.2 Require Invalid Fields Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Require-Invalid-Fields-Type) | `REQUIRE_INVALID_FIELD_TYPE` | ERROR | Supply the require field argument as a selection-map string. |
| [3.1.9.3 Require Invalid Usage](https://graphql.github.io/graphql-federation-spec/draft/#sec-Require-Invalid-Usage) | `REQUIRE_INVALID_USAGE` | ERROR | Remove `@require` from lookup arguments. Use lookup argument mapping instead. |
| [3.1.9.4 Require Inconsistent on Implementation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Require-Inconsistent-on-Implementation) | `REQUIRE_INCONSISTENT_ON_IMPLEMENTATION` | ERROR | Compare an interface argument's requirement with every implementing field's corresponding argument. |
| [3.1.10.1 Invalid Shareable Usage](https://graphql.github.io/graphql-federation-spec/draft/#sec-Invalid-Shareable-Usage) | `INVALID_SHAREABLE_USAGE` | ERROR | Apply `@shareable` to an object or object field, not an interface field. |

### Pre-merge

| Section and rule | Diagnostic | Severity | What to inspect |
| --- | --- | --- | --- |
| [3.2.1.1 Type Kind Mismatch](https://graphql.github.io/graphql-federation-spec/draft/#sec-Type-Kind-Mismatch) | `TYPE_KIND_MISMATCH` | ERROR | Compare same-name type kinds across sources. Account for the interface-object exception. |
| [3.2.2.1 Enum Values Mismatch](https://graphql.github.io/graphql-federation-spec/draft/#sec-Enum-Values-Mismatch) | `ENUM_VALUES_MISMATCH` | Not stated | Compare same-name enum value sets and the rule's inaccessible-value handling. |
| [3.2.3.1 Output Field Types Mergeable](https://graphql.github.io/graphql-federation-spec/draft/#sec-Output-Field-Types-Mergeable) | `OUTPUT_FIELD_TYPES_NOT_MERGEABLE` | ERROR | Compare all return types together for list shape, leaf identity, nullability, and a declared covering composite type. |
| [3.2.3.2 Field Argument Types Mergeable](https://graphql.github.io/graphql-federation-spec/draft/#sec-Field-Argument-Types-Mergeable) | `FIELD_ARGUMENT_TYPES_NOT_MERGEABLE` | ERROR | Compare same-name argument types across the matching field declarations, including list shape and named input type. |
| [3.2.3.3 Field With Missing Required Arguments](https://graphql.github.io/graphql-federation-spec/draft/#sec-Field-With-Missing-Required-Arguments) | `FIELD_WITH_MISSING_REQUIRED_ARGUMENT` | ERROR | Find a required field argument missing from another relevant declaration. Align the contracts. |
| [3.2.4.1 Input Field Default Mismatch](https://graphql.github.io/graphql-federation-spec/draft/#sec-Input-Field-Default-Mismatch) | `INPUT_FIELD_DEFAULT_MISMATCH` | Not stated | Compare defaults of same-name input fields across source input definitions. |
| [3.2.4.2 Input Field Types mergeable](https://graphql.github.io/graphql-federation-spec/draft/#sec-Input-Field-Types-mergeable) | `INPUT_FIELD_TYPES_NOT_MERGEABLE` | Not stated | Compare same-name input field base types and list shape before merging nullability. |
| [3.2.4.3 Input With Missing Required Fields](https://graphql.github.io/graphql-federation-spec/draft/#sec-Input-With-Missing-Required-Fields) | `INPUT_WITH_MISSING_REQUIRED_FIELDS` | ERROR | Find a required input field absent from another definition of the input object. |
| [3.2.5.1 External Missing on Base](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Missing-on-Base) | `EXTERNAL_MISSING_ON_BASE` | ERROR | Find a non-external declaration of the external field in another source. |
| [3.2.5.2 External Type Mismatch](https://graphql.github.io/graphql-federation-spec/draft/#sec-External-Type-Mismatch) | `EXTERNAL_TYPE_MISMATCH` | ERROR | Compare the external field's return type with its base declarations. |
| [3.2.6.1 Override Source Has Override](https://graphql.github.io/graphql-federation-spec/draft/#sec-Override-Source-Has-Override) | `OVERRIDE_SOURCE_HAS_OVERRIDE` | ERROR | Follow the override target to see whether that source declaration itself carries `@override`. |
| [3.2.7.1 Invalid Field Sharing](https://graphql.github.io/graphql-federation-spec/draft/#sec-Invalid-Field-Sharing) | `INVALID_FIELD_SHARING` | ERROR | Count non-external owners after applicable exclusions. Ensure every shared declaration is shareable. |
| [3.2.8.1 Interface Object No Interface](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-No-Interface) | `INTERFACE_OBJECT_NO_INTERFACE` | ERROR | Define the stand-in's name as a real interface in another source. |
| [3.2.8.2 Interface Object Key Mismatch](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-Key-Mismatch) | `INTERFACE_OBJECT_KEY_MISMATCH` | ERROR | Compare each stand-in key structurally with a key on a real interface definition. |
| [3.2.8.3 Interface Object With Implementation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-With-Implementation) | `INTERFACE_OBJECT_WITH_IMPLEMENTATION` | ERROR | Check whether the stand-in source also defines a concrete object implementing that interface. |
| [3.2.8.4 Interface Object Implemented by Interface](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-Implemented-by-Interface) | `INTERFACE_OBJECT_IMPLEMENTED_BY_INTERFACE` | ERROR | Check for an interface implementing the stand-in's target interface, including derived relationships. |
| [3.2.8.5 Interface Object Overlapping Implementations](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-Overlapping-Implementations) | `INTERFACE_OBJECT_OVERLAPPING_IMPLEMENTATIONS` | ERROR | Check whether two stand-ins in one source have a shared concrete implementation. |
| [3.2.8.6 Interface Object Field Multiple Interfaces](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Object-Field-Multiple-Interfaces) | `INTERFACE_OBJECT_FIELD_MULTIPLE_INTERFACES` | ERROR | Find different stand-in interfaces projecting the same non-key field onto one object. |

### Post-merge

| Section and rule | Diagnostic | Severity | What to inspect |
| --- | --- | --- | --- |
| [3.4.1.1 Invalid Merged GraphQL](https://graphql.github.io/graphql-federation-spec/draft/#sec-Invalid-Merged-GraphQL) | `INVALID_MERGED_GRAPHQL` | ERROR | Validate the merged type system. Independently valid sources can combine into invalid GraphQL. |
| [3.4.1.2 No Queries](https://graphql.github.io/graphql-federation-spec/draft/#sec-No-Queries) | `NO_QUERIES` | ERROR | Expose at least one accessible field on the composed query root. |
| [3.4.1.3 Reference To Inaccessible Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Reference-To-Inaccessible-Type) | `REFERENCE_TO_INACCESSIBLE_TYPE` | Not stated | Trace exposed field or argument type references to types hidden by `@inaccessible`. |
| [3.4.1.4 Reference To Internal Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Reference-To-Internal-Type) | `REFERENCE_TO_INTERNAL_TYPE` | Not stated | Trace public references to types removed as `@internal`. |
| [3.4.2.1 Empty Merged Object Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Empty-Merged-Object-Type) | `EMPTY_MERGED_OBJECT_TYPE` | ERROR | Find object fields removed by inaccessible or internal declarations and retain an eligible exposed field. |
| [3.4.2.2 Empty Merged Interface Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Empty-Merged-Interface-Type) | `EMPTY_MERGED_INTERFACE_TYPE` | ERROR | Find interface fields removed by inaccessible or internal declarations and retain an eligible exposed field. |
| [3.4.2.3 Implemented by Inaccessible](https://graphql.github.io/graphql-federation-spec/draft/#sec-Implemented-by-Inaccessible) | `IMPLEMENTED_BY_INACCESSIBLE` | ERROR | Compare visible interface fields with inaccessible declarations on implementing types. |
| [3.4.2.4 Interface Field No Implementation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Field-No-Implementation) | `INTERFACE_FIELD_NO_IMPLEMENTATION` | ERROR | Add the missing interface field to the merged implementing object or interface. |
| [3.4.2.5 Invalid Projected Field Sharing](https://graphql.github.io/graphql-federation-spec/draft/#sec-Invalid-Projected-Field-Sharing) | `INVALID_PROJECTED_FIELD_SHARING` | ERROR | Inspect all direct and projected owners. Make each eligible owner shareable or resolve the ownership conflict. |
| [3.4.2.6 Interface Field Type Mismatch](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Field-Type-Mismatch) | `INTERFACE_FIELD_TYPE_MISMATCH` | ERROR | Compare the rebuilt implementing return type against each interface's permitted return type. |
| [3.4.2.7 Interface Field Argument No Implementation](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Field-Argument-No-Implementation) | `INTERFACE_FIELD_ARGUMENT_NO_IMPLEMENTATION` | ERROR | Find an interface argument lost from the implementing field during merge or projection. |
| [3.4.2.8 Interface Field Argument Type Mismatch](https://graphql.github.io/graphql-federation-spec/draft/#sec-Interface-Field-Argument-Type-Mismatch) | `INTERFACE_FIELD_ARGUMENT_TYPE_MISMATCH` | ERROR | Match interface argument types exactly and ensure additional implementation arguments are optional. |
| [3.4.3.1 Empty Merged Input Object Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Empty-Merged-Input-Object-Type) | `EMPTY_MERGED_INPUT_OBJECT_TYPE` | ERROR | Inspect the input-field intersection and inaccessible filtering. Retain at least one exposed field. |
| [3.4.3.2 Non-Null Input Fields cannot be inaccessible](https://graphql.github.io/graphql-federation-spec/draft/#sec-Non-Null-Input-Fields-cannot-be-inaccessible) | `NON_NULL_INPUT_FIELD_IS_INACCESSIBLE` | Not stated | Find non-null input fields hidden by `@inaccessible` or removed by the intersection. |
| [3.4.4.1 Empty Merged Enum Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Empty-Merged-Enum-Type) | `EMPTY_MERGED_ENUM_TYPE` | ERROR | Find enum values removed by inaccessible filtering and retain at least one exposed value. |
| [3.4.4.2 Enum Type Default Value Inaccessible](https://graphql.github.io/graphql-federation-spec/draft/#sec-Enum-Type-Default-Value-Inaccessible) | `ENUM_TYPE_DEFAULT_VALUE_INACCESSIBLE` | Not stated | Replace defaults that reference enum values hidden by `@inaccessible`. |
| [3.4.5.1 Empty Merged Union Type](https://graphql.github.io/graphql-federation-spec/draft/#sec-Empty-Merged-Union-Type) | `EMPTY_MERGED_UNION_TYPE` | ERROR | Restore an eligible union member after inaccessible and internal filtering. |
| [3.4.6.1 Is Invalid Fields](https://graphql.github.io/graphql-federation-spec/draft/#sec-Is-Invalid-Fields) | `IS_INVALID_FIELDS` | ERROR | Validate each `@is` map against the relevant composed types and selected fields. |
| [3.4.7.1 Require Invalid Fields](https://graphql.github.io/graphql-federation-spec/draft/#sec-Require-Invalid-Fields) | `REQUIRE_INVALID_FIELDS` | ERROR | Validate each `@require` map against composed fields and the rule's cross-source requirement. |

### Satisfiability

| Section and rule | Diagnostic | Severity | What to inspect |
| --- | --- | --- | --- |
| [3.5.1 Unsatisfiable Query Path](https://graphql.github.io/graphql-federation-spec/draft/#sec-Unsatisfiable-Query-Path) | `UNSATISFIABLE_QUERY_PATH` | ERROR | Trace the failing path, owner contexts, lookup inputs, requirements, and abstract-type recovery coverage. |

The companion [resolve selection cases](https://graphql.github.io/graphql-federation-spec/draft/#sec-Resolve-Selection-Cases) section specifies the guarded-map procedure. It does not declare a separate error code or severity.
