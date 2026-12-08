# As-built architecture and delivery status

Inspected on 2026-12-07 in `C:\Dev\Demo_Project`. The baseline is local `main` at `553b525`. The working tree was clean before Lab 16 documentation edits. Local `origin/main` points to `75e3214`, so local main is one commit ahead of that tracking reference. These are local Git observations. Remote refs were not refreshed.

The approved [architecture](architecture_v1.1.md), [handoff](robotics_fleet_codex_handoff.md), [requirements](requirements_v1.0.md), [communication contract](communication_contract_v1.0.md) and [data model](data_model_v1.0.md) remain the design record. This document describes source and configuration currently present. It records delivery gaps without changing approved scope.

## System context

```mermaid
flowchart LR
    User[Developer or demo client] -->|HTTP command and status| System[Robotics Fleet local Compose system]
    Operator[Operator] -->|Health probes and logs| System
    System -->|Metrics and traces| Observe[Local observability interfaces]
    Operator -->|Queries| Observe
    Source[Git source] -->|Local container builds| System
```

The demonstrated behavior is simulated message receipt. Navigation, physical robots, PLC integration and fleet scheduling remain outside the scope.

## Components

```mermaid
flowchart LR
    Client[HTTP client] --> API[ASP.NET Core .NET 10 Minimal API]
    API -->|EF Core INSERT and GET| SQL[(MSSQL dbo.Messages)]
    API -->|Produce PING| Commands[(Kafka robot.commands)]
    Commands --> Bridge[Python 3.12 ROS2 Bridge]
    Bridge -->|Publish String /demo/commands| Simulator[ROS2 Jazzy Simulator]
    Simulator -->|Publish String /demo/receipts| Bridge
    Bridge -->|Produce RECEIVED| Events[(Kafka robot.events)]
    Events --> Consumer[C# ReceiptConsumer BackgroundService]
    Consumer -->|Atomic conditional UPDATE| SQL
    Consumer -.->|Hosted in API process| API
    API -->|OTLP HTTP| Jaeger[Jaeger]
    Prom[Prometheus] -->|Scrape /metrics| API
    Prom --> Exporter[Kafka exporter]
    Exporter --> Kafka[Same single Kafka broker]
    Prom --> AM[Alertmanager local receiver]
    Grafana[Grafana] -->|Prometheus datasource| Prom
```

`Program.cs` registers one DI-managed Kafka producer, EF Core DbContext, hosted receipt consumer, native health checks, OpenTelemetry metrics and tracing. The receipt consumer runs inside the API container. The Bridge and Simulator build from the public ROS Jazzy base image using the existing multi-stage Dockerfile. The source has no dependency on the historical local `ros2-zenoh:backup-20261113` image.

## Compose topology

```mermaid
flowchart TB
    Host[Host loopback ports] --> API[api 8080]
    Host --> SQL[mssql 1433]
    Host --> Kafka[kafka host listener 9092]
    Host --> Prom[prometheus 9090]
    Host --> Grafana[grafana 3000]
    Host --> AM[alertmanager 9093]
    Host --> Jaeger[jaeger UI 16686]
    subgraph Network[robotics-fleet_default bridge network]
        API -->|1433| SQL
        API -->|29092| Kafka
        Bridge[bridge] -->|29092| Kafka
        Bridge <-->|ROS2 DDS| Simulator[simulator]
        Migration[migrations one-shot tool] --> SQL
        API -->|4318 OTLP| Jaeger
        Prom -->|8080 metrics| API
        Prom -->|9308| Exporter[kafka-exporter]
        Exporter -->|29092| Kafka
        Grafana --> Prom
        Prom -->|9093| AM
    end
    SQL --> SQLData[(mssql-data)]
    Kafka --> KafkaData[(kafka-data)]
    Prom --> PromData[(prometheus-data)]
    Grafana --> GrafanaData[(grafana-data)]
    AM --> AMData[(alertmanager-data)]
```

