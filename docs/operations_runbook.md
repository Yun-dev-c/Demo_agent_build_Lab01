# Operational runbook

Use the [deployment guide](deployment_guide.md) and [as-built architecture](as_built_architecture.md) as context. Commands below target the default local `robotics-fleet` demonstration project from the checkout root in PowerShell 7.5+. For an isolated acceptance project, use its recorded `-p <project>` and the same `-f compose.yaml -f tests/lab4.compose.yaml` options on every Compose command. Dynamic host ports can be obtained with `compose port api 8080`. Confirm the project before any recovery command.

Capture UTC observation time, selected Git ref, project, message ID, health HTTP codes, relevant logs and Kafka offsets before restarting anything. Logs can contain user data and exception details. Redact content and credentials before sharing. Avoid publishing `.env`, full Compose rendering or container environment dumps. The commands here are procedures for human execution. Lab 16 performed read-only source/document checks.

## 1. API unavailable

- **Symptoms** — Connection refusal, timeout or HTTP 5xx. The metrics-down alert may follow after 30 seconds.
- **Signals** — `/health/live`, `/health/ready`, API logs, Prometheus `up{job="robotics-api"}` and POST server spans if export occurred.
- **Diagnostics** — Run the commands below. A 404 on the root route is expected because only the documented API/health/metrics routes are mapped.

```powershell
docker compose ps --all api
docker compose logs --tail 80 api
Invoke-WebRequest http://127.0.0.1:8080/health/live -SkipHttpErrorCheck -TimeoutSec 5
Invoke-WebRequest http://127.0.0.1:8080/health/ready -SkipHttpErrorCheck -TimeoutSec 5
```

- **Possible causes** — Stopped process, startup configuration error, port conflict or an HTTP dependency failure. A live process can contain a halted receipt worker.
- **Recovery** — Correct the evidenced configuration/dependency issue, then use `docker compose up --build --wait api` for a stopped service or `docker compose restart api` to restart a halted worker after its cause is resolved.
- **Verification** — Require live 200. Require ready 200 after broker assignment/statistics recover. Query an existing message ID. Create a new smoke command only on the demo environment and inspect its receipt.
- **Consistency risk** — In-flight POST may have committed SQL or Kafka before disconnect. Establish its message ID and outcome before another POST.

## 2. SQL Server unavailable

- **Symptoms** — Readiness 503, GET/POST dependency failures, or `Receipt consumer halted` with database-error metrics after a receipt arrives.
- **Signals** — SQL Docker health, API database exceptions, `robotics_receipts_failures_total{reason="database_error"}` and receipt group offsets.
- **Diagnostics** — Inspect the container and compare liveness with readiness. Use the read-only schema query in the deployment guide after connectivity returns.

```powershell
docker compose ps --all mssql api
docker compose logs --tail 80 mssql api
Invoke-WebRequest http://127.0.0.1:8080/health/live -SkipHttpErrorCheck
Invoke-WebRequest http://127.0.0.1:8080/health/ready -SkipHttpErrorCheck
docker compose exec -T kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server kafka:29092 --describe --group robotics-fleet-receipts
```

- **Possible causes** — Stopped SQL container, password mismatch against an existing volume, unavailable database, storage/resource errors or missing migration. The readiness check establishes a connection and does not prove every table exists.
- **Recovery** — Preserve the existing volume and password. Restore SQL with `docker compose up --wait mssql`. Apply the existing migration if the schema is genuinely uninitialized. If logs show a halted C# worker, restart the API after SQL is healthy. An idle running worker may recover readiness with SQL alone.
- **Verification** — During SQL failure, HTTP liveness can remain 200 while readiness is 503. After recovery and any required API restart, require readiness 200, committed offsets advancing to the broker end, lag clearing, and GET retaining the correct receipt timestamp.
- **Consistency risk** — Failed receipt offsets must remain uncommitted. A SQL update that completed before a commit failure can be redelivered and handled as a duplicate. Avoid migration rollback or volume deletion as recovery.

## 3. Kafka broker unavailable

- **Symptoms** — POST 503 after the SQL write, consumer readiness 503, exporter failure, or Bridge errors.
- **Signals** — API producer/consumer logs, Kafka health, Jaeger `publish robot.commands` errors and missing-telemetry alerts.
- **Diagnostics** — Use the internal listener for tools running in containers.

