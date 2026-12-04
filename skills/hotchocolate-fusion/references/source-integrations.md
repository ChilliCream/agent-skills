# Source integrations and API exposure

## Source schema extensions

Use [source schema extensions](https://chillicream.com/docs/fusion/source-schema-extensions) to annotate an exported or third-party GraphQL source without editing its base SDL. Place `products-extensions.graphqls` next to `products.graphqls`. `nitro fusion compose` discovers it automatically. The archive preserves the base at `source-schemas/{name}/schema.graphqls` and the extension separately at `source-schemas/{name}/schema-extensions.graphqls`, so the extension can be reapplied after re-export.

```graphql
extend type Query {
  productById(id: ID!): Product @lookup @internal
}

extend type Product {
  warehouseLocationCode: String @inaccessible
}
```

Repeat the original field type and any supplied arguments exactly. The parser merges directives into an existing field. A misspelled field becomes a new field instead. Extensions may add fields and types, but an added field still needs an actual subgraph resolver. Duplicate fields in one extension block fail parsing. Reapplying a non-repeatable directive fails composition. Fusion built-in directives need no declaration. Declare other custom directives before composition. If another source computes stock status, put the argument with `@require(field: "warehouseLocationCode")` on its resolver there. Check the composed field and call it through that source.

## Apollo Federation connector

Keep each Apollo Federation subgraph’s exported SDL and reference resolver. Fusion composes the source schemas and serves the client API, including graphs where every subgraph uses Apollo Federation. On an entity crossing, the gateway sends representations to the target’s `_entities` field. For example, a transition to a product keyed by SKU can send `{"__typename":"Product","sku":"B1"}` even when the client selects only its reviews. [Apollo Federation runtime behavior](https://chillicream.com/docs/fusion/connectors/apollofederation#runtime-behavior)

Fusion detects v2 metadata per source. Extract the SDL string from `data._service.sdl` and save that text as `products.graphqls` with a `products-settings.json` companion. For live endpoints, pair each `--source-schema-url` with its corresponding `--source-schema-settings-file`. Runtime transport URL in settings can differ from the acquisition URL.

```json
{
  "name": "Products",
  "transports": {
    "http": {
      "url": "https://products.example.com/graphql"
    }
  },
  "extensions": {
    "chillicream": {
      "apolloFederationSupport": {
        "version": "2.0"
      }
    }
  }
}
```

Absent marker: Nitro GETs the exact URL as plain SDL. Exact `"2.0"` selects POST `_service { sdl }` and normal v2 detection. Exact `"1.0"` selects POST and enables the v1 parser. The support object accepts only `version`. Other values, whitespace variants, or extra properties fail validation. Raw v1 SDL requires the v1 marker.

```sh
nitro fusion compose \
  --source-schema-url https://products.example.com/graphql \
  --source-schema-settings-file ./products/schema-settings.json \
  --source-schema-file ./inventory/schema.graphqls \
  --archive gateway.far
```

The connector translates keys to lookups and `@requires` to `@require`, and honors `@provides`, `@shareable`, `@override`, `@inaccessible`, `@tag`, and `@interfaceObject`. Input-position enums must have identical values across sources (`ENUM_VALUES_MISMATCH`). Output-only enum values merge by union. `SourceLocal` is the default routing policy for shared abstract fields. Select `--shareable-field-runtime-type-routing common-runtime-types` for conservative routing. The latter can leave type-conditioned fields null for source-specific runtime types. It does not filter returned objects.

For a release-specific compatibility question, compare the exported SDL with the connector’s documented behavior. The manual labels the connector preview and lists `@composeDirective`, `@authenticated`, `@requiresScopes`, and `@policy` under `FEDERATION_DIRECTIVE_NOT_SUPPORTED`. Check a graph that uses one of these directives against its deployed composer before relying on it. [Documented limitations](https://chillicream.com/docs/fusion/connectors/apollofederation#current-limitations)

With an existing non-resolvable interface-object key, the connector normally rejects an unreachable projection during composition. Its compatibility switch `--allow-non-resolvable-interface-objects` permits those imported definitions to compose. A selection that needs the missing route then raises a field error during execution. Use a client operation that selects the projected field to evaluate the tradeoff. [Non-resolvable interface objects](https://chillicream.com/docs/fusion/connectors/apollofederation#allow-non-resolvable-interface-objects)

For an established Relay ID format, compose with `--enable-global-object-identification`. The default `--node-resolution gateway` requires gateway-decodable IDs. Choose `--node-resolution source-schema` to keep IDs opaque and forward them to a reachable public `Query.node` lookup that covers the concrete type. Changing an existing archive requires enabling global identification before changing the resolution mode. Inspect each concrete type and test representative IDs. [Global object identification](https://chillicream.com/docs/fusion/connectors/apollofederation#global-object-identification)

For connector-translated `@fromContext` and its supported selection forms, see [context argument translation](context.md#apollo-federation-connector).

## MCP adapter

The [MCP adapter](https://chillicream.com/docs/fusion/adapters/mcp) exposes GraphQL operation tools and prompts over Streamable HTTP. Install `HotChocolate.Fusion.Adapters.Mcp`, then register storage and the endpoint:

```csharp
builder
    .AddGraphQLGateway()
    .AddMcp()
    .AddMcpStorage<MyMcpStorage>();

app.MapGraphQLMcp(); // default /graphql/mcp
```

`IMcpStorage` supplies tool and prompt definitions and update streams. `AddMcpStorage` accepts an instance, DI-created type, or factory. Alternatively install `ChilliCream.Nitro` and `ChilliCream.Nitro.Fusion`, call `builder.Services.AddNitro().AddDefaults()` before the gateway builder, and let Nitro supply storage. Set `NITRO_API_ID`, `NITRO_API_KEY`, and `NITRO_STAGE`. Publish a feature collection for that stage. Incomplete Nitro configuration disables MCP integration with a warning and returns no definitions. A rejected key falls back to a usable local cache or fails startup. Missing storage throws during endpoint mapping. For named gateways, map each with `app.MapGraphQLMcp("/graphql/public/mcp", schemaName: "Public")`. `AddMcp` also accepts server-options and server-builder configuration delegates.

## First- and third-party clients

The [first-party guide](https://chillicream.com/docs/fusion/guides/first-party-api) describes trusted documents for clients controlled by the API owner, not ingesting first-party upstreams. Extract and publish client operations before deploying clients. Configure Nitro and set `PersistedOperations.OnlyAllowPersistedDocuments = true` and `PersistedOperations.AllowDocumentBody = false` via `ModifyRequestOptions`. Map `MapGraphQLPersistedOperations()` in production. The example maps `MapGraphQL()` only in development. The gateway already resolves operations by ID. It does not need `UsePersistedOperationPipeline()`. With only `OnlyAllowPersistedDocuments` enabled, full text can still be parsed and checked against the registry. Disabling document bodies prevents that parsing.

Clients call `/graphql/persisted/{operationId}/{operationName}`. Send variables and extensions in the POST body or GET query string. Use `MapGraphQLPersistedOperations(requireOperationName: true)` when the route requires a name. A stable GET route can act as an HTTP cache key. [Client request format](https://chillicream.com/docs/fusion/guides/first-party-api#client-request-format)

The [third-party guide](https://chillicream.com/docs/fusion/guides/third-party-api) is a draft about public clients sending arbitrary queries. It contains planned topics, not a completed integration procedure. The Fusion manual currently lists Apollo as its documented connector and MCP as its documented adapter. It does not provide a detailed OpenAPI or gRPC integration guide. Do not infer their configuration or feature support from the names alone.
