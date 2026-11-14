# Agent Execution Lifecycle — End-to-End Development Protocol

**Mandatory for every coding agent, every repository and every development session.**  
The agent must follow these steps in order. This is the operational workflow for building Medical Hub without losing context between chats, agents or repositories.

## Lifecycle at a glance

1. Recover project state.
2. Read governing specifications.
3. Select a dependency-ready task.
4. Inspect the target repository and establish baseline.
5. Clarify scope and produce an implementation plan.
6. Check contracts and cross-repository dependencies.
7. Implement the smallest complete change.
8. Test functionality, security and regressions.
9. Review clinical integrity and privacy.
10. Update contracts, documentation and ADRs.
11. Update task status and regenerate roadmap.
12. Commit, report evidence and write handoff.
13. Reconcile milestone gates before advancing.

---

## Step 1 — Recover project state before doing anything

1. Confirm the current date/time only if relevant to the task; do not infer delivery dates.
2. Read `PROJECT_STATE.md`.
3. Run `git status`, inspect current branch and latest commits in `MEDICAL_HUB_DOCS` and the target service repository.
4. Read the latest relevant task files and any in-progress/blocked task notes.
5. Compare reported progress against actual repository state, commits, migrations and tests.
6. Do not trust chat summaries or a task marked Done without evidence in the repository.

**Output:** a short state summary: current milestone, verified completed tasks, in-progress work, blockers, branch/commit and next dependency-ready tasks.

## Step 2 — Read governing specifications

Read in this order:
1. `README.md`
2. `agent/AGENT_WORKING_AGREEMENT.md`
3. `product/PRODUCT_REQUIREMENTS.md`
4. `architecture/SYSTEM_ARCHITECTURE.md`
5. `architecture/SERVICE_BOUNDARIES.md`
6. `architecture/ARCHITECTURAL_CONSTRAINTS.md`
7. Relevant service specification under `services/`
8. Relevant data model section under `data/`
9. `api/API_CONTRACT_STANDARDS.md` and actual contract files in `MEDICAL_HUB_NJ_BE` (contracts consolidated)
10. `security/SECURITY_AND_PRIVACY.md`
11. `testing/QUALITY_AND_ACCEPTANCE_STRATEGY.md` and relevant test scenarios
12. All applicable ADRs referenced by the task.

Do not read every document indiscriminately for every small change; read the mandatory baseline plus all directly relevant specs. If two sources conflict, follow the source-of-truth hierarchy in `README.md` and raise a decision request rather than silently choosing.

## Step 3 — Select one task and verify dependencies

1. Open `ROADMAP.md` for the overview.
2. Open the relevant canonical task file in `roadmap/tasks/`.
3. Confirm status is `ready` or `in_progress` and all dependency task IDs are `done` (or explicitly accepted as external).
4. Confirm task belongs to the correct milestone and repository.
5. Do not start blocked tasks. Do not mark dependencies complete on behalf of another agent without evidence.
6. Prefer one task per agent run. A small tightly coupled set is acceptable only when the task files explicitly define a single work package.

**Output:** selected task ID, dependency verification and bounded goal.

## Step 4 — Inspect the target repository before planning changes

1. Enter the target independent repository named in task frontmatter.
2. Read its README, contribution guide, local agent instructions and architecture notes.
3. Inspect directory structure, package versions, lockfiles, current patterns, environment config and CI.
4. Inspect relevant routes/controllers/services/models/migrations/components.
5. Inspect tests and run the existing baseline test/lint/type/build commands where practical.
6. Inspect current OpenAPI/JSON Schema contracts and generated clients.
7. Identify uncommitted user changes. Never overwrite or discard them.

**Output:** concise baseline report, existing conventions, affected files and any pre-existing failures.

## Step 5 — Produce an implementation plan before coding

For non-trivial work, write a plan in the task file's `Implementation notes` or a work-package note. Include:
- exact behaviour to add/change;
- files/modules expected to change;
- data model and migration impact;
- API/UI impact;
- authorisation and patient-scope impact;
- error/retry/idempotency behaviour;
- test cases;
- documentation/contract changes;
- rollback or recovery concerns.

Keep the plan proportional. For a one-line typo or isolated documentation correction, a brief plan is sufficient.

## Step 6 — Resolve cross-repository contracts first

When work crosses service boundaries:
1. Identify producer and consumer repositories.
2. Update or create the contract in `MEDICAL_HUB_NJ_BE` (contracts consolidated) first.
3. Validate OpenAPI/JSON Schema.
4. Agree compatibility/versioning and error semantics.
5. Implement provider and consumer against the contract.
6. Add contract tests and record compatible contract version.

Never use undocumented endpoint payloads, direct cross-repository source imports, direct browser-to-database access or shared database superuser credentials. Do not add a new service without an approved ADR.

