# Security, cost, and cache control

## Authentication and authorization

Fusion uses ASP.NET Core authentication. Register `AddAuthentication(...).AddJwtBearer(...)`, `AddAuthorization()`, then `UseAuthentication()` and `UseAuthorization()` before mapping the endpoint. Validating a token alone does not require one: use `app.MapGraphQL().RequireAuthorization()` or a named policy to reject anonymous callers at the edge. Subgraphs make data-specific authorization decisions. [Authentication and Authorization](https://chillicream.com/docs/fusion/authentication-and-authorization)

Headers are not forwarded by default. For the default named subgraph client, configure all three parts:

```csharp
builder.Services.AddHeaderPropagation(o => o.Headers.Add("Authorization"));
builder.Services
    .AddHttpClient("fusion")
    .AddHeaderPropagation();

// After building the app, before mapping GraphQL:
app.UseHeaderPropagation();
```

Apply the handler to each configured `clientName`, not just `fusion`. A registered `DelegatingHandler` can exchange tokens or derive identity headers from validated claims. Include any identity or tenant headers it sets in the deduplication hash. Keep subgraphs private: `@internal` assumes they are not public. mTLS can establish client-to-gateway and gateway-to-subgraph trust.

## Request limits

Configure the gateway builder at each stage. Parser defaults are `MaxAllowedFields = 2048`, `MaxAllowedDirectives = 4` per location, `MaxAllowedRecursionDepth = 200`, and unlimited `MaxAllowedNodes` and `MaxAllowedTokens`. Validation defaults include 1,000 fragment visits, 100,000 field-merge comparisons, and five reported validation errors. The field-cycle rule and disabled introspection are default security policy in non-development environments. Introspection depth protects recursive introspection separately. `DisableIntrospection()` applies in all environments. [Request Limits](https://chillicream.com/docs/fusion/request-limits)

```csharp
builder
    .AddGraphQLGateway(maxAllowedRequestSize: 5 * 1000 * 1024)
    .ModifyParserOptions(o =>
    {
        o.MaxAllowedFields = 1024;
        o.MaxAllowedRecursionDepth = 100;
    })
    .AddMaxExecutionDepthRule(10)
    .AddMaxAllowedFieldCycleDepthRule(defaultCycleLimit: 3)
    .SetMaxAllowedValidationErrors(5)
    .ModifyPlannerOptions(o =>
    {
        o.MaxPlanningTime = TimeSpan.FromSeconds(5);
        o.MaxExpandedNodes = 10_000;
        o.MaxQueueSize = 5_000;
    })
    .ModifyRequestOptions(o => o.ExecutionTimeout = TimeSpan.FromSeconds(10))
    .ModifyServerOptions(o => o.EnableMultipartRequests = false);
```

Planner `MaxPlanningTime`, `MaxExpandedNodes`, `MaxQueueSize`, and `MaxGeneratedOptionsPerWorkItem` are disabled by default. Execution timeout defaults to 30 seconds and is not enforced with a debugger attached. HTTP body limit defaults to approximately 20 MB. Oversized JSON or multipart `operations` is rejected before parsing with `HC0010` (HTTP 413 under `Draft20260903`). Cycle limits can be overridden by schema coordinate. Disabling introspection does not remove the schema endpoint exposed by `MapGraphQL`.

## Cost analysis

Composition derives public `@cost` and `@listSize` metadata from source schemas. The gateway evaluates a cached cost plan against coerced variables before planning. Field cost measures resolver/input work. Type cost measures weighted response objects. Optional response-size analysis estimates response field count. Sized lists multiply work below them. Set meaningful source-schema weights and list sizes. The default list size is a composition setting, `SourceSchemaMergerOptions.DefaultListSize`, not a gateway runtime option. [Cost Analysis](https://chillicream.com/docs/fusion/cost-analysis)

```csharp
builder.Services
    .AddGraphQLGatewayServer()
    .ModifyCostOptions(o =>
    {
        o.MaxFieldCost = 5_000;
        o.MaxTypeCost = 5_000;
        o.MaxResponseSize = 10_000;
    });
```

Defaults are field cost 1,000, type cost 10,000, enforcement on in every environment, response-size limit `null` (disabled), cost plan cache size 256, and case budget 510. `disableDefaultSecurity: true` disables enforcement but preserves analysis and reporting. `EnforceCostLimits = false` disables just enforcement, while `SkipAnalyzer = true` skips analysis, enforcement, and reporting. The default case-budget fallback `EvaluatePerRequest` evaluates exactly. `Overestimate` uses a sound compiled overestimate.

`GraphQL-Cost: report` executes and returns `extensions.operationCost`. `validate` does not execute and returns metrics with HTTP 200 even above limits. Both require declared variables. Rejection uses `HC0047`, with actual and maximum limit in extensions. Status is 400 for `application/graphql-response+json` and 200 for `application/json`. Variable batches sum field and type costs across sets but check response size per set. A violation rejects the entire batch before execution. Request batches enforce limits separately for each independent request.

For request-specific limits, an `IHttpRequestInterceptor` can call `requestBuilder.SetCostOptions(new FusionRequestCostOptions(...))`. These options replace all gateway limits, including allowing higher values and `null` response-size limit. Response-size analysis must first be enabled on the gateway: setting it only per request fails with `HC0062`. In a custom pipeline put `UseOperationVariableCoercion()` before `UseCostAnalysis()`, and `UseCostAnalysis()` before `UseOperationPlanCache()`.

## Cache control

Subgraphs declare `@cacheControl` on fields/types. Hot Chocolate subgraphs register `.AddCacheControl()` and can use `[CacheControl(300, SharedMaxAge = 900)]` or `[CacheControl(60, Scope = CacheControlScope.Private, Vary = ["Authorization"])]`. Composition merges declarations conservatively. Fields defined in several source schemas get a lifetime only when every source schema declares it. Private scope wins and `vary` values accumulate. [Cache Control](https://chillicream.com/docs/fusion/cache-control)

The gateway needs both `.AddCacheControl()` for planning and `.UseQueryCache()` to emit headers. It merges selected constraints using minimum lifetimes, private over public, and deduplicated `Vary` values. Field lifetimes override return-type lifetimes, and possible interface/union object types participate. `Vary` already includes `Accept`. Mutations, subscriptions, introspection, and operations without constraints get no cache-control headers. Variable batches receive `no-cache`.

`ModifyCacheControlOptions` defaults: `Enable = true`, `DefaultMaxAge = 0`, `DefaultScope = Public`, `ApplyDefaults = true`. Defaults apply to unannotated root fields and fields fetched directly by an entity lookup, potentially yielding `max-age=0`. Set `ApplyDefaults = false` for explicit opt-in. An interceptor can call `requestBuilder.SkipQueryCaching()` per request. These APIs generate policy headers. HTTP caches enforce them. Persisted GET routes via `MapGraphQLPersistedOperations()` offer stable cache keys. HTTP `QUERY` is disabled by default and enabled with `ModifyServerOptions(o => o.EnableQueryRequests = true)`. Check proxy support for caching it.
