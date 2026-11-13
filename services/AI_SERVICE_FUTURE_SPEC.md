# AI Service — Future Specification (Not MVP)

## Responsibility
Local OCR, document classification suggestions, structured extraction proposals, embeddings, hybrid retrieval and conversational RAG.

## Proposed stack
Python, FastAPI, Pydantic, OCRmyPDF, Tesseract, PyMuPDF, local embedding/reranking models, pgvector and Ollama/llama.cpp as runtime options. Final model selection requires hardware and quality evaluation.

## Document intelligence
- Digital PDF text extraction before OCR.
- OCR scanned pages.
- Preserve page number, bounding boxes/spans where available.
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