```powershell
docker compose ps --all kafka bridge api
docker compose logs --tail 80 kafka bridge api
docker compose exec -T kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:29092 --list
```

- **Possible causes** — Broker stopped, wrong advertised listener, missing topic/partition metadata or unavailable persistent storage.
- **Recovery** — Restore with `docker compose up --wait kafka`. Inspect worker and Bridge logs. Restart a halted API worker and use `docker compose --profile lab7 up --wait bridge` for an exited Bridge after resolving the cause. A temporary connection loss can recover without restarting a still-running consumer.
- **Verification** — Verify both topics, live/ready states, Bridge activity and receipt group lag. On a fresh demo command, require 201 and eventual Acknowledged.
- **Consistency risk** — SQL-success/Kafka-failure can leave Pending rows. A lost producer acknowledgement leaves publication uncertain. Restoring Kafka does not automatically replay every Pending row.

## 4. Receipt consumer lag

- **Symptoms** — `RoboticsReceiptLagHigh` fires after 60 seconds of positive lag, and query results may remain Pending.
- **Signals** — Group offsets, lag metric, `robotics_receipt_consumer_available`, worker halt logs and readiness. Exporter availability must also be checked.
- **Diagnostics** — Kafka committed offset is the next record to consume. Compare it with log end and any failed offset in API logs.

```powershell
docker compose exec -T kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server kafka:29092 --describe --group robotics-fleet-receipts
docker compose logs --tail 100 api
Invoke-WebRequest http://127.0.0.1:8080/health/ready -SkipHttpErrorCheck
```

- **Possible causes** — Database failure, invalid receipt, commit error, group reassignment or genuine slow processing. Lag alone does not identify the cause.
- **Recovery** — Resolve the evidenced error first. Restart a faulted API consumer only after fixing its dependency or approving the malformed-record disposition. Never reset offsets simply to remove an alert.
- **Verification** — Confirm committed offset advances, lag reaches zero, the matching SQL record is correct and consumer/lag alerts resolve after evaluation.
- **Consistency risk** — Resetting past a failed record can lose receipt updates. A zero lag can also include duplicate and unmatched receipts and cannot alone prove message success.

## 5. ROS2 topic discovery failure

- **Symptoms** — Unknown topic, missing Bridge/Simulator endpoints, or discovery-probe failure before command submission.
- **Signals** — Container status, exact ROS CLI stdout/stderr and exit code, node names/types/QoS, and Bridge/Simulator startup logs.
- **Diagnostics** — Collect both probes and status before restart or cleanup.

```powershell
docker compose --profile lab7 ps --all bridge simulator
docker compose logs --tail 60 bridge simulator
docker compose exec -T bridge bash -lc 'source /opt/ros/jazzy/setup.bash && ros2 topic info /demo/commands --verbose --no-daemon'
$LASTEXITCODE
docker compose exec -T bridge bash -lc 'source /opt/ros/jazzy/setup.bash && ros2 topic info /demo/receipts --verbose --no-daemon'
$LASTEXITCODE
```

- **Possible causes** — A node has not started, a process exited, ROS setup/CLI failure, discovery timing or DDS/network configuration. An unknown topic by itself does not establish the underlying cause. Compare selected ROS domain/discovery/RMW settings without dumping all environment variables.
- **Recovery** — Resolve missing processes or configuration first. Recreate the selected ROS services only if their configuration needs reapplication. Wait for both nodes on both topics before submitting another command. Main's acceptance probe exits on a nonzero CLI result. Lab 15 alone has bounded retries for narrowly recognized discovery outcomes and captures `<project>-ros2-discovery.jsonl` before cleanup.
- **Verification** — Commands topic has Bridge publisher/Simulator subscriber. Receipts topic has Simulator publisher/Bridge subscriber. Confirm String type and Reliable/Volatile/Keep Last/depth 10. A subsequent demonstration command must reach Acknowledged.
- **Consistency risk** — A Bridge command offset may already be committed after local publish while a volatile subscriber missed the command. Restarting a subscriber does not replay that ROS publication.

## 6. Missing application receipt

- **Symptoms** — POST 201 succeeded but the same message stays Pending. API readiness may still be healthy.
- **Signals** — Correlated Bridge, Simulator and API logs, command/receipt topic records and the SQL row. POST tracing covers SQL and Kafka publication only.
- **Diagnostics** — Filter logs by a known message ID. The Kafka command below reads a receipt sample with a separate temporary console consumer. Existing topics may contain many records, so a first-record sample can be unrelated to the ID under investigation.

