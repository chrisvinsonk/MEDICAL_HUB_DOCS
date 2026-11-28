# M8/M9 Implementation Plan — Document Intelligence and Conversational RAG

> Companion to `roadmap/IMPLEMENTATION_PLAN.md`. This document records the completed requirements review, owner-confirmed decisions and implemented status for FHR-070–FHR-081. Task Markdown files remain the canonical execution tracker.

**Plan completed:** 2026-11-28  
**Scope:** M8 Document Intelligence (FHR-070–075) and M9 Conversational RAG (FHR-076–081), all 12 tasks, executed in dependency order.  
**Data rule:** Synthetic data only. No real patient/family records until the production gates in `PROJECT_STATE.md` pass.  
**Model rule:** Local inference only. No external model API or cloud fallback.  
**Clinical-integrity rule:** The AI service emits proposals and evidence; the Clinical API remains the sole source of truth for verified clinical records.

## 1. Confirmed decisions

| Decision | Owner-confirmed choice |
|---|---|
| Service stack | New independent `MEDICAL_HUB_AI_SERVICE` repo: Python 3.12, FastAPI, Pydantic v2, psycopg3, SQL migrations in an `ai` schema, DB-backed job queue/worker. No Redis initially. |
| OCR | LiteParse with the local OCRia-nano-1 CPU model for all PDF text: native PDF text-layer items are retained with `native` provenance; OCRia recognises missing/unreadable text. English is the initial evaluation target, but OCRia auto-detects script per line and exposes no `ocr_language` control. Tesseract is explicitly disabled; absent model weights fail closed. OCRia-nano-1 weights use a modified OpenRAIL licence (personal/research use), so commercial/licensing review is required before production or real records. |
| Embeddings/retrieval | Local `sentence-transformers` embeddings, PostgreSQL FTS + pgvector, versioned/rebuildable chunks and vectors. Reranker optional and versioned. |
| LLM runtime | Ollama with a local 3B-class model. Benchmarked and pinned to `qwen2.5:3b-instruct-q4_K_M` (Q4_K_M, digest `357c53fb659c5076de1d65ccb0b397446227b71a42be9d1603d46168015c9e4b`). Qwen Research non-commercial terms require a production licence gate. |
| Host hardware | "Current laptop"; treat specs as unconfirmed. FHR-079 must record measured memory/latency before pinning a model. |
| Auth/scope | Defer **external auth provider integration only**. Keep current `AUTH_DISABLED=true` runtime; implement a server-side dev-header scope seam (`x-family-id`, `x-user-id`) that fails closed when real auth is enabled. No browser-supplied or vector-metadata scope is trusted. |
| Contracts | AI repo owns its OpenAPI 3.0.3 document; a canonical copy is validated in `MEDICAL_HUB_NJ_BE/contracts` as today. New paths use an `/v1/ai/...` prefix to avoid the existing FE proxy route for `/v1/documents/*`. |
| Sequencing | All 12 tasks, one small work package per run, in corrected dependency order. |

## 2. Service boundary

`MEDICAL_HUB_AI_SERVICE` owns OCR jobs and artifacts, classification/extraction proposals, chunks/embeddings, retrieval/reranking, RAG orchestration and citations. It does **not** own login/session authority, patient permission policy, verified diagnoses/medications/observations, or direct writes to authoritative clinical tables.

Data flow:

1. Browser requests scoped document work through the FE API client using `VITE_AI_BASE_URL`.
2. AI service derives patient/case scope from trusted server context (dev header seam now; external auth seam later) and asks the Document Service through a least-privilege internal contract for document content.
3. AI service stores derived artifacts (OCR text, proposals, chunks, embeddings, jobs) in the `ai` schema only.
4. Approved proposals are submitted to the Clinical API, which creates verified records with provenance. AI never writes verified clinical tables directly.
5. RAG answers cite immutable document version + page + text span, or explicitly abstain when evidence is absent.

AI failure must not disable clinical records or document workflows. Vector indexes are derived, rebuildable, and never a security boundary.

## 3. Contract surface

