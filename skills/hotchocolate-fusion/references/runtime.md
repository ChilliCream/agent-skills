# Runtime: batching, subscriptions, and performance

## Batching

Fusion batches subgraph calls in a plan wave without changing the plan. Variable batching sends one operation with an array of variable sets. Request batching sends an array of independent GraphQL requests. Both are protocol extensions. Alias batching combines query root selections into one ordinary GraphQL operation, prefixes item aliases and variables, and reuses fragments for repeated bodies. Mutations and subscriptions are never alias-merged. File uploads take their own multipart round trip. [Batching](https://chillicream.com/docs/fusion/batching)

Configure capabilities per source schema HTTP transport, matching what the subgraph actually supports:

```json
{
  "name": "Products",
  "transports": {
    "http": {
      "url": "http://products/graphql",
      "capabilities": {
        "batching": {
          "variableBatching": true,
          "requestBatching": true,
          "aliasBatching": true
        }
      }
    }
  }
}
```

The default GraphQL connector enables variable and request batching, but disables alias batching. Apollo Federation defaults to alias only. Each explicit flag overrides its own default. Hot Chocolate's exported settings explicitly set all three: variable/request reflect server options enabled by `AddSourceSchemaDefaults()`, alias is true. For many variable sets Fusion prefers variable batching, falling back to alias. For distinct operations it prefers request batching, falling back to alias, then separate requests. A single item uses the native protocol. Apollo `_entities` already carries multiple representations in one operation, so variable batching does not apply to that path.

For alias batches, path-bearing errors are routed to the item named by the first alias segment. Pathless errors apply to all items. `capabilities.onError` independently asks for `propagate` or `null`. Unset leaves the subgraph's behavior in control.

## Subscriptions

Choose between broker-backed federated event streams and a subgraph's GraphQL subscription over SSE/JSON Lines. Clients connect to the gateway via WebSockets or SSE. For event streams services publish to a broker. The gateway consumes events and resolves selected fields through ordinary subgraph fetches per event. The gateway does not publish events or open a subgraph subscription for that field. [Subscriptions](https://chillicream.com/docs/fusion/subscriptions)

Declare the event and payload on its owning source schema. `message` selects the fields supplied by the broker payload. The gateway resolves remaining selected fields, including entity fields owned elsewhere. A topic defaults to the field name and arguments joined by hyphens. `topics` can use `{$args.productId}`. `broker` selects a named broker, otherwise the default unnamed broker is used.

```csharp
public class Subscriptions
{
    [EventStream("{ id }")]
    public Product OnProductPriceChanged(string productId)
        => EventStream.Create<Product>(productId);
}
```

The resolver body never runs. `EventStream.Create<T>` is a throwing placeholder. For `productId: "1"`, publish `{"id":"1"}` to the inferred topic `onProductPriceChanged-1`. Register the corresponding broker package and gateway extension:

| Package suffix `HotChocolate.Fusion.Subscriptions.*` | Gateway registration | Behavior |
| --- | --- | --- |
| `NATS` | `AddNatsEventStreamBroker(o => o.Url = "nats://localhost:4222")` | Core NATS is live only. Configure `o.JetStream = new NatsJetStreamOptions { Stream = "products" }` for resume. |
| `Kafka` | `AddKafkaEventStreamBroker(o => o.BootstrapServers = "localhost:9092")` | A consumer group per subscriber. `AutoOffsetReset` defaults to `Latest`, with `Earliest` for replay. |
| `AzureEventHubs` | `AddAzureEventHubsEventStreamBroker(o => o.FullyQualifiedNamespace = "my-namespace.servicebus.windows.net")` | Topic is the hub name. Default starts at latest, `StartFromEarliest` enables replay. Default credentials are used if no credential is supplied. |
| `AmazonSqs` | `AddAmazonSqsEventStreamBroker(o => o.Region = "us-east-1")` | Per-subscription queue. Configure `ResolveTopicArn` for SNS fan-out. Direct queue mode requires publishing to generated queue URLs. Standard queues are at-least-once. Events can duplicate. |
| `Redis` | `AddRedisEventStreamBroker(o => o.Configuration = "localhost:6379")` | Topic is a Pub/Sub channel. No retained history. |

Use named registrations such as `.AddNatsEventStreamBroker("nats", o => o.Url = "nats://localhost:4222")` with `@eventStream(..., broker: "nats")` when using multiple brokers. For Kafka and Event Hubs, cursor seeding defaults to a two-second query timeout and five-second overall deadline. Missing partition positions fail the subscription. Event Hubs cursor tracking uses one reader per hub/partition and is limited to five concurrent non-exclusive readers per partition per consumer group. Partition discovery defaults to 30 seconds. Default bounded channels wait when full. Drop modes trade lossless resume for at-most-once delivery.

For client resume, mark both the cursor argument and payload field with `@eventCursor`, or `[EventCursor]` and `[property: EventCursor]` in C#. Clients store the opaque cursor and send it on reconnect. Delivery resumes strictly after it. NATS JetStream, Kafka and Event Hubs support resume. Core NATS, SQS and Redis do not. An invalid cursor returns a null field and error without opening the broker subscription.

```graphql
type Subscription {
  onProductPriceChanged(productId: ID!, after: String @eventCursor): ProductPriceChange
    @eventStream(message: "{ product { id } }")
}

type ProductPriceChange {
  product: Product!
  cursor: String @eventCursor
}
```

For a subgraph-owned stream, register a subscription provider and map its GraphQL endpoint. Hot Chocolate negotiates SSE automatically. Set the source HTTP transport's `capabilities.subscriptions.supported` and `formats` as needed. Gateway-to-subgraph streaming is HTTP SSE or JSON Lines, not WebSocket. Apollo Federation connector subgraphs cannot serve subscriptions.

## Performance tuning

Configure the `fusion` named `HttpClient` (or the source's configured client name). For HTTP/2 over TLS enable `SocketsHttpHandler.EnableMultipleHttp2Connections`. H2c additionally requires `DefaultRequestVersion = HttpVersion.Version20`, `DefaultVersionPolicy = HttpVersionPolicy.RequestVersionExact`, and compatible subgraphs and infrastructure. [Performance Tuning](https://chillicream.com/docs/fusion/performance-tuning)

Concurrent identical query deduplication requires both gateway annotation and the client handler:

```csharp
builder.Services
    .AddGraphQLGateway()
    .ModifyRequestOptions(o => o.AnnotateOperationKind = true);

builder.Services
    .AddHttpClient("fusion")
    .AddRequestDeduplication(o =>
        o.HashHeaders = ["Authorization", "Cookie", "X-Tenant-Id"]);
```

Annotation is off by default. The hash includes URL, body, and configured headers. Defaults include `Authorization` and `Cookie`. Include every header affecting response identity, including custom tenant headers. Only concurrent query requests deduplicate. Mutations, subscriptions and multipart uploads do not. Each caller receives a separate result copy.

`ModifyServerOptions(o => o.MaxConcurrentExecutions = 128)` changes the default 64 execution slots. `app.MapGraphQLHttp().WithOptions(...)` overrides it per endpoint, and `null` disables the gate. Excess work queues instead of being rejected. Each query, mutation, or subscription event occupies a slot. Idle subscriptions do not. The default 30-second `ExecutionTimeout` covers both queue wait and execution, including subscription handshakes and each event. Tune from observed queueing, throughput, and event rate.
