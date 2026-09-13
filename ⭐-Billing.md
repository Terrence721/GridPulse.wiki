A Kafka consumer/producer applying a rate plan to a meter's aggregated usage and generating an invoice — the final stage of Phase 1's core loop (Meter Simulator → Usage Aggregation → Billing), now event-driven end to end.

## Composition

- `IRatePlan` — the Strategy pattern interface: one method, `CalculateCost(hourlyUsage)`
- `FlatRateRatePlan`, `TieredRatePlan`, `TimeOfUseRatePlan` — three interchangeable pricing strategies (flat $/kWh; tiered thresholds with an open-ended final bracket; peak/off-peak windows that correctly handle wrapping past midnight)
- `RatePlanOptions` — the actual pricing values, bound from a checked-in `appsettings.json`
- `BillingOptions` — which rate plan applies by default and standard payment terms (`DefaultRatePlanType`, `PaymentTermsDays`), the same checked-in-config reasoning as `RatePlanOptions`, now that there's no per-call rate plan choice
- `Invoice` — the persisted bill: `MeterId`, period, `TotalKwh`, `AmountDue`, `DueDate`, which `RatePlanType` was applied — upserted per `(MeterId, PeriodStart, PeriodEnd, RatePlanType)` rather than always inserted
- `InvoiceGenerator` — composes the above: applies the configured default rate plan directly to the usage figure it's handed, computes the cost, upserts the invoice, publishes it
- `UsageAggregatedConsumer` — a `BackgroundService` subscribed to `usage.aggregated`, feeding each event to `InvoiceGenerator` in its own DI scope
- `IBillingInvoiceGeneratedPublisher` / `BillingInvoiceGeneratedPublisher` — the same narrow-abstraction pattern as Usage Aggregation's publisher, keeping Confluent.Kafka's `IProducer<TKey,TValue>` out of anything that needs testing

## A deliberate exception to "no checked-in config"

Unlike Meter Simulator's deployment-specific config (street/city/zip, which must come from Aspire parameters + user secrets, never a committed file), `RatePlanOptions`' and `BillingOptions`' values live in a checked-in `appsettings.json`. Rate schedules and payment terms are real published business configuration, not a deployment secret — the same reasoning any production billing service would apply.

## Rate plan choice moved from per-call to configured default

`POST /invoices` used to let the caller pick which rate plan applied per invoice, since there's still no Account/Customer Service to know a customer's assigned plan. Now that Billing reacts automatically to `usage.aggregated` events rather than being explicitly called, that per-call choice is gone — `BillingOptions.DefaultRatePlanType` decides for the whole deployment instead. Same underlying deviation as Usage Aggregation: keyed by `MeterId`, not `AccountId`, since that mapping doesn't exist until Phase 3.

## Upserting, not inserting — because events never stop

`usage.aggregated` republishes continuously as usage accumulates within an hour, so `InvoiceGenerator` upserts the `Invoice` row for a given `(MeterId, PeriodStart, PeriodEnd, RatePlanType)` instead of always creating a new one — otherwise every single event would produce its own invoice. A unique index backs this, added via a dedicated EF migration alongside the new `DueDate` column.

## Service boundaries kept real, now via real Kafka

Billing never reached into Usage Aggregation's Postgres tables directly, even when they shared one physical database in Phase 1 — first via a REST call to Usage Aggregation's read endpoint, now by consuming the `usage.aggregated` event it publishes. Same boundary, real transport underneath it now.

## Verification status

Unit-level: verified. Live end-to-end: Billing's Kafka wiring just landed and hasn't yet been run against the full three-service pipeline the way Meter Simulator → Usage Aggregation already has — that's the next open item, tracked in [`todo.md`](https://github.com/Terrence721/GridPulse/blob/main/todo.md).

## Tested

16 xUnit tests: `FlatRateRatePlan`, `TieredRatePlan` (including the exact tier-boundary edge case), and `TimeOfUseRatePlan` (including a peak window wrapping past midnight), plus `InvoiceGenerator` against EF Core's InMemory provider and a hand-rolled fake `IBillingInvoiceGeneratedPublisher` — including a dedicated test for the upsert-not-duplicate behavior.
