# Exercise 3: Reliability, performance and operational excellence

**End-to-end measurement.** Every stage from camera to dispatcher has its own indicator; test events prove the system is alive, not just quiet.

![End-to-end measurement](diagrams/end-to-end-measurement.svg)

**Proposed deployment view.** One primary region across two zones; edge processing only where the network requires it. Illustrative, to validate in discovery.

![Deployment view](diagrams/deployment-view.svg)

---

For me, reliability at LENS goes beyond server uptime. It is whether a real hazard becomes a correct, actionable alert on the dispatcher's screen within seconds, and whether a camera that is down shows as down, not as a quiet road.

Building mission-critical 911 dispatch software at CentralSquare, running 24x365, taught me that reliability, like security, has to be designed into the product and into how engineering teams operate, not added later.

All targets below are illustrative. I would set them against the current baseline and each agency's requirements.

## 1. Metrics

### Mission

I distinguish **observed** outcomes (a detected hazard, an officer intervention) from **estimated** outcomes (whether an accident or death would otherwise have occurred), which need a transparent estimation method and agency outcome data.

| Frequency | Measures |
| --- | --- |
| Daily | Validated detections, interventions, camera coverage, alert latency, operational incidents |
| Monthly | Precision, recall, adoption, response times, reliability, engineering cost per validated detection |
| Annually | Estimated accidents averted and lives saved; engineering investment per estimated accident averted |

### Operational

| Area | Indicator | Example target |
| --- | --- | --- |
| Coverage | Share of priority camera-minutes that are live, fresh and usable; time to detect a dead feed | ≥ 95%, critical roads first; under 60 s |
| Latency | p50, p95 and p99 per stage and end to end, from hazard onset to dispatcher visibility | Set per stage from the baseline |
| Delivery success | Alerts successfully delivered to the dispatcher interface, defined per critical user journey | Agreed with the agency |
| Quality | Missed-detection rate, stale-alert rate, evidence availability | Agreed per hazard type |
| Human | Alerts per dispatcher per shift, time to acknowledge | Within the agreed alert budget |
| Cost | Cost per healthy camera-hour and per validated detection | Known per agency |

### Engineering

Predictability, quality and throughput, plus DORA metrics: deploy frequency, lead time, change failure rate and time to restore.

### What "five nines" should mean

Five nines needs a precise definition before it becomes a commitment: the critical user journey, the measurement window, what counts as success, and how external dependency failures are treated.

| Availability | Downtime allowed per year |
| --- | --- |
| 99.9% | about 8 hours 46 minutes |
| 99.99% | about 52 minutes 34 seconds |
| 99.999% | about 5 minutes 15 seconds |

Time-based availability and event delivery success are different objectives and are measured differently. Camera and network failures outside LENS's control are excluded from the platform SLO but stay visible in customer-facing coverage metrics.

## 2. Measuring end to end

- **Each stage and the whole journey.** Ingestion, inference, event and evidence creation, delivery and display are each measured on their own, plus the full journey from hazard onset. Onset is established from independently reviewed footage. This shows whether the bottleneck is ingestion, inference, evidence or delivery.
- **Correlated identifiers.** Frame, event and trace IDs are carried through every hop (OpenTelemetry), with synchronized clocks. Machine time and human time are reported separately.
- **Percentiles, never averages.** p50, p95 and p99, because the slow alert is the one that matters.
- **Canary test path.** Recorded real-world hazard footage is replayed on a schedule through the real pipeline, isolated from live dispatch, consistent with LENS's real-world data principle. This proves the pipeline works end to end.
- **Processing heartbeats.** Every stage reports in. A quiet road may genuinely have no hazards, so health comes from heartbeats and test events, not from "zero detections."
- **Dashboard session health.** Each dispatch position reports its connection, knowing this proves connectivity, not attention.
- **Field accuracy.** Dispatcher validations give precision; weekly sampled review of footage, plus matching collision records against coverage, estimates missed hazards.

## 3. Failure modes I would prioritize

