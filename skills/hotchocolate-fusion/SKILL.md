---
name: hotchocolate-fusion
description: Build, compose, deploy, and troubleshoot Hot Chocolate Fusion source schemas (subgraphs) and gateways in .NET. Use when C# code uses [Lookup], [Internal], [Require], [EntityKey], [Shareable], or AddGraphQLGateway, when working with schema-settings.json, gateway.far, nitro fusion compose or publish, or Aspire composition, when running Apollo Federation subgraphs on Fusion or Nitro Router, and for Fusion migrations, composition log codes, query plans, batching, subscriptions, gateway security, or cost analysis. For resolver and DataLoader code inside a subgraph use hotchocolate-best-practices. For framework-independent SDL rules use graphql-federation.
---

# Hot Chocolate Fusion

Implement a field in its subgraph, export the source schema and settings, then compose them into `gateway.far`. The gateway loads that archive to serve the public schema and route requests. Fusion and Nitro Router can run existing Apollo Federation subgraphs with their SDL and entity resolvers intact. [Fusion manual](https://chillicream.com/docs/fusion) · [Apollo Federation subgraphs](https://chillicream.com/docs/fusion/connectors/apollofederation)

## Start with the artifact

| The task says | Change |
| --- | --- |
| A subgraph needs new behavior or a new field | The Hot Chocolate resolver, then export and recompose |
| Fusion calls the wrong endpoint | `schema-settings.json` (`name`, `transports.http.url`), then recompose |
| A source contract, field owner, or route changed | Export the affected sources and recompose the archive |
| Composition fails | The source named by the deepest cause in the diagnostic |
| The archive composes but the public operation fails | Inspect the archive loaded by the gateway, the transport address, and the operation plan |
| An Apollo Federation graph should run on Fusion or Nitro Router | Compose the existing subgraph SDL and exercise a query that crosses an entity boundary. [Apollo Federation execution](references/source-integrations.md#apollo-federation-connector) |

## Carry a change through

1. Find how this repository composes, and use that workflow for steps 3 to 5. An Aspire AppHost that calls `AddNitroComposition()` composes on run ([local development](references/local-development.md)). A CI pipeline that runs `nitro fusion validate`, `upload`, and `publish` composes on a Nitro stage ([composition and delivery](references/composition-delivery.md)). Otherwise the archive is built by hand with `nitro fusion compose`.
2. Change the C# source. Each source that contributes fields to an entity needs its own lookup for that entity.
3. Export with `dotnet run --project ./<Source> -- schema export`. This writes `schema.graphqls` and `schema-settings.json`. Aspire reads the live schema instead and needs only the settings file.
4. Check the settings: `name` is unique and matches the schema name, and `transports.http.url` is the address the gateway can reach.
5. Compose through the workflow from step 1 into the archive or stage the gateway loads.
6. Run a public operation that crosses the changed boundary at the gateway and compare the response with the expected data.

The change is done when that cross-source operation returns the expected data from the gateway. A successful composition proves the schema is satisfiable, not that the gateway loaded the archive or reached the subgraph.

## Worked example: connect Reviews to Products by ID

Products already exposes a public `productById(id: Int!): Product` lookup and owns `name`. Reviews has review bodies keyed by the same product ID. In a separate Reviews project, contribute the `reviews` field and an entry point for the gateway. The example uses the `dotnet new graphql` template, its generated type registration, and a single review as fixture data. [Getting started](https://chillicream.com/docs/fusion/getting-started)

```csharp
namespace Reviews;

public sealed record Review(string Body);

public sealed record Product(int Id)
{
    public List<Review> GetReviews()
        => Id == 1 ? [new Review("Sturdy and well-built.")] : [];
}

[QueryType]
public static partial class ProductQueries
{
    [Lookup, Internal]
    public static Product? GetProductById(int id)
        => new(id);
}
```

Export Reviews with its own schema name and HTTP transport URL. With the template's generated `AddTypes()`, source startup is:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder
    .AddGraphQL("Reviews")
    .AddTypes();

var app = builder.Build();

app.MapGraphQL();
app.RunWithGraphQLCommands(args);
```

Build a gateway project using `HotChocolate.Fusion.AspNetCore`. Export both source schemas, compose them, and load the archive from the gateway project directory. Set the list size because the fixture returns unpaginated reviews. [Composition and delivery](references/composition-delivery.md)

```sh
dotnet run --project ./Products -- schema export
dotnet run --project ./Reviews -- schema export

nitro fusion compose \
  -f Products/schema.graphqls \
  -f Reviews/schema.graphqls \
  -a Gateway/gateway.far

nitro fusion settings set default-list-size 10 --archive Gateway/gateway.far
```

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddHttpClient("fusion");
builder
    .AddGraphQLGateway()
    .AddFileSystemConfiguration("./gateway.far");

var app = builder.Build();

app.MapGraphQL();
app.Run();
```

Start Products and Reviews on the addresses in their exported settings, then start the gateway. Run this operation at the gateway.

```graphql
{
  productById(id: 1) {
    name
    reviews {
      body
    }
  }
}
```

With product 1 named "Table", the result includes "Table" and "Sturdy and well-built." The public root lookup belongs to Products. Reviews' same-named internal lookup accepts the product ID and returns a local product reference so its resolver can supply the review.

If composition reports an unsatisfiable path, inspect Reviews' exported SDL for `@lookup @internal` and verify that its argument matches Products' identity. If composition succeeds but Reviews receives no request or returns a transport error, check the active archive, transport address, and operation plan. [Composition](https://chillicream.com/docs/fusion/composition)

## Wrong and right

**A resolver input owned by another source.** Annotate the consuming argument. The gateway fetches the value, passes it in, and removes the argument from the client schema.

```csharp
// Wrong: packageWeight is a public argument, so the client has to know the weight
public static int GetShippingEstimate(
    [Parent] Product product,
    string zip,
    float packageWeight)

// Right: the composite field is shippingEstimate(zip: String!): Int!
public static int GetShippingEstimate(
    [Parent] Product product,
    string zip,
    [Require("weight")] float packageWeight)
```

**A lookup that exists only so the gateway can enter the source.** A stub lookup builds the entity from the ID it receives and does not check that the entity exists. Keep it internal and leave the public entry to the source that owns the entity.

```csharp
// Wrong: a public root field that returns a Product for any ID
[Lookup]
public static Product? GetProductById(int id)
    => new(id);

// Right: gateway-only entry, absent from the public schema
[Lookup, Internal]
public static Product? GetProductById(int id)
    => new(id);
```

**A change to exported SDL.** The export overwrites `schema.graphqls`, so a hand edit disappears on the next export.

```text
Wrong: edit Products/schema.graphqls to add @lookup
Right: add [Lookup] in C# and export again, or for a source you cannot change,
       put the directive in a schema extension file next to the SDL
```

See [source schema extensions](references/source-integrations.md#source-schema-extensions).

## Gotchas

- The exported `transports.http.url` is a generated default and may not match the port the service runs on.
- Composition stops after the first phase with errors. Fix that phase and compose again to see later ones. Read a nested diagnostic from its leaves up, and add `--include-satisfiability-paths` for the failing route.
- `satisfiability.ignoredNonAccessibleFields` suppresses a real failure. Treat it as temporary and remove it once the route is fixed.
- The gateway forwards no headers by default. Forwarding `Authorization` takes three parts. See [security](references/security-and-cost.md).
- Cost limits are enforced by default (field cost 1,000, type cost 10,000) and reject with `HC0047`. An unpaginated list without a size hint counts as unbounded. The default list size is a composition setting on the archive, not a gateway runtime option.
- `[Internal]` and `[Inaccessible]` hide schema elements. Neither is an authorization boundary, and `@internal` assumes subgraphs are not publicly reachable.
- The gateway's schema services are separate from the application's. Bridge each application service a listener or interceptor needs with `AddApplicationService<T>()`.
- A local composition is not a rollout check. Validate against the Nitro stage you deploy to. See [composition and delivery](references/composition-delivery.md).
- For subscriptions, choose a broker-backed event stream or a source that serves GraphQL subscriptions over the default HTTP connector. [Subscription transports](references/runtime.md#subscriptions)

## References

| Task | Reference |
| --- | --- |
| Add a .NET source, reference an entity, pass a resolver dependency, mark field ownership, use interface objects, or stage a schema change | [C# source authoring and directive registry](references/source-authoring.md) |
| Supply a resolver argument from an ancestor with `[Context]` and `[Require]`, or translate a connector context | [Context paths in Fusion](references/context.md) |
| Export SDL and settings, diagnose composition, build a .far, or validate and publish a stage | [Composition, Nitro CLI, and delivery](references/composition-delivery.md) |
| Interpret a Fusion composition log code, a nested unsatisfiability cause, or derived cost metadata | [Fusion composition diagnostics](references/fusion-diagnostics.md) |
| Run the stack locally, choose manual or Aspire composition, mix local and remote sources, or watch a schema | [Local development and Aspire](references/local-development.md) |
| Trace a slow plan, batch subgraph operations, tune parallelism, or deliver subscriptions over HTTP or a message broker | [Batching, subscriptions, and performance](references/runtime.md) |
| Authenticate clients, forward credentials, authorize fields, limit requests, bound list costs, or cache responses | [Security, cost, and cache control](references/security-and-cost.md) |
| Configure OpenTelemetry, execution diagnostic listeners, schema services, or Native AOT | [Gateway diagnostics and Native AOT](references/advanced-configuration.md) |
| Compose and execute an existing Apollo Federation graph | [Apollo Federation source acquisition and execution](references/source-integrations.md#apollo-federation-connector) |
| Extend a source SDL or expose operations through MCP or a client API | [Source integrations and API exposure](references/source-integrations.md) |
| Upgrade Fusion or migrate from another gateway | Open **Migration** in the [Fusion documentation](https://chillicream.com/docs/fusion) and choose your starting version or gateway. |

## Related skills

- `graphql-federation` holds the framework-independent rules behind these attributes: keys, lookups, requirements, field ownership, and satisfiability. Use it to reason about source SDL, and this skill to express the result in C# and ship it.
- `hotchocolate-best-practices` covers the code inside a subgraph: resolvers, DataLoaders, data access, and pagination.
