# Exercise 1: Architecture and technical strategy

![LENS platform architecture](diagrams/platform-architecture.svg)

*Proposed target shape, from LENS's public material plus my assumptions. The versioned hazard event is the contract every application, integration and third party consumes. The Repository closes the loop: dispatcher validations come in as labels, and gated models go out to the runtime.*

Supporting files:
- [`hazard-event.v1.proto`](hazard-event.v1.proto): example versioned hazard-event contract
- [`adr/0001-versioned-hazard-event-contract.md`](adr/0001-versioned-hazard-event-contract.md)
- [`adr/0002-logical-boundaries-before-services.md`](adr/0002-logical-boundaries-before-services.md)

---

I would start with the end in mind. The goal is not a new architecture. The goal is more timely, actionable pre-accident detections, more accidents averted and more lives saved. Technology is the enabler.

Scaling LENS Detect into LENS Platform means scaling four things together:

- **Load:** More cameras, data sources and processing capacity.
- **Customers:** More agencies, each with different networks, systems and regulatory requirements.
- **Product:** More hazard types, new public safety use cases and an API platform enabling third-party applications.
- **Engineering organization and operations:** Potentially growing from a small team to 60+ people over the next 12 months, in line with the growth ambition outlined in the job description.

I would approach this as an evolution of the existing architecture rather than a redesign. My initial thinking is based on the system overview and LENS's published architectural principles, which I would validate with the CTO and engineering team.

## 1. Architectural components, dependencies and system boundaries

I would retain LENS's three conceptual layers (Specific Domain Data, Specific AI and Applications) and establish clear responsibilities and interfaces between the major functional components.

**Key architectural components**

- **Ingestion & Source Management:** Connectivity to cameras and other data sources, reusable adapters, source validation, normalization of timestamps and location, and feed health monitoring.
- **Vision & Perception:** Core models and specialized sub-models for hazard detection, with model versioning, confidence levels and domain-expert validation.
- **Hazard & Evidence:** A standardized hazard event containing location, timestamps, model version and associated evidence, with correlation, deduplication and event lifecycle management. Video evidence would be stored separately and referenced by the event.
- **Alerting & Applications:** Policy-driven alert delivery to the LENS dashboard, Slack, CAD and other authorized systems as needed. Detection determines that something is wrong; alerting determines who needs to know, how and how often.
- **Shared Platform Services & Repository:** Identity, agency isolation, configuration, security, audit, operational monitoring, event tracking, reporting and governed real-world data for model improvement.

**Key dependencies**

- **External:** Cameras, video providers, agency networks, identity providers and CAD/RMS systems.
- **Internal:** The processing flow from ingestion through detection, evidence generation and alert delivery.
- **Infrastructure:** Cloud infrastructure, GPU compute, storage and event processing.

For critical dependencies, I would establish clear expectations around availability, latency, ownership and failure handling. A reporting failure or an unavailable Slack channel, for example, should not interrupt detection or alert delivery through other channels.

**Key system boundaries**

- LENS and external agency systems, with clear ownership and integration responsibilities.
- Detection and alerting, so models and agency-specific notification policies can evolve independently.
- Real-time and offline processing, so model training and reporting do not impact time-critical operations.
- Individual agencies, ensuring data isolation, access control, retention and authorized data sharing.
- Core platform and third-party applications, through secure, versioned APIs.
- AI and human decision-making, preserving human judgment in operational decisions.

These are logical boundaries. I would not necessarily split them into separate services until there is a demonstrated need based on scale, reliability, security or team ownership (see [ADR 0002](adr/0002-logical-boundaries-before-services.md)).

## 2. Initial investigation and assumptions to validate

I have joined transformations midway before. At Black Spectacles, I joined in year two of a platform transformation. The team had made solid progress but was stuck on a few decisions, such as build vs. buy for the LMS. My job was not to change everything; it was to unblock the team and establish a clear, prioritized roadmap. I would take a similar approach at LENS.

In the first 30 days, I would spend time with the CTO, engineering team and customers, understand the existing architecture and observe how dispatchers and officers use the product. I would trace real detections from camera to officer and establish baselines for accuracy, latency, feed health, reliability and cost per camera and agency.

Some key assumptions and areas I would validate:

- How AWS and Google Cloud are currently used, where inference runs, and what the potential compute and cost constraints are.
- Whether the architecture is primarily designed around CHP today, and how much agency-specific behavior exists in code versus configuration.
- Whether video feeds come directly from cameras, centralized video systems or a combination.
- Whether LENS operates alongside CAD or integrates directly with it, and how alert acknowledgment and outcomes are tracked.
- How models perform across different hazards, camera types, lighting and weather conditions, and how models are trained, validated and released.
- Current security, data isolation, retention and customer data usage practices.
- Current engineering practices, technical debt, CI/CD, testing, monitoring, rollback and production ownership.

