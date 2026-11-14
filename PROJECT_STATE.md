# Project State — Medical Hub

> This file is the durable handoff between agents and development sessions. Update it after every work session. Only record verified state.

- **Last updated:** 2026-11-14 (M5 gate re-evaluation: remote CI green, local operational smoke recorded, BE auth fix pushed; FHR-052 device-HTTPS and target deploy/E2E remain blocked)
- **Current milestone:** **M5 — Document Management & Mobile Capture** substantially complete (9/10 done, 1 in progress; exit gate **pending**). **M7 — Backup/Recovery & Production Hardening** partially progressed (2/8 in progress from local drills).
- **Overall status:** M0–M1 documented as done (21, exit gates unverified). M2–M4 completed (local/integration-verified). M5: 9/10 done, 1 in progress (`FHR-052`). M7: 0/8 done, 2 in progress (`FHR-062`, `FHR-063`). **51/86 done, 3 in progress, 32 backlog.**
- **Project directive (owner):** build/run **without authentication** now (`AUTH_DISABLED=true` runtime). Enforcement-capable authz/signed-download/service-validation paths implemented and integration-tested; enable/integrate with real auth/service credentials in target environment later.
- **Active task IDs:** FHR-052, FHR-062, FHR-063
- **Blocked/unverified:** (1) **FHR-052 acceptance evidence** — supported mobile-browser **HTTPS/device** multipage capture→PDF (camera permissions/flow, reorder/retake, quality checks, single-PDF upload) not verifiable here (no physical mobile device, no trusted HTTPS/tunneled mobile test endpoint). (2) **Target deploy + operational E2E** — no target deployment environment/credentials/infrastructure configured in workspace; remote-runner CI executed but target deploy/operational E2E cannot be performed.
- **Latest documentation baseline:** M5/M7 tasks, milestones, and state updated 2026-11-14; `ROADMAP.md` regenerated from task frontmatter.
- **Current deployed version:** none recorded/verified (local dev/runtime and deploy scaffolding only)
- **Database migration state (local dev):** Docker `medical-hub-postgres` (`postgres:18-alpine`, `localhost:55432`, `medical_hub`). Applied/recorded: **002, 003, 004, 005** (BE) and **006** (document service).
- **API contract versions:** BE `MEDICAL_HUB_NJ_BE/contracts/openapi.json` **`0.5.0-m4-progress` (64 paths)**. Document service `MEDICAL_HUB_DOCUMENT_SERVICE/contracts/openapi.json` **`0.2.0-m5-progress` (9 paths, incl. signed-download + Range-capable download)**. Canonical: `MEDICAL_HUB_API_CONTRACTS/` — **PASS** (clinical 64, document 9).
- **Backup/restore state:** **Local drill executed (2026-11-14, document scope):** pg_dump of document tables via Docker (`/tmp/mh-doc-backup-drill/documents.sql`, 410 lines, exit 0) and document storage archive/restore (`document-files.tar.gz`, extracted to `/tmp/mh-doc-restore-drill/storage/documents`, exit 0). Scripts `backup.sh`/`restore.sh` present. **Not sufficient for M7 gates** (no full scheduled/encrypted/off-host automation, no clean full-DB restore demo, no coordinated DR/ops sign-off).

## Remote CI / traceability (2026-11-14)

| Repo | Remote | Commit (pushed) | Workflow run | Result |
|---|---|---|---|---|
| `MEDICAL_HUB_DOCS` | `chrisvinsonk/MEDICAL_HUB_DOCS` | `e492e5a` | `43578392083` (Validate documentation and roadmap) | **success** |
| `MEDICAL_HUB_RE_FE` | `chrisvinsonk/MEDICAL_HUB_RE_FE` | `3ae648a` (M5 UI/workflow) | `43578395931` (web-fe-ci) | **success** |
| `MEDICAL_HUB_RE_FE` | same | `edb0209` (quality-check refinement) | pushed 2026-11-14 | CI triggered (build verified locally PASS) |
| `MEDICAL_HUB_DOCUMENT_SERVICE` | `chrisvinsonk/MEDICAL_HUB_DOCUMENT_SERVICE` | initial/main pushed | `43578395301` (document-service-ci) | **success** |
| `MEDICAL_HUB_API_CONTRACTS` | `chrisvinsonk/MEDICAL_HUB_API_CONTRACTS` | `1d3db23` | `43578395075` (contracts-ci) | **success** |
| `MEDICAL_HUB_NJ_BE` | `chrisvinsonk/MEDICAL_HUB_NJ_BE` | `f8b82c4` | `43578396477` (clinical-api-ci) | **failure** (invalid bearer token expected 401 under `AUTH_DISABLED=true` CI) |
| `MEDICAL_HUB_NJ_BE` | same | `c86981c` fix: reject invalid bearer tokens in no-auth mode | `43578949040` (clinical-api-ci) | **success** |

## Local operational E2E smoke (2026-11-14, dev, `AUTH_DISABLED=true`)

