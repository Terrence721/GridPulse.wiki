A .NET Worker Service generating synthetic meter readings for a configurable city block — 28 meters (both sides of a street) by default — and publishing each one to Usage Aggregation over real HTTP, one reading per meter every 5 seconds.

## Composition

Five small, single-responsibility pieces, composed rather than inherited:

- `MeterReading` — an immutable record matching the design doc's event contract (`meterId`, `timestamp`, `kwh`, `readingId`)
- `MeterReadingGenerator` — produces one synthetic reading per call
- `MeterSimulatorOptions` + `CityBlockMeterIdFactory` — config in, meter-ID list out (see below)
- `CensusAddressValidator` — confirms the configured address is real against the live U.S. Census Geocoding API before the app is allowed to start
- `Worker` — a `BackgroundService` that composes the above on a timer, POSTing each reading to Usage Aggregation via `IHttpClientFactory` and Aspire service discovery

## Configuration: no hardcoded site data, anywhere

`StreetName`, `StartingAddress`, `BuildingsPerSide`, `City`, and `ZipCode` are `[Required]`/`[Range]`-validated with **no default values** — the app refuses to start with a clean error (not a stack trace) if any are missing. `CityBlockMeterIdFactory` computes the actual meter-ID list (even side + odd side) from those numbers at startup, rather than a literal list living in source.

On top of that, `CensusAddressValidator` calls the real U.S. Census Bureau Geocoding API at startup to confirm the composed address (`"{StartingAddress} {StreetName}, {City}, MI {ZipCode}"`) actually exists — a fictitious or mismatched street/city/zip refuses to start the app, not just a missing one.

`AppHost` supplies all five via Aspire's `builder.AddParameter(...)` (itself with no default), which resolves from `dotnet user-secrets` — never a file that gets committed. A real field deployment wouldn't go through `AppHost` at all; it'd set the same config as real OS/container environment variables.

Full reasoning — including several real self-corrections and bugs caught along the way — is in [`todo.md`](https://github.com/Terrence721/GridPulse/blob/main/todo.md).

## Verified live, not just built

Ran the full `AppHost` and confirmed via captured process output: 1,876 of 1,876 readings delivered successfully to Usage Aggregation via real HTTP in one run, each with a unique `ReadingId`. A real bug was caught this way — `AppHost.cs` initially missed `.WithReference(usageAggregation)`, so every send failed with a DNS resolution error until fixed.

## Tested

17 xUnit tests cover `CityBlockMeterIdFactory`, `MeterReadingGenerator`, `MeterSimulatorOptions` fail-fast validation, and `CensusAddressValidator` (mocked match/no-match/error responses, no real network calls in tests).
