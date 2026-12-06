# Exercise 2: Product activation

Getting a mid-sized municipal police department, served by a shared regional dispatch center, live on LENS Detect.

**System context (C4 level 1).** Dashboard-first launch; most systems are owned by others.

![System context](diagrams/system-context.svg)

**Activation phases.** Each phase ends at a gate with agreed exit criteria.

![Activation phases](diagrams/activation-phases.svg)

---

First and foremost, activation starts with people, not tech. A dispatch center runs 24/7 with no room for disruption. I learned this building 911 dispatch software at CentralSquare, where the system had to run 24x365.

So discovery happens through working sessions with dispatchers across shifts, officers, union representatives, leadership, the IT provider, network and identity owners, and the DOT and city camera owners, not just through a questionnaire.

## Working assumptions to validate

- Video may come from centralized city or DOT video systems, directly from cameras, or a combination.
- The LENS dashboard alongside CAD, supplemented by approved Slack notifications, could be sufficient for initial activation. Direct CAD integration could come later if the operational workflow requires it.
- Freeway hazards may not directly transfer to city streets, so the models have to prove themselves on the client's cameras and operating environment.
- Detection accuracy, latency, alert volume and success thresholds are agreed during discovery, not assumed.
- I would start with a limited set of high-value hazards and representative cameras rather than activating all 140 cameras at once.

## 1. Questions I would ask the client, and what each informs

### Operations and adoption

- Which pre-accident conditions, and on which roads, would allow officers to intervene and potentially prevent an accident? What does RMS collision history tell us?
- How do dispatchers prioritize incidents today, and where would LENS alerts fit into their workflow?
- Who validates an alert, and who makes the dispatch decision?
- How many alerts per shift are useful before dispatchers start tuning them out?
- What specifically concerns officers and the union about alert fatigue and automated surveillance?
- What would a successful first month look like to leadership, dispatchers and officers?

| Requirements | Architectural decisions | Risks |
| --- | --- | --- |
| Hazard scope, alert prioritization, evidence content, notification policies, success criteria | Which hazards and cameras launch first | Alert fatigue, low adoption |

### Shared dispatch center and jurisdiction

- How are the 30 dispatch users organized across shifts and agencies?
- Do dispatchers serve multiple jurisdictions? Who can see and act on which alerts?
- Who is responsible for incidents on state roads within city boundaries?
- How are incidents that cross jurisdictional boundaries handled today?
- How are new operational procedures communicated to the 450 officers?

| Requirements | Architectural decisions | Risks |
| --- | --- | --- |
| Role-based access, training | Agency isolation and jurisdiction-aware alert routing (see [Exercise 4](../exercise-4-namespace/)) | Alerts reaching the wrong agency; data shared beyond the agreement |

### Cameras and video sources

- Where do the approximately 140 camera feeds come together today? Can we access them centrally, or do we need individual camera integrations?
- What camera generations, video formats, streaming protocols, resolutions and frame rates are in use?
- Which cameras are accessed through third-party providers, and which have undocumented interfaces? Can we obtain representative feeds and technical support?
- Which cameras cover the highest-risk roads? Which stream continuously versus on demand?
- Are we authorized to access, analyze and retain video or evidence from both DOT and city-owned cameras?
- How do we know today when a camera is unavailable, frozen or providing poor-quality video?

| Requirements | Architectural decisions | Risks |
| --- | --- | --- |
| Ingestion adapters, video normalization, camera registration, feed health monitoring | Central vs. per-camera ingestion; which camera types to validate first | Undocumented feeds, unauthorized use of video, silent feed loss |

I would validate representative camera types before committing to broader coverage.

### Roadway sensors

- What information is available from the DOT loops and radar sensors?
- How is it accessed, and what are the update frequency, accuracy, latency and reliability of the DOT portal?
- Can sensor locations and timestamps be correlated with camera locations and detected hazards?
- Are there restrictions on accessing or using this data?

| Requirements | Architectural decisions | Risks |
| --- | --- | --- |
| Sensor adapter, location and time correlation | Corroborating signal in a later phase vs. launch dependency | Unreliable portal data |

I would design for these additional data sources but would not make the DOT portal a launch dependency unless the selected use cases require it.

### Network and infrastructure

- What bandwidth is available across fiber, cellular and microwave connections?
- What are the typical latency, packet loss and interruptions, particularly at rural locations?
- Can the network support continuous streaming from priority cameras without affecting existing agency operations?
- What firewall, VPN and connectivity restrictions exist?
- Who owns the network, and who can authorize changes or troubleshoot connectivity?

| Requirements | Architectural decisions | Risks |
| --- | --- | --- |
| Bandwidth management, buffering, reconnection, feed health monitoring | Centralized vs. edge processing per site | Rural link degradation; impact on agency operations |

### CAD and RMS

- What CAD and RMS versions are deployed, and what APIs, interfaces or reporting database access exist?
- Does the LENS dashboard fit alongside CAD? Is manually creating a CAD incident acceptable to dispatchers?
- Are there vendor licensing restrictions, integration costs or test environments?
- Given the roughly five-year CAD upgrade cycle, how would we maintain integration compatibility?
- Can we correlate validated LENS alerts with CAD incidents and RMS outcomes to measure effectiveness?

