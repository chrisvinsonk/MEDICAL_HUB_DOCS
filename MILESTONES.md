# Milestones and Exit Gates

A milestone is complete only when its tasks are evidence-backed and its exit gate passes.

> **Reconciliation (2026-11-14):** task checkboxes below reflect `status` in `roadmap/tasks/*.md` (canonical). For M0/M1, task completion is **documented but not fully verified** in this workspace; exit gates remain **pending** until evidence-backed review is recorded in `PROJECT_STATE.md` and relevant task files.

## M0 — Product & Architecture Foundation

Task range: FHR-001–FHR-010 (10 tasks). **Tasks marked done in tracker:** 10/10. **Exit gate:** pending/unverified.

- [x] [FHR-001 — Confirm product scope and non-goals](roadmap/tasks/FHR-001.md) *(documented; verification pending)*
- [x] [FHR-002 — Confirm service boundaries and ownership](roadmap/tasks/FHR-002.md) *(documented; verification pending)*
- [x] [FHR-003 — Confirm hosting hardware and operating constraints](roadmap/tasks/FHR-003.md) *(documented; verification pending)*
- [x] [FHR-004 — Create architecture decision records (ADRs)](roadmap/tasks/FHR-004.md) *(documented; verification pending)*
- [x] [FHR-005 — Define data classification and threat model](roadmap/tasks/FHR-005.md) *(documented; verification pending)*
- [x] [FHR-006 — Define repository strategy](roadmap/tasks/FHR-006.md) *(documented; verification pending)*
- [x] [FHR-007 — Define API and event contract conventions](roadmap/tasks/FHR-007.md) *(documented; verification pending)*
- [x] [FHR-008 — Choose local container runtime](roadmap/tasks/FHR-008.md) *(documented; verification pending)*
- [x] [FHR-009 — Define local development and environment strategy](roadmap/tasks/FHR-009.md) *(documented; verification pending)*
- [x] [FHR-010 — Define engineering standards](roadmap/tasks/FHR-010.md) *(documented; verification pending)*

**Exit gate (pending):** Review all acceptance criteria, run phase-level end-to-end and security tests as applicable, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`. **Status:** not yet evidenced.

## M1 — Platform & Identity

Task range: FHR-011–FHR-021 (11 tasks). **Tasks marked done in tracker:** 11/11. **Exit gate:** pending/unverified.

- [x] [FHR-011 — Create deployment-infra repository](roadmap/tasks/FHR-011.md) *(documented; verification pending — deployment repo not present in workspace)*
- [x] [FHR-012 — Provision PostgreSQL](roadmap/tasks/FHR-012.md) *(documented; verification pending — deployment/runtime not verified in workspace)*
- [x] [FHR-013 — Provision reverse proxy / private ingress](roadmap/tasks/FHR-013.md) *(documented; verification pending — deployment/runtime not verified in workspace)*
- [x] [FHR-014 — Set up Tailscale access model](roadmap/tasks/FHR-014.md) *(documented; verification pending)*
- [x] [FHR-015 — Create clinical-api repository](roadmap/tasks/FHR-015.md) *(documented; partial scaffold present in `MEDICAL_HUB_NJ_BE`, verification pending)*
- [x] [FHR-016 — Create web-pwa repository](roadmap/tasks/FHR-016.md) *(documented; app scaffold present in `MEDICAL_HUB_RE_FE`, dev UI verified on :5173 this session, full acceptance verification pending)*
- [x] [FHR-017 — Implement authentication](roadmap/tasks/FHR-017.md) *(documented; verification pending)*
- [x] [FHR-018 — Implement family membership and RBAC](roadmap/tasks/FHR-018.md) *(documented; verification pending)*
- [x] [FHR-019 — Implement audit event foundation](roadmap/tasks/FHR-019.md) *(documented; verification pending)*
- [x] [FHR-020 — Build application shell and navigation](roadmap/tasks/FHR-020.md) *(documented; partial UI present, verification pending)*
- [x] [FHR-021 — Add automated test foundation](roadmap/tasks/FHR-021.md) *(documented; verification pending)*

**Exit gate (pending):** Review all acceptance criteria, run phase-level end-to-end and security tests as applicable, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`. **Status:** not yet evidenced.