- **Services:** BE `http://127.0.0.1:3333` `/health` 200 OK; Document service `http://localhost:3334` `/health` 200 OK; FE `http://localhost:5173` (network `http://192.168.1.14:5173`).
- **Document flow smoke (doc-service API):** `GET /v1/documents?familyId=11111111-1111-4111-8111-111111111111` → **200**; `POST /v1/documents/upload` (PDF) → **201** (doc created); `GET /v1/documents/:id` → **200**; `GET /v1/documents/:id/download` → **200** (`Accept-Ranges: bytes`, content returned); `GET /v1/documents/:id/download` with `Range: bytes=0-7` → **206** (`Content-Range: bytes 0-7/302`).
- **Browser/tool check (FHR-052 evidence attempt):** opened `http://localhost:5173/#documents` in browser tool (tab loaded, title `MEDICAL HUB`) but snapshot/content extraction was limited in this context and no full interactive capture artifact produced. **Not** acceptable as supported mobile-browser HTTPS/device evidence.

## FHR-052 / M5 gate status

- **Implemented/build-verified:** camera-capable inputs, multipage sequencing/reorder/remove-retake, refined heuristic image-quality checks (size/resolution/sharpness-contrast variance, dark/overexposed warnings), client-side single-PDF assembly (`pdf-lib`), upload via multi-file queue with progress/status/retry (`MEDICAL_HUB_RE_FE/src/modules/documents/DocumentsModule.tsx`). FE build PASS; remote FE CI success (prior commit) and local refinement built/pushed.
- **Verified in supporting stack:** signed downloads, HTTP Range, enforceable authz mode (tested), malware-scan hooks, negative security tests, local operational API smoke, remote CI green across repos.
- **Not evidenced / blockers:** supported mobile-browser **HTTPS/device** acceptance (real device camera permissions and multipage→PDF flow) — **cannot be captured in this environment**. Target deploy and operational E2E in target environment — **blocked (no target infra/credentials)**.
- **M5 exit gate:** **pending** (re-evaluated 2026-11-14).

## M7 progress (local drills only)

- **FHR-062/FHR-063 in progress:** local document-scope backup/restore drill completed (pg_dump of document tables + storage tar archive/restore to `/tmp/mh-doc-backup-drill` / `/tmp/mh-doc-restore-drill`). Full scheduled/encrypted/versioned/off-host automation, clean full-DB restore, coordinated DR, and deployment-integrated integrity verification remain required. **M7 exit not met; no real family records.**

## Verified evidence (workspace/local)

- **BE (`MEDICAL_HUB_NJ_BE`, `AUTH_DISABLED=true`):** build/contract/migrate PASS, integration **14/14 PASS** (local). Remote CI **success** run `43578949040` (commit `c86981c`).
- **Document service (`MEDICAL_HUB_DOCUMENT_SERVICE`, `AUTH_DISABLED=true`):** build/contract/migrate PASS (006), integration **4/4 PASS** (flow, negative security, signed+Range, enforced authz denial/allow). Remote CI **success** run `43578395301`.
- **FE (`MEDICAL_HUB_RE_FE`):** build PASS (including refinement). Remote CI **success** run `43578395931` (commit `3ae648a`); refinement `edb0209` pushed.
- **Contracts (`MEDICAL_HUB_API_CONTRACTS`):** canonical validation PASS (64+9). Remote CI **success** run `43578395075`.
- **Docs (`MEDICAL_HUB_DOCS`):** roadmap/tasks/milestones/state reconciled. Remote CI **success** run `43578392083`.

## Next recommended actions

1. **Close FHR-052 evidence gap:** run and record supported mobile-browser **HTTPS/device** multipage capture→PDF acceptance (camera permission prompt, capture/sequencing/reorder/retake, quality warnings, single-PDF assembly, upload/retry) in a trusted HTTPS environment on real devices/browsers.
2. **Deploy/operational E2E:** provision/configure target environment and credentials, deploy services (BE/doc-service/FE/DB/storage) per deploy scaffolding, run end-to-end operational verification, and record evidence.
3. **M5 gate:** mark closed only when (1) and (2) evidence and runtime authz posture decisions are documented/accepted.
4. **M7:** implement full automated encrypted/versioned/off-host backups, retention/logging, clean restores and coordinated DR drills, host/ingress/TLS/security hardening, and release gates before any real records.
5. **Auth integration:** enable enforced auth/service-to-service validation in target runtime and extend negative isolation tests under enforcement.

## Risks / blockers

- **No-auth runtime by directive:** not production-ready access control; enforcement requires enabled config and integrated auth/credentials.
- **FHR-052:** device HTTPS acceptance evidence outstanding (environment constraint).
- **Deploy/E2E:** target environment/credentials unavailable in workspace.
- **M7:** backup/restore/DR gates unmet — **no real family records before access-control, encryption and restore gates pass**.
- Remote access must remain private; do not expose internal services or router ports.
