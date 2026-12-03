# Context paths

Use context when a field needs data from an ancestor in the query, such as the current user's currency. Use a Fusion version that supports these annotations and check its exported SDL. In the source schema, annotate the providing object, interface, or union with repeatable `@context(name: "userContext")`. In C#, use `[Context("userContext")]` on a class, struct, or interface. Read it on a resolver argument with `@require(field: "$userContext.userCurrency.isoCode")` or `[Require("$userContext.userCurrency.isoCode")]`. Fusion removes the required argument from the client-facing schema and supplies its value. [Directive reference](https://chillicream.com/docs/fusion/directives-reference)

```csharp
[Context("userContext")]
public sealed class User
{
    public required Currency UserCurrency { get; init; }
    public required List<Transaction> Transactions { get; init; }
}

[QueryType]
public static partial class TransactionQueries
{
    [Lookup, Internal]
    public static async Task<Transaction?> GetTransactionByIdAsync(
        [ID<Transaction>] int id,
        ITransactionByIdDataLoader transactionById,
        CancellationToken cancellationToken)
        => await transactionById.LoadAsync(id, cancellationToken);
}

[ObjectType<Transaction>]
public static partial class TransactionNode
{
    public static int GetAmount(
        [Parent] Transaction transaction,
        [Require("$userContext.userCurrency.isoCode")] string currency)
        => CurrencyConverter.Convert(transaction.BaseAmount, currency);
}
```

When a query reaches `Transaction.amount` through `User.transactions`, the gateway obtains the currency from that user and passes it to the resolver. The internal lookup lets the gateway reenter the source schema to resolve the transaction without exposing a public route that bypasses the user. [Directive reference](https://chillicream.com/docs/fusion/directives-reference)

If composition stops at `REQUIRE_INVALID_SYNTAX` on the first `$`, check which composer actually processed the SDL. Match the composer version to the context-path feature before changing a valid map. Once the composer recognizes the syntax, a route that bypasses the provider can produce `UNSATISFIABLE_QUERY_PATH`. [Context path rules](https://chillicream.com/docs/fusion/directives-reference#context)

## Scope and validation

- The nearest ancestor providing the named context wins. The value on which the consuming field itself is selected does not provide context for that field.
- Every query path to the field must pass through a provider, even when the argument is nullable. An absent provider fails composition with `UNSATISFIABLE_QUERY_PATH`. The field's source schema must declare a provider for the context (`REQUIRE_CONTEXT_NOT_SET` otherwise), though selected fields may be served by other source schemas.
- The field's source schema needs a lookup for its parent type to reenter it. Mark the lookup `@internal` (`[Internal]` in C#): a public lookup creates a path without the provider and fails composition with `UNSATISFIABLE_QUERY_PATH`.
- Context names start with an ASCII letter and contain only ASCII letters and digits. Context paths are allowed in `@require`, not `@is`. They cannot be used on interface fields or fields implementing an interface field. A context-reading argument cannot have a default value. `@context` cannot annotate an `@interfaceObject` type. [Directive reference](https://chillicream.com/docs/fusion/directives-reference)

## Selection maps

- Use `$account.locale` when the path is valid on every type providing `account`. Use `$account<User>.locale` to select only an object type that provides it directly or through an annotated interface or union.
- Use typed alternatives for different shapes: `$account<User>.locale | $account<Organization>.defaultLocale`. Alternatives need not cover every provider type. If none matches, a nullable argument receives `null`. A non-null argument fails composition with `UNSATISFIABLE_QUERY_PATH`. This is distinct from a missing provider, which always fails.
- Combine entity and context values in an object: `{ currency: $userContext.userCurrency.isoCode, rate: exchange.rate }`. Entity paths start at the selected entity. Context paths start at the provider.
- Nest context paths in object or list projections: `items[{ weight: weight, currency: $tenant.currency }]`. Each list item supplies its own weight, while currency comes from the provider. Even with only context values, `items[{ currency: $tenant.currency }]` retains the shape of `items`: null gives null and a list gives one entry per element. [Data requirements and mapping](https://chillicream.com/docs/fusion/data-requirements-and-mapping)

## Apollo Federation connector

For Federation v2.8 context arguments, the connector retains `@context` and translates `@fromContext` into `@require`, preserving the argument name and type. For example, `$userContext { userCurrency { isoCode } }` becomes `$userContext.userCurrency.isoCode`. Typed fragments become alternatives such as `$context1<A>.someField | $context1<B>.someField`. The resulting context rules and partial-alternative behavior above apply. [Apollo Federation connector](https://chillicream.com/docs/fusion/connectors/apollofederation)

Import `@context` and `@fromContext` under their default names: renamed or namespaced imports are not translated. The connector accepts one field chain, or typed inline fragments each containing one chain. Fields may have arguments and be followed by typed inline fragments. Aliases, directives, fragment spreads, and selection sets with multiple fields fail with `FEDERATION_FROM_CONTEXT_INVALID`. A missing resolvable key for the consuming type surfaces as `UNSATISFIABLE_QUERY_PATH`. At runtime the gateway sends one `_entities` request per distinct context value, grouping representations that share it. [Apollo Federation connector](https://chillicream.com/docs/fusion/connectors/apollofederation)