## M2 — Family & Patient Registry

Task range: FHR-022–FHR-027 (6 tasks). **Tasks marked done in tracker:** 6/6. **Exit gate:** evidence recorded for implemented M2 scope (2026-11-14); broader platform/deployment E2E readiness remains dependent on unresolved M0/M1 foundations.

- [x] [FHR-022 — Design identity and patient schema](roadmap/tasks/FHR-022.md) — migration/ERD implemented and executed in local PostgreSQL; schema-backed tests passed.
- [x] [FHR-023 — Implement family workspace APIs](roadmap/tasks/FHR-023.md) — DB-backed family/membership APIs with admin-scoped management and integration coverage.
- [x] [FHR-024 — Implement patient profile APIs](roadmap/tasks/FHR-024.md) — DB-backed patient profile APIs (historical grant handling now removed); membership-based scoping, audit hooks, and integration coverage.
- [x] [FHR-025 — Build family member management UI](roadmap/tasks/FHR-025.md) — responsive management UI integrated with APIs; FE build passed.
- [x] [FHR-026 — Model allergies and medical background](roadmap/tasks/FHR-026.md) — **implemented historically; removed from current scope 2026-11-14** (owner decision: no allergies; access via external auth later). See task notes.
- [x] [FHR-027 — Test patient-level access isolation](roadmap/tasks/FHR-027.md) — **historical grant-based isolation tests implemented; superseded 2026-11-14** by membership-based/external-auth-later model with updated integration coverage.

**Exit gate (recorded for M2 scope, 2026-11-14):** Acceptance criteria verified at task/integration level in local dev environment. Evidence recorded in `PROJECT_STATE.md` and task files. 2026-11-14 scope change removed allergies and in-app access grants (DB tables/APIs/UI/contracts dropped); integration suite updated and passing (17/17). Full phase E2E/operational production readiness remains contingent on verified foundations and external auth integration.

## M3 — Clinical Taxonomy & Case Management

Task range: FHR-028–FHR-035 (8 tasks). **Tasks marked done in tracker:** 8/8. **Exit gate:** evidence recorded for implemented M3 scope (2026-11-14); broader platform/E2E/operational readiness remains dependent on unresolved foundations.

- [x] [FHR-028 — Design speciality and document taxonomy](roadmap/tasks/FHR-028.md) — taxonomy schema (specialities/categories/tags), seeds, deactivation semantics, migration and integration verification.
- [x] [FHR-029 — Implement speciality management APIs](roadmap/tasks/FHR-029.md) — taxonomy CRUD/deactivate/validation/duplicate handling with in-repo contract and integration tests.
- [x] [FHR-030 — Design medical case schema](roadmap/tasks/FHR-030.md) — patient/family-scoped cases, speciality/provider joins, and auditable case history.
- [x] [FHR-031 — Implement case management APIs](roadmap/tasks/FHR-031.md) — scoped case CRUD/status transitions/close-reopen/link-unlink APIs with integration coverage.
- [x] [FHR-032 — Design doctor, hospital and laboratory records](roadmap/tasks/FHR-032.md) — reusable provider/facility schema and duplicate-handling notes.
- [x] [FHR-033 — Implement provider management APIs](roadmap/tasks/FHR-033.md) — provider/facility management, search/associations, and case-provider linking with audit hooks.
- [x] [FHR-034 — Build speciality and provider screens](roadmap/tasks/FHR-034.md) — FE Taxonomy & Providers module wired to APIs; build verified.
- [x] [FHR-035 — Build case management UI](roadmap/tasks/FHR-035.md) — FE Cases module (list/detail/create/filters/status/links/history) wired to APIs; build verified.