## Step 7 — Implement the smallest complete change

- Stay within the selected task's scope.
- Follow service ownership and architectural constraints.
- Preserve existing conventions unless there is a documented reason to change them.
- Validate all inputs on the server.
- Enforce patient-level access on every patient-scoped operation.
- Use database constraints as well as application validation.
- Use transactions for multi-record clinical changes.
- Make retriable uploads/jobs idempotent where applicable.
- Preserve original documents and source provenance.
- Keep AI-derived content separate from verified clinical records.
- Do not add paid services, external AI APIs or cloud processing without approval.
- Do not introduce unrelated refactors or speculative abstractions.

## Step 8 — Test and verify the change

Run the target repository's documented commands. At minimum, as applicable:
- formatter;
- linter;
- static type checking;
- unit tests;
- integration tests against disposable/test PostgreSQL;
- API contract validation;
- migration up/down or documented recovery test;
- frontend production build;
- end-to-end workflow tests;
- security negative tests.

For patient data, test both allowed and denied access. For documents, test MIME validation, size limits, checksum, immutable versions, upload retries and access-controlled download. For clinical data, test provenance, verification state, dates, units and distinction between unknown and negative states.

Never report a check as passed unless it was actually run. Record skipped checks and why.

## Step 9 — Clinical integrity and privacy review

Before completion, ask:
- Can a user access another patient's data by changing an ID, filter, URL or request body?
- Are search results, counts, autocomplete, timeline and downloads also scoped?
- Is the source of every clinical fact clear?
- Are manual, patient-reported, clinician-documented and AI-proposed facts distinguishable?
- Are unknown, not recorded and explicitly negative states kept distinct?
- Are prescription and confirmed medication use separate?
- Are source dates, units and reference ranges preserved?
- Are original files immutable and stored outside the web root?
- Did logs, errors, telemetry or tests expose medical data or secrets?
- Is a new external processor/dependency involved?

Stop and escalate any unresolved high-risk issue. Do not trade privacy or clinical integrity for convenience.

## Step 10 — Update docs, contracts and ADRs

Before marking Done:
- update OpenAPI/JSON Schema for interface changes;
- update service specifications for changed ownership or behaviour;
- update data model for schema changes;
- add an ADR for material architectural decisions;
- update deployment/runbooks for operational changes;
- update tests and acceptance criteria if requirements were clarified;
- record known limitations and follow-up tasks.

Do not silently change accepted architecture. Propose a change and wait for approval where required.

## Step 11 — Update the task file and regenerate the roadmap

The task Markdown file is the canonical tracker record.

Update YAML frontmatter:
- `status`: `backlog`, `ready`, `in_progress`, `blocked`, `done`, `deferred`;
- `assignee`: agent/person or `unassigned`;
- `updated`: date in `YYYY-MM-DD`;
- `evidence`: concise test/commit/PR references;
- `blockers`: current blocker or empty list.

Update the task body with implementation notes, files changed, test commands/results, security review, decisions and follow-ups. Then run:

```bash
python3 scripts/render_roadmap.py
python3 scripts/render_roadmap.py --check
```

Review the generated `ROADMAP.md` diff. Do not manually edit generated rows in `ROADMAP.md`; edit task files and regenerate it.

## Step 12 — Commit and provide a durable handoff

1. Review `git diff` for accidental secrets, personal health information, generated files and unrelated changes.
2. Run final checks again if needed.
3. Commit changes using a message containing the task ID, e.g. `FHR-024: implement patient profile API`.
4. Record commit SHA/PR reference in the task file and `PROJECT_STATE.md`.
5. Update `PROJECT_STATE.md` with verified milestone, completed/in-progress/blocked tasks, test state, migrations, contract version, deployment/backup status, open decisions and next tasks.
6. Provide the session report using the required format in `agent/AGENT_WORKING_AGREEMENT.md`.

## Step 13 — Milestone gate review

A milestone is not complete merely because its task list appears done. Review `MILESTONES.md` and satisfy every exit criterion with evidence. Update the milestone status only after gate checks pass. Do not start production onboarding or real family data migration before the M7 security, backup and restore gates are met.

## Agent session report template

```text
Repository / branch / commit:
Task IDs attempted:
Task IDs completed (evidence-backed):
Files changed:
API / schema / migration changes:
Tests and commands run:
Results and skipped checks:
Security / patient-isolation review:
Clinical provenance review:
Docs / ADRs / contracts updated:
Tracker and PROJECT_STATE updated:
Blockers / decisions required:
Next dependency-ready task IDs:
```

## Emergency stop conditions

Stop and ask for approval before destructive migrations/deletions, changes to patient access policy, encryption/key handling, external AI/data processors, public exposure, new paid services, new service boundaries or any automated clinical assertion. Preserve current state and document the decision needed.
