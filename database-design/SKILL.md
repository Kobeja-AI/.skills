---
name: database-design
description: Design and review production data models, schemas, transactions, queries, migrations, and persistence systems.
version: 1.0.0
metadata:
  hermes:
    tags: [database, sql, persistence, data-modeling]
---

# Database Design

## 1. Scope and philosophy

Use for data modeling, storage selection, persistence implementation, schema changes, query tuning, and database reviews. Follow the software-engineering skill and repository instructions when available. Prioritize correctness, integrity, security, recoverability, and simplicity before optimization. Treat persistent data as a long-lived contract, not an implementation detail.

## 2. Requirements and storage selection

- Identify entities, relationships, invariants, ownership, lifecycle, access patterns, expected volume, read/write rates, and retention requirements.
- Establish consistency, latency, availability, and recovery requirements before choosing technology. Record assumptions when measurements are unavailable.
- Prefer the existing supported database when it satisfies requirements. A relational database is a reasonable default for transactional workloads with relationships and constraints.
- Consider document, key-value, analytical, search, or time-series stores only when workload characteristics justify them. Evaluate transaction semantics, query capabilities, operational costs, and recovery options.
- Avoid polyglot persistence and sharding without concrete justification. Assign one authoritative owner for each dataset.

## 3. Logical modeling and schema

- Model domain concepts explicitly; organize persistence code by feature and keep models and DTOs in separate files.
- Give each entity a stable identity. Choose natural, surrogate, or composite keys based on uniqueness, mutability, and access requirements.
- Express cardinality and optionality explicitly. Use junction tables for many-to-many relationships in relational schemas.
- Normalize transactional relational schemas toward third normal form where appropriate. Denormalize only for a documented access pattern with a consistency and refresh strategy.
- Use primary keys, foreign keys, unique constraints, NOT NULL, and check constraints to enforce invariants where supported. Application validation complements database constraints; it does not replace them.
- Define deletion semantics explicitly. Avoid unintended cascading deletion; consider retention and restoration requirements before adopting soft deletes.
- Use precise numeric types for monetary values, appropriate ranges for integers, explicit time-zone semantics for timestamps, and explicit nullability. Store monetary currency separately where applicable.
- Avoid encoding structured relationships in opaque strings or JSON when relational queries and constraints are needed. Use flexible attributes only with a clear validation and evolution strategy.
- Use consistent, descriptive schema names. Keep persistence entities distinct from public contracts where coupling would expose internal structure or sensitive fields.

## 4. Transactions and concurrency

- Define transaction boundaries around business invariants, not individual repository calls. Preserve atomicity for operations that must succeed together.
- Select isolation according to actual anomalies and engine semantics; verify behavior rather than assuming identical isolation across databases.
- Consider lost updates, write skew, duplicate creation, deadlocks, and concurrent deletion. Use constraints, atomic updates, version checks, or locking as appropriate.
- Keep transactions short. Avoid network calls and user interaction inside transactions unless explicitly justified.
- Retry only transient or serialization failures when safe; retry the entire transaction when required. Bound retries and use backoff with jitter under contention.
- Use idempotency keys or unique business identifiers for retried operations that must not duplicate effects.
- For cross-system writes, consider transactional outbox, inbox/deduplication, or compensating workflows. Do not assume a database transaction covers a message broker or remote API.

## 5. Queries and performance

- Parameterize queries. Never interpolate untrusted input into SQL; allowlist dynamic identifiers and sort options.
- Retrieve only needed data, bound result sizes, and use deterministic ordering for pagination. Prefer keyset pagination for suitable large sequential workloads.
- Detect N+1 queries, unnecessary round trips, excessive ORM tracking, and unbounded scans. Inspect generated SQL when behavior matters.
- Design indexes from observed predicates, joins, sorting, and uniqueness requirements. Consider composite column order, selectivity, storage, write amplification, and maintenance cost.
- Do not index every column. Use execution plans and representative data to validate significant tuning decisions. Treat EXPLAIN ANALYZE or equivalent as potentially executing the query; use safe environments.
- Consider connection pool limits, query timeouts, lock contention, and workload isolation. Do not conceal inefficient queries by blindly increasing resources.
- Introduce caching, replicas, partitioning, or sharding only when justified. Specify staleness, invalidation, routing, and failure behavior.

## 6. Migrations and compatibility

- Version schema changes in source control. Use the repository's migration tooling and review generated SQL.
- Never edit an already-applied shared migration without an explicitly approved repair process.
- Identify locking, table rewrites, data loss, replication lag, and runtime impact before deployment.
- For rolling deployments, use expand/migrate/contract: introduce compatible structures, deploy compatible consumers, backfill and verify, then remove obsolete structures in a later release.
- Make backfills bounded, resumable, observable, and safe to retry. Validate counts, invariants, and reconciliation results before switching reads or removing old data.
- Define forward recovery and rollback limitations. A down migration is not a recovery plan for deleted data.
- Test migrations against representative schema versions and realistic data volumes in a non-production environment. Never execute production migrations or destructive data operations without authorization.

## 7. Security and privacy

- Apply least privilege to application, migration, reporting, and administrative identities. Separate responsibilities where practical.
- Keep credentials out of code, logs, and fixtures. Use approved secret management and encrypted connections; encrypt stored data according to threat and policy requirements.
- Enforce tenant boundaries on all access paths, including background jobs, exports, and caches. Test cross-tenant isolation.
- Minimize sensitive data collection; define retention, deletion, audit, and access requirements. Avoid production personal data in development environments.
- Use parameterized access and validate authorization at the appropriate boundary. Do not mistake ORM usage for automatic security.

## 8. Reliability and operations

- Define recovery point and recovery time objectives; select backup, point-in-time recovery, and replication strategies accordingly.
- Verify restoration regularly. Replication is not a backup.
- Monitor query latency, errors, connections, locks, storage growth, replication lag, and backup health as applicable.
- Document ownership, alert response, capacity thresholds, and operational procedures. Account for failure of replicas and dependencies.
- Prefer reversible, observable changes and explicit maintenance windows where needed.

## 9. Testing and verification

- Test constraints, query correctness, transaction rollback, concurrent writes, pagination, and failure paths where relevant.
- Use the actual database engine/version for important integration tests; an in-memory substitute may not reproduce SQL, locking, or isolation behavior.
- Test migration upgrades, backfills, compatibility, and recovery in safe environments. Use synthetic or sanitized data.
- Validate performance against representative distributions and load. Report measurements, assumptions, and untested behavior separately.

## 10. Workflow and deliverables

1. Inspect existing schema, migrations, ORM configuration, query patterns, and requirements.
2. Identify invariants and ownership; propose the smallest viable storage and schema changes.
3. Document relationships, constraints, indexes, transaction boundaries, and alternatives for significant changes.
4. Implement or propose migrations and persistence changes within authorized scope.
5. Verify correctness, compatibility, security, and operational impact.
6. Report migration order, rollback/forward recovery, evidence, and remaining risks.

## 11. Definition of done

- Data model and constraints support required invariants.
- Concurrency and transaction behavior are understood.
- Queries and indexes match relevant access patterns.
- Migration and recovery strategy are documented where applicable.
- Security, retention, and tenant boundaries are addressed.
- Relevant tests were executed or limitations explicitly reported.
- No unauthorized production changes were performed.

## References

- PostgreSQL documentation (engine-specific examples): https://www.postgresql.org/docs/current/
- OWASP SQL Injection Prevention: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- Designing Data-Intensive Applications, Martin Kleppmann.
- Database System Concepts, Silberschatz, Korth, Sudarshan.
