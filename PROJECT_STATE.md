# Project State — Medical Hub

> This file is the durable handoff between agents and development sessions. Update it after every work session. Only record verified state.

- **Last updated:** 2026-11-14 (FHR-052/FHR-060 implementation + local/desktop verification recorded; tasks remain in progress pending external device/target acceptance; M7 local verification complete)
- **Current milestone:** **M5** 9/10 done, 1 in progress (`FHR-052`, gate pending). **M6** 6/7 done, 1 in progress (`FHR-060`, gate pending). **M7** 8/8 done (implementation + local/workspace verification; production/target prerequisites remain).
- **Overall status:** M0–M1 documented as done (21, exit gates unverified). M2–M4 completed (local/integration-verified). M5: 9/10 done, 1 in progress. M6: 6/7 done, 1 in progress. M7: 8/8 done. **65/86 done, 2 in progress, 19 backlog.**
- **Project directive (owner):** build/run **without authentication** now (`AUTH_DISABLED=true` runtime). Enforcement-capable authz/signed-download/service-validation paths implemented and integration-tested; **enable/integrate real auth/service credentials in target environment before any real records**.
- **Active task IDs:** FHR-052, FHR-060
- **Not complete (external prerequisites):** (1) **FHR-052** — supported **physical mobile-browser camera capture over trusted HTTPS** acceptance evidence (permission prompts, capture, reorder/retake, quality checks, assemble single PDF, upload/retry) not executed in this environment. (2) **FHR-060** — **mobile HTTPS/device critical journeys** and **target-environment desktop+mobile operational E2E/deployment validation/release-blocker closure** not executed (depends on FHR-052 and target infra/credentials). (3) **Production gates:** enforced auth runtime, scheduled encrypted off-host backups and host-level DR/reboot/alert validation, independent penetration/remediation closure and formal sign-off. **No real patient/family records before gates pass.**
- **Latest documentation baseline:** M5/M6/M7 tasks, milestones, and state updated 2026-11-14; `ROADMAP.md` regenerated from task frontmatter.
- **Current deployed version:** none recorded/verified (local dev/runtime and deployment scaffolding only)
- **Database migration state (local dev):** Docker `medical-hub-postgres` (`postgres:18-alpine`, `localhost:55432`, `medical_hub`). Applied/recorded: **002–005** (BE) and **006** (document service).
- **API contract versions:** BE **`0.6.0-m6-progress` (66 paths)**, document service **`0.2.0-m5-progress` (9 paths)**, canonical contracts synced/validated **PASS**.
- **Evidence/triage:** `MEDICAL_HUB_NJ_BE/deploy/evidence/E2E_FHR052_FHR060_2026-11-14.md` (implementation + local/desktop/API/browser verification, synthetic pilot, triage, device/target acceptance checklists).

## Implementation artifacts (consolidated)
- **`MEDICAL_HUB_NJ_BE/deploy/`**: compose (config PASS), env template, backup/restore/verify/Restic-wrapper/coordinated-recovery/health/disk scripts (`bash -n` PASS), runbooks (operations/recovery/pilot/release sign-off), host-reliability configs, security checklist/report, E2E evidence report.
- **Service container support:** `MEDICAL_HUB_NJ_BE/Dockerfile`, `.dockerignore`; `MEDICAL_HUB_RE_FE/Dockerfile`, `nginx.conf`, `.dockerignore`.
- **FE UI:** collapsible floating sidebar (`SidebarLayout.tsx`, shadcn tokens) and Documents capture flow with secure-context guidance, multipage PDF assembly, quality checks, queue/retry.

## Verification evidence (2026-11-14, local/workspace)
- **Automated:** BE integration **17/17 PASS**, doc-service **4/4 PASS**, BE/FE builds PASS, contracts PASS (66+9).
- **Operational smokes:** BE/doc `/health` 200, FE 200; upload 201, get 200, download 200 (`Accept-Ranges`), range 206.
- **M7 local:** backup/restore/checksum/integrity verified, staging restore checksum match, **clean-DB restore demonstrated**, coordinated recovery artifacts verified; scoped security review retained; BE/doc `npm audit --omit=dev` 0 vulns.
- **FHR-052 (implemented, not fully accepted):** capture/multipage/PDF/quality/retry implemented and verified on localhost secure context + build/smokes; **physical mobile-browser HTTPS/device acceptance not executed**.
- **FHR-060 (partially verified):** desktop/local API E2E and synthetic pilot PASS (timeline/search verified), automated/UI checks PASS, triage recorded; **mobile HTTPS/device and target-environment operational E2E not executed**.

## Commits / CI (recent)
| Repo | Commit | Notes | CI |
|---|---|---|---|
| `MEDICAL_HUB_DOCS` | `ad2f5d1` | FHR-052/060 reconciliation (to be corrected) | success (43594408660) |
| `MEDICAL_HUB_RE_FE` | `b9b58a4` | secure-context guidance | pushed |
| `MEDICAL_HUB_NJ_BE` | `2407f21` | E2E evidence report | pushed |
| `MEDICAL_HUB_NJ_BE` | `7a7f6fc` | deploy consolidation | success (43593679004) |
| `MEDICAL_HUB_API_CONTRACTS` | `4b926f1` | M6 sync | success (43580701559) |

*(This correction updates docs to reflect FHR-052/FHR-060 as not complete; commit/push required.)*

## Next recommended actions
1. Commit/push this docs correction and confirm CI green.
2. Execute FHR-052 supported physical mobile-browser HTTPS/device acceptance and capture evidence.
3. Execute FHR-060 mobile HTTPS/device and target-environment desktop+mobile operational E2E, triage/close release blockers.
4. Complete production prerequisites (enforced auth, encrypted off-host scheduled backups, host-level DR/reboot/alerts, independent pentest/remediation, formal sign-off) before any real records.
