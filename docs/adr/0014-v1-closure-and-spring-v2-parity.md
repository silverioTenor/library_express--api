# ADR 0014: Close v1 and Establish a Spring-Based v2 Parity Baseline

## Status
Accepted

## Supersedes
ADR 0001 is superseded for the post-v1 direction only. Its rationale for keeping the delivered v1 framework-free remains valid historical context.

## Context
ADR 0001 kept Library Express framework-free and proposed moving Spring adoption to a separate future project. With v1's authentication and RBAC scope complete, the project needs a clear closure point and a safe way to change its architecture without changing user-visible behavior at the same time. The v2 API baseline will also serve as the foundation before work proceeds to the Internet Banking project.

## Decision

- Version **1.0.0** is the release version that marks the close of the framework-free v1 API and its documented operational contract. The version bump and release are separate, explicit release-flow actions.
- V2 may evolve Library Express using Spring. Its first milestone is a parity step: preserve the v1 API, OpenAPI contract, and end-to-end suite before adding new epics or product scope.
- The Internet Banking project follows the v2 parity baseline; it does not replace that baseline or precede it.
- Keep tenant isolation, multi-tenancy, and external-organization administrators out of v1. E11, E12, E13, E17, and E18 are moved to v2.

## Alternatives considered

| Alternative | Reason not selected |
|---|---|
| Keep the project permanently framework-free | Preserves the learning constraint but prevents the project from demonstrating a framework-backed evolution of the same API. |
| Add Spring during v1 closure | Mixes an architecture migration with authentication, authorization, and release changes, making parity harder to verify. |
| Start v2 with new product features | Changes architecture and behavior simultaneously, weakening the v1 API as a reliable baseline. |
| Add tenant accounts before isolation exists | Risks exposing one organization's records to another; tenant data isolation must precede external accounts. |

## Consequences

- V1 remains a useful standalone framework-free implementation and is frozen at its `1.0.0` contract.
- V2 starts with API/OpenAPI/E2E parity, then may add scope after that baseline passes; Internet Banking follows this step.
- The current v1 `SA`, `ADMIN`, `SUPERVISOR`, and `OPERATOR` roles are for one library; do not invite administrators for external organizations.
- The release workflow is separate from feature development: prepare the release branch from `main`, set the clean version before its PR, and publish the version tag and GitHub Release only after merge and rollout validation.
