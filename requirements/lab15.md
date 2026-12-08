# Lab 15 — CI/CD Integration

## Context

Project: Robotics Fleet Operations Platform

Repository: `C:\Dev\Demo_Project`

Lab 15 integrates the existing Lab 14 automated acceptance workflow into GitHub Actions.

Do not introduce new application features.

## Task 1 — Repository Inspection

Before implementation:

- Read AGENTS.md and existing project instructions if present.
- Inspect README.md, compose.yaml, tests/, and existing GitHub Actions workflows.
- Verify the actual Lab 14 acceptance entry point, parameters, exit-code behavior, prerequisites, and report paths.
- Inspect the existing manual acceptance documentation structure.
- Check whether the acceptance scripts support Linux and PowerShell 7.
- Identify Windows-specific commands, paths, Docker dependencies, resource requirements, and cleanup behavior.

Report blockers instead of assuming compatibility.

## Task 2 — GitHub Actions Workflow

Create `.github/workflows/lab15-ci.yml`, unless an existing workflow should be extended.

Requirements:

- Use a GitHub-hosted Ubuntu runner.
- Support push, pull_request, and workflow_dispatch.
- Use minimal permissions, normally contents: read.
- Check out the repository.
- Verify Docker, Docker Compose, and the required PowerShell version.
- Validate Compose configuration without exposing credentials.
- Provision temporary test-only credentials securely.
- Build and execute the existing Lab 14 acceptance suite.
- Reuse existing test infrastructure instead of duplicating tests.
- Set an explicit job timeout.
- Ensure a required test failure produces a failed workflow.
- Do not suppress required test failures with continue-on-error.
- Do not use pull_request_target to execute untrusted code.

Start with a single acceptance job unless separate jobs provide a clear benefit.

## Task 3 — Evidence and Cleanup

Upload the actual acceptance reports and relevant evidence as GitHub Actions artifacts.

Requirements:

- Attempt artifact collection on both successful and failed runs.
- Preserve failure diagnostics.
- Prevent credentials and sensitive payloads from appearing in artifacts.
- Use a reasonable artifact retention period, such as 7 days.
- Execute cleanup after successful and failed runs where the runner remains available.
- Scope cleanup to resources owned by the CI test.
- Do not introduce destructive global Docker cleanup commands.
- Do not modify the local development environment or its named volumes.

## Task 4 — Failure Propagation

Verify that:

- A successful acceptance run returns exit code 0.
- A failed required test returns a nonzero exit code.
- Missing required prerequisites cannot produce a false PASS.
- Missing required test reports cannot silently produce a successful acceptance result.
- A failed acceptance step causes the required CI check to fail.
- Artifact collection does not overwrite the original failure status.

Provide a controlled, non-destructive negative-test procedure.

Do not introduce a mechanism that bypasses mandatory acceptance checks.

## Task 5 — Human Acceptance Documentation

Generate `docs/acceptance/lab15-uat.md`, or use the existing project acceptance-document location.

Include:

- Prerequisites.
- Exact commands for local verification.
- Instructions for triggering the GitHub Actions workflow.
- Expected workflow steps and results.
- Instructions for downloading and inspecting test artifacts.
- A controlled negative-test procedure.
- Instructions for verifying failure propagation.
- Required Status Check configuration.
- Instructions for verifying that a failed check blocks merging.
- Cleanup and restoration steps.
- Actual result, evidence, and PASS / FAIL / BLOCKED fields.

Leave all human acceptance results pending.

## Task 6 — README

Document:

- CI workflow purpose and triggers.
- Runner prerequisites and resource limitations.
- Acceptance execution.
- Artifact locations.
- Failure behavior.
- Required Status Check configuration.
- Known limitations.

## Constraints

- Do not rewrite application architecture.
- Do not duplicate Lab 14 tests.
- Do not weaken existing acceptance criteria.
- Do not add deployment, GHCR publishing, Kubernetes, or Terraform in this lab.
- Do not modify remote repository settings without explicit approval.
- Do not commit or push automatically.
- Do not claim GitHub Actions execution succeeded unless an actual workflow run was observed.

## Validation

Perform available local validation, including workflow syntax checks and acceptance-script verification.

If GitHub Actions cannot be executed locally, explicitly distinguish local verification from remote CI verification.

## Final Response

Provide:

1. Files created or modified.
2. Workflow architecture.
3. Commands executed.
4. Actual local test results.
5. Linux runner compatibility findings.
6. Remaining blockers or risks.
7. Manual UAT document location.
8. Exact human verification steps.

Stop before commit or push and wait for human review.
