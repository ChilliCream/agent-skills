# Fusion composition diagnostics

Use this reference when composition reports a diagnostic or produces unexpected cost metadata. The [composition manual](https://chillicream.com/docs/fusion/composition) is authoritative for full messages, pipeline phases, and current codes. Composition stops after the first phase with errors. Fix that phase and compose again to reveal later errors. Warnings do not stop composition. The inventory below follows the manual's severity tables. `UNSATISFIABLE_QUERY_PATH` has both severities under different conditions.

## Trace a failed route

Read the nested diagnostic tree from the leaves upward. A top-level inaccessible field is often a consequence of a failed transition, not the root cause:

```text
UNSATISFIABLE_QUERY_PATH: cannot access Product.reviews
  Unable to transition from products to reviews
    No lookups found for Product in reviews
```

Add a suitable lookup to the target source, with a usable entity key. If the leaf instead says a lookup requirement cannot be satisfied, expose the required key fields on that path and ensure the lookup's mapping matches. If it identifies a field requirement, make the `@require` inputs reachable at that point. A `Node` leaf saying no non-internal `Query.node<Node>` lookup is available requires a public node lookup for that type in a source schema.

Run `nitro fusion compose --include-satisfiability-paths` with the same inputs to identify the route, e.g. `accounts:Query.viewer<User> -> accounts:User.orders<Order>`. The path segments identify source, field, and resulting type. Compare the failing route with the fields and keys actually available there. A source-schema Node dispatcher that does not cover a composite Node type is a **warning** in source-schema node-resolution mode: the resolver may return null or an error at runtime. Confirm that behavior is acceptable rather than treating the warning as proof of full coverage.

`UNREACHABLE_SOURCE_FIELD` instead identifies a source's field on a type that source cannot reach from its own roots and no other source resolves. Add a root path or lookup to that source, or remove the field. For intentional short-lived exceptions, `satisfiability.ignoredNonAccessibleFields` in the affected source settings maps the field coordinate to exact paths from the diagnostic. A matching coordinate also suppresses `UNREACHABLE_SOURCE_FIELD` regardless of listed paths. Remove the exception after fixing the route. It suppresses a real failure.

## Errors: schema and merging

- `CONFLICTING_SOURCE_SCHEMA_NAME`: assign each distinct source a unique name.
- `INVALID_GRAPHQL`: fix the source SDL using the parser or validation message and re-export. `INVALID_MERGED_GRAPHQL`: inspect the message and `schemaValidation` extension for its HCV code. Correct merged defaults, finite input values, deprecations, or type constraints in the sources.
- `ROOT_QUERY_USED`, `ROOT_MUTATION_USED`, `ROOT_SUBSCRIPTION_USED`: name the corresponding root `Query`, `Mutation`, or `Subscription`. Reserve each name for its root.
- `TYPE_KIND_MISMATCH`: align the kinds for a shared name or rename a distinct type. `OUTPUT_FIELD_TYPES_NOT_MERGEABLE`: align leaf types or list shape, or give composite types a common supertype. Compatible nullability differences can merge.
- `FIELD_ARGUMENT_TYPES_NOT_MERGEABLE`, `FIELD_WITH_MISSING_REQUIRED_ARGUMENT`, `INPUT_FIELD_TYPES_NOT_MERGEABLE`, `INPUT_WITH_MISSING_REQUIRED_FIELDS`, `INPUT_WITH_MISSING_ONEOF`, `INPUT_FIELD_DEFAULT_MISMATCH`: align the relevant input shape, requiredness, `@oneOf`, and defaults across sources. An argument populated by `@require` counts as non-required.
- `ENUM_VALUES_MISMATCH`, `INVALID_ENUM_VALUES_MERGE_BEHAVIOR`: align enum values and use a valid merge behavior (`auto`, `strict`, or `union`). In auto mode an Apollo connector permits output-only enum union. Input positions, including keys and requirements, still require identical value sets.
- `OPT_IN_FEATURE_STABILITY_MISMATCH`: align each shared feature's stability declaration across sources.
- `FEDERATION_DIRECTIVE_NOT_SUPPORTED`, `FEDERATION_V1_NOT_SUPPORTED`: remove or replace the unsupported directive. For v1 input, set the source’s explicit version marker to `"1.0"` before reacquiring its SDL. [Connector settings](source-integrations.md#apollo-federation-connector)

## Errors: visibility and type contracts

- `DISALLOWED_INACCESSIBLE`, `QUERY_ROOT_TYPE_INACCESSIBLE`: remove `@inaccessible` from built-ins, introspection members, built-in directive arguments, or the query root.
- `EMPTY_MERGED_ENUM_TYPE`, `EMPTY_MERGED_INPUT_OBJECT_TYPE`, `EMPTY_MERGED_INTERFACE_TYPE`, `EMPTY_MERGED_OBJECT_TYPE`, `EMPTY_MERGED_UNION_TYPE`, `NO_QUERIES`: expose at least one valid value, field, member, or query after filtering, or remove the unused type.
- `ENUM_TYPE_DEFAULT_VALUE_INACCESSIBLE`, `NON_NULL_INPUT_FIELD_IS_INACCESSIBLE`: expose the enum default or required input field, or change the default or requiredness so clients can construct a value.
- `REFERENCE_TO_INACCESSIBLE_TYPE`, `REFERENCE_TO_INTERNAL_TYPE`, `REFERENCE_TO_DEPRECATED_TYPE`, `IMPLEMENTED_BY_INACCESSIBLE`: align the visibility and deprecation of each reference with the referenced type or interface field. Expose the target or change the public reference.
- `INTERFACE_FIELD_NO_IMPLEMENTATION`: add the required interface field to the merged object or remove that interface implementation.

## Errors: ownership, interface objects, policy

- `INVALID_FIELD_SHARING`, `INVALID_SHAREABLE_USAGE`: give a field one owner or declare intentional sharing consistently where allowed.
- `OVERRIDE_FROM_SELF`, `OVERRIDE_ON_INTERFACE`: point `@override(from:)` to the other source and apply it to an object field, not an interface field.
- `EXTERNAL_MISSING_ON_BASE`, `EXTERNAL_UNUSED`: establish a non-external owner and a valid `@provides` use, or remove the external declaration.
- `EXTERNAL_ARGUMENT_DEFAULT_MISMATCH`, `EXTERNAL_ARGUMENT_MISSING`, `EXTERNAL_ARGUMENT_TYPE_MISMATCH`, `EXTERNAL_TYPE_MISMATCH`: match the canonical field's return type, arguments, nullability, and defaults.
- `EXTERNAL_ON_INTERFACE`, `EXTERNAL_OVERRIDE_COLLISION`, `EXTERNAL_PROVIDES_COLLISION`, `EXTERNAL_REQUIRE_COLLISION`: put `@external` on an appropriate object field and separate it from conflicting ownership directives and required arguments.
- `INTERFACE_OBJECT_NO_INTERFACE`, `INTERFACE_OBJECT_KEY_MISSING`, `INTERFACE_OBJECT_KEY_MISMATCH`: declare the corresponding interface and at least one stand-in key matching its declared or inferred key, including selection shape.
- `INTERFACE_OBJECT_FIELD_REQUIRES_IMPLEMENT`, `IMPLEMENT_WITHOUT_DEFAULT`: use `@implement` only for an intentional replacement of an applicable projected default. Otherwise remove the declaration or add the default.
- `INVALID_PROJECTED_FIELD_SHARING`: mark all contributing unrelated interface-object fields `@shareable` only if semantics and types agree. Otherwise retain one default.
- `POLICY_ON_INTERFACE_OBJECT`: place `@authenticated`, `@requiresScopes`, or `@policy` on the stand-in's fields rather than the stand-in type.
- `POLICY_TRANSITIVE_REQUIREMENTS_MISSING`: add all inherited authentication, scope, and policy requirements of fields read through a lookup key or `@require` to the dependent field. Each alternative group must cover a dependency alternative. This error cannot be downgraded.

## Errors: keys, lookups, requirements

- `KEY_INVALID_FIELDS_TYPE`, `KEY_INVALID_SYNTAX`, `KEY_INVALID_FIELDS`, `KEY_INVALID_ARGUMENTS`, `KEY_DIRECTIVE_IN_FIELDS_ARGUMENT`, `KEY_FIELDS_SELECT_INVALID_TYPE`: use a quoted, valid selection of existing fields. Provide valid constant arguments, omit directive applications, and avoid list, interface, or union key fields.
- `IS_INVALID_FIELD_TYPE`, `IS_INVALID_SYNTAX`, `IS_INVALID_FIELDS`, `IS_INVALID_USAGE`, `IS_FIELDS_HAS_CONTEXT_PATH`: use a valid quoted entity-field map on a lookup argument. Context paths belong in `@require`, not `@is`.
- `LOOKUP_RETURNS_LIST`: return a single entity rather than a list. `INVALID_NODE_RESOLUTION`: use a valid node mode and enable global object identification for source-schema resolution.
- `REQUIRE_INVALID_FIELD_TYPE`, `REQUIRE_INVALID_SYNTAX`, `REQUIRE_INVALID_FIELDS`: use a valid quoted selection map of existing fields. A first-level required field served by the requiring source must instead be external there and served elsewhere, or move the requiring field. Nested fields may be served locally.
- `CONTEXT_NAME_INVALID`, `CONTEXT_ON_INTERFACE_OBJECT`: use a context name beginning with a letter and containing only letters and digits. Put context on the owning interface rather than an interface-object stand-in.
- `REQUIRE_CONTEXT_DEFAULT_VALUE`, `REQUIRE_CONTEXT_NOT_SET`, `REQUIRE_CONTEXT_ON_INTERFACE`: declare the named context in the same source, remove defaults from context-fed arguments, and move context-dependent requirements away from interface fields and their implementations.
- `PROVIDES_INVALID_FIELDS_TYPE`, `PROVIDES_INVALID_SYNTAX`, `PROVIDES_INVALID_FIELDS`, `PROVIDES_DIRECTIVE_IN_FIELDS_ARGUMENT`, `PROVIDES_FIELDS_HAS_ARGUMENTS`, `PROVIDES_FIELDS_MISSING_EXTERNAL`, `PROVIDES_ON_NON_COMPOSITE_FIELD`: use a valid quoted selection of existing argument-less external fields without directive applications, on a field returning a composite type.
- `INVALID_SHAREABLE_FIELD_RUNTIME_TYPE_ROUTING`: select `SourceLocal` or `CommonRuntimeTypes` in programmatic options.
- `UNREACHABLE_SOURCE_FIELD`, `UNSATISFIABLE_QUERY_PATH`: follow the route diagnostic procedure above.

## Warnings

- `LOOKUP_RETURNS_NON_NULLABLE_TYPE`: make the entity result nullable so a missing key can be represented.
- `AUTHENTICATED_MISMATCH`: a shared member becomes authenticated if any source requires it. Align annotations to make the intended restriction explicit.
- `INVALID_POLICY_DIRECTIVE_ARGUMENT`: supply nonblank strings and nonempty alternative groups for `@requiresScopes` or `@policy`.
- `POLICY_GROUP_COUNT_EXCEEDED`: reduce alternatives. Merging combinations can create too many policy groups.
- `POLICY_INHERITED`: review the listed interface and implementation sources and annotate the member explicitly if appropriate. Inherited policy still applies.
- `SOURCE_SCHEMA_DEV_URL_MISSING`, `SOURCE_SCHEMA_URL_VARIABLE_UNRESOLVED`: local Aspire composition of a nonlocal source falls back to `url` if `devUrl` is missing or unresolved. An unresolved `url` can remain unresolved. Set reachable URLs and environment variables. These warnings are not emitted by CLI compose or publish.
- `SPECIFIED_BY_URL_MISMATCH`: align the shared scalar's `@specifiedBy` URLs.
- `UNSATISFIABLE_QUERY_PATH`: the source-schema Node dispatcher exception is described above.

## Cost metadata derivation

Composition retains declared compatible source usages as `@fusion__cost` / `@fusion__listSize` provenance and emits a public directive only when at least one compatible source usage exists. An unannotated *serving* source contributes the coordinate default to the cost fold without a provenance entry. A partial-only source such as an `@external` field provided via `@provides` contributes no implicit default or list-size gap, though its explicit annotations still fold and retain provenance.

For `@cost`, the public weight is the maximum effective weight. Defaults are 1 for object types, composite output fields, and input-object arguments or fields. 0 for scalar or enum types, scalar or enum output fields, and scalar, enum, or ID arguments or input fields. Thus an explicit `-7` for an object field in one source and no annotation on another serving source produces public weight `1`, with provenance only for `-7`.

For `@listSize`, take the maximum declared `assumedSize` and `slicingArgumentDefaultValue`, union `slicingArguments` and `sizedFields` in first-seen order, and apply each definition's default for omitted `requireOneSlicingArgument` before OR-ing the values. Unknown merged names provide no runtime value and selection falls through. If all sources omit `slicingArgumentDefaultValue`, omit it publicly. Local directive definitions may use a compatible subset of canonical arguments. Invalid definitions produce `INVALID_GRAPHQL`.

`SourceSchemaMergerOptions.DefaultListSize` is a composition setting. It appears in execution schema `@fusion__cost_options(defaultListSize:)` and widens the effective assumed size of annotated lists to the higher bound. For a list no source annotates, no public `@listSize` is emitted. The gateway applies that execution-schema default. Inspect provenance and all serving sources before changing a weight or list bound.
