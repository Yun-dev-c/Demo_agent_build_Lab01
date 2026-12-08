# Local deployment and handoff guide

This guide targets the inspected local `main` at `553b525` and the [as-built architecture](as_built_architecture.md). Commands are derived from the checked-in Compose, Dockerfiles and acceptance scripts. Their expected results are described below. Lab 16 executed documentation checks only. Startup, smoke and recovery commands remain human verification steps.

## Prerequisites

Use an x64 host capable of running the SQL Server Linux image, Docker Engine with Linux containers, Docker Compose supporting `!override` and `!reset`, and PowerShell 7.5+ for acceptance scripts. Windows source storage and Docker Desktop are supported. On Linux, use the checkout's actual path. No host .NET or ROS2 installation is required for the container workflow.

Capacity must cover SQL Server, Kafka, two ROS nodes, .NET builds and the monitoring stack. Eight logical CPUs, 16 GB available RAM and 25 GB free Docker storage are a starting allocation recommendation, not a measured minimum or guarantee. Image pulls and builds can need more storage. Record actual resource use on the delivery host. Required host loopback ports are listed below. Registry, NuGet and ROS/Ubuntu package access is needed on cold builds.

```powershell
Set-Location C:\Dev\Demo_Project
$PSVersionTable.PSVersion
docker version
docker compose version
docker info --format 'OS={{.OSType}} CPUs={{.NCPU}} MemoryBytes={{.MemTotal}}'
```

Expected results are PowerShell 7.5 or later, a reachable Docker daemon and Linux container mode. `docker compose config --quiet` below also checks that Compose can parse the actual configuration. Acceptance uses an override file with the additional YAML tags.

## Configuration and credentials

On first setup, copy the example only if `.env` does not exist, then edit the local file to set `MSSQL_SA_PASSWORD`.

```powershell
if (!(Test-Path .env)) { Copy-Item .env.example .env }
# Edit the local .env before continuing.
docker compose config --quiet
```

The example documents SQL password complexity. Single-quote a `.env` value containing `$`. Keep the existing SQL password when reusing its persistent volume. A new Compose environment value does not rotate the password inside an initialized database. Shell environment variables can override `.env`, so investigate stale local overrides without printing secret values.

Compose supplies the password separately from the tracked connection string to the API and migration tool. The database is `RoboticsFleet` on `mssql,1433`. Keep `.env`, credentials, full rendered Compose configuration and Docker environment inspection out of committed files and shared evidence.

`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT` defaults to `http://jaeger:4318/v1/traces` when unset. Start the monitoring profile to use it. An explicitly empty value in `.env` disables export when monitoring is omitted. The application has no separate configuration file for a host-run database connection in this delivery workflow.

## Initialize and start

Run each stage successfully before proceeding. The selected project defaults to `robotics-fleet`.

```powershell
docker compose up --wait mssql kafka
docker compose run --build --rm migrations
foreach ($topic in @('robot.commands', 'robot.events')) {
    docker compose exec -T kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:29092 --create --if-not-exists --topic $topic --partitions 1 --replication-factor 1
    if ($LASTEXITCODE -ne 0) { throw "Topic initialization failed for $topic" }
}
docker compose --profile lab7 up --build --wait api bridge simulator
docker compose --profile monitoring up --wait jaeger prometheus grafana alertmanager kafka-exporter
docker compose --profile lab7 --profile monitoring ps --all
```

Expected results are healthy SQL/Kafka containers, successful application of `20261110052601_InitialMessages`, both topics present, and all selected containers running. The API and ROS services have no Docker healthcheck, so continue with readiness checks. If a stage fails, preserve its output and use the [runbook](operations_runbook.md). Do not proceed on the basis of container startup alone.

For read-only database verification, enter SQL Server with `docker compose exec mssql sh`, run the following inside that shell, and exit it afterward.

```sh
SQLCMDPASSWORD="$MSSQL_SA_PASSWORD" /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -b -d RoboticsFleet -Q "EXEC sys.sp_help N'dbo.Messages'; SELECT MigrationId, ProductVersion FROM dbo.__EFMigrationsHistory;"
exit
```

