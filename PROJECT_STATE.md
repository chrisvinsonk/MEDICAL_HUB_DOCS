# Project State — Medical Hub

> This file is the durable handoff between agents and development sessions. Update it after every work session. Only record verified state.

- **Last updated:** 2026-11-14 (M7 implementation/scaffolding: deployment repo artifacts, backup/restore/recovery/ops/security/runbook work, local drills/checks; docs reconciled)
- **Current milestone:** **M5** substantially complete (9/10 done, 1 in progress; exit gate pending evidence). **M6** substantially complete (6/7 done, 1 in progress; exit gate pending). **M7** implementation progressed (1/8 done, 7/8 in progress; exit gate **not met**).
- **Overall status:** M0–M1 documented as done (21, exit gates unverified). M2–M4 completed (local/integration-verified). M5: 9/10 done, 1 in progress (`FHR-052`). M6: 6/7 done, 1 in progress (`FHR-060`). M7: 1/8 done (`FHR-067`), 7/8 in progress (`FHR-062`–`FHR-066`, `FHR-068`, `FHR-069`). **58/86 done, 9 in progress, 19 backlog.**
- **Project directive (owner):** build/run **without authentication** now (`AUTH_DISABLED=true` runtime). Enforcement-capable authz/signed-download/service-validation paths implemented and integration-tested; enable/integrate with real auth/service credentials in target environment later.
- **Active task IDs:** FHR-052, FHR-060, FHR-062, FHR-063, FHR-064, FHR-065, FHR-066, FHR-068, FHR-069
- **Blocked/unverified:** (1) **FHR-052 acceptance evidence** — supported mobile-browser **HTTPS/device** multipage capture→PDF not verifiable here (no physical mobile device, no trusted HTTPS/tunneled mobile test endpoint). (2) **FHR-060 / M5/M6 gates** — critical journeys not fully validated on mobile and target-environment deploy/operational E2E not executed (no target infra/credentials). (3) **M7 gates** — scheduled+encrypted+off-host backups not executed in target env, clean-DB/full coordinated restore and DR not demonstrated in clean/target environment, host reboot/alert validation pending, enforced-auth/target security validation and independent penetration testing/SCA pending, pilot and formal sign-off not completed.
- **Latest documentation baseline:** M5/M6/M7 tasks, milestones, and state updated 2026-11-14; `ROADMAP.md` regenerated from task frontmatter.
- **Current deployed version:** none recorded/verified (local dev/runtime and deployment scaffolding only)
- **Database migration state (local dev):** Docker `medical-hub-postgres` (`postgres:18-alpine`, `localhost:55432`, `medical_hub`). Applied/recorded: **002, 003, 004, 005** (BE) and **006** (document service).
- **API contract versions:** BE `MEDICAL_HUB_NJ_BE/contracts/openapi.json` **`0.6.0-m6-progress` (66 paths)**. Document service **`0.2.0-m5-progress` (9 paths)**. Canonical `MEDICAL_HUB_API_CONTRACTS/` synced/validated (**clinical 66, document 9, PASS**).
- **Backup/restore state:** Local drills executed (2026-11-14): prior document-scope pg_dump+storage archive/restore; new docker-backed drill produced **full DB custom+SQL dumps** and **document metadata+storage archives** with SHA256 manifests and verified readability/listing (`pg_restore --list` via postgres container, tar readable) under `/tmp/mh-m7-deploy-drill/...`. Deployment scripts/runbooks added, but **not sufficient for M7 release gates** (no scheduled/off-host/encrypted target automation, no clean-environment full restore/DR evidence).

## New implementation artifacts (2026-11-14, workspace)
- **`MEDICAL_HUB_DEPLOYMENT/` (new, untracked/unpushed):** compose stack (`compose/docker-compose.yml`, validated), env template, backup/restore/integrity/Restic-wrapper/coordinated-recovery/health/disk scripts (syntax-checked), runbooks (`OPERATIONS_RUNBOOK.md`, `RECOVERY_RUNBOOK.md`, `PILOT_PLAN.md`, `RELEASE_SIGNOFF_TEMPLATE.md`), host reliability docs + launchd/systemd examples, security checklist/report.
- **Service deploy support:** `MEDICAL_HUB_NJ_BE/Dockerfile` + `.dockerignore`; `MEDICAL_HUB_RE_FE/Dockerfile` + `nginx.conf` + `.dockerignore` (SPA routing with `/v1/documents`→document-service, `/v1`→clinical-api proxy).
- **FE UI:** collapsible floating sidebar implemented in `MEDICAL_HUB_RE_FE/src/components/layout/SidebarLayout.tsx` (shadcn tokens, rail collapse/expand, tooltips, mobile drawer) — FE build PASS.

