# Lab 14 — Automated End-to-End Acceptance & Recovery

## Context

Project: Robotics Fleet Operations Platform

Repository: `C:\Dev\Demo_Project`

Existing stack:
- ASP.NET Core .NET 10 API
- MSSQL / EF Core
- Apache Kafka
- ROS2 Jazzy Bridge
- ROS2 Simulator
- Prometheus / Grafana / Alertmanager
- OpenTelemetry / Jaeger

Labs 1–13 have already implemented the main application, monitoring, and tracing functionality.

## Objective

Implement a repeatable, isolated acceptance test workflow for the complete Robotics Fleet system.

Reuse existing test infrastructure wherever possible. Avoid duplicating the existing Lab 8–13 tests.

## Task 1 — Repository Inspection

Before modifying anything:

1. Inspect `compose.yaml`, `tests/`, and `README.md`.
2. Identify existing acceptance test commands and reusable helper functions.
3. Identify how existing test scripts create and clean up isolated Docker Compose environments.
4. Summarize the implementation plan before making changes.

Do not assume the existing scripts are incorrect.

## Task 2 — Unified Acceptance Entry Point

Create:

`tests/lab14-acceptance.ps1`

Requirements:

- PowerShell 7 compatible.
- Reuse existing test scripts where practical.
- Run acceptance checks for the complete command-to-receipt flow.
- Include existing health, monitoring, alerting, SLO, and tracing checks where supported.
- Avoid destructive operations on the default development environment.
- Preserve existing named volumes and unrelated containers.
- Return exit code 0 only when all required checks pass.
- Return a nonzero exit code on failure.
- Include clear failure diagnostics.

## Task 3 — Failure and Recovery Validation

Verify the existing SQL outage and recovery scenario.

Required checks:

1. The application detects SQL unavailability.
2. Liveness and readiness report the expected states.
3. Receipt processing does not incorrectly commit failed Kafka offsets.
4. The system can resume processing after SQL recovery and the required consumer restart.
5. Final receipt state is consistent.

Reuse the existing fault-injection implementation if it already provides sufficient coverage.

## Task 4 — Evidence and Reporting

Generate machine-readable test results and a human-readable summary.

Suggested outputs:

- `TestResults/lab14/summary.json`
- `TestResults/lab14/report.md`

Include:

- Test name
- PASS / FAIL / SKIP
- Start and end timestamps
- Duration
- Failure diagnostics
- Relevant evidence paths

Ensure generated files do not expose credentials or sensitive payloads.

Keep test outputs out of Git unless the repository already has an established convention for committed evidence.

## Task 5 — Documentation

Update `README.md` with a Lab 14 section explaining:

- Purpose
- Prerequisites
- Execution command
- Acceptance criteria
- Failure recovery behavior
- Evidence locations

## Constraints

- Do not rewrite existing application architecture.
- Do not change the current OpenTelemetry instrumentation.
- Do not introduce new infrastructure dependencies.
- Do not modify production data or remove existing development volumes.
- Do not claim tests passed without executing them.
- Do not commit or push changes automatically.
- Keep changes minimal and reviewable.

## Validation

Execute the implemented acceptance workflow where Docker and other dependencies are available.

If execution is unavailable, report the exact limitation and provide the command for local verification.

## Final Response Format

Provide:

1. Files created or modified
2. Implementation summary
3. Commands executed
4. Actual test results
5. Remaining risks or limitations
6. Exact local verification command

Stop after implementation and verification. Wait for human approval before Git Commit.