Expected application columns are `MessageId`, `Content`, `Status`, `CreatedAt` and nullable `ReceivedAt`, with the approved clustered PK and CHECK constraints. Keep migration rollback commands from the historical Lab 2 section out of a deployment/recovery routine because rollback drops application data.

## Profiles and network addresses

| Profile | Purpose |
|---|---|
| Default | API, SQL Server, Kafka |
| `lab6` | Add the Bridge for command-only experiments |
| `lab7` | Add both Bridge and Simulator for the complete receipt flow |
| `monitoring` | Add Prometheus, Grafana, Alertmanager, Kafka exporter and Jaeger |
| `tools` | Migration tool, normally selected explicitly by `compose run migrations` |

The historical README command that starts `bridge` directly selects that service without also selecting `simulator`. Use `lab7` for the complete demo.

| Interface | Host access | Container network access |
|---|---|---|
| API | `http://127.0.0.1:8080` | `http://api:8080` |
| MSSQL | `127.0.0.1,1433` | `mssql,1433` |
| Kafka | `127.0.0.1:9092` | `kafka:29092` |
| Prometheus | `http://127.0.0.1:9090` | `http://prometheus:9090` |
| Grafana | `http://127.0.0.1:3000` | `http://grafana:3000` |
| Alertmanager | `http://127.0.0.1:9093` | `http://alertmanager:9093` |
| Jaeger UI | `http://127.0.0.1:16686` | `http://jaeger:16686` |
| OTLP traces | Container-internal | `http://jaeger:4318/v1/traces` |
| Kafka exporter | Container-internal | `http://kafka-exporter:9308/metrics` |

Published ports bind to host loopback. ROS2 endpoints communicate through DDS on the shared Compose bridge network. Both services set `ROS_AUTOMATIC_DISCOVERY_RANGE=SUBNET` and otherwise inherit the base ROS environment.

## ROS2 readiness and API smoke test

Before submitting a command, verify both topic pairs. A single unknown-topic result can reflect discovery timing. Record its stderr/exit code and repeat within a bounded manual observation window. Investigate persistent failure rather than assuming a timing problem.

```powershell
docker compose exec -T bridge bash -lc 'source /opt/ros/jazzy/setup.bash && ros2 topic info /demo/commands --verbose --no-daemon'
docker compose exec -T bridge bash -lc 'source /opt/ros/jazzy/setup.bash && ros2 topic info /demo/receipts --verbose --no-daemon'
Invoke-WebRequest http://127.0.0.1:8080/health/live -SkipHttpErrorCheck
Invoke-WebRequest http://127.0.0.1:8080/health/ready -SkipHttpErrorCheck
```

Expected ROS endpoints are Bridge publisher and Simulator subscriber on `/demo/commands`, then Simulator publisher and Bridge subscriber on `/demo/receipts`. Each topic must show both `robotics_fleet_bridge` and `robotics_fleet_simulator`, with String type and the approved QoS. Expected liveness/readiness statuses are 200 with `Healthy`. Kafka group assignment can take a few seconds after startup. Readiness also depends on the SQL connection.

```powershell
$response = Invoke-WebRequest http://127.0.0.1:8080/api/messages -Method Post -ContentType application/json -Body (@{ content = 'Delivery smoke test' } | ConvertTo-Json)
$message = $response.Content | ConvertFrom-Json
$id = $message.messageId
$response.StatusCode
$response.Headers.Location
$record = $null
foreach ($attempt in 1..30) {
    $record = Invoke-RestMethod "http://127.0.0.1:8080/api/messages/$id"
    if ($record.status -eq 'Acknowledged') { break }
    Start-Sleep -Seconds 1
}
if ($record.status -ne 'Acknowledged' -or !$record.receivedAt) { throw 'Receipt was not persisted within the smoke-test window' }
$record | Select-Object messageId, status, createdAt, receivedAt
```

