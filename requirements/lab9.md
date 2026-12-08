Robotics Fleet Operations Platform — Lab 9
專案位置：`C:\Dev\Demo_Project`
Goal
Implement Health Checks & Failure Detection for the existing ASP.NET Core API and Kafka Receipt Consumer.

The objective is to detect background consumer failures without confusing application process health with dependency availability.
Step 1 — Repository inspection
Read the following files before implementation:
- AGENTS.md
- architecture_v1.1.md
- docs/requirements_v1.0.md
- docs/communication_contract_v1.0.md
- docs/data_model_v1.0.md
- Current C# ReceiptConsumer.cs
- Program.cs
- compose.yaml
- README.md
Run git status and inspect the latest commits.

Confirm whether Lab 8 has been committed. If unrelated or uncommitted changes exist, report them before modifying overlapping files.

Do not modify frozen contracts.
Step 2 — Health endpoints
Implement ASP.NET Core native Health Checks using existing .NET 10 infrastructure.

Proposed endpoints:
- GET /health/live
- GET /health/ready
Expected behavior:

Liveness
- Healthy when the HTTP process can respond.
- Do not check MSSQL or Kafka connectivity.
- Do not report Unhealthy solely because an external dependency is temporarily unavailable.
Readiness
- Verify MSSQL availability using a bounded timeout.
- Include Kafka Receipt Consumer operational state.
- Return HTTP 200 when Healthy and HTTP 503 when Unhealthy.
- Avoid heavy database queries, unbounded blocking, or per-request Kafka Consumer creation.
- Do not assume Kafka connectivity is healthy solely because a consumer task exists.
Use standard ASP.NET Core Health Check abstractions where practical.
Step 3 — Consumer health state
Inspect the existing ReceiptConsumer lifecycle.

Introduce minimal, thread-safe consumer state tracking, for example:
- Starting
- Running
- Faulted
- Stopped
Ensure state transitions reflect actual lifecycle behavior.

A permanently failed consumer must not appear Healthy simply because the HTTP process remains available.

Distinguish a running consumer that has no incoming records from a stalled or failed consumer. Do not treat an idle Kafka topic as a failure.

Do not introduce automatic message skipping, DLQ, or new retry policies.
Step 4 — Docker integration
Review the existing Docker Compose configuration.

If appropriate, add a Docker healthcheck for the API, using a command actually available inside its runtime image.

Do not introduce unnecessary dependencies or new services.

Document that Docker Compose health status does not automatically guarantee application recovery or restart an unhealthy container.
Step 5 — Failure tests
Test the following cases:
1. Normal operation: liveness and readiness return Healthy.
2. MSSQL unavailable: liveness remains Healthy; readiness becomes Unhealthy.
3. MSSQL restored: readiness recovers when the consumer and dependencies are operational.
4. Receipt Consumer fatal failure: readiness reports Unhealthy.
5. HTTP API still responding after Consumer failure: demonstrate that liveness and readiness differ.
6. Idle Kafka topic: no false failure solely because no new messages arrive.
7. Existing Lab 8 message flow still works when the system is healthy.
Use an isolated Compose stack where possible.

If the existing consumer deliberately stops on database failure, do not claim that restoring MSSQL alone restores readiness. Verify whether restarting the API is necessary.

Avoid destructive Docker cleanup and preserve persistent volumes.
Step 6 — Documentation
Update README or the existing runbook with:
- Health endpoint URLs
- Healthy and Unhealthy examples
- HTTP status codes
- Failure injection commands
- Recovery commands
- Liveness vs Readiness explanation
- Known limitations
Do not introduce Prometheus or Kubernetes in this Lab.
Step 7 — Report
Return:
- Modified files
- Health check architecture
- Consumer state lifecycle
- Test commands and actual results
- HTTP status codes for each test
- Recovery evidence
- PASS / FAIL / NOT RUN
- git diff --check
- git status
Do not run git commit or git push.

Stop after implementation and verification for review.