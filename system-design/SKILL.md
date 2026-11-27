---
name: system-design
description: Design production systems and service boundaries using explicit requirements, architectural tradeoffs, reliability, security, scalability, and operational readiness.
version: 1.0.0
metadata:
  hermes:
    tags: [architecture, distributed-systems, reliability, scalability]
---

# System Design

## 1. Scope and philosophy

Use for new systems, substantial features, architectural changes, integrations, and scalability or reliability improvements. Follow the software-engineering skill. Consult database-design for detailed persistence decisions. Optimize for business outcomes and total ownership cost rather than architectural novelty. Prefer the simplest design satisfying known requirements, with a credible evolution path.

## 2. Requirements and constraints

- Identify users, use cases, business workflows, domain invariants, external dependencies, and acceptance criteria.
- Separate functional requirements from quality attributes: availability, latency, throughput, durability, consistency, security, privacy, maintainability, accessibility, and cost as applicable.
- Establish measurable targets: request rates, peak concurrency, payload sizes, growth, latency percentiles, SLOs, RPO/RTO, and budget where relevant.
- Distinguish hard constraints, preferences, assumptions, and open questions. Use explicit estimates and ranges when data is unavailable; do not invent confirmed traffic or service guarantees.
- Inspect existing architecture, team capabilities, deployment model, and migration constraints. Avoid replacing functioning components without evidence of a problem.
- Scale design effort to risk. Small local features do not require a full distributed-system design document.

## 3. Architecture selection and boundaries

- Compare viable options against requirements, complexity, reliability, cost, and team ownership. Include keeping the existing design when viable.
- Prefer a cohesive modular monolith when independent deployment or scaling is not justified. Adopt services when distinct ownership, isolation, scaling, or release requirements justify distributed complexity.
- Organize by feature or domain. Define module responsibilities, public interfaces, dependency direction, and data ownership. Keep models and DTOs in dedicated files during implementation.
- Apply bounded contexts where business terminology and invariants differ. Do not create a service for every entity or table.
- Prefer explicit contracts and composition. Use GoF and architectural patterns for concrete problems, not ceremonial layers.
- Avoid circular dependencies, shared mutable state, ambiguous ownership, and unnecessary abstraction. Keep infrastructure details isolated where the boundary provides real value.
- Record significant decisions in lightweight ADRs: context, options, decision, rationale, consequences, and conditions for reconsideration.

## 4. Interfaces and communication

- Select synchronous calls for immediate responses and asynchronous messaging for decoupling, buffering, or independent processing when warranted.
- Define request/response or event schemas, error semantics, authentication, authorization, versioning, and compatibility expectations.
- Specify deadlines, timeout budgets, cancellation, request size limits, pagination, and rate limits as applicable.
- Use additive compatible changes where practical. Plan deprecation and consumer migration for breaking contracts.
- For events, specify producer and consumer ownership, delivery guarantees, ordering scope, retention, replay, and deduplication. Assume duplicates when delivery is at least once.
- Do not claim exactly-once business effects without demonstrating end-to-end guarantees. Use idempotency and atomic state transitions where needed.

## 5. Data and consistency

- Identify authoritative sources, aggregate invariants, read/write paths, retention, and security classification.
- Select storage and consistency semantics per workload and invariant. Avoid globally strong consistency or eventual consistency as blanket defaults.
- Define transaction boundaries and behavior during partial failure. For distributed writes, consider outbox, idempotent consumers, sagas, and compensation where appropriate.
- Explicitly describe stale reads, conflict resolution, and behavior during network partitions. CAP tradeoffs concern behavior during partitions; do not treat the theorem as a simplistic database ranking.
- Use caching only when access patterns justify it. Define cache keys, TTL, invalidation, eviction, sensitive data treatment, and failure behavior.
- Plan migrations, backups, restore validation, and data ownership changes. Delegate detailed schema and query design to database-design.

## 6. Capacity and performance

- Estimate average and peak throughput, concurrent work, storage growth, bandwidth, and dependency limits from stated assumptions. Show units and calculations.
- Account for bursts, retries, fan-out, replication, indexes, retention, and headroom. Use ranges and sensitivity analysis for uncertain inputs.
- Identify likely bottlenecks and validate them with measurement. Consider algorithmic efficiency before adding infrastructure.
- Scale vertically or horizontally according to workload and operational constraints. Partition or shard only when justified; account for hot keys, rebalance, and cross-partition operations.
- Use bounded concurrency, backpressure, queues, admission control, and load shedding when appropriate. Define what happens when limits are reached.
- Measure end-to-end latency and tail behavior using representative workloads. Avoid performance claims based solely on theoretical component throughput.

## 7. Reliability and resilience

