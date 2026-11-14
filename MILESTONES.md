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
- [x] [FHR-024 — Implement patient profile APIs](roadmap/tasks/FHR-024.md) — DB-backed patient profile/grant APIs with scoping, audit hooks, and integration coverage.
- [x] [FHR-025 — Build family member management UI](roadmap/tasks/FHR-025.md) — responsive management UI integrated with M2 APIs; FE build passed.
- [x] [FHR-026 — Model allergies and medical background](roadmap/tasks/FHR-026.md) — allergy/condition schema and APIs supporting required states/source/verification; tests passed.
- [x] [FHR-027 — Test patient-level access isolation](roadmap/tasks/FHR-027.md) — automated negative isolation tests for implemented patient APIs passed.

**Exit gate (recorded for M2 scope, 2026-11-14):** Acceptance criteria verified at task/integration level in local dev environment (`medical-hub-postgres` on `localhost:55432`; `MEDICAL_HUB_NJ_BE` build/contract/migrate/tests 10/10 pass; `MEDICAL_HUB_RE_FE` build pass). Evidence recorded in `PROJECT_STATE.md` and task files. Full phase E2E/operational production readiness remains contingent on verified M0/M1 platform foundations (auth/session, canonical contracts/CI, deployment/ingress, backup/restore).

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

Task range: FHR-045–FHR-054 (10 tasks). **Tasks:** 9 done, 1 in progress, 0 backlog (workspace/local + remote CI evidence, 2026-11-14). **Exit gate:** pending (re-evaluated; blockers remain).

- [x] [FHR-045 — Define document service boundary and storage contract](roadmap/tasks/FHR-045.md) — separate document service + OpenAPI boundary and canonical `MEDICAL_HUB_API_CONTRACTS` baseline.
- [x] [FHR-046 — Create document-service repository](roadmap/tasks/FHR-046.md) — independent service/repo (pushed), health/docs/config/scripts/tests, CI workflow, deploy scaffolding, backup/restore scripts.
- [x] [FHR-047 — Design document metadata and version schema](roadmap/tasks/FHR-047.md) — migration 006 applied; immutable metadata/versions/links/events schema verified.
- [x] [FHR-048 — Implement filesystem storage adapter](roadmap/tasks/FHR-048.md) — private storage, UUID keys, atomic writes, SHA-256, path safety, cleanup helper.
- [x] [FHR-049 — Implement secure upload/download APIs](roadmap/tasks/FHR-049.md) — multipart/limits/allowlist+signature, filename sanitisation, malware scan integration hooks (deny-eicar/clamscan/clamd/required), audited streaming with safe headers, **HTTP Range (206/416)**, **signed download URLs/tokens**, and **enforceable authz/unauthorised-download-denial mode** (integration-tested). Runtime remains no-auth by directive unless enforcement flags enabled.
- [x] [FHR-050 — Implement document metadata and linking APIs](roadmap/tasks/FHR-050.md) — metadata/link/unassigned APIs with audited events verified.
- [x] [FHR-051 — Build document upload and management UI](roadmap/tasks/FHR-051.md) — drag/drop, multi-file queue/progress/retry, metadata/filters/unassigned inbox/detail/preview/version/link UI; FE build verified.
- [~] [FHR-052 — Implement mobile camera capture and multipage workflow](roadmap/tasks/FHR-052.md) *(in progress — camera-capable inputs, multipage sequencing/reorder/retake, refined heuristic image-quality checks (size/resolution/blur-contrast/brightness), client-side PDF assembly, and upload retry implemented/build+remote-CI verified; **supported mobile-browser HTTPS/device acceptance evidence not captured** — blocker)*.
- [x] [FHR-053 — Implement document versioning and duplicate detection](roadmap/tasks/FHR-053.md) — immutable versions, SHA-256, duplicate warning without discard, retrievable history.
- [x] [FHR-054 — Harden document handling](roadmap/tasks/FHR-054.md) — baseline hardening, malware hook, safe headers/private storage, negative security tests (oversized/malformed/spoofed/malicious/EICAR hook) passing.

