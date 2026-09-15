.NET Aspire is the orchestration layer that boots and wires together every resource in GridPulse's five-service pipeline from a single `dotnet run` — this page walks through what `src/AppHost/AppHost.cs` actually declares and why.

## What actually starts

`AppHost.cs` declares 10 resources total, all visible (and individually restartable/stoppable) in the Aspire dashboard's Resources view:

- **`postgres`** — one Postgres container (`WithDataVolume()`, so data survives restarts) hosting two logical databases, `gridpulsedb` and `accountsdb`
- **`kafka`** — one Kafka container (`WithDataVolume()`) plus a Kafka UI sidecar (`WithKafkaUI()`) for inspecting topics/consumer groups directly
- **`schema-registry`** — a raw `confluentinc/cp-schema-registry` container (no first-party Aspire integration exists for it), wired to Kafka's own internal broker endpoint and given an HTTP health check against `/subjects`
- **`account-customer`**, **`usage-aggregation`**, **`billing`** — the three .NET projects, each `AddProject<...>` referencing whichever of Postgres/Kafka/schema-registry it actually needs
- **`meter-simulator`** — the fourth .NET project; depends on Kafka, schema-registry, *and* `account-customer` (it resolves real account IDs for each simulated meter at startup)
- **`notification-service`** — the one non-.NET resource, added via `AddNodeApp(...).WithYarn().WithRunScript("start")` rather than `AddProject<...>`, since it's the TypeScript/Node service from Phase 3

## The dependency graph is real, not decorative

Every `.WithReference(x)` is paired with a `.WaitFor(x)` — `WithReference` alone only injects connection info (a connection string, a discovered URL); it does not make one resource wait for another to actually be ready. Without `WaitFor`, `usage-aggregation` could start and immediately fail its first `dbContext.Database.Migrate()` call because `gridpulsedb` isn't accepting connections yet. The graph this produces: `postgres`/`kafka` at the root, `schema-registry` waits for `kafka`, `account-customer` waits for `accountsdb`, and `usage-aggregation`/`billing`/`meter-simulator`/`notification-service` all wait for `kafka` + `schema-registry` (`meter-simulator` and `notification-service` additionally wait for `account-customer`, since both need it live at startup — one to resolve account IDs, the other to look up webhook URLs).

## Health checks feed the dependency graph, not just the dashboard

`.WithHttpHealthCheck(path: "/health", endpointName: "http")` on `account-customer` and `usage-aggregation` (added when the ESPI feature gave `usage-aggregation` real HTTP endpoints worth verifying) means Aspire polls each service's actual `/health` endpoint, not just "is the process running" — a service that starts but can't reach its own dependencies shows unhealthy rather than a false-positive green. `schema-registry`'s `/subjects` health check works the same way for the one container-based resource with real request/response semantics to check.

## Where configuration actually comes from

`streetName`/`startingAddress`/`buildingsPerSide`/`city`/`zipCode`/`notificationWebhookUrl` are all `builder.AddParameter(...)` calls with no default values — Aspire resolves each one from this project's `dotnet user-secrets` store at development time (never committed; see the "Meter Simulator configuration" decision in [`docs/architecture.md`](https://github.com/Terrence721/GridPulse/blob/main/docs/architecture.md) for the full fail-fast reasoning). `AppHost` itself refuses to start if any are missing, one layer up from `MeterSimulator`'s own equivalent fail-fast validation.

## The dashboard

`dotnet run` (or `scripts/run-app.ps1`) prints a `https://localhost:17038/login?t=...` URL — the Aspire dashboard, a web UI (not a GridPulse-authored page; it ships with Aspire itself) showing every resource's live state, structured logs, distributed traces, and metrics across all 10 resources in one place, correlated by the OpenTelemetry instrumentation `ServiceDefaults` wires into every .NET project. The Resources tab is the fastest way to confirm the whole stack is actually healthy (not just "the terminal didn't print an error") during live verification.

## Cleanup runs from here too

`AppHost.cs` itself (not just `scripts/stop-app.ps1`) registers an `IHostApplicationLifetime.ApplicationStopping` callback that shells out to `stop-app.ps1` on any *graceful* stop, regardless of how the AppHost was started (Visual Studio, `dotnet run`, `aspire run`, or the script) — because `AppHost` is the one process supervising every other resource's lifecycle, it's the natural place for this to live rather than depending on whichever tool happened to launch it. A forceful kill bypasses this by OS design; `stop-app.ps1` stays available to run manually as a safety net for that case. Full reasoning in [`todo.md`](https://github.com/Terrence721/GridPulse/blob/main/todo.md).
