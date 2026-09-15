A Kafka consumer/producer receiving meter readings, deduplicating them by `ReadingId`, and rolling them up into hourly usage totals per meter — the middle stage of Phase 1's core loop (Meter Simulator → Usage Aggregation → Billing), now event-driven end to end.

## Composition

- `MeterReadingRequest` — the internal shape `ReadingProcessor` works with, matching the design doc's `meter.readings.raw` schema
- `MeterReadingRaw` — the Avro wire-format record actually consumed off Kafka; `MeterReadingConsumer` converts it to a `MeterReadingRequest` at the boundary, keeping transport concerns out of the domain logic
- `ProcessedReading` — one row per reading ever accepted, keyed by `ReadingId`; its existence *is* the idempotency check; carries both `MeterId` and `AccountId` since one physical reading has both identities
- `HourlyUsage` — the rollup record, one row per `(AccountId, PeriodStart)` hour, enforced unique at the database level — a real account-level rollup now, not per-meter
- `ReadingProcessor` — composes the above: checks for a duplicate first, upserts the hour bucket, then publishes the updated total via `IUsageAggregatedPublisher`
- `MeterReadingConsumer` — a `BackgroundService` subscribed to `meter.readings.raw`, feeding each message to `ReadingProcessor` in its own DI scope
- `IUsageAggregatedPublisher` / `UsageAggregatedPublisher` — a small project-owned abstraction wrapping the real Kafka producer, so tests don't need to fake Confluent.Kafka's much larger `IProducer<TKey,TValue>` interface

## A Phase 1 deviation, resolved in Phase 3

`HourlyUsage` used to be keyed by `MeterId`, not `accountId` as the design doc's `usage.aggregated` schema always specified — there was no Account/Customer Service yet to map a meter to an account. Phase 3 built that service and re-keyed `HourlyUsage` to `AccountId` for real: two meters on the same account now roll into one hourly total, matching the design doc exactly. Old `MeterId`-keyed rows had no valid `AccountId` to migrate to (they predate accounts existing at all), so the migration deletes them rather than carrying forward data that would be wrong under the new column's meaning — an expected one-time clean transition, not silent data loss.

## REST is gone — `usage.aggregated` republishes continuously

`POST /readings` and `GET /usage/{meterId}` have both been removed entirely (`/health` stays). Every time `ReadingProcessor` updates an `HourlyUsage` bucket, it immediately publishes the new running total as a `usage.aggregated` event — a continuously-updated aggregate stream, similar to a Kafka Streams KTable changelog, rather than a one-time snapshot returned on request.

## EF Core migrations against a service `AppHost` doesn't run standalone

Generating a migration requires EF's design-time tooling to construct the `DbContext`, but there's no running `AppHost` at that point to supply the real Aspire-resolved connection string. `UsageAggregationDbContextFactory` supplies a placeholder one instead — never used to actually connect, only so the tooling knows to generate Postgres-flavored SQL. The real app always uses Aspire's injected connection string at runtime.

Full reasoning in [`todo.md`](https://github.com/Terrence721/GridPulse/blob/main/todo.md).

## Verified live, not just built

Confirmed against a real running Postgres: idempotency (a resent `ReadingId` is a no-op, not reprocessed) and hourly rollup (two readings for the same meter/hour sum into one row with the correct total). Receives 100% of its traffic from Meter Simulator through real Kafka — 1,231 real `INSERT INTO "ProcessedReadings"` statements confirmed in one live run, 0 errors. Re-verified after the `AccountId` re-keying as part of Phase 3's full pipeline check: real `AccountId` values flowing correctly from `meter.readings.raw` through to `usage.aggregated`.

## Tested

5 xUnit tests cover `ReadingProcessor` against EF Core's InMemory provider (idempotency and rollup logic unchanged by the move to Kafka, or by the `AccountId` re-keying) and a hand-rolled fake `IUsageAggregatedPublisher` — no mocking library needed. Includes a dedicated test proving two different meters on the same account roll into one account-level hourly total.
