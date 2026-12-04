# Fusion migration guide

Use the guide for each version crossed. Update all Fusion packages together to the target version, and test composition and representative client operations before cutover.

## 16.7 to 16.8

Indirect circular directive references now fail composition with `HCV0033`. Remove the cycle. Merged schemas that violate GraphQL type-system rules now fail with `INVALID_MERGED_GRAPHQL`, including invalid merged defaults, uninhabitable input types, cyclic defaults, and required deprecated inputs. Reconcile the contributing source definitions. [Migration details](https://chillicream.com/docs/fusion/migration/migrate-from-16-7-to-16-8)

Empty selection sets are accepted by default on composite fields, fragments, queries and mutations. An empty subscription remains invalid. The gateway requests `__typename` upstream in place of an empty selection. `FusionOptions.EnableEmptySelectionSets` and `ValidationOptions.EnableEmptySelectionSets` are obsolete for removal in v17. Remove explicit `true`. Temporarily set the gateway option to `false` to retain rejection.

## 16.6 to 16.7

[Migration details](https://chillicream.com/docs/fusion/migration/migrate-from-16-6-to-16-7):

- In custom request pipelines order `UseDocumentValidation()`, `UseOperationVariableCoercion()`, `UseCostAnalysis()`, `UseOperationPlanCache()`, `UseOperationPlan()`, `UseSkipWarmupExecution()`, `UseConcurrencyGate()`, and `UseOperationExecution()`.
- Cost enforcement defaults to 1,000 field cost and 10,000 type cost, returning `HC0047` before planning. An unbounded composite list can have infinite cost: annotate it with `@listSize(assumedSize: ...)` or set `SourceSchemaMergerOptions.DefaultListSize` at composition. `disableDefaultSecurity: true` disables enforcement, but cost analysis remains available.
- Direct `IServerDiagnosticEvents` implementations add `WebSocketConnectionInitialized(ISocketSession, IOperationMessagePayload)`. Copy needed payload values during the callback. Direct `IFusionExecutionDiagnosticEvents` or listener implementations add `AnalyzeOperationCost(RequestContext)` and `OperationCost(RequestContext, double, double)`. The respective listener base classes supply implementations.
- Mutation over GET now returns 405 with `Allow: POST`, unless `AllowedGetOperations.QueryAndMutation` is configured. Incremental operations without an acceptable incremental media type return 406. Accept `multipart/mixed` or `text/event-stream`. With `EnableQueryRequests`, mutations and subscriptions over HTTP QUERY return 422.
- Multipart operations over the maximum request size use `HC0010`. Oversized multipart sections use `HC0135`. Web-server or buffered body limits use `HC0136`. HTTP status depends on transport version. Persisted routes also change unsupported-method and OPTIONS responses under `Draft20260903`.
- Replace raw `ulong` selection condition overloads with `ConditionFlags` and use `OperationPlanContext.IncludeConditionFlags` / `DeferConditionFlags`. The deprecated overloads can throw when more than 64 corresponding conditions exist. `MaxAllowedIncludeConditions` and `MaxAllowedDeferConditions` both default to 1,024 and are configurable through `ModifyRequestOptions`.

## 16.5 to 16.6

Breaking changes affect the Aspire AppHost integration. Solutions without it update package versions. Rename `WithGraphQLSchemaComposition()` to `WithNitroComposition()` and check changed overload parameter order. Rename `AddGraphQLOrchestrator()` to `AddNitroComposition()`. [Migration details](https://chillicream.com/docs/fusion/migration/migrate-from-16-5-to-16-6)

Each source must declare its GraphQL route. Replace `WithGraphQLSchemaEndpoint()` and `WithGraphQLSchemaFile(...)` with `WithGraphQLHttpEndpoint(path: "/graphql", schemaPath: "/graphql/schema.graphql")`. The old endpoint `path` meant schema-download path. Move a custom value to `schemaPath`. Apollo sources acquire their SDL from `path` and ignore `schemaPath`. When composing against a Nitro stage and API ID, schema validation runs by default. `WithNitroComposition(disableValidation: true)` disables it. For 16.6 preview migrations, consult the guide for the collapsed `AddNitroComposition` API and its stage and endpoint constraints.

## 15 to 16

[Fusion v15 migration](https://chillicream.com/docs/fusion/migration/migrate-from-15-to-16) is a coordinated archive and pipeline migration, not just a package update:

1. For each subgraph convert `subgraph-config.json` to `schema-settings.json` with `dnx ChilliCream.Nitro.CommandLine fusion migrate subgraph-config`. Change `subgraph` to `name`, and `http.baseAddress` to `transports.http.url`. Retain `"version": "1.0.0"` for v1 compatibility, including inferred `ById` lookups and relaxed sharing checks. Disable `transports.http.capabilities.batching.variableBatching` for older v15 or non-HotChocolate sources that do not support it. Replace environment-specific URLs with `{{URL}}` and `environments` values, selecting `--environment` on compose or matching Nitro stage names on publish.
2. Continue the v15 composition and `.fgp` deployment while adding v16 source-schema upload and publication to `.far`. The Nitro v16 publishing workflow accepts the old archive through `--legacy-v1-archive`. Validation also uses the legacy archive during transition. When every subgraph publishes both, upgrade the gateway and cut over to `.far`. Rollback remains possible while `.fgp` publication continues.
3. Optionally migrate each subgraph to v16, call `AddSourceSchemaDefaults()`, then remove `"version": "1.0.0"`. Declare `[Lookup]` explicitly on formerly inferred `ById` fields and `[Shareable]` on each overlapping provider. Missing declarations commonly produce `UNSATISFIABLE_QUERY_PATH` or `INVALID_FIELD_SHARING`. Remove old publication only after cutover.

Replace the gateway's old `HotChocolate.AspNetCore` and `HotChocolate.Fusion` references with `HotChocolate.Fusion.AspNetCore`. `AddFusionGatewayServer()` becomes `AddGraphQLGatewayServer()`. Configure extensions directly on `IFusionGatewayBuilder` instead of `CoreBuilder`. Split options among `ModifyOptions`, `ModifyRequestOptions`, and `ModifyPlannerOptions`. Document and operation plan cache sizes move to per-gateway options. Server options move to `ModifyServerOptions`. Initialization is eager by default: migrate warmup delegates to `AddWarmupTask`, or opt into `LazyInitialization` if required. `ConfigureFromDocument` becomes `AddInMemoryConfiguration`. Nitro's `ConfigureFromCloud()` becomes service-level `AddNitro().AddDefaults()` with per-gateway `ModifyNitroOptions()`. Review the full guide for package and configuration changes.

## From Apollo Federation

The connector can run existing Apollo sources unchanged while subgraphs are converted one at a time. For a native GraphQL Federation source, replace `@key` and `__resolveReference` with typed Query fields marked `[Lookup]`. Mark gateway-only lookups `[Internal]`. Map field-level `@requires` to argument-level `[Require("...")]`, `@provides` to `[Provides]` on the returning resolver, and use `[Shareable]`, `[Override]`, `[Inaccessible]`, and `[Tag]` as appropriate. Required arguments are hidden from the composed API. Export source SDL with `dotnet run -- schema export`, compose with Nitro, and migrate gateway and CI/CD only after verifying equivalent client operations. Do not assume the unchanged Apollo wire protocol is the native lookup protocol. [Protocol migration guide](https://chillicream.com/docs/fusion/migration/coming-from-apollo-federation)

## From schema stitching

Move gateway `@delegate` business logic and type extensions into the source that owns the behavior. Replace `AddRemoteSchema()` and runtime stitching with source schema exports, settings, and build-time `nitro fusion compose`. The Fusion gateway loads the `.far` with `AddFileSystemConfiguration` or Nitro. Use entity stubs and an internal lookup to extend another source's entity. Express cross-source inputs with `[Require]` on the consuming argument. Use `[Parent(requires: ...)]` when a resolver needs members of its local parent. [Stitching migration guide](https://chillicream.com/docs/fusion/migration/migrating-from-schema-stitching)

```csharp
[EntityKey("upc")]
public sealed record Product(int Upc);

[QueryType]
public static partial class InventoryQueries
{
    [Lookup, Internal]
    public static Product? GetProductByUpc(int upc)
        => new(upc);
}
```

The entity stub identifies an existing entity. It does not copy the owning source's implementation. Move header propagation into gateway HTTP client configuration and verify authorization, schema conflicts, client compatibility, and deployment sequence as part of the cutover.
