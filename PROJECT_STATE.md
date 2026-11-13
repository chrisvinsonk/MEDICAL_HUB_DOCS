# Project State — Medical Hub

> This file is the durable handoff between agents and development sessions. Update it after every work session. Only record verified state.

- **Last updated:** 2026-11-14
- **Current milestone:** M0 — Product & Architecture Foundation
- **Overall status:** Planning baseline prepared; implementation not yet verified
- **Active task IDs:** none
- **Blocked task IDs:** none recorded
- **Latest documentation baseline:** v1.2
- **Current deployed version:** none recorded
- **Database migration state:** not started
- **API contract version:** not established
- **Backup/restore state:** not implemented; must be proven before real family records

## Verified completed work
- Product/architecture documentation baseline assembled.
- 86 roadmap tasks migrated to individual Markdown task files.
- Agent lifecycle and generated roadmap workflow defined.

## Current open decisions
- Confirm exact Mac host and always-on suitability.
- Confirm storage volume and separate encrypted backup target.
- Select container runtime on Apple Silicon.
- Approve private remote access approach (Tailscale or alternative).
- Decide authentication/session and MFA approach.
- Select Document Service framework.
- Confirm private ingress and certificate strategy.
- Finalise encryption/key recovery and retention policy.

## Next recommended actions
1. Review `README.md`, product scope and architecture specs.
2. Resolve M0 open decisions and update/create ADRs.
3. Validate task dependencies and adjust any inaccurate assumptions.
4. Begin only the first dependency-ready M0 task after architecture approval.

## Active work log
_No implementation sessions recorded yet._

## Risks / blockers
- A Mac laptop is not highly available; sleep, power, network and disk reliability need explicit validation.
- Remote access must remain private; do not expose internal services or router ports.
- Medical records are sensitive; no real family records before access-control, encryption and restore gates pass.