```powershell
$id = '<messageId from the actual POST response>'
Invoke-RestMethod "http://127.0.0.1:8080/api/messages/$id"
docker compose logs --tail 300 bridge simulator api | Select-String -SimpleMatch $id
docker compose exec -T kafka /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server kafka:29092 --topic robot.events --from-beginning --max-messages 1 --timeout-ms 10000 --property print.key=true
```

- **Possible causes** — Missing ROS endpoint, local publish without subscriber receipt, failed Bridge event publication, or a halted C# consumer. Capture the stage reached rather than assigning a speculative cause.
- **Recovery** — Restore the missing stage using the relevant scenario above. Examine whether a receipt is already waiting on Kafka. Replay or reissue decisions require the owner to consider the uncertain original outcome. A fresh POST creates a fresh UUID.
- **Verification** — Match the original UUID through Kafka key, JSON and GET, then check Acknowledged/receivedAt. On a separate smoke command, validate the complete flow.
- **Consistency risk** — The implementation has no durable ROS receipt replay store, Pending reconciliation job or end-to-end exactly-once guarantee. Some Pending rows can remain unresolved after process recovery.

## 7. Duplicate or unmatched receipt

- **Symptoms** — API logs `Duplicate receipt` or `Unmatched receipt`. These outcomes are processed and committed.
- **Signals** — `robotics_receipts_processed_total` with `outcome="duplicate"` or `outcome="unmatched"`, the first persisted timestamp and Kafka correlation values.
- **Diagnostics** — Query the ID and inspect logs. An unmatched GET should return 404.

```powershell
$id = '<receipt messageId>'
Invoke-WebRequest "http://127.0.0.1:8080/api/messages/$id" -SkipHttpErrorCheck
docker compose logs --tail 150 api | Select-String -SimpleMatch $id
```

- **Possible causes** — Kafka redelivery after offset uncertainty, repeated receipt publication, a foreign/stale test ID or use of a different database/project.
- **Recovery** — A duplicate requires no data rewrite. Investigate unmatched origin/project and retain the warning. Do not create a row to conceal it. Review rising counts with the owner.
- **Verification** — Duplicate keeps the first ReceivedAt. Unmatched stays absent, offset advances and the consumer remains healthy.
- **Consistency risk** — Unmatched receipts are committed and cannot later update a newly created row automatically. Receipt counters include these outcomes and need outcome filtering for interpretation.

## 8. Malformed receipt

- **Symptoms** — The worker halts on parsing/validation, readiness becomes 503 and the HTTP process remains live.
- **Signals** — `robotics_receipts_failures_total{reason="invalid_receipt"}`, failed partition/offset in API logs and positive lag. Required fields include canonical UUID v4 matching the key, `RECEIVED`, exact source and UTC `receivedAt` ending in `Z`.
- **Diagnostics** — Preserve failed-offset evidence and inspect the specific Kafka record using tools that do not join or modify the production receipt group. Treat raw record content as sensitive.

```powershell
docker compose logs --tail 100 api
docker compose exec -T kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server kafka:29092 --describe --group robotics-fleet-receipts
Invoke-WebRequest http://127.0.0.1:8080/health/live -SkipHttpErrorCheck
Invoke-WebRequest http://127.0.0.1:8080/health/ready -SkipHttpErrorCheck
```

- **Possible causes** — Invalid JSON, key/UUID mismatch, wrong type/source, invalid timestamp or an incompatible external producer.
- **Recovery** — Stop the invalid publisher and obtain an owner-approved record-disposition decision. Kafka records are immutable. This delivery has no automated repair, skip or DLQ procedure. A restart alone encounters the same invalid record again.
- **Verification** — After approved remediation and API restart, require successful processing of the affected backlog, appropriate SQL state, ready 200 and alert resolution.
- **Consistency risk** — The consumer deliberately leaves the failed record uncommitted. Manually skipping it would abandon its receipt update and is outside this runbook's authorized recovery commands.

## 9. Prometheus scrape failure

- **Symptoms** — `up{job="robotics-api"}=0`, `RoboticsApiMetricsDown` fires, or the SLO reports failed scrapes.
- **Signals** — Prometheus `/targets`, `/metrics`, direct health endpoints and API logs. An absent series is handled separately by telemetry alerts.
- **Diagnostics** — Compare direct API accessibility with Prometheus target state.

