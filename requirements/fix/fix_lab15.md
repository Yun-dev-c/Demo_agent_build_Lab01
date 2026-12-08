# Lab 15 — Hosted CI ROS2 Discovery Failure

## Observed failure

GitHub Actions Ubuntu runner successfully completed isolated stack initialization, database migrations, monitoring provisioning, and cleanup.

Lab 14 failed at:

```text
Compose failed: exec -T bridge bash -lc source /opt/ros/jazzy/setup.bash && ros2 topic info /demo/receipts --verbose --no-daemon
```

Source: `tests/lab8-receipts.ps1`, line 29.

Acceptance result: 3 PASS, 1 FAIL, 8 SKIP.

## Investigation

Inspect:

- `Invoke-Compose`
- `Wait-For`
- ROS2 topic discovery checks
- Bridge and Simulator startup
- Docker Compose configuration
- Lab 14 checkpoint reporting

The current ROS2 discovery polling calls `Invoke-Compose`, which throws on any nonzero exit code. This can terminate polling before the retry budget is exhausted.

Treat transient discovery failure as a hypothesis, not a confirmed root cause.

## Required changes

1. Investigate the original ROS2 CLI error.
2. Implement bounded retry behavior specifically for ROS2 discovery probes.
3. Distinguish transient topic unavailability from permanent container, configuration, or CLI failures.
4. Preserve strict failure behavior for other Compose operations.
5. Capture sanitized ROS2 CLI stdout, stderr, exit codes, retry attempts, and elapsed time.
6. On terminal discovery failure, collect relevant Bridge and Simulator container status and sanitized diagnostics before cleanup.
7. Preserve the requirement that both ROS2 topic pairs contain the expected endpoints.
8. Do not skip ROS2 discovery or weaken acceptance assertions.
9. Ensure the workflow still fails when discovery cannot complete.
10. Correct checkpoint attribution so ROS2 discovery failure is not misleadingly reported as an SQL availability failure. Preserve consistency between the required checkpoint list and CI report validation.

## Validation

Test the following scenarios:

- Discovery succeeds immediately.
- Discovery initially fails but succeeds within the retry budget.
- Discovery never succeeds.
- Bridge or Simulator is unavailable.
- Full local Lab 14 acceptance.

Update the existing Lab 15 UAT documentation if verification steps change.

Report actual results, remaining uncertainty, and the minimal changed files.

Do not commit or push automatically. Do not claim hosted CI success without an observed GitHub Actions run.
