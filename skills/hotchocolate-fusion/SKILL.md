---
name: hotchocolate-fusion
description: Implement, compose, deploy, and troubleshoot Hot Chocolate Fusion subgraphs and gateways in .NET. Use for C# entity lookups and field dependencies, Apollo Federation subgraphs on Fusion or Nitro Router, Nitro fusion compose, gateway.far, Aspire, Fusion migrations, cross-subgraph query plans, subscriptions, security, or cost analysis.
---

# Hot Chocolate Fusion

Start with the artifact named in the task. Change a Hot Chocolate resolver when a subgraph needs new behavior. Change source settings when Fusion points at the wrong endpoint. Recompose when source contracts, ownership, or routing change. Inspect the running gateway when the archive composes but the public operation fails. [Fusion manual](https://chillicream.com/docs/fusion)

For an Apollo Federation graph on Fusion or Nitro Router, start with the existing subgraph SDL and entity resolvers. Fusion can serve a graph made entirely of Apollo Federation subgraphs or compose them alongside native GraphQL Federation sources. Choose the migration guide only when the task includes changing a source’s schema conventions. [Running Apollo Federation subgraphs](https://chillicream.com/docs/fusion/connectors/apollofederation)

If a team is deciding where to split, look for a domain it can deploy independently and a client path that will cross the boundary. A small, tightly coupled schema can stay in one service. For an existing monolith, compose it as the first source, route its existing client operations through the gateway, then extract a second domain and verify those operations again. [When to use Fusion](https://chillicream.com/docs/fusion#when-to-use-fusion) · [Migrating from a monolith](https://chillicream.com/docs/fusion#migrating-from-a-monolith)

## Choose the reference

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
| Move from schema stitching or Apollo Federation, upgrade Fusion v1, or cross a 16.x release boundary | [Migration guides by starting version](references/migrations.md) |

## Connect Reviews to Products by ID

Products already exposes a public `productById(id: Int!): Product` lookup and owns `name`. Reviews has review bodies keyed by that same product ID. In a separate Reviews project, contribute the `reviews` field and an entry point for the gateway. These declarations can share a file in the Reviews project's namespace. The example uses the `dotnet new graphql` template, its generated type registration, and a single review as fixture data. [Getting started](https://chillicream.com/docs/fusion/getting-started)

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

Build a gateway project using `HotChocolate.Fusion.AspNetCore`. Export both source schemas, compose them, and load the archive from the gateway project directory. Set the example's list size because its fixture returns unpaginated reviews. [Composition and delivery](references/composition-delivery.md)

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

With product 1 named “Table”, the result includes “Table” and “Sturdy and well-built.” The public root lookup belongs to Products. Reviews' same-named internal lookup accepts the product ID and returns a local product reference so its resolver can supply the review.

If composition reports an unsatisfiable path, inspect Reviews' exported SDL for `@lookup @internal` and verify that its argument matches Products' identity. If composition succeeds but Reviews receives no request or returns a transport error, check the active archive, transport address, and operation plan. [Composition](https://chillicream.com/docs/fusion/composition) · [Getting started](https://chillicream.com/docs/fusion/getting-started)
