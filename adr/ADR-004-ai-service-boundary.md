# ADR-004: Independent AI Service Boundary

- Status: Accepted (owner decision 2026-11-28)
- Decision: Add `MEDICAL_HUB_AI_SERVICE` as an independent Python/FastAPI service for M8 Document Intelligence and M9 Conversational RAG. It owns OCR artifacts, proposals, chunks/embeddings, retrieval, local model orchestration and citations. It does not own login/session authority, patient permission policy, verified clinical records, direct clinical table writes, or document bytes/filesystem access.

## Rationale

- M8/M9 require OCR, local embeddings and local LLM inference; the Python ecosystem fits these requirements and the detailed `AI_SERVICE_FUTURE_SPEC.md` already specifies FastAPI/Pydantic.
- Independent deployability keeps AI failures from disabling clinical records or document workflows (Architectural Constraint #25).
- The Clinical API remains the sole source of truth (ADR-002); AI output is proposal or cited evidence requiring human verification.
- A `/v1/ai` prefix avoids collision with the existing FE `/v1/documents` proxy while keeping all cross-service interactions contractual.

## Consequences

- New repo, Dockerfile, CI job, Compose service and FE proxy/base URL are required.
- Postgres image moves to a pgvector-capable build; vector/chunk data is derived and rebuildable in the `ai` schema.
- Document content is fetched through a least-privilege Document Service internal contract with job/scope/request IDs.
- External auth integration stays deferred. In `AUTH_DISABLED=true` mode, trusted `x-family-id`/`x-user-id` headers define the dev scope; when auth is enabled without an external provider, scoped endpoints fail closed.
- No external model API or cloud fallback. The local Ollama model is benchmarked and pinned to `qwen2.5:3b-instruct-q4_K_M` (Q4_K_M, digest `357c53fb…`, mean 11.9 s over three synthetic prompts at `num_ctx=4096`).
- OCR uses LiteParse with the OCRia-nano-1 local CPU model package. Tesseract is deliberately not selected; a missing model package returns `model_unavailable` rather than falling back. OCRia auto-detects script per line, so no `ocr_language` setting exists; English is only the initial evaluation target.
- OCRia-nano-1 weights are licensed separately from Apache-2.0 LiteParse under a modified OpenRAIL licence for personal/research use. The pinned Qwen model is under the Qwen RESEARCH LICENSE for non-commercial use. Commercial/licensing review for both is required before production or real records.
- Synthetic data only until the production gates in `PROJECT_STATE.md` pass.
- Implemented boundary (2026-11-28): the AI service writes only the `ai` schema; human approvals are delegated to the Clinical API's service-token-only internal route; the Document Service exposes service-token-only internal content/metadata routes for immutable versions. M8/M9 completed with 16 AI contract paths and zero cross-workspace leakage in the synthetic evaluator.

## Alternatives considered

- Node/Express AI service: reuses current tooling but diverges from the documented Python OCR/embedding design and adds framework churn.
- AI inside the clinical API: fewer containers but violates independent deployability and risks AI dependencies affecting authoritative records.
- Redis queue from day one: mature semantics but unnecessary host/operations surface; FHR-075 uses a DB-backed queue first.
