# Project State — Medical Hub

> This file is the durable handoff between agents and development sessions. Update it after every work session. Only record verified state.

- **Last updated:** 2026-11-14 (M8/M9 deferred; M10 FHR-083–086 in scope/verified locally; FHR-082 appointments removed; **allergies and in-app access grants removed from scope** — access to be handled by external auth service later; contracts consolidated in BE; attribution/unified members/master data/global selectors/animation shipped; FHR-052/FHR-060 remain in progress pending external acceptance)
- **Current milestone:** **M5** 9/10 done, 1 in progress (`FHR-052`, gate pending). **M6** 6/7 done, 1 in progress (`FHR-060`, gate pending). **M7** 8/8 done (local/workspace verification; production/target prerequisites remain). **M8/M9** deferred/skipped (AI OCR/RAG to be built later). **M10** 3/5 done, 2 deferred/removed from scope (`FHR-082` appointments, `FHR-084` lab trends).
- **Overall status:** M0–M1 documented as done (21, exit gates unverified). M2–M4 completed (local/integration-verified). M5 9/10, M6 6/7, M7 8/8, M8 0/6 (deferred), M9 0/6 (deferred), M10 3/5 done + 2 deferred. **68/86 done, 2 in progress, 0 backlog, 16 deferred**. (2026-11-14 scope changes: allergies/access grants removed; appointments and lab trends modules removed.)
- **Project directive (owner):** build/run **without authentication** now (`AUTH_DISABLED=true` runtime). In-app allergies/access-grant features removed; access control to be integrated via **external auth service later**. **Enable/integrate real auth/service credentials and required production controls in target environment before any real records**.
- **Active task IDs:** FHR-052, FHR-060 (external/device-target acceptance pending).
- **Not complete (external prerequisites):** (1) **FHR-052** — supported **physical mobile-browser camera capture over trusted HTTPS** acceptance evidence not executed. (2) **FHR-060** — **mobile HTTPS/device critical journeys** and **target-environment desktop+mobile operational E2E/deployment validation/release-blocker closure** not executed. (3) **Production gates:** enforced auth runtime, scheduled encrypted off-host backups and host-level DR/reboot/alert validation, independent penetration/remediation closure and formal sign-off. **No real patient/family records before gates pass.**
- **Latest documentation baseline:** M5–M10 task docs, milestones, and state reconciled 2026-11-14 (appointments/allergies/access removed from scope, contracts consolidated in BE); `ROADMAP.md` regenerated from task frontmatter.
- **Current deployed version:** none recorded/verified (local dev/runtime and deployment scaffolding only)
- **Database migration state (local dev):** Docker `medical-hub-postgres` (`postgres:18-alpine`, `localhost:55432`, `medical_hub`). Applied/recorded: **002–005** (BE), **006** (document service), **006 (M10 clinical, revised)**, **011 remove allergies/access grants** (new). `appointments`, `patient_access_grants`, `patient_allergies`, and `patient_conditions` dropped from dev DB.
- **API contract versions:** BE **`0.7.0-m10-progress` (75 paths, appointments/allergies/access-grants/lab-trends removed)**, document service **`0.2.0-m5-progress` (9 paths)**, canonical contracts in `MEDICAL_HUB_NJ_BE/contracts` validated **PASS** (159 paths across 3 files, 2026-11-14).
- **Evidence/triage:** `MEDICAL_HUB_NJ_BE/deploy/evidence/E2E_FHR052_FHR060_2026-11-14.md`; M10 local smoke/API/UI/build/contract/test evidence recorded in FHR-082–FHR-086 task files.

## Implementation artifacts (recent additions)
- **Attribution:** sidebar/footer show "Kunnankada Tech Inc. 2026" (`MEDICAL_HUB_RE_FE/src/components/layout/SidebarLayout.tsx`).
- **UX refactor:** sidebar-top Context (family/member/case), flow-ordered nav, unified `Members`, tabbed `Master Data`, encounter+document upload in one flow, Documents for loose/unlinked docs, rich member-wise Dashboard with export; module-switch animation. FHIR/Export integrated into Dashboard. Patient-tethered Timeline and Medication Schedules are accessible as tiles from the selected member’s profile in the Members module only (open as separate screens). Local dev data managed for testing (integration tests repopulate DB).
- **Scope removals (2026-11-14):** appointments removed (FHR-082); lab trends removed (FHR-084); **allergies and in-app access grants removed entirely** (APIs/UI/models/contracts/DB tables), access to be handled by external auth service later.
- **M10 (BE, in-scope):** migration `database/migrations/20261114_006_m10_expanded_clinical.sql` (revised, no appointments); models/routes for medication schedules/adherence, insurance policies/claims, and FHIR evaluation export (no AllergyIntolerance); timeline/search integration.
- **M10 (FE, in-scope):** modules `medication-schedules`, `insurance`; export/evaluation surfaced in Dashboard. **Appointments, Lab Trends, and Allergies & Access modules removed**.
- **Contracts/docs:** clinical OpenAPI synced/revised (`0.7.0-m10-progress`, 75 paths) consolidated in `MEDICAL_HUB_NJ_BE/contracts`; FHIR evaluation mapping/limitations doc updated (`MEDICAL_HUB_NJ_BE/docs/FHIR_EVALUATION_M10.md`). Migration `20261114_011_remove_allergies_access_grants.sql` added.

## Verification evidence (2026-11-14, local/workspace)
- **Automated (latest, this session):** after lab trends removal — BE `npm run build` (syntax) **PASS**, `npm run contract:validate` **PASS** (75+9, 159 paths), BE integration **17/17 PASS** (`DB_PORT=55432`); FE `npm run build` **PASS**.
- **Contracts:** canonical contracts in `MEDICAL_HUB_NJ_BE/contracts` (`clinical-api.openapi.json`, `openapi.json` 75 paths; `document-service.openapi.json` 9 paths) validated PASS.
- **Operational sanity:** BE `/health` 200 on `127.0.0.1:3333` (`AUTH_DISABLED=true`); basic list endpoints respond. Document-service not present/restarted in this workspace session.
- **Historical:** earlier M10 runs (pre-removal) and doc-service smokes recorded in prior session notes/task evidence; integration tests repopulate dev DB.
- **FHR-052/FHR-060:** implementation + local/desktop/API/browser verification and synthetic pilot recorded; **device/target acceptance remains pending** (see evidence report/checklists).

## Git / CI (session updates)
- Uncommitted local changes across FE/BE/DOCS/API_CONTRACTS for appointments removal, UX refactor, attribution, and scope/doc reconciliation (to be rebuilt/validated/committed/pushed this session).

## Next recommended actions
1. Commit/push `MEDICAL_HUB_NJ_BE`, `MEDICAL_HUB_RE_FE`, `MEDICAL_HUB_DOCS` with accurate messages and confirm CI green (contracts consolidated in BE; verify/remove any separate `MEDICAL_HUB_API_CONTRACTS` workflow as applicable).
2. Locate/start document-service if needed for document flows and re-run document smokes; reseed/clear dev DB if a clean manual-test baseline is desired.
3. Execute external prerequisites: FHR-052 physical mobile-browser HTTPS/device acceptance; FHR-060 mobile HTTPS/device and target-environment desktop+mobile operational E2E.
4. Integrate external auth service and complete production prerequisites (enforced auth, encrypted off-host scheduled backups, host-level DR/reboot/alerts, independent pentest/remediation, formal sign-off) before any real records.