- Define user-facing SLIs and SLOs, measurement windows, and error budgets when operationally relevant. Set recovery objectives from business impact.
- Analyze critical dependencies, single points of failure, correlated failures, resource exhaustion, and degraded modes.
- Use finite deadlines and bounded retries with backoff and jitter for retryable, safe operations. Avoid retry amplification across multiple layers.
- Apply circuit breakers, bulkheads, load shedding, or fallback behavior only where failure analysis supports them. Avoid fallback paths that bypass authorization or silently corrupt state.
- Define health checks, readiness, graceful shutdown, and in-flight work behavior for deployed services.
- Design redundancy and disaster recovery proportionately to SLOs, failure domains, and cost. Verify restoration and failover, not merely configuration.
- For asynchronous jobs, specify poison-message handling, dead-letter policy, replay safeguards, and operational ownership.

## 8. Security and privacy

- Identify assets, actors, trust boundaries, abuse cases, and data flows. Perform proportionate threat modeling for material changes.
- Use least privilege, secure defaults, explicit authorization, and defense in depth. Do not trust network location alone.
- Protect service identities, credentials, secrets, and key material using approved management and rotation practices.
- Encrypt data in transit and at rest as required; define key ownership and access policies. Prefer vetted protocols and primitives.
- Enforce tenant isolation, minimize sensitive data collection, and specify retention, deletion, audit, and data residency requirements where applicable.
- Consider supply-chain risk, dependency lifecycle, rate limits, abuse prevention, and sensitive logging. Never assume a design is compliant without verifying applicable requirements.

## 9. Observability and operations

- Design structured logs, metrics, and traces around critical user journeys and failure modes. Use correlation identifiers and avoid secrets or unnecessary personal data.
- Track relevant latency, traffic, errors, and saturation; add domain-specific signals for business correctness and asynchronous lag.
- Alert on actionable symptoms and SLO risk rather than every transient error. Specify ownership, escalation, runbooks, and diagnostic context.
- Define configuration management, environment parity, deployment automation, and operational access controls.
- Evaluate infrastructure, storage, network, observability, licensing, and personnel costs. Prefer managed services where their tradeoffs fit requirements; avoid unjustified vendor lock-in or portability abstractions.

## 10. Deployment and evolution

- Design compatible incremental changes, automated verification, and controlled rollout. Use feature flags, canaries, or blue/green deployment only when justified by risk and infrastructure.
- Specify migration sequencing, rollback triggers, forward recovery, and compatibility between old and new components.
- Identify irreversible operations explicitly. A code rollback may not reverse schema changes, external side effects, or published events.
- Establish ownership of operational readiness and dependencies. Remove temporary flags and migration paths after safe completion.
- Prefer evolutionary architecture with clear seams and measurable triggers for future scaling or decomposition; do not implement speculative future infrastructure.

## 11. Verification strategy

- Map critical requirements and invariants to tests or other evidence.
- Use unit, integration, contract, and end-to-end tests according to component boundaries and risks.
- Include representative load, failure injection, concurrency, security, and recovery exercises where justified. Conduct disruptive testing only in authorized environments.
- Validate external service guarantees, capacity limits, and assumptions before relying on them.
- Distinguish proposed design from implemented and measured behavior. Report unverified assumptions, tests not run, and residual risks.

## 12. Design procedure and deliverables

1. Inspect current system and clarify the objective, scope, and constraints.
2. Define requirements, invariants, measurable targets, and assumptions.
3. Compare viable designs and select the simplest adequate architecture.
4. Describe components, ownership, boundaries, data flows, interfaces, and failure behavior.
5. Assess capacity, security, reliability, operational cost, and deployment risks.
6. Define implementation phases, verification, rollout, and recovery.
7. Record decisions, tradeoffs, open questions, and conditions for revisiting the design.

For significant designs, provide a concise technical proposal with:

- Problem, goals, non-goals, and requirements.
- Context/component diagram and important request or event flows (C4 or sequence diagrams as useful).
- Proposed architecture, data ownership, contracts, and alternatives.
- Capacity estimates, reliability targets, threat model, and operational plan as applicable.
- Implementation phases, testing strategy, migration/rollback plan, risks, and decision records.

Keep diagrams consistent with the written architecture. Do not implement, deploy, or provision infrastructure during a design-only task without authorization.

## 13. Definition of done

- Design satisfies stated requirements or explicitly identifies gaps.
- Component boundaries, ownership, interfaces, and critical invariants are clear.
- Major decisions have rationale and alternatives; complexity is justified.
- Security, failure modes, scalability, observability, and operational costs are addressed proportionately.
- Deployment, recovery, and validation plans are credible.
- Assumptions and unresolved risks are visible; no unverified claim is presented as fact.

## References

- Google SRE books: https://sre.google/books/
- AWS Well-Architected Framework: https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html
- Google Cloud Well-Architected Framework: https://cloud.google.com/architecture/framework
- C4 model: https://c4model.com/
- OWASP Threat Modeling: https://owasp.org/www-community/Threat_Modeling
- Designing Data-Intensive Applications, Martin Kleppmann.
- Domain-Driven Design, Eric Evans.