All services use the Compose default network. Project naming changes the network and volume prefixes. Kafka's KRaft controller at `kafka:9093` is internal to its container network. Alertmanager independently uses port 9093 in its own container and on host loopback. Jaeger OTLP port 4318 is container-internal. Jaeger storage is in memory.

| Profile | Services selected by the profile |
|---|---|
| Default | `api`, `mssql`, `kafka` |
| `lab6` | `bridge` |
| `lab7` | `bridge`, `simulator` |
| `monitoring` | `prometheus`, `grafana`, `alertmanager`, `kafka-exporter`, `jaeger` |
| `tools` | `migrations` |

SQL and Kafka have Docker healthchecks. The API, Bridge and Simulator currently have no Compose healthcheck. For those services, `up --wait` establishes container startup. [Deployment readiness checks](deployment_guide.md) establish application and ROS graph readiness separately. API readiness covers SQL connectivity and the C# consumer's broker connection/assignment. Bridge and Simulator health require additional evidence.

## Command and receipt sequence

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant SQL as MSSQL
    participant Kafka
    participant Bridge
    participant ROS as ROS2 command topic
    participant Simulator
    participant Worker as C# consumer in API
    Client->>API: POST /api/messages with content
    API->>API: Validate and generate UUID v4
    API->>SQL: INSERT Pending and CreatedAt UTC
    SQL-->>API: Insert committed
    API->>Kafka: robot.commands key=messageId, PING JSON
    Kafka-->>API: Producer delivery confirmed
    API-->>Client: 201, Location and initial Pending record
    Kafka->>Bridge: Command record
    Bridge->>ROS: publish /demo/commands returns locally
    Bridge->>Kafka: Commit command offset after local publish returns
    ROS-->>Simulator: Command delivery through DDS
    Simulator->>Bridge: /demo/receipts with RECEIVED and receivedAt
    Bridge->>Kafka: robot.events with same key and messageId
    Kafka->>Worker: Receipt record
    Worker->>SQL: UPDATE WHERE MessageId matches AND Status=Pending
    SQL-->>Worker: Acknowledged and first receivedAt persisted
    Worker->>Kafka: Commit receipt offset
    Client->>API: GET /api/messages/{messageId}
    API->>SQL: Query matching message
    SQL-->>API: Current state
    API-->>Client: 200 with Acknowledged and receivedAt