All paths are OpenAPI 3.0.3, JSON except binary, `/v1/ai` base, UUID IDs, ISO 8601 instants, `YYYY-MM-DD` clinical dates, stable error envelope with `code`, `message` and request ID, idempotency keys on retriable creates, and version metadata on proposal reads.

Final path inventory (16 paths in `MEDICAL_HUB_AI_SERVICE/contracts/openapi.json`, version `0.9.0-m9-rag`; canonical copy validated in `MEDICAL_HUB_NJ_BE/contracts`):

- `POST /v1/ai/jobs` — enqueue OCR/classification/extraction/reindex work; idempotency key required.
- `GET /v1/ai/jobs/{jobId}` — job status, retry count, failure state, cancellation state.
- `GET /v1/ai/documents/{documentVersionId}/jobs` — scoped per-document job status.
- `POST /v1/ai/jobs/{jobId}/cancel`, `POST /v1/ai/jobs/{jobId}/retry` — scoped cancellation and retry.
- `GET /v1/ai/documents/{documentVersionId}/classification-proposals`
- `GET /v1/ai/documents/{documentVersionId}/extraction-proposals`
- `GET /v1/ai/review-queue` — scoped list of proposals requiring human review.
- `POST /v1/ai/documents/{documentVersionId}/extraction-proposals/{proposalId}/review` — approve/edit/reject; approval delegates authoritative write to Clinical API.
- `POST /v1/ai/retrieval/search` — scoped hybrid retrieval returning citable evidence.
- `POST /v1/ai/patients/{patientId}/assistant/messages` — conversational thread message; case scope selected server-side.
- `GET /v1/ai/patients/{patientId}/assistant/threads/{threadId}`
- `POST /internal/v1/ai-approvals` — Clinical API service-token-only authoritative write for human-approved proposals.
- Internal Document Service contract: `GET /internal/v1/documents/{versionId}/content` and `/metadata` require a service token plus scoped family/user/job/request headers; no document content in logs.

The FE proxy (`vite.config.ts` and `nginx.conf`) needs an `/v1/ai` route before the existing `/v1/documents` rule.

## 4. Corrected dependency graph

Body dependencies are made authoritative in task frontmatter. Gaps are closed as follows:

- FHR-074 adds FHR-073 (it verifies extraction proposals).
- FHR-077 adds FHR-071 and FHR-076 (it needs OCR text and the permission contract).
- FHR-080 adds FHR-078 and FHR-079 (it needs retrieval and local LLM).
- FHR-081 adds FHR-079 and FHR-080 (answer quality and escalation need the runtime and UI).

Execution order:

1. **FHR-070** — AI service boundary, ADR, OpenAPI/schemas, repo skeleton, Compose/CI scaffold.
2. **FHR-071** — OCR pipeline (depends on FHR-047, FHR-068).
3. **FHR-072** — Classification proposals (depends on FHR-069).
4. **FHR-073** — Structured extraction proposals (depends on FHR-069).
5. **FHR-075** — Processing queue and retry model (depends on FHR-068).
6. **FHR-074** — Human verification UI (depends on FHR-070, FHR-071, FHR-073).
7. **FHR-076** — Retrieval permissions and safety contract (depends on FHR-020, FHR-068).
8. **FHR-077** — Chunking and embedding pipeline (depends on FHR-069, FHR-074, FHR-071, FHR-076).
9. **FHR-078** — Hybrid retrieval (depends on FHR-075, FHR-077).
10. **FHR-079** — Local LLM runtime (depends on FHR-075, FHR-078 for benchmark corpus).
11. **FHR-080** — Conversational API and UI (depends on FHR-076, FHR-077, FHR-078, FHR-079).
12. **FHR-081** — RAG quality/safety evaluation (depends on FHR-078, FHR-079, FHR-080).

FHR-068/FHR-069 are accepted as satisfied for development with their production blockers explicitly carried forward; no approved or real records may be used.

## 5. Work packages