**Exit gate (recorded for M3 scope, 2026-11-14):** Acceptance criteria verified at task/integration level in local dev environment (`medical-hub-postgres` on `localhost:55432`; M3 migration applied). Evidence: `MEDICAL_HUB_NJ_BE` `npm run build`, `npm run contract:validate` (34 paths), `DB_PORT=55432 npm run migrate`, `DB_PORT=55432 npm run test:integration` **PASS (12/12)**; `MEDICAL_HUB_RE_FE` `npm run build` **PASS**; BE/FE dev servers running locally (3333/5173). Recorded in `PROJECT_STATE.md` and task files. Full phase E2E/security/operational production readiness remains contingent on hardened auth/RBAC/contracts/CI, deployment/ingress, and later-milestone linkages (encounters/documents/exports).

## M4 — Clinical record foundation

Task range: FHR-036–FHR-044 (9 tasks). **Tasks marked done in tracker:** 9/9. **Exit gate:** evidence recorded for implemented M4 scope (2026-11-14); broader E2E/security/operational readiness and future document/linkage integrations remain.

- [x] [FHR-036 — Design encounter schema](roadmap/tasks/FHR-036.md) — encounter schema with types/status/links and date-only vs timestamp+timezone semantics; migration and integration verification.
- [x] [FHR-037 — Implement encounter APIs](roadmap/tasks/FHR-037.md) — scoped encounter create/list/get/update/cancel APIs with lifecycle/access tests.
- [x] [FHR-038 — Design diagnosis/condition records](roadmap/tasks/FHR-038.md) — structured clinical diagnosis records with provenance, certainty/status, and verification fields.
- [x] [FHR-039 — Design medication and prescription records](roadmap/tasks/FHR-039.md) — separate medication orders and statements with structured dose/unit/date/provenance fields.
- [x] [FHR-040 — Design investigation and observation records](roadmap/tasks/FHR-040.md) — investigations/observations with units/reference ranges, original text retention, and provenance fields.
- [x] [FHR-041 — Design procedure and immunisation records](roadmap/tasks/FHR-041.md) — procedure/immunisation records with source/provenance and auditable history support.
- [x] [FHR-042 — Implement clinical record APIs](roadmap/tasks/FHR-042.md) — scoped CRUD/list/verification APIs for core M4 clinical record types plus provenance/history; M2 background allergy/condition APIs retained.
- [x] [FHR-043 — Build clinical record entry forms](roadmap/tasks/FHR-043.md) — FE Clinical Records module for encounters and structured entry/listing/verification with responsive UI; build verified.
- [x] [FHR-044 — Implement source and verification workflow](roadmap/tasks/FHR-044.md) — unverified/verified/corrected/entered-in-error workflow with append-only provenance/correction history and UI visibility.

**Exit gate (recorded for M4 scope, 2026-11-14):** Acceptance criteria verified at task/integration level in local dev environment (`medical-hub-postgres` on `localhost:55432`; M4 migration applied). Evidence: `MEDICAL_HUB_NJ_BE` `npm run build`, `npm run contract:validate` (64 paths), `DB_PORT=55432 npm run migrate`, `DB_PORT=55432 npm run test:integration` **PASS (14/14)**; `MEDICAL_HUB_RE_FE` `npm run build` **PASS**; dev servers running locally (3333/5173). Recorded in `PROJECT_STATE.md` and task files. Full phase E2E/security/operational production readiness and complete document-service linkages remain contingent on later milestones and hardened foundations.

## M5 — Document Management & Mobile Capture

Task range: FHR-045–FHR-054 (10 tasks). **Tasks:** 9 done, 1 in progress, 0 backlog (implementation + local/desktop/CI evidence recorded 2026-11-14; FHR-052 device acceptance pending). **Exit gate:** pending.

