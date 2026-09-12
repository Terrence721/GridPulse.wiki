A REST API applying a rate plan to a meter's aggregated usage and generating an invoice — the final stage of Phase 1's core loop (Meter Simulator → Usage Aggregation → Billing).

## Composition

- `IRatePlan` — the Strategy pattern interface: one method, `CalculateCost(hourlyUsage)`
- `FlatRateRatePlan`, `TieredRatePlan`, `TimeOfUseRatePlan` — three interchangeable pricing strategies (flat $/kWh; tiered thresholds with an open-ended final bracket; peak/off-peak windows that correctly handle wrapping past midnight)
- `RatePlanOptions` — the actual pricing values, bound from a checked-in `appsettings.json`
- `Invoice` — the persisted bill: `MeterId`, period, `TotalKwh`, `AmountDue`, which `RatePlanType` was applied
- `InvoiceGenerator` — composes the above: calls Usage Aggregation's `GET /usage/{meterId}` over real HTTP, picks the requested rate plan, computes the cost, persists the invoice

## A deliberate exception to "no checked-in config"

Unlike Meter Simulator's deployment-specific config (street/city/zip, which must come from Aspire parameters + user secrets, never a committed file), `RatePlanOptions`' pricing values live in a checked-in `appsettings.json`. Rate schedules are real published business configuration, not a deployment secret — the same reasoning any production billing service would apply.

## Keyed by MeterId, not AccountId — same deviation as Usage Aggregation

There's no Account/Customer Service yet to say which customer a meter belongs to, so the caller of `POST /invoices` picks which rate plan applies per invoice, rather than the system knowing a customer's assigned plan.

## Service boundaries kept real even with one shared database

Billing doesn't read Usage Aggregation's Postgres tables directly, even though they currently share one physical database for Phase 1's simplicity — it calls Usage Aggregation's own `GET /usage/{meterId}` endpoint over HTTP, the same way a real Kafka consumer would only see published events, not another service's internal state.

## Verified live, not just built

Ran the full `AppHost` (all four resources) and called `POST /invoices` for a real meter with real accumulated usage, against all three rate plans — Flat, Tiered, and Time-of-Use — with the resulting `AmountDue` math-checked by hand and confirmed persisted in Postgres via `psql`.

## Tested

15 xUnit tests: `FlatRateRatePlan`, `TieredRatePlan` (including the exact tier-boundary edge case), and `TimeOfUseRatePlan` (including a peak window wrapping past midnight), plus `InvoiceGenerator` against a fake Usage Aggregation response and EF Core's InMemory provider.