| Requirements | Architectural decisions | Risks |
| --- | --- | --- |
| Dashboard workflow, alert-to-incident correlation, outcome measurement | Dashboard-only launch vs. direct CAD integration | Vendor cost and timeline; disrupting a mission-critical system |

I would avoid unnecessary changes to the existing mission-critical CAD system.

### Security, privacy and legal

- Who owns identity management, and what authentication and access control mechanisms are available?
- What is considered Criminal Justice Information (CJI), and which CJIS requirements must LENS and its personnel satisfy?
- What do state records retention laws and the local data-sharing agreement allow?
- Who owns the video, evidence and incident data? Can any of it be used for model improvement?
- Is Slack approved for operational notifications, and what can be shared through it?
- What privacy safeguards would address officer and union concerns about automated surveillance?

| Requirements | Architectural decisions | Risks |
| --- | --- | --- |
| Authentication, authorization, encryption, audit, agency isolation, retention, data sharing | Compliance posture; delivery channels (Slack); use of data for training | CJIS non-compliance; privacy and surveillance concerns |

I would preserve LENS's approach of not using facial or license plate recognition for hazard detection.

### Support and operational ownership

- With minimal agency IT support, who gets the 2am call when a feed or integration stops working?
- Since the IT provider does not control the network or identity systems, who owns escalation across these organizations?
- What are the expectations for availability, incident response, maintenance windows and customer communication?
- What procedures should dispatchers fall back on if LENS becomes unavailable?

| Requirements | Architectural decisions | Risks |
| --- | --- | --- |
| Monitoring, automated recovery, runbooks, escalation paths, service levels | Support model and responsibilities | Unowned outages; no tested fallback |

## 2. Highest-risk phase and direct customer involvement

My deployment approach:

1. Discovery and requirements validation.
2. Technical validation using recorded clips, then a representative set of 10-15 live cameras across camera types, owners and network conditions.
3. Shadow mode: detections are evaluated without alerts that dispatchers depend on.
4. Limited live pilot with agreed hazards, cameras and dispatch users.
5. Phased rollout based on pilot results and customer feedback.

**The highest-risk phase is the transition from shadow mode to live alerts.**

Shadow mode identifies many technical and model issues before dispatchers depend on the system. What it cannot fully replicate is how people respond to alerts under real operational pressure.

A correct detection that arrives late, is duplicated or lacks actionable context can quickly undermine trust. Too many false positives lead to alert fatigue, while missed detections or unavailable feeds create a false sense of coverage. This is also where leadership enthusiasm needs to turn into real adoption by dispatchers and officers.

Where I would pursue direct customer involvement:

- Camera coverage walkthrough with DOT and city camera owners: priority roads, representative camera types, known blind spots.
- Working sessions with dispatchers across shifts to review real shadow-mode detections and agree on accuracy, latency and alert volume.
- Reviewing privacy concerns and operational policies with officers and union representatives.
- Weekly shadow-mode reviews with dispatchers, which I would personally join during the initial deployment.
- Simulating duplicate, stale or incorrectly routed alerts to see how dispatchers respond.
- Failure drills with IT, network and system owners: camera outages, network interruptions, fallback to existing procedures.
- Security and compliance reviews with authorized agency representatives.
- A joint go/no-go decision before moving from shadow mode to live operations.

I would rather delay a live deployment than introduce a system that has not earned the trust of the people who depend on it.

## 3. Ready to go live

Readiness for a limited live pilot, with criteria agreed with the customer during discovery:

| Area | Criterion |
| --- | --- |
| Coverage | Priority cameras are healthy; representative camera types and network conditions are tested; known coverage gaps are understood and accepted |
| Accuracy | Detection accuracy, including false positives and missed detections, meets agreed thresholds on the client's cameras across lighting, weather and traffic conditions |
| Latency | End-to-end latency from detection to operator visibility meets the agreed target across approved alert channels |
| Alert volume | Within agreed limits, with handling of duplicate, stale and incorrectly routed alerts |
| Access and routing | Agency access controls, jurisdiction-based routing and authorized data sharing are validated |
| CAD workflow | Tested and accepted by dispatchers, through direct integration or manual incident creation |
| People | Dispatchers across all shifts are trained; officers understand the expected response procedures |
| Privacy | Policies (no facial or license plate recognition, human judgment in dispatch decisions) reviewed with officers and union representatives |
| Compliance | CJIS, retention, security and data-sharing requirements validated and approved by agency representatives |
| Operations | Monitoring, on-call ownership, escalation, runbooks, feed recovery, kill switch, rollback and fallback procedures are tested |
| Measurement | Baseline operational and mission metrics established, with a way to correlate dispatched alerts with CAD incidents and RMS outcomes |

Go-live requires joint sign-off from agency operations, IT/security and LENS. I would not proceed with unresolved critical security or compliance issues, unacceptable accuracy or alert volume, unreliable alert delivery, or untested fallback procedures.

During the pilot, frequent reviews with dispatchers and operational leadership would evaluate accuracy, alert volume, response times, adoption and actual interventions. Expansion to more cameras, hazards and users would follow these results, not a predetermined date.

Go-live is the start of the pilot, not the end of the work.
