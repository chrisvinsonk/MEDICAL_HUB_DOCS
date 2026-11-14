# Project State — Medical Hub

> This file is the durable handoff between agents and development sessions. Update it after every work session. Only record verified state.

- **Last updated:** 2026-11-14 (M8/M9 deferred per owner; M10 FHR-082–FHR-086 implemented/verified locally; FE attribution added; FHR-052/FHR-060 remain in progress pending external acceptance)
- **Current milestone:** **M5** 9/10 done, 1 in progress (`FHR-052`, gate pending). **M6** 6/7 done, 1 in progress (`FHR-060`, gate pending). **M7** 8/8 done (local/workspace verification; production/target prerequisites remain). **M8/M9** deferred/skipped (AI OCR/RAG to be built later). **M10** 5/5 done (local verification/contract/doc evidence recorded).
- **Overall status:** M0–M1 documented as done (21, exit gates unverified). M2–M4 completed (local/integration-verified). M5 9/10, M6 6/7, M7 8/8, M8 0/6 (deferred), M9 0/6 (deferred), M10 5/5. **70/86 done, 2 in progress, 2 backlog (none), 12 deferred**.
- **Project directive (owner):** build/run **without authentication** now (`AUTH_DISABLED=true` runtime). Enforcement-capable authz/signed-download/service-validation paths implemented and integration-tested; **enable/integrate real auth/service credentials in target environment before any real records**.
- **Active task IDs:** FHR-052, FHR-060 (external/device-target acceptance pending).
- **Not complete (external prerequisites):** (1) **FHR-052** — supported **physical mobile-browser camera capture over trusted HTTPS** acceptance evidence not executed. (2) **FHR-060** — **mobile HTTPS/device critical journeys** and **target-environment desktop+mobile operational E2E/deployment validation/release-blocker closure** not executed. (3) **Production gates:** enforced auth runtime, scheduled encrypted off-host backups and host-level DR/reboot/alert validation, independent penetration/remediation closure and formal sign-off. **No real patient/family records before gates pass.**
- **Latest documentation baseline:** M5–M10 task docs, milestones, and state updated 2026-11-14; `ROADMAP.md` regenerated from task frontmatter.
- **Current deployed version:** none recorded/verified (local dev/runtime and deployment scaffolding only)
- **Database migration state (local dev):** Docker `medical-hub-postgres` (`postgres:18-alpine`, `localhost:55432`, `medical_hub`). Applied/recorded: **002–005** (BE), **006** (document service), **006 (M10 clinical: `20261114_006_m10_expanded_clinical.sql`)**.
- **API contract versions:** BE **`0.7.0-m10-progress` (84 paths)**, document service **`0.2.0-m5-progress` (9 paths)**, canonical contracts synced/validated **PASS**.
- **Evidence/triage:** `MEDICAL_HUB_NJ_BE/deploy/evidence/E2E_FHR052_FHR060_2026-11-14.md`; M10 local smoke/API/UI/build/contract/test evidence recorded in FHR-082–FHR-086 task files.

## Implementation artifacts (recent additions)
- **Attribution:** "Application by Kunnankada Tech Group" added to FE sidebar bottom and main footer (`MEDICAL_HUB_RE_FE/src/components/layout/SidebarLayout.tsx`), preserving shadcn theme.
- **M10 (BE):** migration `database/migrations/20261114_006_m10_expanded_clinical.sql`; models/routes for appointments, medication schedules/adherence, insurance policies/claims, lab trends, and FHIR evaluation export; timeline/search integration updates.
- **M10 (FE):** modules `appointments`, `medication-schedules`, `lab-trends`, `insurance`, `interoperability`; nav/API wiring.
- **M10 (contracts/docs):** clinical OpenAPI bumped/synced (`0.7.0-m10-progress`, 84 paths); FHIR evaluation mapping/limitations doc `MEDICAL_HUB_API_CONTRACTS/docs/FHIR_EVALUATION_M10.md`.

## Verification evidence (2026-11-14, local/workspace)
- **Automated:** BE integration **17/17 PASS** (`DB_PORT=55432`), doc-service **4/4 PASS**, BE/FE builds PASS, contracts PASS (84+9), canonical contract validation PASS.
- **Operational smokes:** BE/doc `/health` 200, FE 200; document upload/get/download/range 201/200/206.
- **M10 API smoke (PASS):** appointments create/cancel 201/200; medication schedule + adherence 201/201 + list 200; observations + lab trends 200 (comparable series); insurance policy/claim 201/201 + list 200; FHIR evaluation 200 and export 200 (bundle/mapped concepts/limitations, no compliance claim).
- **FHR-052/FHR-060:** implementation + local/desktop/API/browser verification and synthetic pilot recorded; **device/target acceptance remains pending** (see evidence report/checklists).

## Git / CI (session updates)
- Local uncommitted changes prepared across FE/BE/DOCS/API_CONTRACTS for M10 + attribution + M8/M9 deferral reconciliation (to be committed/pushed in this session).

## Next recommended actions
1. Commit/push FE, BE, DOCS, API_CONTRACTS M10/attribution/deferral changes and confirm CI green.
2. Execute external prerequisites: FHR-052 physical mobile-browser HTTPS/device acceptance; FHR-060 mobile HTTPS/device and target-environment desktop+mobile operational E2E.
3. Complete production prerequisites (enforced auth, encrypted off-host scheduled backups, host-level DR/reboot/alerts, independent pentest/remediation, formal sign-off) before any real records.
