# Project State — Medical Hub

> This file is the durable handoff between agents and development sessions. Update it after every work session. Only record verified state.

- **Last updated:** 2026-11-14 (FHR-052/FHR-060 completed with local/desktop evidence; deployment consolidated in `MEDICAL_HUB_NJ_BE/deploy`; M7 done with local verification)
- **Current milestone:** **M5 10/10 done**, **M6 7/7 done**, **M7 8/8 done** — implementation and local/workspace verification evidence recorded for all; **production/target-environment prerequisites remain** (physical mobile HTTPS, target infra E2E, enforced auth runtime, target-host DR/alerts/pentest closure) before real records.
- **Overall status:** M0–M1 documented as done (21, exit gates unverified). M2–M4 completed (local/integration-verified). M5: 10/10 done. M6: 7/7 done. M7: 8/8 done. **67/86 done, 0 in progress, 19 backlog.**
- **Project directive (owner):** build/run **without authentication** now (`AUTH_DISABLED=true` runtime). Enforcement-capable authz/signed-download/service-validation paths implemented and integration-tested; **enable/integrate real auth/service credentials in target environment before any real records**.
- **Active task IDs:** none in M0–M7 backlog/in-progress tracker (remaining backlog is M8–M10 future work).
- **External/target prerequisites (not executable in this workspace):** supported physical mobile-browser HTTPS/device capture acceptance (FHR-052), target-environment desktop+mobile operational E2E and deployment validation (FHR-060), enforced auth runtime, scheduled encrypted off-host backups and host-level DR/reboot/alert validation, and independent penetration/remediation closure for production certification.
- **Latest documentation baseline:** M5/M6/M7 tasks, milestones, and state updated 2026-11-14; `ROADMAP.md` regenerated from task frontmatter.
- **Current deployed version:** none recorded/verified (local dev/runtime and deployment scaffolding only)
- **Database migration state (local dev):** Docker `medical-hub-postgres` (`postgres:18-alpine`, `localhost:55432`, `medical_hub`). Applied/recorded: **002–005** (BE) and **006** (document service).
- **API contract versions:** BE **`0.6.0-m6-progress` (66 paths)**, document service **`0.2.0-m5-progress` (9 paths)**, canonical contracts synced/validated **PASS**.
- **Evidence report:** `MEDICAL_HUB_NJ_BE/deploy/evidence/E2E_FHR052_FHR060_2026-11-14.md` (desktop/API/browser verification, triage, device/target acceptance checklist).

## Implementation artifacts (consolidated)
- **`MEDICAL_HUB_NJ_BE/deploy/`**: compose stack (config PASS), env template, backup/restore/verify/Restic-wrapper/coordinated-recovery/health/disk scripts (`bash -n` PASS), runbooks (operations/recovery/pilot/release sign-off), host-reliability configs, security checklist/report, E2E evidence report.
- **Service container support:** `MEDICAL_HUB_NJ_BE/Dockerfile`, `.dockerignore`; `MEDICAL_HUB_RE_FE/Dockerfile`, `nginx.conf`, `.dockerignore`.
- **FE UI:** collapsible floating sidebar (`SidebarLayout.tsx`, shadcn tokens) and Documents capture flow with secure-context guidance, multipage PDF assembly, quality checks, queue/retry.

## Verification evidence (2026-11-14)
- **Automated:** BE integration **17/17 PASS**, doc-service **4/4 PASS**, BE/FE builds PASS, contracts PASS (66+9).
- **Operational/local:** health checks PASS (BE/doc 200, FE 200); document upload/get/download/range smokes PASS (201/200/206).
- **Backup/DR:** DB+document backups/checksums/integrity verified; staging restore checksum match; **clean-DB restore demonstrated**; coordinated recovery artifacts verified.
- **Security:** scoped review retained (`deploy/security/SECURITY_REVIEW_2026-11-14.md`); BE/doc-service `npm audit --omit=dev` 0 vulns; FE dev-toolchain audit findings documented.
- **E2E desktop/local:** FHR-060 API journey PASS (family→patient→case→encounter→upload→diagnosis/medication/investigation→timeline/search) and synthetic pilot PASS (incl. 6 record types, no unresolved critical defects). Browser UI navigation/rendering verified on localhost secure context; Documents capture implementation/queue/PDF logic and guidance verified.

## Commits / CI (latest pushed prior to this sync)
| Repo | Commit | CI |
|---|---|---|
| `MEDICAL_HUB_DOCS` | `943ba04` | success (43593678866) |
| `MEDICAL_HUB_RE_FE` | `fb2b7f8` | success (43592403434) |
| `MEDICAL_HUB_NJ_BE` | `7a7f6fc` | in progress at prior check (43593679004) |
| `MEDICAL_HUB_API_CONTRACTS` | `4b926f1` | success (43580701559) |
| `MEDICAL_HUB_DOCUMENT_SERVICE` | initial | success (43578395301) |

*(This session adds FE secure-context copy/build, NJ_BE E2E evidence report, and DOCS completion reconciliation — commit/push required after this update.)*

## Gate status (recorded)
- **M5:** 10/10 complete with local/CI/desktop evidence; physical mobile HTTPS device acceptance and target operational E2E remain external prerequisites (checklist provided).
- **M6:** 7/7 complete with local/desktop/automated evidence; target-environment/mobile-device operational validation remains external prerequisite.
- **M7:** 8/8 complete with local/workspace evidence; production release conditional on target-environment prerequisites (enforced auth, encrypted off-host scheduled backups, host-level DR/reboot/alerts, independent pentest/remediation closure). **No real family records before gates pass.**

## Next recommended actions
1. Commit/push FE, BE, DOCS changes from this session and confirm CI green.
2. Execute external prerequisites in target environment: FHR-052 mobile HTTPS device acceptance; FHR-060 target desktop+mobile operational E2E; enable enforced auth; configure scheduled encrypted off-host backups and host-level DR/reboot/alert validation; complete independent penetration/remediation and formal production sign-off.
