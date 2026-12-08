# Robotics Fleet Operations Platform — Lab 10

## Objective

Implement application metrics and an operational dashboard using OpenTelemetry-compatible .NET instrumentation, Prometheus, and Grafana.

Repository: `C:\Dev\Demo_Project`

Scope: observability only. Preserve the existing Kafka → ROS2 → MSSQL message flow.

## Step 1 — Inspect repository

Read:

- `AGENTS.md`
- `architecture_v1.1.md`
- `docs/requirements_v1.0.md`
- `docs/communication_contract_v1.0.md`
- `docs/data_model_v1.0.md`
- `src/RoboticsFleet.Api/Program.cs`
- `src/RoboticsFleet.Api/Messages/ReceiptConsumer.cs`
- `src/RoboticsFleet.Api/Messages/ReceiptConsumerHealth.cs`
- `compose.yaml`
- `README.md`

Run:

- `git status`
- `git log -3 --oneline`
- `git diff --check`

Check whether Lab 9 was committed. Do not overwrite uncommitted changes.

## Step 2 — Application metrics

Use `System.Diagnostics.Metrics` and the OpenTelemetry .NET SDK with a Prometheus-compatible scrape endpoint.

Avoid unnecessary custom metric infrastructure.

Implement these metrics:

### Receipt processing

1. `robotics_receipts_processed_total`

Counter with bounded `outcome` labels:

- acknowledged
- duplicate
- unmatched

2. `robotics_receipts_failures_total`

Counter with bounded `reason` labels, for example:

- invalid_receipt
- database_error
- kafka_commit_error
- unexpected_error

Do not label metrics with exception messages.

3. `robotics_receipt_processing_duration_seconds`

Histogram recording elapsed processing time in seconds.

Document precisely whether the duration includes SQL persistence, Kafka commit, or both. Use monotonic elapsed time.

4. `robotics_consumer_last_success_timestamp_seconds`

Gauge containing the Unix timestamp of the last successfully processed and committed receipt.

Do not update it for failed processing.

### Instrumentation requirements

- Use stable metric names and units.
- Keep label cardinality bounded.
- Never include `messageId`, message content, exception messages, or raw URLs as labels.
- Preserve Lab 8 offset-commit semantics.
- Preserve Lab 9 consumer-health behavior.
- Metrics failures must not cause receipt loss or skipped offsets.

## Step 3 — Prometheus endpoint

Expose:

`GET /metrics`

Use the supported Prometheus exporter for the selected .NET/OpenTelemetry package versions.

Verify the actual exported metric names rather than assuming that .NET instrument names are unchanged.

Do not expose secrets, SQL connection strings, or Kafka credentials.

Ensure `/metrics` is reachable from Prometheus inside the Compose network.

Keep `/health/live` and `/health/ready` unchanged.

## Step 4 — Kafka Consumer Lag

Evaluate the simplest reliable approach to measuring Consumer Group Lag for:

- Topic: `robot.events`
- Group: `robotics-fleet-receipts`

Prefer an established Kafka exporter if it integrates cleanly with the existing Compose stack.

Requirements:

- Use committed consumer offsets and Kafka log-end offsets.
- Do not substitute the application's last processed timestamp.
- Do not confuse the topic's absolute offset with lag.
- Verify actual exporter compatibility with Kafka 4.1.1.
- Avoid creating an additional custom Kafka consumer just for metrics.
- Keep Kafka monitoring credentials and connectivity appropriately scoped.

If a suitable exporter cannot be integrated reliably, report the limitation. Preserve a reproducible CLI-based lag verification instead of inventing metrics.

## Step 5 — Prometheus

Add Prometheus to Docker Compose.

Requirements:

- Scrape the API metrics endpoint.
- Scrape the Kafka exporter if implemented.
- Use Compose service discovery by service name.
- Use a persistent named volume.
- Include a configuration file tracked in Git.
- Keep scrape intervals reasonable for local development.

Verify targets are UP and metrics can be queried through Prometheus.

## Step 6 — Grafana

Add Grafana with provisioned Prometheus datasource and a dashboard stored as JSON in the repository.

Create an operational dashboard containing:

1. Receipt processing rate.
2. Receipt outcomes by type.
3. Receipt processing failures.
4. Receipt processing P95 latency.
5. Consumer last-success age.
6. Kafka Consumer Group Lag, if exporter integration succeeded.
7. API readiness / availability, using an appropriate measurable signal.

Do not represent Prometheus scrape `up` as application readiness. If readiness is shown, implement an actual readiness probe metric or document that this panel is not yet available.

Avoid manually configured dashboards that cannot be recreated from Git.

## Step 7 — Verification

Use an isolated Compose project when possible.

Test:

A. Normal HTTP → Kafka → ROS2 → Kafka → MSSQL → GET flow still passes.

B. `/metrics` exposes expected application metrics.

C. Prometheus successfully scrapes the API.

D. Grafana loads the datasource and dashboard automatically.

E. A new valid receipt increases the acknowledged counter.

F. Duplicate and unmatched receipts increase the correct counters.

G. An invalid receipt or database failure increments the appropriate failure counter without incorrectly committing Kafka offsets.

H. Processing latency Histogram produces usable samples and a P95 query.

I. Kafka Consumer Lag increases when consumption stops while new events arrive and decreases after recovery.

J. Existing Lab 9 liveness and readiness tests still pass.

K. A new Compose deployment can reconstruct monitoring configuration from repository files.

Do not claim PASS for tests not actually executed.

## Step 8 — Documentation

Update README with:

- Monitoring architecture
- Local service URLs and ports
- Metrics catalog
- PromQL queries
- Dashboard provisioning instructions
- Consumer Lag explanation
- Failure injection and recovery instructions
- Known limitations

Do not modify frozen architecture or communication contracts.

## Step 9 — Final report

Return:

- Changed files
- Metrics implementation approach
- Exact exported metric names
- Prometheus scrape results
- Grafana dashboard verification
- Kafka Consumer Lag implementation and evidence
- Lab 8 and Lab 9 regression results
- PASS / FAIL / NOT RUN matrix
- `git diff --check`
- `git status`

Do not run Git Commit or Push.

Do not delete Docker volumes or perform destructive cleanup.

Stop after implementation and verification for review.