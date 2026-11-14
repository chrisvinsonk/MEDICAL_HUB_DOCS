# Project State — Medical Hub

> This file is the durable handoff between agents and development sessions. Update it after every work session. Only record verified state.

- **Last updated:** 2026-11-14 (M7 implementation + local verification completed; deployment consolidated into `MEDICAL_HUB_NJ_BE/deploy`; docs reconciled)
- **Current milestone:** **M5** 9/10 done, 1 in progress (`FHR-052`, gate pending). **M6** 6/7 done, 1 in progress (`FHR-060`, gate pending). **M7** **8/8 done** (implementation + local/workspace verification evidence recorded; **production release gate conditional** on target-environment prerequisites).
- **Overall status:** M0–M1 documented as done (21, exit gates unverified). M2–M4 completed (local/integration-verified). M5: 9/10 done, 1 in progress. M6: 6/7 done, 1 in progress. M7: 8/8 done. **65/86 done, 2 in progress, 19 backlog.**
- **Project directive (owner):** build/run **without authentication** now (`AUTH_DISABLED=true` runtime). Enforcement-capable authz/signed-download/service-validation paths implemented and integration-tested; **enable/integrate real auth/service credentials in target environment before any real records**.
- **Active task IDs:** FHR-052, FHR-060
- **Blocked/unverified (environmental/target prerequisites):** (1) **FHR-052** — supported mobile-browser **HTTPS/device** multipage capture→PDF acceptance evidence (no physical mobile device / trusted HTTPS endpoint). (2) **FHR-060** — target-environment desktop+mobile critical journey E2E and release-blocker triage. (3) **M7 production prerequisites (despite task completion evidence):** enforced auth runtime, scheduled encrypted off-host backups on target host, host-level DR/reboot/alert validation, and independent penetration/remediation closure for production certification.
- **Latest documentation baseline:** M5/M6/M7 tasks, milestones, and state updated 2026-11-14; `ROADMAP.md` regenerated from task frontmatter.
- **Current deployed version:** none recorded/verified (local dev/runtime and deployment scaffolding only)
- **Database migration state (local dev):** Docker `medical-hub-postgres` (`postgres:18-alpine`, `localhost:55432`, `medical_hub`). Applied/recorded: **002–005** (BE) and **006** (document service).
- **API contract versions:** BE **`0.6.0-m6-progress` (66 paths)**, document service **`0.2.0-m5-progress` (9 paths)**, canonical contracts synced/validated **PASS**.
- **Backup/restore state:** **Local/workspace verified (2026-11-14):** DB custom+SQL backups with checksums, document metadata+storage archives with checksums/integrity checks, staging file restore with matching sample SHA-256 checksums, and **restore-to-clean-database demonstrated** (`medical_hub_restore_test` restored and verified). Coordinated recovery procedure/runbooks/scripts validated. **Target-host scheduled encrypted off-host execution and host-level DR evidence remain operational prerequisites.**

## Implementation artifacts (consolidated)
- **Deployment/ops/security now in `MEDICAL_HUB_NJ_BE/deploy/`** (no separate deployment repo): `compose/docker-compose.yml` (config PASS), `env/stack.env.example`, backup/restore/verify/restic-wrapper/coordinated-recovery/health/disk scripts (`bash -n` PASS), runbooks (`OPERATIONS_RUNBOOK.md`, `RECOVERY_RUNBOOK.md`, `PILOT_PLAN.md`, `RELEASE_SIGNOFF_TEMPLATE.md`), host-reliability configs (launchd/systemd examples), security checklist/report (`deploy/security/SECURITY_REVIEW_2026-11-14.md`).
- **Service container support:** `MEDICAL_HUB_NJ_BE/Dockerfile`, `.dockerignore`; `MEDICAL_HUB_RE_FE/Dockerfile`, `nginx.conf`, `.dockerignore`.
- **FE UI:** collapsible floating sidebar in `MEDICAL_HUB_RE_FE/src/components/layout/SidebarLayout.tsx` (shadcn tokens, rail collapse/expand, tooltips, mobile drawer).

## Verification evidence (2026-11-14)
- **Automated:** BE `npm run build`/contract PASS, integration **17/17 PASS**; doc-service integration **4/4 PASS**; FE `npm run build` PASS; canonical contracts **PASS (66+9)**.
- **Deployment checks:** `docker compose ... config` PASS; deployment scripts syntax PASS; health checks PASS against running services (`/health` BE+doc, FE 200); disk-check alert path demonstrated.
- **Backup/DR (local):** backup artifacts created/verified; clean-DB restore and coordinated recovery checks demonstrated; document archive restore/checksum verification demonstrated.
- **Security:** scoped review retained; BE/doc-service `npm audit --omit=dev` **0 vulnerabilities**; FE audit reported dev-toolchain vulnerabilities in shadcn/ts-morph chain (documented, non-runtime tooling path).
- **Synthetic pilot (local, no-auth dev):** end-to-end workflow PASS — family/patient/case/encounter, diagnosis/medication/investigation/observation/procedure/immunisation, document upload (201), timeline (200, 7 events, expected types), search (200, results). No unresolved critical defects observed.

## Remote CI / commits (latest pushed prior to this doc sync)
| Repo | Commit | Note | CI |
|---|---|---|---|
| `MEDICAL_HUB_DOCS` | `683ac77` | M7 progress/reconciliation docs | **success** (43592388054) |
| `MEDICAL_HUB_RE_FE` | `fb2b7f8` | sidebar + deployment container config | **in progress/success pending check** (43592403434) |
| `MEDICAL_HUB_NJ_BE` | `0f986e7` | Dockerfile for deployment stack | **in progress/success pending check** (43592403132) |
| `MEDICAL_HUB_API_CONTRACTS` | `4b926f1` | M6 sync | success (43580701559) |
| `MEDICAL_HUB_DOCUMENT_SERVICE` | initial | baseline | success (43578395301) |

*(This session adds deployment consolidation into `MEDICAL_HUB_NJ_BE/deploy`, M7 completion doc updates, and requires new commits/pushes; rerun/confirm CI after push.)*

## Gate status
- **M5:** pending (`FHR-052` mobile HTTPS/device evidence; target deploy/operational E2E).
- **M6:** pending (`FHR-060` target-environment/mobile critical journeys).
- **M7:** tasks complete with local/workspace evidence; **production release conditional** on target-environment prerequisites (enforced auth, encrypted off-host scheduled backups, host-level DR/reboot/alerts, independent pentest/remediation closure). **No real family records before gates pass.**

## Next recommended actions
1. Commit/push `MEDICAL_HUB_NJ_BE` (deploy consolidation + any fixes), `MEDICAL_HUB_DOCS` (this reconciliation), confirm CI green.
2. Capture `FHR-052` mobile-browser HTTPS/device evidence and complete `FHR-060` target-environment E2E/release-blocker triage.
3. Execute target-environment operational prerequisites for production: enable enforced auth, configure scheduled encrypted off-host backups, run host-level DR/reboot/alert validation, and complete independent penetration/remediation closure and formal sign-off before any real records.
