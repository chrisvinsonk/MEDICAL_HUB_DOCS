# MEDICAL_HUB_DOCS — Medical Hub Product & Engineering Source of Truth

**Repository:** `MEDICAL_HUB_DOCS`  
**Product:** Private family clinical records platform  
**Planning baseline:** v1.2  
**Architecture:** Separate repositories and independently deployable services. No monorepo.

This repository is the canonical product, architecture, engineering workflow and development-state source of truth for Medical Hub. It is designed to be read and maintained by both humans and coding agents.

## Start here — mandatory agent reading order

1. [`AGENT_EXECUTION_LIFECYCLE.md`](agent/AGENT_EXECUTION_LIFECYCLE.md) — end-to-end rules for planning, coding, testing, tracking and handoff.
2. [`agent/AGENT_WORKING_AGREEMENT.md`](agent/AGENT_WORKING_AGREEMENT.md) — non-negotiable agent contract.
3. [`product/PRODUCT_REQUIREMENTS.md`](product/PRODUCT_REQUIREMENTS.md) — product scope and workflows.
4. [`architecture/SYSTEM_ARCHITECTURE.md`](architecture/SYSTEM_ARCHITECTURE.md) — runtime and system design.
5. [`architecture/SERVICE_BOUNDARIES.md`](architecture/SERVICE_BOUNDARIES.md) — repository and service ownership.
6. [`architecture/ARCHITECTURAL_CONSTRAINTS.md`](architecture/ARCHITECTURAL_CONSTRAINTS.md) — constraints that must not be violated.
7. [`data/CLINICAL_DATA_MODEL.md`](data/CLINICAL_DATA_MODEL.md) — clinical domain data model.
8. [`api/API_CONTRACT_STANDARDS.md`](api/API_CONTRACT_STANDARDS.md) — API contract rules.
9. [`security/SECURITY_AND_PRIVACY.md`](security/SECURITY_AND_PRIVACY.md) — security, privacy and clinical safety.
10. [`testing/QUALITY_AND_ACCEPTANCE_STRATEGY.md`](testing/QUALITY_AND_ACCEPTANCE_STRATEGY.md) — testing and release gates.
11. [`PROJECT_STATE.md`](PROJECT_STATE.md) — latest verified project state and next actions.
12. [`ROADMAP.md`](ROADMAP.md) — generated status dashboard; task files are canonical.

## Repository structure

```text
MEDICAL_HUB_DOCS/
├── README.md
├── PROJECT_STATE.md
├── ROADMAP.md                 # generated from task frontmatter
├── MILESTONES.md
├── AGENT_EXECUTION_LIFECYCLE.md
├── product/
├── architecture/
├── adr/
├── data/
├── api/
├── services/
├── security/
├── testing/
├── operations/
├── roadmap/
│   ├── IMPLEMENTATION_PLAN.md
│   ├── CHANGE_CONTROL.md
│   └── tasks/                 # one editable Markdown file per task
├── agent/
└── scripts/
    └── render_roadmap.py
```

## How development tracking works

- Every task is an individual Markdown file under `roadmap/tasks/`.
- YAML frontmatter is the machine-readable task state; Markdown body is the human/agent implementation brief.
- The task file is canonical. Do not maintain a second manually edited task spreadsheet.
- `ROADMAP.md` is generated from task files by `python3 scripts/render_roadmap.py`.
- `PROJECT_STATE.md` is the concise handoff file and must be updated after each work session.
- Git history provides the audit trail for planning/status changes.

## Render and validate the roadmap

Requires Python 3 and PyYAML:

```bash
python3 -m pip install -r scripts/requirements.txt
python3 scripts/render_roadmap.py
python3 scripts/render_roadmap.py --check
```

The renderer validates task IDs and dependency references. `--check` fails if the generated roadmap is stale.

## Repository strategy — no monorepo

Independent repositories are expected:
- `MEDICAL_HUB_RE_FE` — React + Vite frontend (replaces `MEDICAL_HUB_WEB` / `family-health-web`)
- `MEDICAL_HUB_NJ_BE` — Express/AdonisJS backend inclusive of:
  - Clinical API (replaces `MEDICAL_HUB_CLINICAL_API` / `family-health-clinical-api`)
  - Document Service (formerly separate `MEDICAL_HUB_DOCUMENT_SERVICE`)
  - API Contracts (formerly separate `MEDICAL_HUB_NJ_BE` (contracts consolidated))
- `MEDICAL_HUB_AI_SERVICE` (post-MVP) — Python/FastAI service for OCR, embeddings, RAG
- `MEDICAL_HUB_DOCS` (this repository)

Names are proposed conventions; the user may adjust them. Do not create a shared monorepo.

## Decision status

- Confirmed: separate repositories/services; no monorepo; family clinical-records scope; manual document processing for MVP; remote access; hosting category is Mac; ingestion includes upload and camera scanning.
- Proposed: PostgreSQL, AdonisJS clinical API, React PWA, separate Node/TypeScript Document Service, Tailscale/private VPN, private filesystem storage, Python/FastAPI AI service later.
- Open: exact host Mac, disk/backup target, container runtime, auth/session strategy, Document Service framework, ingress implementation and detailed encryption/key-recovery choices.

Do not treat proposed/open items as approved. Resolve them through M0 and ADRs.