### FHR-070 — Service boundary and data contracts
Deliver independent FastAPI repo with health/readiness endpoints, `/openapi.json`, versioned Pydantic/JSON Schema proposal models, ADR for the new service, `ai` schema migration skeleton, least-privilege DB role template, Compose/CI scaffold, synthetic-data test suite, and negative test proving the service cannot write clinical tables. Contract published to AI repo and copied/validated in BE contracts.

### FHR-071 — OCR pipeline
Local LiteParse + OCRia-nano-1 parsing: native PDF text-layer items retained with `native` provenance and confidence 1.0; OCRia used where text is missing/unreadable; page numbers, dimensions, text items/bounding boxes and canonical text offsets preserved; pipeline/model/schema version metadata; original bytes unchanged; explicit failure states (`invalid_document`, `model_unavailable`, `parse_failed`, `timeout`, `page_error`); scope-filtered derived artifacts in the `ai` schema; synthetic digital and scanned PDF fixtures. No Tesseract fallback, no external OCR service, and no `ocr_language` flag (OCRia auto-detects script per line; English-only remains an evaluation constraint). Model weights are licensed separately from Apache-2.0 LiteParse; licensing review is a production gate.

### FHR-072 — Classification suggestions
Classify prescription, lab report, imaging report, discharge summary, invoice, insurance, referral, unknown; confidence + rationale; versioned proposal schema; threshold and review-queue constants owned by the AI service; low-confidence/unknown never auto-commit. Implemented with deterministic local cue scoring (`rules-2026-11-28.1`) until the LLM runtime arrives. Numeric thresholds recorded in FHR-072: `MIN_CONFIDENCE=0.70`, `UNKNOWN_CONFIDENCE=0.25`, `MIN_CUES=2`, confidence `min(0.95, 0.55 + 0.1*(matches-1))`; review queue is server-scoped.

### FHR-073 — Structured extraction proposals
Schema-validated dates, patient identity clues, provider, facility, diagnosis text, medication orders, test names/results/units/reference ranges. Every field carries page/span and confidence; raw text, units and ranges preserved; no verified write without approval.

### FHR-075 — Processing queue and retry model
Implemented with PostgreSQL `ai.ai_jobs` table containing idempotency key, status, attempts, backoff due time, dead-letter state, cancellation, per-document status, scope and correlation ID. Claims use `FOR UPDATE SKIP LOCKED`; `MAX_ATTEMPTS=3`, backoff `min(60, 2 ** attempts)` seconds, non-retryable failures dead-letter immediately. Duplicate scoped idempotency keys return the original job; a reused key with a different payload returns 409. Worker handlers reuse the idempotent OCR/classification/extraction repositories so duplicate jobs cannot duplicate proposed or verified records. Redis is not introduced.

### FHR-074 — Human verification UI (implemented)
Implemented `AiVerificationModule.tsx` with side-by-side OCR pages and editable extracted fields, patient/case resolution, approve/edit/reject and decision history. The AI review endpoint records rejection history and keeps proposals in review on Clinical API failure. Approved values are written only by `POST /internal/v1/ai-approvals` in the Clinical API, which requires `AI_SERVICE_TOKEN`, scoped headers and `clinical:write`, is idempotent, writes version/page/span provenance and audit, and is covered by migration `20261128_013_ai_approval_provenance.sql` plus a 3/3 integration suite.

### FHR-076 — Retrieval permissions and safety contract (implemented)
`app/retrieval/permissions.py` derives a server-side `ScopeFilter`, checks active membership/patient permission and denies with `PatientAccessDenied` before retrieval. `app/retrieval/safety.py` escapes document evidence, validates citations against retrieved spans, detects prompt injection, surfaces dated conflicts/escalation and returns `NO_EVIDENCE_ANSWER` when evidence is absent. Negative tests prove isolation.

### FHR-077 — Chunking and embeddings (implemented)
`CHUNK_PIPELINE_VERSION=chunks-page-aware-2026-11-28.1`; page/section-aware chunks preserve document ID, version, patient, case, encounter, date, speciality, page and offsets. `embed`/`reindex` jobs rebuild versioned local `sentence-transformers` vectors from OCR artifacts in migration `20261128_006_rag_and_approvals.sql`. Derived chunks/vectors are rebuildable and never an authorisation boundary.