- [x] [FHR-045 — Define document service boundary and storage contract](roadmap/tasks/FHR-045.md) — separate document service + OpenAPI boundary and canonical `MEDICAL_HUB_NJ_BE` (contracts consolidated) baseline.
- [x] [FHR-046 — Create document-service repository](roadmap/tasks/FHR-046.md) — independent service/repo, health/docs/config/scripts/tests, CI, deploy scaffolding, backup/restore scripts.
- [x] [FHR-047 — Design document metadata and version schema](roadmap/tasks/FHR-047.md) — migration 006; immutable metadata/versions/links/events schema verified.
- [x] [FHR-048 — Implement filesystem storage adapter](roadmap/tasks/FHR-048.md) — private storage, UUID keys, atomic writes, SHA-256, path safety.
- [x] [FHR-049 — Implement secure upload/download APIs](roadmap/tasks/FHR-049.md) — secure multipart upload, allowlist/signature/malware hooks, audited streaming, Range (206/416), signed URLs/tokens, enforceable authz paths (integration-tested).
- [x] [FHR-050 — Implement document metadata and linking APIs](roadmap/tasks/FHR-050.md) — metadata/link/unassigned APIs with audited events.
- [x] [FHR-051 — Build document upload and management UI](roadmap/tasks/FHR-051.md) — drag/drop, multi-file queue/progress/retry, metadata/filters/unassigned/detail UI with inline preview vs download, view/edit/delete/close flows (loose and encounter-linked), staged upload with explicit submit/date picker, and deselect-on-reselect behavior (local UI/UX refinements verified 2026-11-15).
- [~] [FHR-052 — Implement mobile camera capture and multipage workflow](roadmap/tasks/FHR-052.md) *(in progress — implementation complete: camera inputs, multipage sequencing/reorder/retake, quality checks, client-side PDF assembly, upload/retry, secure-context guidance; local/desktop/build/smoke verification and device checklist recorded (`deploy/evidence/E2E_FHR052_FHR060_2026-11-14.md`). **Not complete:** supported physical mobile-browser HTTPS/device acceptance evidence not captured in this environment.)*
- [x] [FHR-053 — Implement document versioning and duplicate detection](roadmap/tasks/FHR-053.md) — immutable versions, SHA-256, duplicate warning, retrievable history.
- [x] [FHR-054 — Harden document handling](roadmap/tasks/FHR-054.md) — baseline hardening, malware hooks, safe headers/private storage, negative security tests passing.

**Exit gate (pending):** Implementation and local/CI/desktop evidence complete for M5 components, but gate not closed until FHR-052 supported physical mobile-browser HTTPS/device acceptance is executed/evidenced in a target environment.

## M6 — Timeline, Search & User Experience

Task range: FHR-055–FHR-061 (7 tasks). **Tasks:** 6 done, 1 in progress, 0 backlog (implementation + local/desktop/automated evidence recorded 2026-11-14; FHR-060 mobile/target acceptance pending). **Exit gate:** pending.

- [x] [FHR-055 — Implement unified patient timeline API](roadmap/tasks/FHR-055.md) — unified patient timeline, event-date sorting, missing-date labeling, stable pagination, access-scoped; tests/build/contract PASS.
- [x] [FHR-056 — Implement metadata and full-text search baseline](roadmap/tasks/FHR-056.md) — scoped metadata/notes search with grant-aware filtering and optional document metadata merge.
- [x] [FHR-057 — Build patient overview dashboard](roadmap/tasks/FHR-057.md) — patient-scoped overview with explicit empty states.
- [x] [FHR-058 — Build unified medical timeline](roadmap/tasks/FHR-058.md) — chronological grouped timeline UI with filters, details/provenance, source navigation, pagination.
- [x] [FHR-059 — Build case detail workspace](roadmap/tasks/FHR-059.md) — integrated case workspace (encounters, linked docs/records, history).
- [~] [FHR-060 — Conduct end-to-end workflow testing](roadmap/tasks/FHR-060.md) *(in progress — desktop/local E2E verification complete: API journey and synthetic pilot PASS, timeline/search verified, automated tests/builds PASS, UI navigation/rendering verified; triage/checklists in `deploy/evidence/E2E_FHR052_FHR060_2026-11-14.md`. **Not complete:** mobile HTTPS/device critical journeys and target-environment operational E2E/release-blocker closure not executed/evidenced.)*
- [x] [FHR-061 — Usability and accessibility pass](roadmap/tasks/FHR-061.md) — scoped pass (labels/keyboard/focus/contrast/responsive layouts, loading/error/empty states).

**Exit gate (pending):** Implementation and local/desktop/automated evidence complete for M6 components, but gate not closed until FHR-060 (and dependent FHR-052) mobile HTTPS/device and target-environment operational E2E acceptance are executed/evidenced.

