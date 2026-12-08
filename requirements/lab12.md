Lab 12 — SLO & Error Budget
Repository: C:\Dev\Demo_Project

You are implementing Lab 12 for the Robotics Fleet Operations Platform.
Preflight
1. Inspect Git status and the latest commit.
2. Verify that Lab 11 is committed. If it is not committed, stop and report the state without modifying files.
3. Read the existing Prometheus, Grafana, Docker Compose, metrics, and Lab 11 test configuration.
4. Preserve the existing architecture and communication contracts.
5. Do not push or commit automatically.
Goal
Implement a minimal SLO and Error Budget dashboard using existing Prometheus metrics.

Do not introduce new infrastructure or change the business processing flow.
SLI definition
Service: robotics-api

SLI: Prometheus scrape success ratio for the API metrics endpoint.

Metric:

up{job="robotics-api"}

SLO:
- Rolling window: 7 days
- Target: 99%
- Error Budget: 1%
Important limitations:
- This measures metrics scrape reliability, not user-facing API availability.
- Prometheus outages and missing samples must not be silently counted as healthy.
- A newly started environment does not have 7 days of history.
- Do not interpret these measurements as Receipt processing success rate.
Implementation
1. Add a provisioned Grafana dashboard for the API Scrape SLO.
2. Display:
   - Current scrape status
   - Observed 7-day scrape success ratio
   - 99% SLO target
   - Error Budget consumed
   - Error Budget remaining
   - Scrape success history
3. Use PromQL queries against the existing Prometheus datasource.
4. Clearly label the observed sample coverage and the limitations of the measurement.
5. If the API target is missing, the query returns no data, or there is insufficient history, display an appropriate unknown/insufficient-data state instead of silently showing 100%.
6. Do not add unnecessary recording rules, exporters, services, or dependencies.
Verification
Use an isolated Docker Compose project.
1. Confirm existing Lab 8–11 functionality remains intact.
2. Confirm Grafana dashboard provisioning succeeds.
3. Verify all SLO PromQL expressions against Prometheus.
4. Confirm the baseline when API scraping succeeds.
5. Stop the API and verify:
   - up becomes 0
   - Observed SLI decreases
   - Error Budget consumption increases
6. Restart the API and verify:
   - up returns to 1
   - The rolling SLI retains the observed failure history
   - The SLI does not immediately reset to 100%
7. Preserve Docker volumes.
8. Do not alter unrelated running environments.
Documentation
Add a Lab 12 section to README explaining:
- SLI, SLO, and Error Budget
- The exact PromQL formulas
- Why scrape availability is not user-facing availability
- How to manually trigger and verify an SLO degradation
- How to interpret insufficient history
Constraints
- Do not modify frozen architecture or contract documents.
- Do not modify Kafka Receipt business behavior.
- Do not introduce CI/CD workflows or AI-based test auditing.
- Do not automatically commit or push.
- Preserve existing Grafana dashboards.
Final report
Provide:
1. Changed files
2. Implementation summary
3. Manual verification steps
4. Actual test results marked PASS / FAIL / NOT RUN
5. PromQL query outputs
6. Remaining limitations
7. Git status
Do not claim a test passed unless it was actually executed.