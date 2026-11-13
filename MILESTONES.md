# Milestones and Exit Gates

A milestone is complete only when its tasks are evidence-backed and its exit gate passes.

## M0 — Product & Architecture Foundation

Task range: FHR-001–FHR-010 (10 tasks).

- [ ] [FHR-001 — Confirm product scope and non-goals](roadmap/tasks/FHR-001.md)
- [ ] [FHR-002 — Confirm service boundaries and ownership](roadmap/tasks/FHR-002.md)
- [ ] [FHR-003 — Confirm hosting hardware and operating constraints](roadmap/tasks/FHR-003.md)
- [ ] [FHR-004 — Create architecture decision records (ADRs)](roadmap/tasks/FHR-004.md)
- [ ] [FHR-005 — Define data classification and threat model](roadmap/tasks/FHR-005.md)
- [ ] [FHR-006 — Define repository strategy](roadmap/tasks/FHR-006.md)
- [ ] [FHR-007 — Define API and event contract conventions](roadmap/tasks/FHR-007.md)
- [ ] [FHR-008 — Choose local container runtime](roadmap/tasks/FHR-008.md)
- [ ] [FHR-009 — Define local development and environment strategy](roadmap/tasks/FHR-009.md)
- [ ] [FHR-010 — Define engineering standards](roadmap/tasks/FHR-010.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M1 — Platform & Identity

Task range: FHR-011–FHR-021 (11 tasks).

- [ ] [FHR-011 — Create deployment-infra repository](roadmap/tasks/FHR-011.md)
- [ ] [FHR-012 — Provision PostgreSQL](roadmap/tasks/FHR-012.md)
- [ ] [FHR-013 — Provision reverse proxy / private ingress](roadmap/tasks/FHR-013.md)
- [ ] [FHR-014 — Set up Tailscale access model](roadmap/tasks/FHR-014.md)
- [ ] [FHR-015 — Create clinical-api repository](roadmap/tasks/FHR-015.md)
- [ ] [FHR-016 — Create web-pwa repository](roadmap/tasks/FHR-016.md)
- [ ] [FHR-017 — Implement authentication](roadmap/tasks/FHR-017.md)
- [ ] [FHR-018 — Implement family membership and RBAC](roadmap/tasks/FHR-018.md)
- [ ] [FHR-019 — Implement audit event foundation](roadmap/tasks/FHR-019.md)
- [ ] [FHR-020 — Build application shell and navigation](roadmap/tasks/FHR-020.md)
- [ ] [FHR-021 — Add automated test foundation](roadmap/tasks/FHR-021.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M2 — Family & Patient Registry

Task range: FHR-022–FHR-027 (6 tasks).

- [ ] [FHR-022 — Design identity and patient schema](roadmap/tasks/FHR-022.md)
- [ ] [FHR-023 — Implement family workspace APIs](roadmap/tasks/FHR-023.md)
- [ ] [FHR-024 — Implement patient profile APIs](roadmap/tasks/FHR-024.md)
- [ ] [FHR-025 — Build family member management UI](roadmap/tasks/FHR-025.md)
- [ ] [FHR-026 — Model allergies and medical background](roadmap/tasks/FHR-026.md)
- [ ] [FHR-027 — Test patient-level access isolation](roadmap/tasks/FHR-027.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M3 — Clinical Taxonomy & Case Management

Task range: FHR-028–FHR-035 (8 tasks).

- [ ] [FHR-028 — Design speciality and document taxonomy](roadmap/tasks/FHR-028.md)
- [ ] [FHR-029 — Implement speciality management APIs](roadmap/tasks/FHR-029.md)
- [ ] [FHR-030 — Design medical case schema](roadmap/tasks/FHR-030.md)
- [ ] [FHR-031 — Implement case management APIs](roadmap/tasks/FHR-031.md)
- [ ] [FHR-032 — Design doctor, hospital and laboratory records](roadmap/tasks/FHR-032.md)
- [ ] [FHR-033 — Implement provider management APIs](roadmap/tasks/FHR-033.md)
- [ ] [FHR-034 — Build speciality and provider screens](roadmap/tasks/FHR-034.md)
- [ ] [FHR-035 — Build case management UI](roadmap/tasks/FHR-035.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M4 — Encounters & Structured Clinical Records

Task range: FHR-036–FHR-044 (9 tasks).

- [ ] [FHR-036 — Design encounter schema](roadmap/tasks/FHR-036.md)
- [ ] [FHR-037 — Implement encounter APIs](roadmap/tasks/FHR-037.md)
- [ ] [FHR-038 — Design diagnosis/condition records](roadmap/tasks/FHR-038.md)
- [ ] [FHR-039 — Design medication and prescription records](roadmap/tasks/FHR-039.md)
- [ ] [FHR-040 — Design investigation and observation records](roadmap/tasks/FHR-040.md)
- [ ] [FHR-041 — Design procedure and immunisation records](roadmap/tasks/FHR-041.md)
- [ ] [FHR-042 — Implement clinical record APIs](roadmap/tasks/FHR-042.md)
- [ ] [FHR-043 — Build clinical record entry forms](roadmap/tasks/FHR-043.md)
- [ ] [FHR-044 — Implement source and verification workflow](roadmap/tasks/FHR-044.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M5 — Document Management & Mobile Capture

Task range: FHR-045–FHR-054 (10 tasks).

- [ ] [FHR-045 — Define document service boundary and storage contract](roadmap/tasks/FHR-045.md)
- [ ] [FHR-046 — Create document-service repository](roadmap/tasks/FHR-046.md)
- [ ] [FHR-047 — Design document metadata and version schema](roadmap/tasks/FHR-047.md)
- [ ] [FHR-048 — Implement filesystem storage adapter](roadmap/tasks/FHR-048.md)
- [ ] [FHR-049 — Implement secure upload/download APIs](roadmap/tasks/FHR-049.md)
- [ ] [FHR-050 — Implement document metadata and linking APIs](roadmap/tasks/FHR-050.md)
- [ ] [FHR-051 — Build document upload and management UI](roadmap/tasks/FHR-051.md)
- [ ] [FHR-052 — Implement mobile camera capture and multipage workflow](roadmap/tasks/FHR-052.md)
- [ ] [FHR-053 — Implement document versioning and duplicate detection](roadmap/tasks/FHR-053.md)
- [ ] [FHR-054 — Harden document handling](roadmap/tasks/FHR-054.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M6 — Timeline, Search & User Experience

Task range: FHR-055–FHR-061 (7 tasks).

- [ ] [FHR-055 — Implement unified patient timeline API](roadmap/tasks/FHR-055.md)
- [ ] [FHR-056 — Implement metadata and full-text search baseline](roadmap/tasks/FHR-056.md)
- [ ] [FHR-057 — Build patient overview dashboard](roadmap/tasks/FHR-057.md)
- [ ] [FHR-058 — Build unified medical timeline](roadmap/tasks/FHR-058.md)
- [ ] [FHR-059 — Build case detail workspace](roadmap/tasks/FHR-059.md)
- [ ] [FHR-060 — Conduct end-to-end workflow testing](roadmap/tasks/FHR-060.md)
- [ ] [FHR-061 — Usability and accessibility pass](roadmap/tasks/FHR-061.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M7 — Backup, Recovery & Production Hardening

Task range: FHR-062–FHR-069 (8 tasks).

- [ ] [FHR-062 — Implement PostgreSQL backup automation](roadmap/tasks/FHR-062.md)
- [ ] [FHR-063 — Implement document backup automation](roadmap/tasks/FHR-063.md)
- [ ] [FHR-064 — Implement coordinated recovery procedure](roadmap/tasks/FHR-064.md)
- [ ] [FHR-065 — Perform security review and penetration-style tests](roadmap/tasks/FHR-065.md)
- [ ] [FHR-066 — Configure host reliability](roadmap/tasks/FHR-066.md)
- [ ] [FHR-067 — Create operational runbooks](roadmap/tasks/FHR-067.md)
- [ ] [FHR-068 — Run family pilot with synthetic then approved records](roadmap/tasks/FHR-068.md)
- [ ] [FHR-069 — MVP release gate and sign-off](roadmap/tasks/FHR-069.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M8 — Document Intelligence (Post-MVP)

Task range: FHR-070–FHR-075 (6 tasks).

- [ ] [FHR-070 — Create AI service boundary and data contracts](roadmap/tasks/FHR-070.md)
- [ ] [FHR-071 — Implement OCR pipeline](roadmap/tasks/FHR-071.md)
- [ ] [FHR-072 — Implement document classification suggestions](roadmap/tasks/FHR-072.md)
- [ ] [FHR-073 — Implement structured clinical extraction proposals](roadmap/tasks/FHR-073.md)
- [ ] [FHR-074 — Build human verification UI](roadmap/tasks/FHR-074.md)
- [ ] [FHR-075 — Create processing queue and retry model](roadmap/tasks/FHR-075.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M9 — Conversational RAG

Task range: FHR-076–FHR-081 (6 tasks).

- [ ] [FHR-076 — Define retrieval permissions and safety contract](roadmap/tasks/FHR-076.md)
- [ ] [FHR-077 — Design chunking and embedding pipeline](roadmap/tasks/FHR-077.md)
- [ ] [FHR-078 — Implement hybrid retrieval](roadmap/tasks/FHR-078.md)
- [ ] [FHR-079 — Integrate local LLM runtime](roadmap/tasks/FHR-079.md)
- [ ] [FHR-080 — Build conversational API and UI](roadmap/tasks/FHR-080.md)
- [ ] [FHR-081 — Evaluate clinical RAG quality and safety](roadmap/tasks/FHR-081.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

## M10 — Advanced Clinical Workflows

Task range: FHR-082–FHR-086 (5 tasks).

- [ ] [FHR-082 — Add appointment management](roadmap/tasks/FHR-082.md)
- [ ] [FHR-083 — Add medication schedule and reminders](roadmap/tasks/FHR-083.md)
- [ ] [FHR-084 — Add lab result trend visualisation](roadmap/tasks/FHR-084.md)
- [ ] [FHR-085 — Add insurance and claims records](roadmap/tasks/FHR-085.md)
- [ ] [FHR-086 — Evaluate FHIR export/import](roadmap/tasks/FHR-086.md)

**Exit gate:** Review all acceptance criteria, run phase-level end-to-end and security tests, confirm documentation/operational readiness, and record evidence in `PROJECT_STATE.md`.

