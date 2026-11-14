# Project State — Medical Hub

> This file is the durable handoff between agents and development sessions. Update it after every work session. Only record verified state.

- **Last updated:** 2026-11-14 (M8/M9 deferred; M10 FHR-083–086 in scope/verified locally; FHR-082 appointments removed from FE/BE/contracts per owner; attribution/unified members/master data/global selectors/animation shipped; FHR-052/FHR-060 remain in progress pending external acceptance)
- **Current milestone:** **M5** 9/10 done, 1 in progress (`FHR-052`, gate pending). **M6** 6/7 done, 1 in progress (`FHR-060`, gate pending). **M7** 8/8 done (local/workspace verification; production/target prerequisites remain). **M8/M9** deferred/skipped (AI OCR/RAG to be built later). **M10** 4/5 done, 1 deferred/removed from scope (`FHR-082` appointments).
- **Overall status:** M0–M1 documented as done (21, exit gates unverified). M2–M4 completed (local/integration-verified). M5 9/10, M6 6/7, M7 8/8, M8 0/6 (deferred), M9 0/6 (deferred), M10 4/5 done + 1 deferred. **69/86 done, 2 in progress, 0 backlog, 15 deferred**.
- **Project directive (owner):** build/run **without authentication** now (`AUTH_DISABLED=true` runtime). Enforcement-capable authz/signed-download/service-validation paths implemented and integration-tested; **enable/integrate real auth/service credentials in target environment before any real records**.
- **Active task IDs:** FHR-052, FHR-060 (external/device-target acceptance pending).
- **Not complete (external prerequisites):** (1) **FHR-052** — supported **physical mobile-browser camera capture over trusted HTTPS** acceptance evidence not executed. (2) **FHR-060** — **mobile HTTPS/device critical journeys** and **target-environment desktop+mobile operational E2E/deployment validation/release-blocker closure** not executed. (3) **Production gates:** enforced auth runtime, scheduled encrypted off-host backups and host-level DR/reboot/alert validation, independent penetration/remediation closure and formal sign-off. **No real patient/family records before gates pass.**
- **Latest documentation baseline:** M5–M10 task docs, milestones, and state reconciled 2026-11-14 (including appointments removal from scope); `ROADMAP.md` regenerated from task frontmatter.
- **Current deployed version:** none recorded/verified (local dev/runtime and deployment scaffolding only)
- **Database migration state (local dev):** Docker `medical-hub-postgres` (`postgres:18-alpine`, `localhost:55432`, `medical_hub`). Applied/recorded: **002–005** (BE), **006** (document service), **006 (M10 clinical, revised)**. `appointments` table dropped from dev DB; M10 migration definition updated to exclude appointments.
- **API contract versions:** BE **`0.7.0-m10-progress` (80 paths, appointments removed)**, document service **`0.2.0-m5-progress` (9 paths)**, canonical contracts synced/validated **PASS** (post-removal validation to be recorded in this session).
- **Evidence/triage:** `MEDICAL_HUB_NJ_BE/deploy/evidence/E2E_FHR052_FHR060_2026-11-14.md`; M10 local smoke/API/UI/build/contract/test evidence recorded in FHR-082–FHR-086 task files.

## Implementation artifacts (recent additions)
- **Attribution:** sidebar/footer show "Kunnankada Tech Inc. 2026" (`MEDICAL_HUB_RE_FE/src/components/layout/SidebarLayout.tsx`).
- **UX refactor:** global family/member `ContextBar` on every screen, unified `Members` module (members treated as patients in workflow), tabbed `Master Data` module (specialities/document categories/tags/facilities/providers), simplified consistent module headers, module-switch animation. Local dev data cleared/reseeded for fresh end-to-end personal testing.
- **M10 (BE, in-scope):** migration `database/migrations/20261114_006_m10_expanded_clinical.sql` (revised, no appointments); models/routes for medication schedules/adherence, insurance policies/claims, lab trends, and FHIR evaluation export; timeline/search integration.
- **M10 (FE, in-scope):** modules `medication-schedules`, `lab-trends`, `insurance`, `interoperability`; nav/API wiring. **Appointments module removed** from FE/BE/contracts (2026-11-14).
- **M10 (contracts/docs):** clinical OpenAPI synced/revised (`0.7.0-m10-progress`, 80 paths, appointments removed); FHIR evaluation mapping/limitations doc `MEDICAL_HUB_API_CONTRACTS/docs/FHIR_EVALUATION_M10.md`.

## Verification evidence (2026-11-14, local/workspace)
- **Automated (historical M10 run before appointments removal):** BE integration **17/17 PASS** (`DB_PORT=55432`), doc-service **4/4 PASS**, BE/FE builds PASS, contracts PASS (84+9), canonical contract validation PASS.
- **M10 API smoke (historical, before removal):** schedules/adherence/lab trends/insurance/FHIR export PASS; appointment create/cancel step later removed with feature (2026-11-14).
- **Post-removal validation (this session):** to be recorded after rebuild/contract validation/integration rerun following appointments removal.
- **Operational smokes:** BE/doc `/health` 200, FE 200; document upload/get/download/range 201/200/206 (earlier in session).
- **FHR-052/FHR-060:** implementation + local/desktop/API/browser verification and synthetic pilot recorded; **device/target acceptance remains pending** (see evidence report/checklists).

## Git / CI (session updates)
- Uncommitted local changes across FE/BE/DOCS/API_CONTRACTS for appointments removal, UX refactor, attribution, and scope/doc reconciliation (to be rebuilt/validated/committed/pushed this session).

## Next recommended actions
1. Rebuild/validate (BE build+contract, canonical contract validation, FE build), rerun relevant integration tests/smokes, and restart services.
2. Commit/push FE, BE, DOCS, API_CONTRACTS with accurate messages and confirm CI green.
3. Execute external prerequisites: FHR-052 physical mobile-browser HTTPS/device acceptance; FHR-060 mobile HTTPS/device and target-environment desktop+mobile operational E2E.
4. Complete production prerequisites (enforced auth, encrypted off-host scheduled backups, host-level DR/reboot/alerts, independent pentest/remediation, formal sign-off) before any real records.