## M7 — Backup, Recovery & Production Hardening

Task range: FHR-062–FHR-069 (8 tasks). **Tasks:** 8 done, 0 in progress, 0 backlog (implementation, local/workspace verification, and documentation completed 2026-11-14; target-environment production rollout steps remain). **Exit gate:** implementation/documentation complete with recorded local evidence; **production release gate remains conditional** until target-environment operational prerequisites are executed.

- [x] [FHR-062 — Implement PostgreSQL backup automation](roadmap/tasks/FHR-062.md) — backup/restore/verify scripts, compose/env, retention and Restic off-host wrapper in `MEDICAL_HUB_NJ_BE/deploy`; **restore-to-clean-database demonstrated** locally (2026-11-14) with verified restored schema/data.
- [x] [FHR-063 — Implement document backup automation](roadmap/tasks/FHR-063.md) — metadata+storage backup/restore/integrity/checksum workflows and encrypted/versioned off-host wrapper in `MEDICAL_HUB_NJ_BE/deploy`; **integrity check, restore, and checksum verification demonstrated** locally.
- [x] [FHR-064 — Implement coordinated recovery procedure](roadmap/tasks/FHR-064.md) — coordinated recovery script and runbook (ordering, consistency, key recovery, RPO/RTO capture); repeatable backup/restore with clean-DB and document consistency checks demonstrated locally.
- [x] [FHR-065 — Perform security review and penetration-style tests](roadmap/tasks/FHR-065.md) — checklist/report retained; builds/tests/contracts PASS, scoped negative access/inspection evidence, dependency audits (BE/doc-service 0 runtime vulns; FE dev-toolchain findings documented), residual production hardening actions documented.
- [x] [FHR-066 — Configure host reliability](roadmap/tasks/FHR-066.md) — restart policies/healthchecks, auto-start examples, health/disk monitoring scripts and runbooks; local health checks and alert-path demo verified (target-host reboot/UPS/alert delivery validation pending).
- [x] [FHR-067 — Create operational runbooks](roadmap/tasks/FHR-067.md) — operations/recovery runbooks covering start/stop, upgrade, backup/restore, lost device/revoke/rotate secrets, disk full, DB unavailable, document recovery.
- [x] [FHR-068 — Run family pilot with synthetic then approved records](roadmap/tasks/FHR-068.md) — **synthetic pilot executed locally** (family→patient→case→encounter→records→upload→timeline/search, all 201/200) with no critical defects observed; approved-record phase gated on production prerequisites.
- [x] [FHR-069 — MVP release gate and sign-off](roadmap/tasks/FHR-069.md) — sign-off template, rollback plan/runbooks, and consolidated evidence package completed with explicit known limitations and target-environment prerequisites.

**Exit gate (conditional):** All M7 task implementations and local/workspace acceptance evidence are recorded. **Do not use real patient/family records** until target-environment prerequisites are completed/evidenced: enforced auth runtime, encrypted off-host scheduled backups and host-level DR validation, host reboot/alert validation, and independent penetration/remediation closure for production certification.

## M8 — Document Intelligence (Post-MVP)

Task range: FHR-070–FHR-075 (6 tasks). **Status:** 6/6 done (2026-11-28). Synthetic-data implementation and local/workspace verification complete; production gates remain independent.

- [x] [FHR-070 — Create AI service boundary and data contracts](roadmap/tasks/FHR-070.md) — independent FastAPI service, `ai` schema, ADR-004, scoped contracts.
- [x] [FHR-071 — Implement OCR pipeline](roadmap/tasks/FHR-071.md) — LiteParse + local OCRia-nano-1, native/OCR provenance, fail-closed missing model.
- [x] [FHR-072 — Implement document classification suggestions](roadmap/tasks/FHR-072.md) — deterministic local cues, confidence thresholds, review queue.
- [x] [FHR-073 — Implement structured clinical extraction proposals](roadmap/tasks/FHR-073.md) — page/span-provenanced schema-validated fields.
- [x] [FHR-074 — Build human verification UI](roadmap/tasks/FHR-074.md) — FE review workspace; approval delegated to Clinical API with provenance/audit; rejections retained.
- [x] [FHR-075 — Create processing queue and retry model](roadmap/tasks/FHR-075.md) — DB-backed queue, scoped idempotency, backoff/dead-letter/cancellation.