### FHR-078 — Hybrid retrieval (implemented)
`POST /v1/ai/retrieval/search` applies server-derived metadata filters before PostgreSQL FTS + pgvector ranking (`RETRIEVAL_VERSION=hybrid-fts-pgvector-rrf-2026-11-28.1`, minimum FTS 0.25, vector 0.35). `LexicalReranker` is optional and versioned; logs contain ranking/filter metadata only. Compose uses `pgvector/pgvector:pg18-trixie`; negative cross-patient retrieval tests pass.

### FHR-079 — Local LLM runtime (implemented; benchmarked)
`OllamaRuntime` enforces `OLLAMA_ALLOWED_HOSTS`, memory/timeout caps and fail-closed `model_unavailable`, `llm_external_url_rejected` and `llm_unavailable` errors. Prompts are versioned as `PROMPT_VERSION=rag-answer-2026-11-28.2` (few-shot citation marker format added after the pinned local model emitted `[H1]` instead of `[1]`; the parser also normalises H/E-prefixed markers to plain numbered citations only when they resolve to retrieved spans). `scripts/benchmark_llm.py` measured the local host: `qwen2.5:3b-instruct-q4_K_M` (3.1B, Q4_K_M, digest `357c53fb…`), 3 synthetic prompts, mean 11.9 s, max 19.2787 s, peak traced 2,688,822 bytes, `num_ctx=4096`. The model/quantisation is pinned; no external fallback exists. Qwen Research non-commercial terms require a production licence gate.

### FHR-080 — Conversational API and UI (implemented)
Patient/case-scoped assistant threads and message routes enforce `ThreadAccessDenied` server-side. Answers use grounded citations, `NO_EVIDENCE_ANSWER`, conflict/escalation output and a disclaimer. FE assistant cards render evidence and deep links (`#documents?doc=<version-id>&page=<n>`); document view validates the session-only link payload against the active family/patient before showing evidence.

### FHR-081 — Evaluation (implemented)
`eval/rag_cases.json` isolates each synthetic case in its own family/user workspace; `scripts/evaluate_rag.py` measures retrieval hit rate, citation validity, missing-evidence abstention, leakage, disclaimer coverage and conflict escalation against recorded thresholds. Generated `eval/rag_metrics.json` reports all rates at 1.0 and `leakage_count=0` with `passed=true`.

## 6. Cross-cutting acceptance gates

Every task must record automated tests, lint/type/build, negative authorisation tests where patient data is involved, and exact commands/results. Cross-repo changes follow contract-first policy. Each completed task updates its own frontmatter/body, `PROJECT_STATE.md`, and the generated `ROADMAP.md`. Phase release gates in `MILESTONES.md` are updated only after their acceptance criteria and release conditions pass.

Production gates from `PROJECT_STATE.md` remain independent of M8/M9 task completion: enforced auth runtime, encrypted off-host scheduled backups, host DR/reboot/alert validation, independent pentest/remediation closure, formal sign-off, OCRia-nano-1 OpenRAIL review and Qwen RESEARCH licence review. No real records before those gates pass.

## 7. Completed status and verification (2026-11-28)

- All 12 tasks FHR-070–FHR-081 are `done` in canonical task frontmatter; `ROADMAP.md` reports M8 6/6 and M9 6/6.
- AI service version is `0.9.0-m9-rag`; schema `2026-11-28.9`; contract has 16 paths. Cross-repo validation passes at 175 paths across four canonical contract files.
- Final local verification: AI `ruff` PASS, `pytest` 78/78 PASS, `evaluate_rag.py` `passed=true`; Document Service build/contract and 5/5 integration PASS; BE contract validation and new approval suite 3/3 PASS; FE `npm run build` PASS; Compose config PASS.
- Data remains synthetic. No external model API, cloud fallback or real patient/family record was used.
- Carry-forwards: reconcile nine pre-existing legacy BE integration failures and clear the production gates in `PROJECT_STATE.md`, including both AI model licence reviews.