Expected results are POST 201, a matching Location, and GET 200 with the same UUID, Acknowledged and a UTC receipt timestamp. POST writes one new demonstration row and one command. Use a dedicated demo environment for this step. A POST error can leave a Pending row or an uncertain Kafka result, so inspect evidence before repeating it.

## Observability checks

Open Grafana's `robotics-fleet` and `robotics-api-scrape-slo` dashboards. Anonymous access is provisioned as Viewer. Query `up{job="robotics-api"}` and `robotics_receipt_consumer_available` in Prometheus. Use Alertmanager to inspect grouped local alerts. In Jaeger, search for service `robotics-api`.

For a predictable trace lookup on the demo stack, create a fresh W3C context before submitting another smoke command.

```powershell
$traceId = [guid]::NewGuid().ToString('N')
$parentId = [guid]::NewGuid().ToString('N').Substring(0, 16)
Invoke-WebRequest http://127.0.0.1:8080/api/messages -Method Post -ContentType application/json `
    -Body (@{ content = 'Delivery trace test' } | ConvertTo-Json) `
    -Headers @{ traceparent = "00-$traceId-$parentId-01" }
"http://127.0.0.1:16686/trace/$traceId"
```

Allow a few seconds for batched export. Expect one POST server span with SQL insert and Kafka publish children. The observability check creates a second command. Receipt processing and ROS2 have no trace propagation. The SLO dashboard reports provisional observed history until it has sufficient samples for seven days.

## Existing acceptance entry points

These are documented commands for separately approved verification. Lab 16 did not execute them.

| Ref and command | Coverage and operational effect |
|---|---|
| Main `pwsh -NoProfile -File ./tests/lab14-acceptance.ps1` | Full isolated Lab 8–13 suite, twelve checkpoints, including SQL/Kafka failures, alerts, SLO and traces. Multi-minute runtime. Keeps named volumes. |
| Main `pwsh -NoProfile -File ./tests/lab8-receipts.ps1 -CheckTracing` | Underlying full suite used by Lab 14. Optional health/monitoring/alerting/SLO flags are documented in README. |
| Main `pwsh -NoProfile -File ./tests/lab4-http.ps1` | Historical HTTP/SQL/Kafka tests. Its finally block deletes its own generated test volumes. It is outside this handoff's volume-preserving verification procedure. |
| Lab 15 branch `pwsh -NoProfile -File ./tests/ros2-discovery-checks.ps1` | Native CLI capture and simulated discovery/error/reporting tests. File exists only on Lab 15. |
| Lab 15 branch `pwsh -NoProfile -File ./tests/lab14-acceptance.ps1` | Thirteen checkpoints with dedicated bounded ROS discovery, sanitized diagnostics and report/evidence guards. |

Lab 14 owns a unique `fleet-lab8-check-<suffix>` project, overrides public ports dynamically and applies migrations in fresh test volumes. Main's discovery loop can fail immediately on a nonzero CLI probe. Lab 15 improves that behavior and adds a cleanup marker. Keep results associated with their originating ref and project. Lab 15 remains on its dedicated branch. Its workflow and UAT guide can be read without checkout through `git show lab15-ci-integration:.github/workflows/lab15-ci.yml` and `git show lab15-ci-integration:docs/acceptance/lab15-uat.md`.

## Shutdown and operational evidence

Stop only this development project's services using the same project/profile selection used for startup.

```powershell
docker compose --profile lab7 --profile monitoring stop
# When container and network removal is wanted, preserve named volumes.
docker compose --profile lab7 --profile monitoring down
```

Keep named SQL, Kafka, Prometheus, Grafana and Alertmanager volumes. Jaeger traces disappear when its process restarts. Existing volumes are persistence, with backups and restore verification still deferred. Preserve sanitized message IDs, HTTP statuses, timestamps, offsets and relevant failure output before shutdown. Store local evidence under ignored `TestResults`. Follow [Lab 16 human acceptance](acceptance/lab16-uat.md) to record observed results separately from these expected outcomes.
