# Composition and delivery

Use this reference for source schema export, composition errors, archive settings, and Nitro delivery. Commands target the current Fusion manual. Inspect the installed `nitro fusion <command> --help` when versions differ. [Getting Started](https://chillicream.com/docs/fusion/getting-started), [Composition](https://chillicream.com/docs/fusion/composition), [CLI](https://chillicream.com/docs/fusion/cli), [Deployment and CI/CD](https://chillicream.com/docs/fusion/deployment-and-ci-cd).

## Export and compose

Install the Nitro CLI (`dotnet tool install --global ChilliCream.Nitro.CommandLine`), then check `nitro --version`. Each Hot Chocolate subgraph needs `HotChocolate.AspNetCore.CommandLine` and command-enabled startup, for example:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.AddGraphQL("Products").AddTypes();
var app = builder.Build();
app.MapGraphQL();
app.RunWithGraphQLCommands(args);
```

From the solution root, export and compose:

```sh
dotnet run --project ./Products -- schema export
dotnet run --project ./Reviews -- schema export

nitro fusion compose \
  -f Products/schema.graphqls \
  -f Reviews/schema.graphqls \
  -a Gateway/gateway.far \
  --environment Development
```

Create the `Gateway` directory first. Export generates `schema.graphqls` and `schema-settings.json`. Set the unique `name` to match the schema name and `transports.http.url` to the subgraph's reachable GraphQL URL. The generated default URL may not match the service port. Composition validates sources, merges types, checks satisfiability, and writes the `.far`, which contains the public composite schema and execution/routing configuration. Confirm the archive exists. Execute a query crossing subgraphs against the gateway to verify routing.

`-f` accepts files or directories and repeats. Without it the CLI discovers `*.graphql` and `*.graphqls` in the working directory. Remote sources can use repeated `--source-schema-url` and paired `--source-schema-settings-file` options in corresponding order. `--environment` selects substitution values in each source settings file and defaults to `ASPNETCORE_ENVIRONMENT` or `Development`:

```json
{
  "name": "Products",
  "transports": {
    "http": {
      "url": "{{API_URL}}"
    }
  },
  "environments": {
    "development": {
      "API_URL": "http://localhost:5110/graphql"
    },
    "production": {
      "API_URL": "https://products.example.com/graphql"
    }
  }
}
```

## Diagnostics and settings

Use the [Fusion diagnostic code index](fusion-diagnostics.md) to find the failing phase. Read a composition error’s nested causes from the leaves up. For `UNSATISFIABLE_QUERY_PATH`, run `nitro fusion compose ... --include-satisfiability-paths` and fix the missing lookup, key, requirement, or field reachability. `satisfiability.ignoredNonAccessibleFields` belongs in the affected source's settings, not archive settings. It suppresses real diagnostics and should be temporary. See the [diagnostic examples](https://chillicream.com/docs/fusion/composition).

Archive-level settings persist on later composition into that archive. For example, the tutorial's unpaginated lists have no size hint, so set a realistic default to avoid cost analysis treating them as unbounded:

```sh
nitro fusion settings set default-list-size 10 --archive Gateway/gateway.far
```

Prefer explicit list size metadata or pagination for real workloads. Other archive settings include `global-object-identification`, `node-resolution` (`gateway` or `source-schema`), `shareable-field-runtime-type-routing`, merge behaviors, and `exclude-by-tag`. Use the [CLI settings table](https://chillicream.com/docs/fusion/cli). `transports.http.devUrl` is used only for nonlocal subgraphs during local Aspire composition. CLI composition and publishing ignore it.

## Validate and publish with Nitro

Provide `NITRO_API_ID`, `NITRO_API_KEY` and `NITRO_STAGE` via the CI secret environment. `--api-key` overrides the environment, and an interactive `nitro login` session is the fallback. Validate the proposed source against the same stage you intend to deploy:

```sh
nitro fusion validate \
  --source-schema-file ./Products/schema.graphqls \
  --stage production

nitro fusion upload \
  --source-schema-file ./Products/schema.graphqls \
  --tag "$BUILD_TAG"

# Deploy Products and wait until its production endpoint is reachable.
nitro fusion publish \
  --source-schema "Products@$BUILD_TAG" \
  --tag "$BUILD_TAG" \
  --stage production
```

Upload only registers a schema. Publish updates the stage. Publish accepts mutually exclusive modes: a precomposed `--archive`, repeated `--source-schema-file`, or repeated uploaded `--source-schema name@version`. Repeat references for the intended siblings when pinning their versions. Validate likewise accepts either source files or an archive. Check the validation result, then ensure the deployed gateway loads the stage and serves a cross-subgraph operation. For controlled multi-step deployment the CLI also supports `publish begin`, `start`, `validate`, `commit`, and `cancel`. Follow the [CLI reference](https://chillicream.com/docs/fusion/cli).

A Nitro-connected gateway uses `builder.Services.AddNitro().AddDefaults()` with `AddGraphQLGatewayServer()` and Nitro API/stage configuration. `AddDefaults()` needs `ChilliCream.Nitro.Fusion`. Use `.AddFusion()` explicitly if the generated method is unavailable. Nitro delivers successful publishes to subscribed gateways. Without Nitro, arrange serialized publishes, validation against the previous archive and persisted operations, durable distribution, and atomic replacement yourself. A successful local composition alone is not a rollout safety check.

## Retrieve an archive or migrate old source settings

Use `nitro fusion download --stage production --output-file gateway.far` to inspect the configuration currently published for a stage. Supply the API identity and credentials through the same environment used by validate and publish. Treat a nonzero exit code as a failed operation and inspect stderr. [Download](https://chillicream.com/docs/fusion/cli#nitro-fusion-download) · [Exit codes](https://chillicream.com/docs/fusion/cli#exit-codes)

Run `nitro fusion migrate subgraph-config --working-directory ./subgraphs` to convert the legacy source settings. It maps the old source name and HTTP base address to `name` and `transports.http.url`, skipping directories that already contain `schema-settings.json`. Review the resulting transport addresses before composing. [Migrate](https://chillicream.com/docs/fusion/cli#nitro-fusion-migrate)
