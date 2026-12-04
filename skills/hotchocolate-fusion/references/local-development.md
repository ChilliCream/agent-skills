# Local development

Use this reference to run a local Fusion gateway with Aspire or a manual CLI composition loop. [Local Development](https://chillicream.com/docs/fusion/local-development), [Getting Started](https://chillicream.com/docs/fusion/getting-started), [CLI](https://chillicream.com/docs/fusion/cli).

## Aspire composition

Add `HotChocolate.Fusion.Aspire` to the AppHost. Each local subgraph needs its generated `schema-settings.json`. See [composition and delivery](composition-delivery.md) for export. Reference the projects in the AppHost and configure the composition orchestrator:

```csharp
var builder = DistributedApplication.CreateBuilder(args);

builder.AddNitroComposition();

var products = builder
    .AddProject<Projects.Products>("products-api")
    .WithGraphQLHttpEndpoint();

var reviews = builder
    .AddProject<Projects.Reviews>("reviews-api")
    .WithGraphQLHttpEndpoint();

builder
    .AddProject<Projects.Gateway>("gateway-api")
    .WithNitroComposition()
    .WithReference(products)
    .WithReference(reviews);

builder.Build().Run();
```

Run the AppHost. Aspire starts the referenced services, fetches their live schemas, composes them, and writes `gateway.far` to the gateway project directory. Query a field that crosses both subgraphs to verify the gateway uses the new archive. Set `path`, `schemaPath`, `endpointName`, and `sourceSchemaName` on `WithGraphQLHttpEndpoint` when defaults do not match the service. `WithNitroComposition(outputFileName: "composed.far")` changes the archive filename.

The default live schema route is `/graphql/schema.graphql` on a native subgraph. The GraphQL operation route defaults to `/graphql`. For a connector source, Aspire requests the schema over the GraphQL operation endpoint. Match the registered source name to the stage entry being replaced. [Live schema extraction](https://chillicream.com/docs/fusion/local-development#live-schema-extraction)

For a team developing one subgraph against an existing graph, replace the registration with `builder.AddNitroComposition("dev")` and add `.WithNitroApiId("<api-id>")` to the gateway before `.WithNitroComposition()`. Sign in with `nitro login` or supply `NITRO_API_KEY`. `NITRO_CLOUD_URL` selects a self-hosted Nitro instance. Aspire overlays local sources on the stage configuration. One AppHost run binds to one stage. Registering different stage names throws.

While `aspire run` is active, use `aspire resource products-api restart` to restart a subgraph and trigger recomposition. Use `aspire resource gateway-api recompose` to download a fresh stage configuration first. A failed recomposition retains the previous gateway schema. A failure during initial composition prevents that gateway from starting. A failed stage download falls back to a cached configuration if one exists, with a warning. Otherwise the gateway cannot start. Check the gateway console for composition and cache messages.

Stage-bound Aspire validation reports breaking changes and affected persisted operations after the new archive has already been installed. It is observational, not a publish gate. Unchanged schemas are not revalidated, and `aspire publish` does not run validation. Use `WithNitroComposition(disableValidation: true)` only when that feedback is unwanted. `devUrl` in source transport settings selects a developer-reachable route for remote sources during local Aspire composition, and falls back to `url` with a warning when missing.

Set global identification, cleanup of unreferenced types, cache and tag merge behavior, or tag exclusions under the gateway registry's composition settings. A setting takes effect on the next supported stage publish. A bound AppHost downloads what that stage currently contains. [Composition settings](https://chillicream.com/docs/fusion/local-development#composition-settings)

## Manual loop

Export each changed schema, compose the archive, and start the subgraphs and gateway. To recompose when local files change:

```sh
nitro fusion compose \
  -f Products/schema.graphqls \
  -f Reviews/schema.graphqls \
  -a Gateway/gateway.far \
  --watch
```

Watch mode observes local schema directories and paired remote settings files. A change triggers composition and re-fetches remote schemas, but remote URLs are not polled. Confirm that the gateway reloads the updated archive or restart it if its configuration does not reload automatically. From the gateway project directory, run `dotnet run` with the generated archive configured as the file-system source. [Getting Started](https://chillicream.com/docs/fusion/getting-started)
