# ADR 0001: One versioned hazard-event contract between detection and everything downstream

**Status:** Proposed (illustrative)

## Context

Today detection, the dispatcher dashboard, Slack alerts and reporting are likely built by a very small team that can coordinate informally. LENS plans to triple hazard types, onboard more agencies, open a Developer Center for third parties, and grow engineering many times over. Without a fixed contract, a change in the detection layer (a renamed field, a new hazard type) can silently break the dashboard, Slack delivery or a future CAD integration, possibly during a live safety alert.

## Decision

Define a single **hazard event** schema (see [`hazard-event.v1.proto`](../hazard-event.v1.proto)) as the only contract between detection and every consumer: dashboard, alert delivery, reporting, the Repository and third-party APIs.

- The schema lives in a registry and is versioned.
- Changes are additive within a version; breaking changes create a new version, and the old one stays supported until all consumers move.
- Contract tests run in CI for every producer and consumer.
- Video evidence is referenced, never embedded.

## Alternatives considered

- **Shared database tables read by every component.** Fast to start, but couples every team to one schema and makes safe change nearly impossible as the team grows.
- **Per-consumer formats.** Each integration gets a custom payload. Flexible, but multiplies the work for every new hazard type and agency.

## Consequences

- Teams can work in parallel: a new hazard type or a new delivery channel does not require coordinated releases.
- The same contract becomes the public surface for the Developer Center.
- Cost: schema discipline (reviews, registry, contract tests) from early on. This is small compared with the cost of breaking alerts later.
