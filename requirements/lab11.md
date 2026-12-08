Lab 11 — Alerting & Incident Response
Repository: C:\Dev\Demo_Project
1. Preflight
Read AGENTS.md, existing architecture/requirements contracts, compose.yaml, monitoring/prometheus.yml, Grafana dashboard, README and existing acceptance tests.

Check git status, git log -3 --oneline and git diff --check.

Verify whether Lab 10 was committed. If uncommitted changes remain, stop and report them. Do not mix Lab 10 and Lab 11 changes.
2. Prometheus Alert Rules
Implement these alerts:
- RoboticsApiMetricsDown: up{job="robotics-api"} == 0, sustained for 30 seconds.
- RoboticsReceiptLagHigh: consumer group lag above 0 for 60 seconds.
- RoboticsReceiptConsumerUnavailable: detect a faulted or unavailable receipt consumer using an actual consumer-health signal, not merely up.
For the third alert, inspect the existing Lab 9 health state. Add minimal, bounded-cardinality instrumentation only if necessary.

Do not infer readiness from the last-success timestamp or Kafka Lag.

Handle missing time series and unavailable exporters explicitly; avoid reporting healthy merely because a metric disappeared.
3. Alertmanager
Add Alertmanager to the monitoring Compose profile.
- Use pinned image versions.
- Provision configuration from Git.
- Configure grouping and deduplication.
- Provide a local receiver without external credentials.
- Make Alertmanager UI available on host loopback.
- Connect Prometheus alerting to Alertmanager.
- Preserve existing monitoring services and volumes.
4. Incident Runbook
Document for each alert:
- Trigger condition
- Severity
- Likely causes
- Investigation commands
- Recovery procedure
- Verification commands
- Known limitations
Distinguish application failures from Prometheus scrape failures.
5. Isolated Verification
Use a separate Compose project.

Test:

A. Normal operation produces no unexpected firing alerts.

B. API metrics endpoint unavailable causes RoboticsApiMetricsDown to fire after its configured duration.

C. Consumer stops processing while Kafka receives new receipts; lag grows and RoboticsReceiptLagHigh fires.

D. Consumer terminal failure triggers RoboticsReceiptConsumerUnavailable.

E. Recovery resolves alerts after evaluation.

F. Alertmanager receives and groups alerts.

G. Lab 8–10 regression remains valid.

Record raw Prometheus alert state, Alertmanager state, timestamps, Kafka offsets, HTTP status codes, and actual recovery evidence.

Do not mark unexecuted tests PASS.
6. Final Report
Return changed files, alert expressions, routing configuration, incident runbooks, verification matrix, limitations, git diff --check, and git status.

Do not commit, push, or delete Docker volumes.

Stop after implementation and verification.