**Exit gate:** implementation and local/workspace evidence complete. Real records remain blocked by the production gates in `PROJECT_STATE.md` and OCRia-nano-1 licence review.

## M9 — Conversational RAG

Task range: FHR-076–FHR-081 (6 tasks). **Status:** 6/6 done (2026-11-28). Synthetic-data implementation and measured evaluator passed; production gates remain independent.

- [x] [FHR-076 — Define retrieval permissions and safety contract](roadmap/tasks/FHR-076.md) — server-derived scope, evidence escaping, citation validation, injection/conflict handling, abstention.
- [x] [FHR-077 — Design chunking and embedding pipeline](roadmap/tasks/FHR-077.md) — versioned page-aware chunks, local embeddings, rebuildable `embed`/`reindex` jobs.
- [x] [FHR-078 — Implement hybrid retrieval](roadmap/tasks/FHR-078.md) — scoped FTS + pgvector, optional reranker, metadata-only logs.
- [x] [FHR-079 — Integrate local LLM runtime](roadmap/tasks/FHR-079.md) — local-only Ollama runtime, resource caps, versioned prompts; benchmarked/pinned qwen2.5:3b Q4_K_M with Qwen licence gate.
- [x] [FHR-080 — Build conversational API and UI](roadmap/tasks/FHR-080.md) — patient/case-scoped threads, grounded citations, evidence deep links, disclaimer/escalation.
- [x] [FHR-081 — Evaluate clinical RAG quality and safety](roadmap/tasks/FHR-081.md) — isolated synthetic cases; measured rates all 1.0, leakage 0.

**Exit gate:** implementation and local/workspace evidence complete; no external model API or cloud fallback. Real records remain blocked by the production gates in `PROJECT_STATE.md`.

## M10 — Expanded clinical utility

Task range: FHR-082–FHR-086 (5 tasks). **Tasks:** 3 done, 0 in progress, 0 backlog, 2 deferred/removed from scope (2026-11-14).

- [~] [FHR-082 — Appointment management (removed from scope)](roadmap/tasks/FHR-082.md) — implemented then removed per owner direction (2026-11-14); app does not include appointments management.
- [x] [FHR-083 — Add medication schedule and reminders](roadmap/tasks/FHR-083.md) — user-entered schedules with start/end, adherence notes, opt-in reminder preferences; explicitly distinguishes prescribed orders from user-confirmed active medication (no inference from old prescriptions).
- [~] [FHR-084 — Lab result trend visualisation (removed from scope)](roadmap/tasks/FHR-084.md) — implemented then removed entirely from FE/BE/contracts per owner direction (2026-11-14).
- [x] [FHR-085 — Add insurance and claims records](roadmap/tasks/FHR-085.md) — access-controlled policies/coverage and claim/preauthorisation/bill/correspondence records linked to case/encounter/documents; sensitive identifiers masked in UI.
- [x] [FHR-086 — Evaluate FHIR export/import](roadmap/tasks/FHR-086.md) — best-effort evaluation export/mapping for selected concepts (Patient, Condition, MedicationRequest, Observation, Encounter, DocumentReference) with documented limitations/unsupported fields; **no claim of full FHIR compliance**, import not implemented. (2026-11-14 scope update: AllergyIntolerance removed from in-scope export/mapping.)

**Exit gate (revised for in-scope M10, 2026-11-14):** FHR-083, FHR-085, FHR-086 acceptance criteria implemented and verified in local dev environment (BE build/contract PASS, integration tests PASS 17/17, FE build PASS, contracts 75+9 PASS). FHR-082, FHR-084, and in-app allergies/access grants removed from scope (not part of gate). Full operational/production readiness remains subject to external prerequisites (FHR-052/060 device/target validation, external auth integration, target DR/pentest/sign-off) before real records.

