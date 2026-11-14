# Project State — Medical Hub

> This file is the durable handoff between agents and development sessions. Update it after every work session. Only record verified state.

- **Last updated:** 2026-11-14 (M5 gaps closed where feasible, M7 backup/restore drill progressed)
- **Current milestone:** **M5 — Document Management & Mobile Capture** substantially complete (9/10 done, 1 in progress; exit gate pending evidence). **M7 — Backup/Recovery & Production Hardening** partially progressed (2/8 in progress from local drills).
- **Overall status:** M0–M1 documented as done (21, exit gates unverified). M2–M4 completed (local/integration-verified). M5: 9/10 done, 1 in progress (`FHR-052`). M7: 0/8 done, 2 in progress (`FHR-062`, `FHR-063`). **51/86 done, 3 in progress, 32 backlog.**
- **Project directive (owner):** build/run **without authentication** now (`AUTH_DISABLED=true` runtime). Enforcement-capable authz/signed-download paths implemented and integration-tested; enable/integrate with real auth/service credentials later.
- **Active task IDs:** FHR-052, FHR-062, FHR-063
- **Blocked/unverified evidence:** supported mobile-browser HTTPS/device capture acceptance for FHR-052; remote CI execution and target deploy/operational E2E not run from this environment; full M7 automation/encryption/off-host/clean-restore/DR gates not met.
- **Latest documentation baseline:** M5/M7 task, milestone, and state docs updated 2026-11-14; `ROADMAP.md` regenerated from task frontmatter.
- **Current deployed version:** none recorded/verified (local dev/runtime and deploy scaffolding only)
- **Database migration state (local dev):** Docker `medical-hub-postgres` (`postgres:18-alpine`, `localhost:55432`, `medical_hub`). Applied/recorded: **002, 003, 004, 005** (BE) and **006** (document service).
- **API contract versions:** BE `MEDICAL_HUB_NJ_BE/contracts/openapi.json` **`0.5.0-m4-progress` (64 paths)**. Document service `MEDICAL_HUB_DOCUMENT_SERVICE/contracts/openapi.json` **`0.2.0-m5-progress` (9 paths, incl. signed-download + Range-capable download)**. Canonical: `MEDICAL_HUB_API_CONTRACTS/` (`clinical-api.openapi.json`, `document-service.openapi.json`, validator, CI workflow) — **PASS**.
- **Backup/restore state:** **Local drill executed (2026-11-14, document scope):** pg_dump of document tables via Docker (`/tmp/mh-doc-backup-drill/documents.sql`, 410 lines, exit 0) and document storage archive/restore (`document-files.tar.gz`, extracted to `/tmp/mh-doc-restore-drill/storage/documents`, exit 0). Service scripts `backup.sh`/`restore.sh` added. **Not sufficient for M7 gates** (no full scheduled/encrypted/off-host automation, no clean full-DB restore demo, no coordinated DR/ops sign-off).

## Reconciliation (2026-11-14)

- **M5:** FHR-049 marked **done** with signed download URLs/tokens, HTTP Range (206/416), enforceable authz/unauthorised-download-denial mode (integration-tested), and malware scanner integration hooks (deny-eicar/clamscan/clamd/required). FHR-052 remains **in progress** with added heuristic image-quality checks and client-side multipage capture→PDF assembly, but without supported-device HTTPS acceptance evidence.
- **M7:** FHR-062/FHR-063 moved to **in progress** based on local backup/restore drill and scripts; full acceptance criteria remain unmet.
- **Docs:** `roadmap/tasks/FHR-049.md`, `FHR-052.md`, `FHR-062.md`, `FHR-063.md`, `MILESTONES.md`, `PROJECT_STATE.md` updated; `ROADMAP.md` regenerated/validated.
- **Evidence quality:** local/workspace verified (builds, contracts, migrations, integration tests, runtime smoke, local backup/restore drill). Not production-deployed; remote CI/deploy/operational E2E and real-device HTTPS capture not executed. Runtime no-auth by directive (enforcement implemented/tested but not default-enabled).
- **Commit traceability:** BE/FE/docs/contracts/doc-service changes uncommitted in workspace; `MEDICAL_HUB_DOCUMENT_SERVICE` git-initialized locally without remote push.

## Verified in this workspace