```powershell
Invoke-WebRequest http://127.0.0.1:8080/metrics -TimeoutSec 5
Invoke-WebRequest http://127.0.0.1:8080/health/live -SkipHttpErrorCheck
Invoke-RestMethod 'http://127.0.0.1:9090/api/v1/query?query=up'
docker compose logs --tail 60 prometheus api
```

- **Possible causes** — API stopped, scrape timeout, Prometheus/network/configuration failure or target removal. A scrape failure can occur independently of business processing.
- **Recovery** — Restore the evidenced service/configuration. Start selected monitoring services with the `monitoring` profile. Preserve Prometheus storage so historical samples remain available.
- **Verification** — Require fresh `up=1`, inspect readiness separately, and wait for metrics-down alert resolution. Recorded failed scrapes continue to affect rolling SLO history.
- **Consistency risk** — A telemetry outage hides evidence about processing. It should not trigger automatic command replay. Missing samples reduce coverage and cannot establish successful service operation.

## 10. Missing telemetry or Jaeger traces

- **Symptoms** — Missing metric series, empty Grafana panels, missing lag or an absent POST trace.
- **Signals** — `RoboticsTelemetryMissing` with consumer/lag signal labels, `up{job="kafka-exporter"}`, Grafana datasource, OTLP configuration and Jaeger/API logs.
- **Diagnostics** — Compare actual services and local monitoring endpoints. These requests do not submit commands.

```powershell
docker compose --profile monitoring ps --all
docker compose logs --tail 60 jaeger prometheus grafana kafka-exporter api
Invoke-RestMethod 'http://127.0.0.1:9090/api/v1/query?query=robotics_receipt_consumer_available'
Invoke-RestMethod http://127.0.0.1:16686/api/services
```

- **Possible causes** — Monitoring profile absent, exporter unavailable, group not yet initialized, datasource/provisioning failure, tracing explicitly disabled, unsampled parent context, batching delay or Jaeger restart. The API traces POST submissions only. Receipt processing has no spans in this lab.
- **Recovery** — Restore the relevant existing service. Check the endpoint is `http://jaeger:4318/v1/traces` inside the API container using configuration values without revealing credentials. Recreate the API only if its environment changed. Use the deployment guide's sampled trace smoke request on the demo stack when authorized.
- **Verification** — Require fresh metrics and datasource queries. Use a known TraceId to confirm POST, SQL and Kafka spans in Jaeger. Wait for missing-telemetry alerts to resolve. Alertmanager's local receiver only provides local grouping/UI.
- **Consistency risk** — Jaeger data is ephemeral. Missing traces cannot prove a command failed, and retrying POST to obtain a trace creates another command.

## 11. Acceptance test failure

- **Symptoms** — Nonzero exit, FAIL checkpoint, subsequent SKIP entries, missing reports or a failed Lab 15 workflow.
- **Signals** — Run-specific `summary.json`, `report.md`, referenced alert/SLO/trace evidence and console output. Lab 15 adds ROS2 discovery JSONL and a startup project marker.
- **Diagnostics** — Read the saved result without rerunning expensive suites.

```powershell
Get-Content ./TestResults/lab14/summary.json -Raw
Get-Content ./TestResults/lab14/report.md
git status --short --branch
```

- **Possible causes** — Missing Docker/PowerShell/Compose prerequisites, image/build/network failures, actual application faults, timing or branch-specific test behavior. Main can attribute a discovery failure to the next SQL-health checkpoint. Lab 15 has a dedicated ROS checkpoint and better error/evidence handling.
- **Recovery** — Associate evidence with its run ID, project and Git ref. Preserve the original failure before cleaning up. Restore the evidenced dependency or propose a narrowly scoped test fix for review. Full Lab 14/Lab 15 reruns require explicit approval during Lab 16.
- **Verification** — On an approved rerun, require process exit 0, all expected checkpoints, valid reports and supporting evidence. Main expects twelve checkpoints. Lab 15 expects thirteen. A failed or missing required report must not be reported as acceptance success.
- **Consistency risk** — Shared latest-report paths can refer to an earlier run. Consult the unique run directory. An interrupted main run has no Lab 15 cleanup marker. Inspect only the exact generated project if manual cleanup is needed, preserve volumes and avoid global cleanup. Lab 15 hosted success is owner-confirmed. Mandatory merge-gate validation remains **DEFERRED**.