```

The asynchronous receipt can race with the POST response. GET reads the database's current state. Kafka producer acknowledgement establishes broker delivery. Bridge offset commit establishes local ROS publisher handoff. The simulator receipt and persisted Acknowledged status establish the end-to-end acceptance outcome.

| Boundary | Actual identifier and behavior |
|---|---|
| HTTP | POST `/api/messages`, GET `/api/messages/{messageId}`. UUID v4 in lowercase D format. API validates nonblank content. |
| `robot.commands` | Key is messageId. JSON contains `messageId`, `type=PING`, `content`, `createdAt` ending in `Z`. Bridge group is `robotics-fleet-bridge`. |
| ROS commands | `/demo/commands`, `example_interfaces/msg/String`, `data` contains command JSON. |
| ROS receipts | `/demo/receipts`, same String type. JSON contains `messageId`, `type=RECEIVED`, `source=ros2-simulator`, `receivedAt` ending in `Z`. |
| `robot.events` | Key is messageId. C# group is `robotics-fleet-receipts`, with auto commit and auto offset store disabled. |
| ROS QoS | Reliable, Volatile, Keep Last, depth 10 on Bridge and Simulator endpoints. Both use `ROS_AUTOMATIC_DISCOVERY_RANGE=SUBNET`. |
| SQL | `dbo.Messages` with application-generated Guid clustered PK, content `nvarchar(max)`, status `tinyint` 0/1, UTC `datetimeoffset(7)` timestamps. EF also maintains its migration-history table. |

MSSQL schema creation uses the checked-in `InitialMessages` migration. Application startup does not apply migrations. The database constraints enforce status/ReceivedAt consistency and UTC offsets. Duplicate receipts retain the first stored timestamp. Unmatched receipts produce a warning and consume the event without inserting a row.

## Observability and recovery boundaries

Prometheus scrapes the API and Kafka exporter every five seconds. The exporter is restricted to `robot.events` and `robotics-fleet-receipts`. Grafana provisions the operations and API Scrape SLO dashboards using datasource UID `robotics-prometheus`. There is no direct Bridge or Simulator metrics exporter.

| Signal | Actual implementation |
|---|---|
| Liveness | `/health/live`, HTTP 200 when the process responds. |
| Readiness | `/health/ready`, HTTP 200/503. SQL connection probe with two-second timeout plus consumer statistics, connection and assignment. Statistics become stale after ten seconds. |
| Receipt metrics | Processed count by acknowledged/duplicate/unmatched, failure count by bounded reason, processing histogram, last-success timestamp, consumer-available gauge. |
| Alerts | Metrics down after 30s, positive receipt lag after 60s, consumer unavailable after 15s, missing consumer/lag telemetry after 60s. Alertmanager groups by `service` into the local receiver. |
| SLO | Observed seven-day `up{job="robotics-api"}` sample success, target 99%, one-percent error budget and sample coverage. Missing data and insufficient history remain visible. |
| Tracing | Service `robotics-api`, source `RoboticsFleet.Api.Commands`, POST server span with `INSERT Messages` and `publish robot.commands` child spans. OTLP HTTP exports to Jaeger. |

SQL and Kafka publication are separate operations. An unconfirmed Kafka result can leave Pending data and still have delivered a command. Receipt database/query, parsing or commit failures halt the C# worker without advancing past the failed record. HTTP can remain live while readiness fails. Restore the dependency and restart the API to resume a halted worker. A malformed record needs an explicit owner-approved repair decision before restart can succeed. The Bridge exits on command handoff/commit failure. Its receipt producer reports publication failures without a durable replay store.

## Branch-specific delivery

```mermaid
flowchart LR
    Main[Local main 553b525] --> Manual[Manual Lab 14 acceptance, 12 checkpoints]
    CI[lab15-ci-integration b1e1b31] --> Events[push, pull_request, workflow_dispatch]
    Events --> Runner[Ubuntu 24.04 hosted acceptance job]
    Runner --> Suite[Lab 14 with 13 checkpoints and ROS2 probe diagnostics]
    Suite --> Artifacts[Reports and bounded evidence, 7-day retention]
    Runner --> Cleanup[Scoped cleanup preserving volumes]
```

Source comparison found no application, Compose or monitoring changes between those refs. Lab 15 adds the workflow, discovery helper/tests, more precise acceptance reporting, cleanup ownership marker and evidence guards. Its hosted run success is confirmed by the project owner in the Lab 16 request. A successful run URL was not supplied or independently observed in this milestone. Mandatory merge-gate validation is **DEFERRED** by owner decision. Lab 15 remains on its dedicated branch.

## Differences from planning documents

| Planning or document statement | Observed delivery status |
|---|---|
| Architecture header says planning only | Historical metadata. Source now implements the local integration and observability stack. The frozen header is retained. |
| CI, GHCR and Kubernetes are planned components and Week 3 requirements | CI acceptance exists only on Lab 15. GHCR publishing, Kubernetes manifests/deployment and deployment automation are absent on both inspected refs. Week 3 delivery is incomplete against that full requirement. |
| Handoff diagram includes Bridge metrics | Current Prometheus configuration scrapes the API and Kafka exporter. Bridge and Simulator diagnostics use logs and ROS CLI. |
| Contract labels several HTTP details proposed | Current routes, validation, status codes and serialization are implemented as described above. The frozen approval labels have not been promoted by this handoff. |
| Reliability details were initially deferred | Later labs implement bounded diagnostics, atomic receipt updates and halt-on-error behavior. Outbox, advanced retry, DLQ and exactly-once remain absent. |

See [deployment](deployment_guide.md), [operations](operations_runbook.md), [limitations](limitations_and_deferred_work.md) and [Lab 16 acceptance](acceptance/lab16-uat.md) for the handoff and remaining decisions.
