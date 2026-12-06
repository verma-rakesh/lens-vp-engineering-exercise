# Exercise 3: Reliability, performance and operational excellence

**End-to-end measurement.** Every stage from camera to dispatcher has its own indicator; synthetic probes prove the system is alive, not just quiet.

![End-to-end measurement](diagrams/end-to-end-measurement.svg)

**Proposed deployment view.** One cloud region with CJIS-aligned controls across two zones; edge processing only where bandwidth requires it.

![Deployment view](diagrams/deployment-view.svg)

---

To be frank, reliability for LENS is not server uptime. It is whether a real hazard turns into a correct alert on the dispatcher's screen within seconds, and whether a camera that is down shows as down, not as a quiet road. Building 911 dispatch software at CentralSquare, running 24x365 at about 100 million transactions a year, taught me that reliability, just like security, has to be designed into how you work, not added later.

All targets below are illustrative, to be agreed with the CTO and agencies.

## Metrics at three levels

**1. Mission**

- Daily: validated pre-accident detections, interventions, coverage, alert latency, false-alarm burden.
- Monthly: precision and recall by hazard type and condition, agency adoption, time to activate, reliability, cost.
- Annual: accidents prevented and lives saved, reported as estimates with a clear method and agency outcome data, not as a count of every intervention.

**2. Operational** (indicator → example target)

| Area | What we measure | Example target |
| --- | --- | --- |
| Coverage | Share of priority camera-minutes that are live, fresh and usable; time to detect a dead feed | ≥ 95%; under 60 s |
| Detection | Time from hazard confirmed (after the deliberate wait that filters false alarms) to alert created | 95% within 3 s |
| Delivery | Time from alert created to visible on dashboard or Slack; delivery success on the LENS-owned path | 95% within 2 s; 99.999% |
| Accuracy | Precision and recall per hazard type, camera and condition, as trends | Agreed per hazard; alarm on drift |
| Human | Alerts per dispatcher per shift, time to acknowledge, share of alerts reviewed | Within the agreed alert budget |
| Cost | Cost per healthy camera-hour and per validated detection | Known per agency |

Five nines makes sense for the alert path LENS owns. For cameras and networks we don't own, we track coverage and make outages visible instead.

**3. Engineering**

Predictability, quality and throughput, plus deploy frequency, lead time, change failure rate and time to restore (DORA).

## Measuring end to end

- **One ID per hazard event**, carried from camera frame through the model, the alert, the dashboard and the dispatcher's action, with synchronized clocks. Machine time and human time are reported separately.
- **Percentiles, not averages** (p50, p95, p99), because the slow alert is the one that matters.
- **A test camera** in each region replays a known hazard clip through the real pipeline every minute, so we know the system is alive, not just quiet.
- **A dead-man's switch** alerts when an agency or hazard type produces zero detections for longer than normal.
- **Dashboard heartbeats:** each open dashboard reports in, so we alarm if no dispatch position is watching.
- **Field accuracy:** dispatcher validations give precision; weekly sampled review of footage, plus matching collision records to coverage, estimates missed hazards.

## Failure modes I would prioritize

| # | Failure mode | Mitigation |
| --- | --- | --- |
| 1 | Silent feed loss or frozen frames | Freshness checks; clear "feed down" status on the dashboard; escalation when a priority camera is down; never imply an offline camera is hazard-free |
| 2 | Central video source limits (stream caps, resolution drops, on-demand-only cameras) | Monitor per-stream quality; agree capacity with the owner; on-site processing only where needed |
| 3 | Model drift (seasons, roadworks, moved cameras) | Field evaluation, scene-change detection, shadow testing, per-camera rollout, one-step rollback |
| 4 | Alert storms and fatigue | One incident, one alert with updates; severity tiers; rate limits; kill switch per hazard type |
| 5 | Delivery failure (dashboard closed or frozen, Slack down) | Dashboard plus Slack, retries, delivery receipts, named human escalation if both fail |
| 6 | Overload and backpressure | Bounded queues; shed the oldest frames and record the gap. A known gap is better than an unknown delay |
| 7 | Evidence or record loss | Evidence saved before the alert is sent; replicated event store; tested backups |
| 8 | Security incident | Isolation per agency, least privilege, encryption, audit, rehearsed response with the agency's CJIS Systems Officer |

In every case, fail visibly and keep the manual dispatch procedure as the fallback.

## Observability, incidents and ownership

- **Observability:** OpenTelemetry traces, metrics and logs joined by the event ID, with no sensitive data in telemetry. Dashboards show the full camera-to-dispatcher journey per agency and camera, not just server uptime. Alerts fire on SLO burn and leading signals (feed loss, drift, queue depth).
- **Incidents:** severity defined upfront (any agency's alert path down, or a hazard type silently failing, is the top severity); a named incident commander; the agency told within 15 minutes; runbooks per failure class; blameless postmortems with owners and dates.
- **Ownership:** today, with 2-3 engineers, that means a simple rotation, monitoring and runbooks. As teams form, each team owns its services in production, and a Platform & Reliability team owns the shared tooling, capacity and readiness reviews. On-call load is a metric, not a badge of honor. Agencies and their IT providers own feeds and networks, written into the operating agreement.

## Balancing reliability and shipping

- **Error budgets decide:** within budget, we ship; if the budget is burned or a safety risk is found, reliability comes first.
- **Reserved capacity:** about 20-30% for reliability and platform work, reviewed each planning cycle.
- **Reliability ships inside features:** a feature isn't done without monitoring, a runbook and rollback.
- **Small, reversible releases:** feature flags, rollout camera by camera, shadow testing for models.
## Infrastructure decisions and rationale

| Decision | Choice | Rationale |
| --- | --- | --- |
| Cloud provider | One primary provider with CJIS-aligned controls, for example AWS GovCloud (AWS is already one of LENS's listed vendors) | One provider keeps the safety-critical path simple to operate and audit. A second cloud doubles the on-call and compliance surface; I would keep it only for burst GPU training if supply or cost justifies it. |
| Availability | Alert path active in two availability zones; control plane with a warm standby in a second region | Zone failures are the common case and cheap to absorb. Full multi-region active-active waits until recovery targets or customers require it. |
| Network | Site-to-site VPN or private links from each agency's central video system into a regional cell; edge boxes only at bandwidth-poor rural sites | Central sources keep integration to one connection per agency. Edge boxes run the same container and send only events and clips, so they don't need a separate code path. |
| Managed services | Managed event backbone, storage and, where it fits, inference serving | The team's scarcest resource is attention; it should go to detection quality, not running infrastructure. |
| Capacity | Size by camera frames per second and video decoding, not camera count. For example, 140 cameras at 5 fps is about 700 inferences per second, roughly 3-4 GPUs plus spare capacity (rough estimate). Load-test at 2x observed peak. | A known cost per camera and per agency turns growth into a planning exercise. Motion-gated sampling can cut GPU cost at larger scale. |

Business needs predictability, and this gives it without slowing the mission down.