The outcome would be a shared understanding of what is working, what is limiting us today, and what could become a bottleneck as we scale. I would use this to establish a prioritized roadmap with the CTO.

## 3. What I would preserve, change or simplify

**Preserve**

- LENS's Specific AI principles of domain-specific intelligence, validated sources and real-world rather than synthetic training data.
- Human validation, privacy by design, and the models and operational workflows that are delivering value today.
- The startup's speed, engineering craftsmanship and ability to make decisions quickly.

**Change**

- Address the bottlenecks identified during the initial investigation rather than changing things that already work.
- Build reusable integration adapters so onboarding additional agencies and supported camera types increasingly becomes configuration rather than custom development.
- Standardize event contracts and interfaces to reduce dependencies between components (see [ADR 0001](adr/0001-versioned-hazard-event-contract.md) and the [example contract](hazard-event.v1.proto)).
- Strengthen model release practices through real-world validation, shadow testing and rollback.

**Simplify**

- Prefer a common event backbone with separately governed audit records.
- Prefer a primary production cloud unless business, regulatory or reliability requirements justify additional complexity.
- Keep modules together until there is a good reason to separate them.
- Reduce duplicated processing and agency-specific implementations wherever possible.
- Use proven building blocks such as Kafka, gRPC and Kubernetes where they fit, subject to what the team already runs.

I would evaluate architectural decisions based on their impact on the mission, customer experience, reliability and engineering efficiency.

## 4. Future expansion without overengineering

The first agency is a product, the second is a pattern, and the third is a platform. I would use this as a guiding principle rather than a rigid rule.

For **additional agencies**, I would design data and access isolation early (see the [namespace design in Exercise 4](../exercise-4-namespace/)), along with configurable workflows, alerting policies, integration adapters and retention rules. More sophisticated tenancy automation can evolve as the customer base grows.

For **additional data sources**, such as radar and roadway sensors, I would extend the ingestion framework through standardized interfaces so that we can introduce new sources without significant changes to downstream components.

For **new safety use cases**, such as smaller roadway hazards, debris, infrastructure hazards or roadway flooding, I would reuse the existing ingestion, event, evidence and alerting capabilities while introducing specialized models and workflows where needed.

As the platform evolves, I would provide **secure, versioned APIs** for external products to integrate with LENS and leverage its Specific AI capabilities, consistent with the published API Platform Architecture.

My approach would be to design for extensibility early but build additional abstractions and shared services when actual use cases justify them. I want to avoid both customer-specific product forks and unnecessary platform complexity.

## 5. Engineering organization and operating practices

Architecture only scales if the engineering organization and its operating practices scale with it.

My leadership approach is based on **clarity, empowerment and accountability**. Teams understand the priorities, why they matter and how success is measured. They are empowered to determine how to deliver and are accountable for the outcomes.

I would start with clear functional ownership rather than creating multiple teams prematurely. As the organization grows, these ownership areas could evolve into focused engineering pods:

- Vision & Perception
- Hazard & Evidence
- Applications & Integrations
- Platform & Reliability

Each pod would own development, quality, deployment and production reliability for its functional area. A cross-functional Customer Activation team would coordinate agency implementations and launches, with recurring integration needs becoming part of the product roadmap.

I would prioritize hiring based on where we need the most help, establish technical leadership early, and build repeatable recruiting and onboarding practices.

From an engineering practices perspective, my initial focus would be on modular architecture, versioned interfaces, security by design, automated testing, CI/CD, infrastructure as code, observability, measurable service-level objectives and controlled model releases. I would also strengthen the LENS Programming Guide and Interface Guidelines, including practices for reviewing AI-generated code.

Frameworks and standards I would draw on: C4 diagrams and architecture decision records, SRE practices (SLOs and error budgets), DORA metrics, OpenTelemetry for observability, the FBI CJIS Security Policy and NIST 800-53 for security, and Team Topologies for team design.

I would measure success across four areas:

- **Mission:** Validated pre-accident detections, estimated accidents averted and lives saved.
- **Engineering effectiveness:** Delivery predictability, quality, throughput and reliability.
- **Team health:** Engagement, eNPS and retention.
- **Efficiency:** Engineering investment per agency onboarded and per validated detection.

I would do this in stages: understand and strengthen the current product, standardize interfaces and prove repeatable agency onboarding, and then scale shared capabilities and teams as demand grows.

For me, one important measure of platform success is how much less engineering effort it takes to onboard each additional agency or introduce a new safety use case, while maintaining reliability and increasing our mission impact.
