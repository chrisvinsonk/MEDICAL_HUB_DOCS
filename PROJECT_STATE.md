# Project State — Medical Hub

> This file is the durable handoff between agents and development sessions. Update it after every work session. Only record verified state.

- **Last updated:** 2026-11-14 (M6 tasks implemented: timeline/search APIs, dashboard/timeline/case-workspace UI, E2E smoke, usability pass; docs/contracts reconciled)
- **Current milestone:** **M5** substantially complete (9/10 done, 1 in progress; exit gate pending evidence). **M6** substantially complete (6/7 done, 1 in progress; exit gate pending). **M7** partially progressed (2/8 in progress from local drills).
- **Overall status:** M0–M1 documented as done (21, exit gates unverified). M2–M4 completed (local/integration-verified). M5: 9/10 done, 1 in progress (`FHR-052`). M6: 6/7 done, 1 in progress (`FHR-060`). M7: 0/8 done, 2 in progress (`FHR-062`, `FHR-063`). **57/86 done, 4 in progress, 25 backlog.**
- **Project directive (owner):** build/run **without authentication** now (`AUTH_DISABLED=true` runtime). Enforcement-capable authz/signed-download/service-validation paths implemented and integration-tested; enable/integrate with real auth/service credentials in target environment later.
- **Active task IDs:** FHR-052, FHR-060, FHR-062, FHR-063
- **Blocked/unverified:** (1) **FHR-052 acceptance evidence** — supported mobile-browser **HTTPS/device** multipage capture→PDF not verifiable here (no physical mobile device, no trusted HTTPS/tunneled mobile test endpoint). (2) **FHR-060 / M5/M6 gates** — critical journeys not fully validated on mobile and target-environment deploy/operational E2E not executed (no target infra/credentials). (3) **M7** — full scheduled/encrypted/off-host backups, clean/DR restores, host/ingress/TLS/security hardening not met.
- **Latest documentation baseline:** M5/M6/M7 tasks, milestones, and state updated 2026-11-14; `ROADMAP.md` regenerated from task frontmatter.
- **Current deployed version:** none recorded/verified (local dev/runtime and deploy scaffolding only)
- **Database migration state (local dev):** Docker `medical-hub-postgres` (`postgres:18-alpine`, `localhost:55432`, `medical_hub`). Applied/recorded: **002, 003, 004, 005** (BE) and **006** (document service).
- **API contract versions:** BE `MEDICAL_HUB_NJ_BE/contracts/openapi.json` **`0.6.0-m6-progress` (66 paths, incl. timeline/search)**. Document service **`0.2.0-m5-progress` (9 paths)**. Canonical `MEDICAL_HUB_API_CONTRACTS/` synced/validated (**clinical 66, document 9, PASS**).
- **Backup/restore state:** **Local drill executed (2026-11-14, document scope):** pg_dump of document tables via Docker (`/tmp/mh-doc-backup-drill/documents.sql`, 410 lines, exit 0) and document storage archive/restore (`/tmp/mh-doc-backup-drill/document-files.tar.gz`, extracted to `/tmp/mh-doc-restore-drill/storage/documents`, exit 0). Scripts present. **Not sufficient for M7 gates**.

## Remote CI / traceability (2026-11-14)

| Repo | Remote | Commit (pushed) | Workflow run | Result |
|---|---|---|---|---|
| `MEDICAL_HUB_DOCS` | `chrisvinsonk/MEDICAL_HUB_DOCS` | `d94fb9a` | `43579212085` | **success** |
| `MEDICAL_HUB_DOCUMENT_SERVICE` | `chrisvinsonk/MEDICAL_HUB_DOCUMENT_SERVICE` | initial `main` | `43578395301` | **success** |
| `MEDICAL_HUB_API_CONTRACTS` | `chrisvinsonk/MEDICAL_HUB_API_CONTRACTS` | `4b926f1` (M6 sync) | `43580701559` | **success** |
| `MEDICAL_HUB_NJ_BE` | `chrisvinsonk/MEDICAL_HUB_NJ_BE` | `c86981c` | `43578949040` | **success** |
| `MEDICAL_HUB_NJ_BE` | same | `577aa8d` (M6 timeline/search) | `43580654315` | **success** |
| `MEDICAL_HUB_RE_FE` | `chrisvinsonk/MEDICAL_HUB_RE_FE` | `edb0209` | `43579136425` | **success** |
| `MEDICAL_HUB_RE_FE` | same | `616ffd1` (M6 dashboard/timeline/case workspace) | `43580653991` | **success** |

