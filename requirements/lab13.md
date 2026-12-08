# Lab 13 — Distributed Tracing MVP

Repository: `C:\Dev\Demo_Project`

Project: Robotics Fleet Operations Platform

## Preflight

1. Inspect Git status and the latest commit.
2. Verify Lab 12 was committed. If not, stop without modifying files.
3. Read the current ASP.NET Core API, Kafka producer, Docker Compose, OpenTelemetry, monitoring, and acceptance test implementation.
4. Preserve existing architecture and business contracts.
5. Do not commit or push automatically.

## Goal

Introduce distributed tracing for the ASP.NET Core command submission path using OpenTelemetry and Jaeger.

Scope: HTTP request → SQL persistence → Kafka publish.

Do not attempt full cross-service ROS2 tracing in this lab.

## Implementation

1. Add a Jaeger service to the existing monitoring Compose profile.
2. Configure an OTLP endpoint accessible from the API container.
3. Enable ASP.NET Core automatic HTTP server tracing.
4. Add an application ActivitySource with a stable service name.
5. Add explicit spans around important SQL persistence and Kafka publish boundaries, using the actual existing code structure.
6. Preserve the existing OpenTelemetry Metrics pipeline.
7. Record exceptions and mark failed operations with Error status where appropriate.
8. Do not expose passwords, Kafka payload content, or sensitive data in span attributes.
9. Use existing message identifiers only where necessary; do not introduce high-cardinality Prometheus labels.
10. Avoid duplicate instrumentation or misleading parent-child relationships.

## Verification

Use an isolated Docker Compose project.

1. Confirm Jaeger starts and accepts OTLP traces.
2. Submit a valid HTTP command.
3. Verify an HTTP server span is exported.
4. Verify SQL and Kafka operation spans have the expected trace and parent relationships.
5. Verify the command still reaches Kafka.
6. Inject a controlled failure into a disposable environment.
7. Confirm the failed operation records an appropriate span error.
8. Confirm existing application behavior remains unchanged.
9. Run Lab 8–12 regression tests.
10. Preserve test volumes and avoid unrelated environment modifications.

## Documentation

Add a Lab 13 section to README covering:

- Trace, Span, and Context Propagation
- OpenTelemetry ActivitySource
- OTLP and Jaeger responsibilities
- How to locate a TraceId
- How to inspect failed spans
- Current cross-service tracing limitations

## Constraints

- Do not modify frozen architecture documents.
- Do not change Kafka message contracts.
- Do not change database schemas.
- Do not modify ROS2 simulator behavior.
- Do not introduce unrelated CI/CD features.
- Do not automatically commit or push.

## Final Report

Return:

1. Changed files
2. Tracing architecture
3. Actual TraceId from the isolated test
4. Span hierarchy and durations
5. Evidence that Jaeger received the trace
6. Failure injection results
7. Regression results marked PASS / FAIL / NOT RUN
8. Known limitations
9. Git status

Do not report PASS for tests that were not executed.