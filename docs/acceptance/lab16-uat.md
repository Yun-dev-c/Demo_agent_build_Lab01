# Lab 16 delivery acceptance

Review date is 2026-12-07. The inspected checkout is local main `553b525`, with local Lab 15 branch `lab15-ci-integration` at `b1e1b31`. Full acceptance suites and remote CI were not run in this documentation milestone. No branches were switched or combined.

## Status and evidence rules

PASS requires evidence for the named check. FAIL records an executed check that missed its expected result. PENDING means a human check is awaiting execution. BLOCKED identifies a concrete prerequisite or access limitation. DEFERRED records an explicit scope decision.

The project owner confirmed a successful Lab 15 hosted run on its dedicated branch in the Lab 16 request. Treat that as owner-provided evidence. Add the successful run URL, commit and retained artifact if available. The previously discussed failing run is not evidence of a later success. Mandatory merge-gate validation is **DEFERRED** by owner decision. Keep Lab 15 on its dedicated branch.

## Human verification procedure

1. Inspect `git status --short --branch`, `git log -1 --oneline`, `git branch -avv` and `git diff main..lab15-ci-integration --stat`. Confirm the expected branch separation. Reading another ref with `git show` does not require a checkout.
2. Review each Mermaid diagram in the [as-built architecture](../as_built_architecture.md) using the repository viewer. Compare service edges, ports, groups, topics and process boundaries with `compose.yaml`, `Program.cs`, `ReceiptConsumer.cs` and the Bridge/Simulator source. Record rendering and source-agreement outcomes separately.
3. Follow the [deployment guide](../deployment_guide.md) on a designated demonstration environment after approving its data-writing smoke steps. Record actual Docker/Compose/PowerShell versions, resource allocation, migrations, topic initialization and service startup outcomes. Do not replace an existing `.env` or password.
4. Record both topic endpoint pairs, live/ready HTTP responses and one actual POST UUID/Location. Poll GET within the documented window and verify Acknowledged plus the first receivedAt. Compare the matching SQL record and receipt key where needed. The [contract](../communication_contract_v1.0.md) and [data model](../data_model_v1.0.md) provide the expected fields.
5. Inspect Grafana, Prometheus, Alertmanager and Jaeger. Distinguish application health, collection availability, consumer state, sample coverage and POST tracing. Capture sanitized screenshots or query results and the TraceId from an approved demo request.
6. Walk through all eleven [runbook scenarios](../operations_runbook.md). Read-only diagnostics can be reviewed directly. Obtain explicit approval before failure injection, consumer restarts or another full Lab 14/Lab 15 run. On an approved SQL outage exercise, record live 200/ready 503, protected Kafka offsets, restored SQL, required API restart, zero lag and consistent final receipt state.
7. Review [limitations and deferred work](../limitations_and_deferred_work.md). Confirm GHCR/Kubernetes absence and the branch-specific CI status are understood. Keep mandatory merge-gate verification DEFERRED. Check all local documentation links and render diagrams before signing off the handoff.

Existing manual acceptance commands and expected twelve/main versus thirteen/Lab 15 checkpoints are in the deployment guide. Do not rerun the expensive suites simply to fill this table. A newly approved run must retain its originating ref, run ID and evidence directory.

## Human acceptance record

| Check | Expected result | Actual result | Evidence | Status |
|---|---|---|---|---|
| System context and component diagrams | Match implemented code and process boundaries | Awaiting human review | Source comparison and rendered diagrams pending | PENDING |
| Compose topology and deployment guide | Accurate services, profiles, ports, storage and startup sequence | Awaiting walkthrough | Host and command output pending | PENDING |
| Communication and SQL model | Routes, payloads, UUID, QoS, groups and DB schema match | Awaiting verification | API/SQL/topic evidence pending | PENDING |
| End-to-end flow | Same messageId reaches Acknowledged with receivedAt | Awaiting approved smoke test | Actual UUID and GET/SQL result pending | PENDING |
| Health and observability | Expected states, dashboards, alerts and POST spans | Awaiting walkthrough | HTTP/query/TraceId evidence pending | PENDING |
| Runbook usability | Eleven scenarios provide usable diagnostic and recovery steps | Awaiting operator review | Review notes pending | PENDING |
| Recovery verification | Protected offsets and consistent state after approved recovery | Awaiting explicit execution approval | Project, offsets and timestamps pending | PENDING |
| Mermaid rendering | All five diagrams render in repository viewer | Awaiting rendering | Viewer screenshots pending | PENDING |
| Local documentation links | Resolve from the current checkout | Awaiting human navigation | Link review pending | PENDING |
| Main/Lab 15 distinction | Main baseline and separate CI branch are clear | Awaiting owner review | Branch refs pending human acknowledgement | PENDING |
| Hosted Lab 15 evidence retention | Successful run associated with its actual ref and artifact | Success confirmed by owner, URL/artifact awaiting recording | Owner statement in Lab 16 request | PENDING |
| Limitations and original requirement gaps | GHCR, Kubernetes and deferred reliability items acknowledged | Awaiting owner review | Delivery decision pending | PENDING |
| Mandatory merge-gate behavior | Owner decision preserves deferral | Explicitly deferred | Lab 16 request | DEFERRED |

## Documentation checks in this milestone

The following checks were executed locally on 2026-12-07. Source inspection and link/configuration checks establish documentation consistency only. Live container availability, deployment, recovery and a new hosted CI result require separate observed evidence. Historical `TestResults` files are local ignored evidence and may be absent in a fresh clone.

| Lightweight check | Observed result | Status |
|---|---|---|
| Python standard-library local-link and fence scan | Six delivery Markdown files, 28 local links, closed code fences | PASS |
| Mermaid structural inventory | Five diagrams with recognized declarations | PASS |
| Runbook completeness scan | Eleven scenarios, each with all seven required operational fields | PASS |
| Compose parsing | Combined tools/lab7/monitoring profiles and acceptance override parsed with `config --quiet` and a temporary placeholder environment value | PASS |
| Existing PowerShell syntax | Main Lab 4, Lab 8 and Lab 14 scripts parsed without execution | PASS |
| Branch source comparison | `src`, `compose.yaml` and `monitoring` have no diff between inspected main/Lab 15 refs | PASS |
| Visual diagram rendering | Awaiting repository-viewer verification | PENDING |

`git diff --check` and documentation-only file scope are checked before handoff. These agent-run checks leave the human acceptance table pending.

## Handoff approval

| Field | Value |
|---|---|
| Reviewer | PENDING |
| Review timestamp | PENDING |
| Accepted documentation commit | PENDING |
| Successful hosted CI run URL and commit | PENDING |
| Sanitized evidence location | PENDING |
| Outstanding blockers | Record after human execution |
| Delivery approval | PENDING |

The owner decides whether the documented local-system delivery is accepted with the listed gaps. A completed documentation milestone does not imply every original Week 3 requirement is complete. Stop before any Git commit, push or merge until human acceptance.
