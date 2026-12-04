# Gateway diagnostics and Native AOT

## Trace gateway execution

The gateway instrumentation package is separate from `HotChocolate.Fusion.AspNetCore`. Add `HotChocolate.Fusion.Diagnostics` at the same version as the other Hot Chocolate packages, enable gateway instrumentation, and register the activity source with the application's OpenTelemetry tracing pipeline:

```csharp
builder.Services
    .AddGraphQLGatewayServer()
    .AddInstrumentation();

builder.Services
    .AddOpenTelemetry()
    .WithTracing(tracing => tracing.AddHotChocolateFusionInstrumentation());
```

Configure a tracing exporter in the application's OpenTelemetry pipeline to send the recorded spans to its observability backend. `GraphQL Operation Planning` identifies planning, while `GraphQL Step Execution` represents one execution node. A source-fetch step includes `graphql.source_schema.name`. A single-operation step also includes `graphql.source_schema.operation.name`, which can join the gateway trace to the subgraph log. Native batch steps instead report `graphql.source_schema.batch.operation_count`. Alias batching writes the `_Batch_<compositionHash>` name after the span records the plan name. Correlate these batches by source name and timing instead. See [OpenTelemetry instrumentation for the gateway](https://chillicream.com/docs/fusion/migration/migrate-from-15-to-16#opentelemetry-instrumentation-for-the-gateway).

## Custom diagnostic listeners and schema services

Extend `FusionExecutionDiagnosticEventListener` to observe execution stages. Scoped callbacks such as `PlanOperation` and `ExecuteOperationNode` return `IDisposable` for measuring stage duration. Error callbacks include `PlanOperationError`, `ExecutionNodeError`, and `SourceSchemaTransportError`. The last also handles subscription transport failures. Parse, validation, and variable-coercion hooks are available on the same listener. See [Diagnostic listener API redesigned](https://chillicream.com/docs/fusion/migration/migrate-from-15-to-16#diagnostic-listener-api-redesigned).

The gateway's schema service provider is separate from the application provider. Explicitly bridge each application service needed by a listener, error filter, HTTP request interceptor, or operation planner interceptor:

```csharp
builder.Services.AddLogging();
builder.Services
    .AddGraphQLGatewayServer()
    .AddApplicationService<ILogger<MyLoggingDiagnosticEventListener>>()
    .AddDiagnosticEventListener<MyLoggingDiagnosticEventListener>();

public class MyLoggingDiagnosticEventListener(
    ILogger<MyLoggingDiagnosticEventListener> logger)
    : FusionExecutionDiagnosticEventListener
{
}
```

Implement the relevant callbacks in the listener. The base class supplies defaults for the others. The same rule applies to factory-created schema services. See [schema and application services](https://chillicream.com/docs/fusion/migration/migrate-from-15-to-16#clearer-separation-between-schema-and-application-services).

## Native AOT build controls

With `PublishAot=true`, `HotChocolate.Fusion.AspNetCore` supplies a package-version-specific static PGO profile. On .NET 10 or later it also supplies a code order file intended to reduce resident memory. These do not change the application's other publish settings. Disable either optimization independently when comparing a build or diagnosing a publishing issue:

```xml
<PropertyGroup>
  <PublishAot>true</PublishAot>
  <HotChocolateFusionStaticPgo>disable</HotChocolateFusionStaticPgo>
  <HotChocolateFusionCodeOrder>disable</HotChocolateFusionCodeOrder>
</PropertyGroup>
```

See [Native AOT](https://chillicream.com/docs/fusion/performance-tuning#native-aot).
