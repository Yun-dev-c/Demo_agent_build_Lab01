# Limitations and deferred delivery work

This register records the inspected implementation on local main `553b525` and Lab 15 `b1e1b31` on 2026-12-07. It introduces no implementation work. See [as-built architecture](as_built_architecture.md) for source boundaries and [operations](operations_runbook.md) for existing recovery behavior.

| Area | Actual limitation and operational implication | Delivery disposition |
|---|---|---|
| Kafka | One broker/controller in KRaft mode, one partition and replication factor 1 in initialization commands. `acks=all` has only one replica here. Broker or storage failure interrupts the demo. | High availability remains DEFERRED. |
| SQL and Kafka consistency | SQL insert commits before command publication. Failed/uncertain publication can leave Pending while Kafka may contain the command. Repeating POST generates a new ID. | Outbox, Pending reconciliation and advanced retry remain DEFERRED. |
| Receipt processing | Conditional Pending-to-Acknowledged update preserves the first timestamp. SQL/parse/commit failure halts the worker. Restart is explicit after resolving the cause. | Automatic worker recovery, DLQ and malformed-record remediation remain DEFERRED. |
| Delivery guarantees | SQL commit and Kafka offset commit are independent. Bridge local publish and simulator receipt are separate stages. | Exactly-once and complex idempotency remain outside the delivered scope. |
| ROS2 DDS | Subnet discovery depends on the actual container network and runtime. Reliable/Volatile QoS with depth 10 does not supply historical replay for late subscribers. A committed command can lack an application receipt. | DDS diagnosis is required on each environment. A hosted failure's exact cause needs its CLI evidence. |
| Bridge receipt producer | Publication failure is logged, with a bounded flush on shutdown. There is no durable receipt retry queue or reconciliation store. | Durable recovery is DEFERRED. |
| Readiness | SQL connectivity and C# consumer connection/assignment/statistics are checked. Bridge/Simulator availability, complete schema validity and end-to-end receipt success need separate checks. | Operational boundary is documented. |
| Metrics | Prometheus directly scrapes the API and Kafka exporter. Idle last-success timestamps, lag and scrape success measure different conditions. | Direct ROS/Bridge application exporters remain optional future work. |
| Alerts | Alertmanager groups locally with a receiver containing no external delivery integration. Compose health does not automatically restart unhealthy containers. | External escalation and automated remediation remain DEFERRED. |
| Traces | Only POST submission is instrumented. SQL/Kafka operation spans end before asynchronous receipt processing. Payloads and exception messages/stacks are excluded from those application spans. | Cross-service Kafka/ROS2 propagation remains DEFERRED. |
| Jaeger | Trace data is in memory and lost on process restart. | Durable trace storage remains DEFERRED. |
| SLO | Seven-day 99% target uses observed API metrics scrape samples. It measures collection reliability. Gaps reduce coverage, new environments lack seven days, and missing queries/targets need Unknown or Insufficient history. | User-facing and receipt-success SLOs remain optional future work. |
| CI runtime | Full startup, builds, alert hold periods and recovery tests take minutes. Public image/package access, runner RAM/disk and ROS discovery affect reproducibility. | Avoid unapproved full reruns. Hosted capacity is environment-specific. |
| Branch delivery | Lab 15 workflow, discovery retries/tests and enhanced reporting exist only on `lab15-ci-integration`. Main keeps Lab 14's twelve-checkpoint implementation. | Keep Lab 15 on its branch by owner decision. |
| Hosted CI evidence | Owner confirmed Lab 15 succeeded on its dedicated branch. A successful run URL was not independently verified in Lab 16. Older branch UAT cells may still be pending. | Record provenance and retain a run URL/artifact before claiming independently observed evidence. |
| Mandatory merge gate | A successful acceptance job does not establish that required checks were configured or blocked a failing merge. | **DEFERRED** by explicit owner decision. |
| GHCR | No image publication workflow exists on either inspected ref. Images build locally with Compose. | Planned requirement remains unimplemented. |
| Kubernetes | No manifests, cluster deployment or rollout evidence exists on either inspected ref. | Planned requirement remains unimplemented. |
| Security | Development `sa` credentials, trusted local SQL certificate, plaintext internal Kafka/DDS, loopback service UIs, anonymous Grafana Viewer and no application authentication. Logs and command content may contain sensitive data. | Production security review and hardening remain DEFERRED. |
| Persistence | Five services have named volumes, while Jaeger is ephemeral. No backup/restore or disaster-recovery procedure has been validated. | Backups and restore testing remain DEFERRED. |
| Build reproducibility | Several existing base images use moving tags, SQL uses `2022-latest`, and OS packages are installed during build. NuGet/Python package versions are pinned in source. | Further digest/package locking remains optional future work. |

The original Week 3 requirement includes GitHub Actions, GHCR and a selected Kubernetes deployment. The current delivery completes local integration/observability and branch-specific CI acceptance. It does not close every original delivery requirement. The historical planning metadata and partially proposed contract labels are retained in frozen documents.

Extra Labs may explore the deferred items only after an explicit scope decision. They are optional follow-on work and create no new requirement for the current handoff. Current exclusions continue to include PLC, physical hardware, navigation and fleet scheduling.
