# LENS VP of Engineering: Take-Home Exercise

**Rakesh Verma** · Supporting material for my written responses

This repository expands on the four answers I submitted in the form. The form answers are the concise version; each folder here holds the full write-up plus the diagrams and examples that don't fit in a text field.

| Exercise | Folder | What's here |
| --- | --- | --- |
| 1. Architecture and technical strategy | [`exercise-1-architecture`](exercise-1-architecture/) | Full write-up, platform architecture diagram, example hazard-event contract, two architecture decision records |
| 2. Product activation | [`exercise-2-activation`](exercise-2-activation/) | Full write-up: discovery questions, highest-risk phase, go-live criteria |
| 3. Reliability, performance and operational excellence | [`exercise-3-reliability`](exercise-3-reliability/) | Full write-up: metrics, end-to-end measurement, failure modes, operating model |
| 4. Namespace schema | [`exercise-4-namespace`](exercise-4-namespace/) | Full write-up, namespace diagram, example namespace records |

## Basis and assumptions

- My understanding of LENS comes from its public material: [lensdetect.com](https://www.lensdetect.com/) (Platform, Detect, Specific AI, Impact, Company, Subprocessors and News pages) and the LENS Help Center, plus the exercise brief and job description.
- I have not seen LENS's code or internal architecture. Everything about the current implementation is an assumption to validate with the CTO and engineering team, and is labeled that way.
- Key working assumptions used across the exercises:
  - LENS Detect runs as cloud-hosted software and is built mostly around CHP today.
  - Video is ingested from central sources (agency or DOT video systems), not from each camera.
  - Alerts reach dispatchers through the LENS dashboard alongside CAD, plus Slack; CAD integration is an optional later capability.
  - The engineering team is small today and expected to grow quickly.
- All numbers, thresholds, identifiers and codes are illustrative unless stated otherwise.

## AI usage

Form answers: based on my own experience and decisions, written and edited by me, with Claude used for research on LENS's public material and for discussing trade-offs.
This repository: expanded by Claude from my answers, then reviewed and edited by me.