**Exit gate (pending, re-evaluated 2026-11-14):** **Remote CI green** for pushed repos: DOCS `43578392083` success, FE `43578395931` success, DOCUMENT_SERVICE `43578395301` success, API_CONTRACTS `43578395075` success, BE `43578949040` success (auth-context fix committed/pushed as `c86981c`). **Local operational smoke (dev, no-auth):** BE `:3333` + doc-service `:3334` healthy; document list 200, upload 201, get 200, download 200 (Accept-Ranges), range 206. Local build/test/contract evidence: doc-service 4/4 integration, BE 14/14, FE build PASS, canonical contracts 9+64 PASS. **Not fully closed** due to: (1) FHR-052 requires **supported mobile-browser HTTPS/device** multipage capture→PDF acceptance evidence (no physical device/HTTPS test environment available), and (2) **target-environment deploy and operational E2E** not executed (no target infra/credentials configured). Owner-directed runtime remains no-auth (`AUTH_DISABLED=true`); enforcement paths implemented/tested.

## M6 — Timeline, Search & User Experience

Task range: FHR-055–FHR-061 (7 tasks). **Tasks:** 6 done, 1 in progress, 0 backlog (local/workspace + remote CI evidence for pushed commits, 2026-11-14). **Exit gate:** pending.

- [x] [FHR-055 — Implement unified patient timeline API](roadmap/tasks/FHR-055.md) — unified patient timeline (clinical events + optional document merge when configured), event-date sorting, missing-date labeling, stable pagination, access-scoped; BE build/contract/tests PASS (17/17), E2E smoke PASS.
- [x] [FHR-056 — Implement metadata and full-text search baseline](roadmap/tasks/FHR-056.md) — scoped metadata/notes search baseline across key entities with grant-aware filtering and optional document metadata merge; tests/build/contract PASS.
- [x] [FHR-057 — Build patient overview dashboard](roadmap/tasks/FHR-057.md) — patient-scoped overview (summary, active cases, allergies, current meds, recent encounters/docs, timeline entry points) with explicit empty states; FE build PASS.
- [x] [FHR-058 — Build unified medical timeline](roadmap/tasks/FHR-058.md) — chronological grouped timeline UI with filters, details/provenance hints, source navigation, missing-date labels, pagination; FE build PASS.
- [x] [FHR-059 — Build case detail workspace](roadmap/tasks/FHR-059.md) — integrated case workspace (overview/notes, specialities/providers, encounter timeline, linked docs/clinical records, history) with empty/context states; FE build PASS.
- [~] [FHR-060 — Conduct end-to-end workflow testing](roadmap/tasks/FHR-060.md) *(in progress — local API workflow E2E smoke PASS 2026-11-14: family/patient→case→encounter→upload→diagnosis/medication/investigation→timeline/search; BE 17/17, FE build PASS. Blocked on FHR-052 mobile HTTPS/device acceptance and target-environment/desktop+mobile critical journey evidence.)*
- [x] [FHR-061 — Usability and accessibility pass](roadmap/tasks/FHR-061.md) — scoped pass (labels/keyboard-operable controls, focus/contrast via theme tokens, responsive layouts, loading/error/empty states, no critical defects observed in reviewed core flows); FE build PASS.

**Exit gate (pending):** M6 implementation substantially complete with local and pushed-commit CI/build/test evidence, but gate not fully closed pending FHR-060 completion (mobile/device HTTPS evidence tied to FHR-052 and target-environment desktop+mobile critical journey/release-blocker triage).

## M7 — Backup, Recovery & Production Hardening

Task range: FHR-062–FHR-069 (8 tasks). **Tasks:** 1 done, 7 in progress, 0 backlog (workspace implementation/scaffolding, local drills/checks, and documentation completed 2026-11-14; target-environment validation pending). **Exit gate:** not met.

