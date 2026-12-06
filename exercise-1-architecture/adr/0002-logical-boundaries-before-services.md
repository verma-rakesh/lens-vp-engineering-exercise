# ADR 0002: Define logical boundaries now; split into separate services only when needed

**Status:** Proposed (illustrative)

## Context

The target architecture has clear boundaries: ingestion, perception, hazard and evidence, alerting, and platform services. With a small team, turning each boundary into its own deployable service would multiply deployment pipelines, on-call surface, network failure modes and cost, before there is evidence that any of them needs to scale or change independently.

## Decision

Keep the boundaries as **modules with clear interfaces** inside a small number of deployables. Split a module into a separate service only when at least one of these is true:

1. **Scale:** it needs to scale on a different profile (for example GPU inference vs. a web dashboard).
2. **Reliability:** its failure must be isolated from the alert path.
3. **Security or compliance:** it needs a separate trust or data boundary.
4. **Ownership:** a separate team now owns it and needs an independent release cycle.

Interfaces between modules follow the same contracts that a split would use (for example the hazard-event contract in ADR 0001), so a later split is a deployment change, not a redesign.

## Alternatives considered

- **Microservices from day one.** Clean on paper, but heavy for a small team and slower to change while the product is still being shaped.
- **One unstructured codebase.** Fastest now, but every later split becomes a rewrite.

## Consequences

- Faster delivery now with fewer moving parts to operate.
- The likely first splits are predictable: GPU inference (different scaling) and alert delivery (failure isolation).
- Requires discipline to keep module boundaries clean, enforced through code review and the LENS Programming Guide.