| # | Failure mode | Mitigation |
| --- | --- | --- |
| 1 | Silent feed loss or frozen frames | Freshness checks; visible degraded coverage; escalation when a priority camera is down; never imply an offline camera is hazard-free |
| 2 | Central video source limits (stream caps, resolution drops, on-demand-only cameras) | Capacity monitoring; coordination with the source owner |
| 3 | Model drift (seasons, roadworks, moved cameras) | Field evaluation, scene-change detection, shadow testing, per-camera rollout, rollback |
| 4 | Alert storms and fatigue | Correlate detections into one incident; suppress unnecessary duplicates; allow meaningful escalations and updates; per-hazard kill switch |
| 5 | Alert delivery failure | Durable delivery, retries, delivery confirmation; Slack as an approved secondary channel, not a replacement for the dispatcher interface |
| 6 | Processing overload | Bounded queues, stale-frame expiry, workload prioritization, scaling; any coverage gap is reported, never silent |
| 7 | Wrong agency or jurisdiction routing | Authorization, routing validation, agency isolation |
| 8 | Evidence missing or delayed | Evidence availability monitoring, retries, a clear "evidence pending" indication |
| 9 | Clock drift or wrong timestamps | Time synchronization, timestamp validation, stale-alert rejection |
| 10 | Infrastructure or storage failure | Failure isolation, backups, tested recovery and failover |

In every case: fail visibly, and keep manual dispatch as the fallback.

## 4. Observability, incidents and ownership

**Observability**

- Traces, metrics and logs joined by correlated IDs, with no sensitive data in telemetry.
- Dashboards show the full camera-to-dispatcher journey per agency and camera, not just server uptime.
- Alerts fire on SLO burn and leading signals (feed loss, drift, queue depth, heartbeat gaps).

**Incident response**

- Severity is defined upfront by customer and safety impact, not only technical impact.
- A named incident commander; agency notification within a severity-based window (for example 15 minutes for the top severity); runbooks per failure class.
- Blameless postmortems with owners and dates; recovery time and repeat incidents tracked as trends.
- Clear escalation paths for external dependencies: camera providers, agency networks, identity systems.

**Recovery objectives**

| Capability | RTO (how fast it must come back) | RPO (how much data we can lose) |
| --- | --- | --- |
| Real-time alerting | Minutes | Near zero for validated alerts |
| Evidence storage | Hours | Near zero for evidence attached to alerts |
| Historical reporting | A day | Recoverable from the event store |

Illustrative; set per capability with the CTO and agencies. Backups and failover are tested on a schedule, not assumed.

**Ownership as the team grows**

- Today, with a small team: a simple rotation, monitoring and runbooks.
- As teams form: each team owns its services in production, and a Platform & Reliability team owns shared tooling, capacity and readiness reviews.
- On-call load is a metric, not a badge of honor.
- Agencies and their IT providers own feeds and networks; the operating agreement names who owns what.

## 5. Balancing reliability and shipping

- **Error budgets guide release pace.** Within budget, we ship; a burned budget shifts focus to reliability. A known critical safety or security issue overrides the error budget either way.
- **Reserved capacity.** As a starting point, about 20-30% of engineering capacity for reliability, technical debt and platform work, revisited each planning cycle against operational metrics, customer commitments and identified risks. Early on it may need to be higher.
- **Definition of done.** A feature isn't done without monitoring, automated tests, rollback and an owner.
- **Small, reversible releases.** Feature flags, rollout camera by camera, shadow testing for models.

## Infrastructure approach and rationale

These are directions to validate during the discovery described in Exercise 1, not decisions made before it.

| Area | Approach | Rationale |
| --- | --- | --- |
| Cloud provider | Evaluate the current AWS and Google Cloud setup against CJIS and customer requirements, then prefer one primary provider for the safety-critical path | Fewer moving parts to operate and audit. Using AWS does not by itself mean GovCloud or CJIS compliance. |
| Availability | Design for zone failure and test failover; regional recovery sized by RTO and RPO | Zone failures are the common case; multi-region complexity waits until recovery objectives require it. |
| Network | VPN or private links chosen per agency's connectivity and security | One connection per agency's central video system keeps integration simple. |
| Edge processing | Where bandwidth, latency, reliability or cost requires it, not by location alone | Edge boxes run the same container and send only events and clips. |
| Managed services | Prefer managed event backbone, storage and, where it fits, inference serving, subject to security and cost | The team's attention should go to detection quality, not running infrastructure. |
| Capacity | Plan from frame rates, resolution, model complexity and measured inference throughput | See below. |

**Capacity planning.** 140 cameras sampled at 5 fps generate about 700 frames per second. The GPU count depends on model complexity, resolution, batching, preprocessing, GPU type and how many models run per frame. For example, if one GPU handled 200 frames/s at a 70% utilization target, that would be 5 GPUs before failover capacity. The real figure comes from benchmarking the actual models. I would benchmark, add headroom, load-test peak conditions and track cost per agency before committing to sizing. Motion-gated sampling can reduce GPU cost at larger scale.

Business needs predictability, and this gives it without slowing the mission down.