- **Backend (`MEDICAL_HUB_NJ_BE`, runtime `AUTH_DISABLED=true`)**: `npm run build` PASS, `npm run contract:validate` PASS (64), `DB_PORT=55432 npm run migrate` PASS, `DB_PORT=55432 npm run test:integration` **PASS 14/14**. `http://127.0.0.1:3333` `/health` OK.
- **Document service (`MEDICAL_HUB_DOCUMENT_SERVICE`, runtime `AUTH_DISABLED=true`)**: `npm run build` PASS, `npm run contract:validate` PASS (9), `DB_PORT=55432 npm run migrate` PASS (006), `DB_PORT=55432 npm run test:integration` **PASS 4/4** (flow, negative security oversized/malformed/spoofed/active/EICAR, signed URL + Range, enforced authz denial/allow). `http://localhost:3334` `/health` OK. Contract `0.2.0-m5-progress`.
- **Frontend (`MEDICAL_HUB_RE_FE`)**: `npm run build` **PASS**. Documents UI includes drag/drop queue/progress/retry, metadata/version/link/preview, unassigned inbox, camera-capable inputs, multipage sequencing/reorder/retake, heuristic image-quality checks, client-side PDF assembly (`pdf-lib`). `http://localhost:5173`.
- **Canonical contracts (`MEDICAL_HUB_API_CONTRACTS`)**: `node scripts/validate-contracts.js` **PASS** (clinical 64, document 9).
- **Local CI-equivalent evidence:** BE/FE/doc-service build+contract+tests run locally (and CI workflow files present). **Remote CI not executed**.
- **Backup/restore drill (local, document scope):** document tables dump + storage archive created and restored/extracted successfully to `/tmp/mh-doc-backup-drill` / `/tmp/mh-doc-restore-drill`.

## M5 exit gate re-evaluation

- **Status:** pending (not fully closed).
- **Met locally:** core M5 functionality, hardening, malware hook integration points, signed/Range downloads, enforceable authz mode (tested), negative security tests, FE upload/management/multipage-PDF workflow, contracts/CI/deploy scaffolding, local backup/restore drill evidence.
- **Not fully met/evidenced:** supported mobile-browser HTTPS/device capture acceptance (FHR-052), remote CI execution, target-environment deploy/operational E2E, and production authz enabled by default (owner-directed no-auth runtime).

## Next recommended actions

1. **FHR-052 evidence:** obtain and record supported mobile-browser HTTPS/device capture→PDF acceptance (and refine image-quality checks as needed) to close M5.
2. **M5 gate closure:** run remote CI on pushed repos, execute target deploy/operational E2E, and document runtime authz configuration decision/evidence.
3. **M7 progression:** implement full PostgreSQL + document backup automation in deployment context (scheduled, encrypted, versioned, off-host, retention/logs), perform clean restore and coordinated DR drills, verify checksums/integrity, and complete M7 gates before any real records.
4. **Auth integration:** enable/enforce verified auth/service-to-service access in target env and extend negative isolation tests under enforcement.
5. Commit/push all repos/changes with traceability and continue to M6 after M5 gate closure.

## Active work log

- **2026-11-14 (M2–M4):** local/integration-verified implementation (migrations 002–005, BE 14/14, FE build).
- **2026-11-14 (M5 baseline + gap closure):** document service, migration 006, FE Documents module, no-auth directive support, hardening/malware hooks, signed URLs/Range, enforceable authz mode (tested), negative security tests (doc 4/4), multipage capture→PDF + heuristic quality checks, canonical contracts/CI/deploy scaffolds.
- **2026-11-14 (backup/restore drill, M7 progress):** local document bytes+metadata backup/restore drill executed (Docker pg_dump + storage archive/extract) with evidence; FHR-062/063 set in progress. Updated tasks/milestones/state and regenerated/validated ROADMAP.

## Risks / blockers

- **No-auth runtime by directive:** do not treat as production-ready access control; enforcement paths exist but require enabled configuration and integrated auth.
- **M5 gate open:** device HTTPS evidence and remote CI/deploy/operational E2E outstanding.
- **M7 not met:** no full automated/encrypted/off-host backups, clean restores, DR/ops sign-off; **no real family records before access-control, encryption and restore gates pass**.
- **Uncommitted changes / local-only drills:** traceability and reproducibility depend on committing/pushing and running target-environment validations.
- Remote access must remain private; do not expose internal services or router ports.
