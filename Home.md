A self-contained, event-driven platform simulating a utility company's meter-reading, usage-aggregation, and billing pipeline. An original design — not a fork or a cloned reference app — built to demonstrate the skills a Principal Developer role expects: distributed systems design, microservices decomposition, event streaming, resilient service-to-service communication, CI/CD, and production-grade observability.

This wiki is a set of short pointers, not a duplicate of the real documentation — each page states one thing worth knowing and links to the authoritative source rather than repeating it. For the full picture, start with [`README.md`](https://github.com/Terrence721/GridPulse#readme) and [`todo.md`](https://github.com/Terrence721/GridPulse/blob/main/todo.md) in the main repo.

**Status: Phase 1 and Phase 2 both complete.** Phase 1's core loop (Meter Simulator → Usage Aggregation → Billing over real REST) shipped first; Phase 2 then replaced those REST calls with real Kafka events through a real Confluent Schema Registry — all three services produce/consume Avro-encoded events, the full three-service pipeline is verified live end-to-end (a real `Invoice` row landing in Postgres from real Kafka traffic), and the automated smoke test now exercises that same event-driven flow. Backed by 38 automated tests. See [Meter Simulator](./⭐-Meter-Simulator), [Usage Aggregation](./⭐-Usage-Aggregation), and [Billing](./⭐-Billing). See [`todo.md`](https://github.com/Terrence721/GridPulse/blob/main/todo.md) for the phase-by-phase log.

## Foundation

- [Design Document](https://github.com/Terrence721/GridPulse/blob/main/docs/gridpulse-design-doc.html) — architecture rationale, service breakdown, Kafka event contracts, cross-cutting concerns (resiliency, idempotency, tracing, security, testing), CI/CD pipeline plan, and interview talking points
- [`todo.md`](https://github.com/Terrence721/GridPulse/blob/main/todo.md) — the source of truth for what's done and what's left, phase by phase
- [Project board](https://github.com/users/Terrence721/projects/9) — Backlog/Planned/In Progress/Verification & QA/Done, synced with `todo.md`

## Services

- [Meter Simulator](./⭐-Meter-Simulator) — publishes to Kafka, verified live end-to-end
- [Usage Aggregation](./⭐-Usage-Aggregation) — consumes + publishes via Kafka, verified live end-to-end
- [Billing](./⭐-Billing) — consumes via Kafka, verified live end-to-end as part of the full pipeline

## Elsewhere

- [Portfolio page](https://terrence721.github.io/GridPulse/portfolio.html) — the 60-second version
- [Portfolio hub](https://terrence721.github.io/) — this project's card
- [GitHub repo](https://github.com/Terrence721/GridPulse)
