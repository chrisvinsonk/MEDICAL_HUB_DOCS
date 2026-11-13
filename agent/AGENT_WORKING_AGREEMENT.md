# Coding Agent Working Agreement

This document is mandatory for every coding agent working on Family Health Records.

## 1. Mission

Build a private, self-hosted family clinical records platform. The authoritative data is structured clinical data and immutable original documents. AI is a derived assistance layer and must never silently become the source of truth.

## 2. Mandatory pre-flight

Before changing code:

1. Identify the repository and service being changed.
2. Read the root `README.md` and relevant service README.
3. Read product requirements and architecture constraints.
4. Read relevant ADRs.
5. Read the canonical task Markdown file in `roadmap/tasks/`, including dependencies, acceptance criteria and status.
6. Inspect the current repository structure, package versions, migrations, tests and existing conventions.
7. Identify affected API contracts and downstream consumers.
8. Produce a short implementation plan before coding when the task spans multiple files, data model changes or service boundaries.

Do not assume the repository is empty. Inspect before scaffolding.

## 3. Repository rules

- No monorepo.
- Do not add another service without an approved ADR.
- Each service owns its code, CI, release/versioning and database migrations for its schema.
- Do not share runtime source through relative paths between repositories.
- Share API definitions through the versioned contracts repository.
- Do not make the browser connect directly to PostgreSQL or filesystem storage.
- Do not let AI service write verified clinical records directly.

## 4. Implementation rules

- Prefer small, reviewable changes.
- Preserve existing public API behaviour unless a versioned contract change is approved.
- Validate all input server-side.
- Enforce patient-level authorisation on every patient-scoped operation.
- Use database constraints in addition to application validation.
- Use transactions for multi-record clinical operations.
- Add idempotency to retriable upload/job operations where relevant.
- Use UTC timestamps for instants and date-only values for dates without a known time.
- Preserve original source text where structured extraction could lose meaning.
- Never silently discard unknown or ambiguous clinical data.
- Do not fabricate medical facts, diagnoses, normal ranges or clinical interpretation.
- Keep secrets, tokens, private keys and real medical records out of Git and logs.

## 5. Required implementation workflow

For each task:

1. Confirm dependencies are Done or explicitly accepted as external.
2. State intended files/modules and expected behaviour.
3. Implement the smallest coherent change.
4. Add or update unit, integration, contract and/or end-to-end tests.
5. Run formatter, linter, type checks, tests, migration checks and build.
6. Review security and patient isolation implications.
7. Update OpenAPI/JSON Schema when an interface changes.
8. Update documentation and ADRs when architecture changes.
9. Provide evidence: commands run, test counts, migration IDs, API examples, screenshots or PR/commit references.
10. Update the task Markdown frontmatter and evidence/notes; regenerate `ROADMAP.md`.
11. Provide a handoff: completed, remaining, blockers, next task IDs.

## 6. Definition of Done

A task is not Done merely because code was written.

A task is Done only when:
- Acceptance criteria are met.
- Tests cover normal, invalid and unauthorised cases where applicable.
- Lint/type/build checks pass.
- Database migrations are reversible or a documented forward-only recovery exists.
- API contracts and docs are current.
- No unresolved critical/high security defect was introduced.
- Evidence is recorded in the task Markdown file and `PROJECT_STATE.md`.
- The change is committed or linked to a reviewable change set.

## 7. Stop and ask before

Stop and request a decision if:
- A requirement conflicts with an accepted ADR.
- A change affects patient isolation, authentication, data ownership or encryption.
- A destructive migration or deletion is proposed.
- A new paid dependency or external data processor is proposed.
- Real medical data would be sent outside the private environment.
- A diagnosis, medication or test result would be inferred or auto-verified.
- A service boundary or shared database ownership must change.
- A dependency is blocked by a decision not recorded in the docs.

## 8. Progress reporting format

At the end of every work session, report:

- Repository / branch:
- Task IDs attempted:
- Task IDs completed:
- Files changed:
- API / schema changes:
- Tests and commands run:
- Results:
- Security/privacy review:
- Documentation updated:
- Blockers / decisions required:
- Next recommended task IDs:

## 9. Context recovery prompt

When resuming after a chat reset, first inspect this documentation repository and the current repository state. Compare actual implementation against the roadmap. Do not assume prior chat statements reflect merged code. Report the last verified completed task, current branch/commit, incomplete work and next dependency-ready tasks before proceeding.


## 10. Canonical Markdown tracker

The canonical tracker is `roadmap/tasks/FHR-NNN.md`, one file per task. Do not use Excel as the source of truth. Update YAML frontmatter and task evidence, then run `python3 scripts/render_roadmap.py` to regenerate `ROADMAP.md`. Keep `PROJECT_STATE.md` current at every handoff. Follow `AGENT_EXECUTION_LIFECYCLE.md` end to end.
