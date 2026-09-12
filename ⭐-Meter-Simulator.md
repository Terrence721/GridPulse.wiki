A .NET Worker Service generating synthetic meter readings for a configurable city block — 28 meters (both sides of a street) by default, one reading per meter every 5 seconds, logged for now (the HTTP publish to Usage Aggregation lands once that service exists — [#7](https://github.com/Terrence721/GridPulse/issues/7)).

## Composition

Four small, single-responsibility pieces, composed rather than inherited:

- `MeterReading` — an immutable record matching the design doc's event contract (`meterId`, `timestamp`, `kwh`, `readingId`)
- `MeterReadingGenerator` — produces one synthetic reading per call
- `MeterSimulatorOptions` + `CityBlockMeterIdFactory` — config in, meter-ID list out (see below)
- `Worker` — a `BackgroundService` that composes the three above on a timer

## Configuration: no hardcoded site data, anywhere

`StreetName`, `StartingAddress`, and `BuildingsPerSide` are `[Required]`/`[Range]`-validated with **no default values** — the app refuses to start with a clean error (not a stack trace) if they're missing. `CityBlockMeterIdFactory` computes the actual meter-ID list (even side + odd side) from those three numbers at startup, rather than a literal list living in source.

`AppHost` supplies them via Aspire's `builder.AddParameter(...)` (itself with no default), which resolves from `dotnet user-secrets` — never a file that gets committed. A real field deployment wouldn't go through `AppHost` at all; it'd set the same config as real OS/container environment variables, which is exactly what `AppHost`'s parameters stand in for locally.

Full reasoning — including two real self-corrections caught along the way (a stack-trace-noise bug in the validation ordering, and an `AppHost` fix that initially just relocated hardcoded values instead of removing them) — is in [`todo.md`](https://github.com/Terrence721/GridPulse/blob/main/todo.md#phase-1--meter-simulator-done-blocked-on-usage-aggregation-for-the-http-publish) and [`docs/architecture.md`](https://github.com/Terrence721/GridPulse/blob/main/docs/architecture.md).

## Verified live, not just built

Ran the full `AppHost` and confirmed via the DCP-captured process output: exactly 28 unique meters, each with a unique `ReadingId` and randomized kWh, ticking every 5 seconds for 2+ minutes with zero crashes. Also verified the negative case — zero config produces exactly 3 clean validation messages, no stack trace.