All listed remote CI runs for current pushed implementation commits are green.

## Local verification evidence (2026-11-14)

- **BE (`MEDICAL_HUB_NJ_BE`, `AUTH_DISABLED=true`):** `npm run build` PASS, `npm run contract:validate` PASS (66), `npm run test:integration` **PASS 17/17** (api, m2, m3, m4, **m6 timeline/search**). `/health` 200 OK.
- **Document service (`MEDICAL_HUB_DOCUMENT_SERVICE`, `AUTH_DISABLED=true`):** build/contract/migrate/integration **PASS 4/4** (prior), `/health` 200 OK.
- **FE (`MEDICAL_HUB_RE_FE`):** `npm run build` **PASS** (M6 dashboard, unified timeline, case workspace, refined capture checks).
- **Canonical contracts:** `node MEDICAL_HUB_API_CONTRACTS/scripts/validate-contracts.js` **PASS** (clinical 66, document 9).
- **Local operational/API E2E smokes:**
  - Document flow: list 200, upload 201, get 200, download 200 (`Accept-Ranges: bytes`), range 206.
  - **M6 workflow smoke (PASS):** create family → patient → case → encounter → upload report (doc-service 201) → add diagnosis/medication/investigation → `GET /v1/patients/:id/timeline` **200** (expected event types, stable meta, event-date ordering/missing-date handling) and `GET /v1/search?q=E2E` **200**.
- **FHR-052 browser/tool check:** opened local `http://localhost:5173/#documents` (title `MEDICAL HUB`) but automated snapshot/content extraction limited; **not** supported mobile-browser HTTPS/device acceptance evidence.

## M5/M6 gate status

- **M5 (pending):** core implementation, hardening, signed/Range downloads, enforceable authz mode (tested), remote CI green for pushed commits, local smoke/drill evidence present. Not closed due to FHR-052 **mobile HTTPS/device** evidence and target deploy/operational E2E.
- **M6 (pending):** FHR-055–059,061 done with scoped local/CI/build/test evidence; FHR-060 **in progress** (feasible local workflow smoke done) blocked on mobile/device HTTPS (FHR-052) and target-environment desktop+mobile critical journey/release-blocker evidence.

## M7 progress (local drills only)

- **FHR-062/FHR-063 in progress:** local document-scope backup/restore drill completed (pg_dump of document tables + storage archive/restore). Full scheduled/encrypted/versioned/off-host automation, clean full-DB restore, coordinated DR, and deployment-integrated integrity verification remain required. **M7 exit not met; no real family records.**

## Next recommended actions

1. **FHR-052:** capture and record supported mobile-browser **HTTPS/device** multipage capture→PDF acceptance evidence.
2. **FHR-060 / gates:** execute and record desktop+mobile critical journey E2E in target/trusted environment (including mobile HTTPS path), triage/release blockers, and close M5/M6 gates with evidence.
3. **Deploy/operational E2E:** provision target env/credentials, deploy per scaffolds, run operational verification, and document runtime auth posture.
4. **M7:** implement full automated encrypted/versioned/off-host backups, retention/logging, clean restores and coordinated DR drills, host/ingress/TLS/security hardening, and release gates before any real records.
5. **Auth integration:** enable enforced auth/service-to-service validation in target runtime and extend negative isolation tests under enforcement.

## Risks / blockers

- **No-auth runtime by directive:** not production-ready access control; enforcement requires enabled config and integrated auth/credentials.
- **FHR-052/FHR-060:** mobile HTTPS/device and target-environment E2E evidence outstanding.
- **M7:** backup/restore/DR gates unmet — **no real family records before access-control, encryption and restore gates pass**.
- Timeline document-event merge and document search in Clinical API are best-effort when document service is reachable/configured; local smoke without `DOCUMENT_SERVICE_URL` showed clinical merge only.
- Remote access must remain private; do not expose internal services or router ports.