- [~] [FHR-062 — Implement PostgreSQL backup automation](roadmap/tasks/FHR-062.md) *(in progress — `MEDICAL_HUB_DEPLOYMENT` backup/restore scripts, compose/env scaffolding, and Restic wrapper added; docker-backed local DB backup/checksum drill and script/compose validation completed. Pending: scheduled runs, encrypted off-host config/execution, and clean-DB restore demonstration in target environment.)*
- [~] [FHR-063 — Implement document backup automation](roadmap/tasks/FHR-063.md) *(in progress — document metadata+storage backup/restore/integrity scripts and Restic wrapper added; local archive+checksum drill completed. Pending: encrypted/versioned off-host automation and target-environment verified restore/checksum validation.)*
- [~] [FHR-064 — Implement coordinated recovery procedure](roadmap/tasks/FHR-064.md) *(in progress — coordinated recovery script and recovery runbook added with ordering/consistency/RPO-RTO guidance; artifact-level local drills verified. Pending: full clean-environment restore reconstructing working app and document references.)*
- [~] [FHR-065 — Perform security review and penetration-style tests](roadmap/tasks/FHR-065.md) *(in progress — security checklist and workspace review report retained with local automated/test and targeted inspection evidence. Pending: enforced-auth target validation, dependency/container scans, and independent/authenticated penetration testing; release cannot be certified "no unresolved critical/high findings" yet.)*
- [~] [FHR-066 — Configure host reliability](roadmap/tasks/FHR-066.md) *(in progress — host reliability guide, launchd/systemd examples, disk/health check scripts, and compose restart/healthcheck policies added. Pending: target-host reboot/recovery and low-disk/service-failure alert validation.)*
- [x] [FHR-067 — Create operational runbooks](roadmap/tasks/FHR-067.md) — operations and recovery runbooks created (start/stop, upgrade, backup/restore, lost device/revoke user/rotate secrets, disk full, DB unavailable, document recovery) with pilot/release templates and script references.
- [~] [FHR-068 — Run family pilot with synthetic then approved records](roadmap/tasks/FHR-068.md) *(in progress — synthetic-first pilot plan/evidence framework prepared. Blocked pending security/backup/restore/reliability gates and target readiness; no approved real-record onboarding before gates pass.)*
- [~] [FHR-069 — MVP release gate and sign-off](roadmap/tasks/FHR-069.md) *(in progress — release sign-off template and consolidated evidence inputs prepared. Blocked: critical gates not passed, no production sign-off/tag/rollback closure.)*

**Exit gate (not met):** M7 implementation artifacts and local validation progressed significantly, but release gates remain open (enforced auth/target security validation, scheduled+encrypted+off-host backups, clean/DR restore evidence, host reliability validation, pilot, and formal sign-off). **No real patient/family records** before access-control, encryption, and restore gates pass.

## M8 — Document Intelligence (Post-MVP)

Task range: FHR-070–FHR-075 (6 tasks).

- [ ] [FHR-070 — Create AI service boundary and data contracts](roadmap/tasks/FHR-070.md)
- [ ] [FHR-071 — Implement OCR pipeline](roadmap/tasks/FHR-071.md)
- [ ] [FHR-072 — Implement document classification suggestions](roadmap/tasks/FHR-072.md)
- [ ] [FHR-073 — Implement structured clinical extraction proposals](roadmap/tasks/FHR-073.md)
- [ ] [FHR-074 — Build human verification UI](roadmap/tasks/FHR-074.md)
- [ ] [FHR-075 — Create processing queue and retry model](roadmap/tasks/FHR-075.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M9 — Conversational RAG

Task range: FHR-076–FHR-081 (6 tasks).

- [ ] [FHR-076 — Define retrieval permissions and safety contract](roadmap/tasks/FHR-076.md)
- [ ] [FHR-077 — Design chunking and embedding pipeline](roadmap/tasks/FHR-077.md)
- [ ] [FHR-078 — Implement hybrid retrieval](roadmap/tasks/FHR-078.md)
- [ ] [FHR-079 — Integrate local LLM runtime](roadmap/tasks/FHR-079.md)
- [ ] [FHR-080 — Build conversational API and UI](roadmap/tasks/FHR-080.md)
- [ ] [FHR-081 — Evaluate clinical RAG quality and safety](roadmap/tasks/FHR-081.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M10 — Advanced Clinical Workflows

Task range: FHR-082–FHR-086 (5 tasks).

- [ ] [FHR-082 — Add appointment management](roadmap/tasks/FHR-082.md)
- [ ] [FHR-083 — Add medication schedule and reminders](roadmap/tasks/FHR-083.md)
- [ ] [FHR-084 — Add lab result trend visualisation](roadmap/tasks/FHR-084.md)
- [ ] [FHR-085 — Add insurance and claims records](roadmap/tasks/FHR-085.md)
- [ ] [FHR-086 — Evaluate FHIR export/import](roadmap/tasks/FHR-086.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

