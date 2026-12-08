# Lab 16 — System Delivery & Operational Readiness

## Objective

Complete the final documentation and operational handoff for the Robotics Fleet Operations Platform.

This is a documentation and delivery milestone. Do not introduce new application features or infrastructure.

## Current decision

- Lab 15 GitHub Actions execution succeeded on its dedicated branch, as confirmed by the project owner.
- The full CI workflow is expensive to execute in terms of time.
- Keep Lab 15 on its existing branch.
- Do not merge Lab 15 into main.
- Mark mandatory merge-gate validation as DEFERRED, not PASS.
- Do not trigger remote CI unnecessarily.

## Phase 1 — Repository inspection

Before modifying files:

1. Read AGENTS.md, architecture_v1.1.md, robotics_fleet_codex_handoff.md, README.md and existing documentation.
2. Inspect the current Git branch, working tree and repository structure.
3. Identify implemented services, configuration, communication contracts, test scripts and observability components.
4. Identify differences between the approved architecture and actual implementation.
5. Distinguish features available on main from features available only on the Lab 15 branch.
6. Reuse existing documentation and directory conventions.

Do not automatically switch branches, merge, cherry-pick or modify repository history.

## Phase 2 — As-built architecture

Create or update architecture documentation based on actual source code and configuration.

Include:

- System context diagram.
- Component architecture diagram.
- Docker Compose deployment topology.
- Command submission and receipt sequence diagram.
- Kafka topics, consumer groups and ROS2 topics.
- HTTP API and SQL persistence boundaries.
- Metrics, alerts and trace collection.
- Failure propagation and recovery boundaries.
- CI/CD architecture, clearly identifying branch-specific functionality.

Use Mermaid for diagrams.

Do not represent planned components as implemented components.

## Phase 3 — Deployment guide

Create a reproducible deployment guide covering:

- Hardware and software prerequisites.
- Environment configuration and secret handling.
- Docker Compose profiles.
- Database initialization and migrations.
- Kafka topic initialization.
- Service startup order.
- ROS2 discovery readiness.
- API smoke testing.
- Grafana, Prometheus, Alertmanager and Jaeger access.
- Existing acceptance test entry points.
- Safe shutdown and cleanup.

Derive commands from the actual repository.

Separate expected results from observed execution results.

Do not expose credentials or delete existing persistent volumes.

## Phase 4 — Operational runbook

Document troubleshooting procedures for:

1. API unavailable.
2. SQL Server unavailable.
3. Kafka broker unavailable.
4. Kafka consumer lag.
5. ROS2 topic discovery failure.
6. Missing application receipt.
7. Duplicate or unmatched receipt.
8. Malformed receipt.
9. Prometheus scrape failure.
10. Missing telemetry or Jaeger traces.
11. Acceptance test failure.

For each scenario include:

- Symptoms.
- Relevant metrics, logs or traces.
- Diagnostic commands.
- Possible causes.
- Recovery procedure.
- Post-recovery verification.
- Data consistency risks.

Prefer evidence-based troubleshooting over speculative root-cause conclusions.

## Phase 5 — Limitations and technical debt

Document actual limitations and deferred work, including where applicable:

- Single-broker Kafka.
- SQL persistence and Kafka publication consistency.
- Transactional outbox not implemented.
- ROS2 discovery and volatile QoS limitations.
- Trace propagation boundaries.
- In-memory Jaeger storage.
- SLO sample coverage limitations.
- CI execution duration.
- Lab 15 merge-gate validation deferred.
- Kubernetes and GHCR implementation status.
- Production security and high-availability limitations.

Do not implement fixes during this milestone.

Keep Extra Labs as optional future work.

## Phase 6 — Delivery acceptance

Create a Lab 16 human acceptance document.

Include verification of:

- Architecture diagrams against source code.
- Deployment guide accuracy.
- Documented endpoints and communication contracts.
- Successful end-to-end message flow.
- Runbook usability.
- Recovery verification.
- Known limitations.
- Documentation links.
- Separation between implemented and planned functionality.

Use PASS, FAIL, PENDING, BLOCKED and DEFERRED appropriately.

Run lightweight documentation and repository consistency checks.

Do not rerun the full Lab 14 or Lab 15 acceptance suite without explicit approval.

Update README.md and existing progress documentation.

## Constraints

- Documentation-focused changes only.
- No new dependencies.
- No application architecture changes.
- No CI workflow changes.
- No GitHub ruleset changes.
- No remote CI triggers.
- No automatic commit, push or merge.
- No destructive Docker commands.
- Do not fabricate test evidence.

## Final report

Provide:

1. Repository and branch inspected.
2. Files created or modified.
3. Architecture discrepancies identified.
4. Validation commands actually executed.
5. Validation results.
6. Outstanding human acceptance items.
7. Known limitations and deferred work.
8. Recommended Git commit message.

Stop before Git commit and wait for human acceptance.