## Remote CI / traceability (latest recorded)
| Repo | Remote | Commit (pushed) | Workflow run | Result |
|---|---|---|---|---|
| `MEDICAL_HUB_DOCS` | `chrisvinsonk/MEDICAL_HUB_DOCS` | `baae91a` | `43580923053` | **success** |
| `MEDICAL_HUB_DOCUMENT_SERVICE` | `chrisvinsonk/MEDICAL_HUB_DOCUMENT_SERVICE` | initial `main` | `43578395301` | **success** |
| `MEDICAL_HUB_API_CONTRACTS` | `chrisvinsonk/MEDICAL_HUB_API_CONTRACTS` | `4b926f1` | `43580701559` | **success** |
| `MEDICAL_HUB_NJ_BE` | `chrisvinsonk/MEDICAL_HUB_NJ_BE` | `577aa8d` | `43580654315` | **success** |
| `MEDICAL_HUB_RE_FE` | `chrisvinsonk/MEDICAL_HUB_RE_FE` | `616ffd1` | `43580653991` | **success** |

*(New workspace changes in this session — FE sidebar/dockerfiles, BE dockerfiles, M7 docs/deployment artifacts — are not yet committed/pushed in all repos at time of writing; rerun CI after push as applicable.)*

## Local verification evidence (2026-11-14)
- **BE:** `npm run build` PASS, `npm run contract:validate` PASS (66), integration tests **PASS 17/17** (last recorded). `/health` 200.
- **Document service:** integration **PASS 4/4** (last recorded), `/health` 200.
- **FE:** `npm run build` **PASS** (including collapsible floating sidebar changes).
- **Canonical contracts:** `node MEDICAL_HUB_API_CONTRACTS/scripts/validate-contracts.js` **PASS** (66+9).
- **Deployment/M7 checks:** `bash -n` PASS for `MEDICAL_HUB_DEPLOYMENT/scripts/*.sh`; `docker compose -f MEDICAL_HUB_DEPLOYMENT/compose/docker-compose.yml --env-file MEDICAL_HUB_DEPLOYMENT/env/stack.env.example config` **PASS**. Docker-backed backup drill: DB dump+SQL+checksums and doc metadata+storage archive+checksums created and verified readable/listable.
- **Security review (scoped, workspace):** checklist/report added (`MEDICAL_HUB_DEPLOYMENT/security/*`); no unresolved critical/high findings identified in limited local automated/inspection scope, but production gate risks remain open (enforced auth, target pentest/SCA, TLS/ingress, full DR validation).

## Gate status
- **M5:** pending (FHR-052 mobile HTTPS/device acceptance evidence; target-environment deploy/operational E2E).
- **M6:** pending (FHR-060 mobile/target critical journey evidence).
- **M7:** **not met** (FHR-067 done; FHR-062–066,068,069 in progress with scaffolding/local drills but target-environment validation, enforced security posture, and pilot/sign-off incomplete). **No real family records.**

## Next recommended actions
1. Commit/push session changes in affected repos (`MEDICAL_HUB_RE_FE`, `MEDICAL_HUB_NJ_BE`, `MEDICAL_HUB_DOCS`), initialize/track `MEDICAL_HUB_DEPLOYMENT` as repo and publish remote if desired; rerun/confirm CI.
2. **FHR-052/FHR-060:** capture supported mobile-browser HTTPS/device evidence and execute target-environment desktop+mobile critical journeys/release-blocker triage.
3. **M7 FHR-062/063/064:** configure scheduled encrypted off-host backups in target, execute and evidence clean-DB and coordinated full restore/DR drills (RPO/RTO).
4. **M7 FHR-065:** enable enforced auth in target-like env, run dependency/container scans and authenticated penetration-style tests, remediate/retain evidence.
5. **M7 FHR-066:** validate host reboot auto-recovery and low-disk/service-failure alerts on target host.
6. **M7 FHR-068/069:** run synthetic pilot after gates, collect evidence, complete release sign-off only when all critical gates pass.

## Risks / blockers
- **No-auth runtime by directive:** not production-ready; enforcement required before real records.
- **M5/M6:** mobile HTTPS/device and target-environment E2E evidence outstanding.
- **M7:** release gates unmet (backup/restore/DR, host reliability, security validation, pilot/sign-off). **No real patient/family records before access-control, encryption, and restore gates pass.**
- Local host lacked PostgreSQL client tools; deployment backup scripts require `pg_dump/psql/pg_isready` in ops environment (docker-based alternatives validated).
