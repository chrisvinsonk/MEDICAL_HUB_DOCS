# AI Service — Future Specification (Not MVP)

## Responsibility
Local OCR, document classification suggestions, structured extraction proposals, embeddings, hybrid retrieval and conversational RAG.

## Proposed stack
Python, FastAPI, Pydantic, LiteParse with OCRia-nano-1 local CPU OCR/table/layout models, local embedding/reranking models, pgvector and Ollama/llama.cpp as runtime options. Final LLM selection requires hardware and quality evaluation. Tesseract and external OCR services are disabled; the OCRia-nano-1 model package must be present or the pipeline fails closed. LiteParse is Apache-2.0, while OCRia-nano-1 weights are under a separate modified OpenRAIL licence requiring review before production/real records.

## Document intelligence
- Native PDF text-layer items are read first and kept as `native` provenance; OCRia-nano-1 recognises missing/unreadable text as `ocr` provenance.
- Parse document bytes in memory; original documents are never rewritten and no filesystem storage path is configured.
- Preserve page number and dimensions, text items, bounding boxes, reading-order offsets, confidence and source for every span.
- Classify document type with confidence.
- Extract dates, provider, facility, diagnosis text, medication instructions and investigation values.
- Validate against versioned schemas.
- Return proposals, never verified facts.
- Human review side-by-side with source page.
- Store model, prompt, schema and pipeline version.

## RAG
- Patient/case scope is derived from authenticated server context.
- Apply permission filters before retrieval.
- Hybrid keyword + vector retrieval.
- Optional reranker.
- Cite document ID, immutable version, page and relevant text span.
- Abstain if evidence is absent.
- Surface conflicting source documents and dates.
- Treat uploaded document text as untrusted input; resist prompt injection.
- No external model API or cloud fallback.
- Embeddings/chunks are rebuildable derived data.
