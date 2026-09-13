A Kafka consumer/producer receiving meter readings, deduplicating them by `ReadingId`, and rolling them up into hourly usage totals per meter — the middle stage of Phase 1's core loop (Meter Simulator → Usage Aggregation → Billing), now event-driven end to end.

## Composition

- `MeterReadingRequest` — the internal shape `ReadingProcessor` works with, matching the design doc's `meter.readings.raw` schema
- `MeterReadingRaw` — the Avro wire-format record actually consumed off Kafka; `MeterReadingConsumer` converts it to a `MeterReadingRequest` at the boundary, keeping transport concerns out of the domain logic
- `ProcessedReading` — one row per reading ever accepted, keyed by `ReadingId`; its existence *is* the idempotency check
- `HourlyUsage` — the rollup record, one row per `(MeterId, PeriodStart)` hour, enforced unique at the database level
- `ReadingProcessor` — composes the above: checks for a duplicate first, upserts the hour bucket, then publishes the updated total via `IUsageAggregatedPublisher`
- `MeterReadingConsumer` — a `BackgroundService` subscribed to `meter.readings.raw`, feeding each message to `ReadingProcessor` in its own DI scope
- `IUsageAggregatedPublisher` / `UsageAggregatedPublisher` — a small project-owned abstraction wrapping the real Kafka producer, so tests don't need to fake Confluent.Kafka's much larger `IProducer<TKey,TValue>` interface

## A deliberate deviation from the design doc

`HourlyUsage` is keyed by `MeterId`, not `accountId` the way the design doc's `usage.aggregated` Kafka schema shows. There's no Account/Customer Service yet to map a meter to an account — that's Phase 3 — so account-level aggregation isn't buildable yet. Meter-level rollup now, re-keyed to accounts once that mapping exists. The same deviation carries into the Avro schema itself.

## REST is gone — `usage.aggregated` republishes continuously

`POST /readings` and `GET /usage/{meterId}` have both been removed entirely (`/health` stays). Every time `ReadingProcessor` updates an `HourlyUsage` bucket, it immediately publishes the new running total as a `usage.aggregated` event — a continuously-updated aggregate stream, similar to a Kafka Streams KTable changelog, rather than a one-time snapshot returned on request.

## EF Core migrations against a service `AppHost` doesn't run standalone

Generating a migration requires EF's design-time tooling to construct the `DbContext`, but there's no running `AppHost` at that point to supply the real Aspire-resolved connection string. `UsageAggregationDbContextFactory` supplies a placeholder one instead — never used to actually connect, only so the tooling knows to generate Postgres-flavored SQL. The real app always uses Aspire's injected connection string at runtime.

Full reasoning in [`todo.md`](https://github.com/Terrence721/GridPulse/blob/main/todo.md).

## Verified live, not just built

Confirmed against a real running Postgres: idempotency (a resent `ReadingId` is a no-op, not reprocessed) and hourly rollup (two readings for the same meter/hour sum into one row with the correct total). Now receiving 100% of its traffic from Meter Simulator through real Kafka — 1,231 real `INSERT INTO "ProcessedReadings"` statements confirmed in one live run, 0 errors.

## Tested

4 xUnit tests cover `ReadingProcessor` against EF Core's InMemory provider (idempotency and rollup logic unchanged by the move to Kafka) and a hand-rolled fake `IUsageAggregatedPublisher` — no mocking library needed.
