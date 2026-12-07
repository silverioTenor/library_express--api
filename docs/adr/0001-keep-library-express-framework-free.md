# ADR 0001: Keep Library Express Framework-Free; Defer Spring Boot to the Next Project

## Status
Superseded by ADR 0014 for the post-v1 project direction.

## Supersession note
The framework-free decision remains the architecture of v1. ADR 0014 changes only the forward-looking decision: v2 will evolve Library Express on Spring, beginning with API, OpenAPI, and end-to-end parity before new features.

## Context
The original Phase 2 engineering roadmap included an epic (previously numbered E9) for migrating Library Express from raw Java/JDBC to Spring Boot, planned to run after Go Live (Marco 2). Library Express was deliberately built without a framework — manual dependency injection, raw JDBC, hand-rolled test infrastructure — specifically so that the concepts a framework like Spring abstracts away (DI containers, ORM, connection pooling wiring, etc.) would be understood firsthand before being hidden behind annotations. The original decision removed that migration from the roadmap; ADR 0014 supersedes that forward-looking decision for the post-v1 direction.

On review, forcing the Spring migration into this same project was judged inefficient: it would extend an already-scoped learning vehicle indefinitely and dilute its core narrative. The decision at that time was to keep framework adoption outside this project's scope.

The long-term product vision document (`VISION.md`) was also reviewed in this context. It was explicitly aspirational and non-executable — it never generated epics directly, only informed low-cost architectural choices in the current roadmap (e.g., the domain/application/infrastructure layering, which incidentally also supports a future Strangler Fig extraction). Retiring it has no material impact on delivered or planned epics.

## Decision
- The Spring Boot migration epic is removed from the Library Express roadmap entirely (not deferred — descoped).
- `VISION.md` is retired. Its long-term expansions (self-service platform, third-party marketplace, payments, subscriptions, audiobook/video media, microservices/EDA) are not planned for this project and the document will no longer be revisited each phase.
- Spring Boot adoption remained outside this project's scope under the original decision; ADR 0014 supersedes this direction for v2.
- Library Express's terminal roadmap becomes: E4 → E6 → E7 → E8 (Reputation + automatic status Job) → E9 (CD / Go Live on AWS — Marco 2) → E10 (Notifications, post-Marco 2). After E10, the project is frozen; only maintenance-level adjustments are expected afterward.

## Consequences
**Positive**
- Preserves the bounded scope of the original framework-free learning vehicle.
- Avoids indefinite scope creep in a project that was always meant to be a bounded learning vehicle.
- No rework required on already-shipped epics (E4, E6 in progress) — the decision only affects unstarted scope.

**Negative / Risks**
- A reviewer skimming the v1 repository alone will not see any Spring Boot usage. This is intentional for the delivered v1 baseline; ADR 0014 documents the later v2 direction.
- The retired `VISION.md` expansions (marketplace, payments, subscriptions, media, microservices/EDA) will not be pursued in any project unless explicitly revisited in the future.
