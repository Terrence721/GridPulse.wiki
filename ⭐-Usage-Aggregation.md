A REST API receiving meter readings, deduplicating them by `ReadingId`, and rolling them up into hourly usage totals per meter — the middle stage of Phase 1's core loop (Meter Simulator → Usage Aggregation → Billing).

## Composition

- `MeterReadingRequest` — the incoming POST shape, matching the design doc's `meter.readings.raw` schema
- `ProcessedReading` — one row per reading ever accepted, keyed by `ReadingId`; its existence *is* the idempotency check
- `HourlyUsage` — the rollup record, one row per `(MeterId, PeriodStart)` hour, enforced unique at the database level
- `ReadingProcessor` — composes the two above: checks for a duplicate first, then upserts the hour bucket
- `HourlyUsageResponse` — the read-side DTO returned by `GET /usage/{meterId}`, which Billing calls to fetch a meter's rollups for a billing period

## A deliberate deviation from the design doc

`HourlyUsage` is keyed by `MeterId`, not `accountId` the way the design doc's `usage.aggregated` Kafka schema shows. There's no Account/Customer Service yet to map a meter to an account — that's Phase 3 — so account-level aggregation isn't buildable yet. Meter-level rollup now, re-keyed to accounts once that mapping exists.

## EF Core migrations against a service `AppHost` doesn't run standalone

Generating a migration requires EF's design-time tooling to construct the `DbContext`, but there's no running `AppHost` at that point to supply the real Aspire-resolved connection string. `UsageAggregationDbContextFactory` supplies a placeholder one instead — never used to actually connect, only so the tooling knows to generate Postgres-flavored SQL. The real app always uses Aspire's injected connection string at runtime.

Full reasoning in [`todo.md`](https://github.com/Terrence721/GridPulse/blob/main/todo.md).

## Verified live, not just built

Confirmed against a real running Postgres: idempotency (a resent `ReadingId` is a no-op, not reprocessed) and hourly rollup (two readings for the same meter/hour sum into one row with the correct total). Now receiving real traffic from Meter Simulator — 1,876 readings processed and persisted in one live run — and serving real reads to Billing via `GET /usage/{meterId}`.

## Tested

4 xUnit tests cover `ReadingProcessor` against EF Core's InMemory provider: new reading persists, duplicate `ReadingId` is a no-op, same-hour readings sum correctly, different-hour readings stay separate.
