# Architectural Constraints and Non-Negotiable Rules

1. Separate repositories; no monorepo.
2. Independent deployability for each service.
3. Do not introduce additional services without an ADR and operational justification.
4. PostgreSQL is the authoritative relational store.
5. Original uploaded documents are immutable.
6. Derived files, OCR text, thumbnails, embeddings and summaries are not originals.
7. Patient-level authorisation is enforced server-side on every read, write, search, preview and download.
8. VPN membership is not application authorisation.
9. No direct browser access to database or filesystem.
10. No public document URLs or unauthenticated object storage.
11. No clinical data sent to third-party AI APIs.
12. AI outputs are proposals and require human verification before becoming confirmed clinical records.
13. Medication orders are not evidence of actual medication use.
14. Unknown, not recorded and none/negative are distinct states where clinically relevant.
15. Preserve original text, units, reference ranges and dates.
16. Store provenance for manually entered and document-derived clinical facts.
17. Never infer a diagnosis or clinical conclusion silently.
18. Vector indexes are derived and rebuildable; they are not the security boundary or source of truth.
19. Use OpenAPI/JSON Schema for service contracts.
20. Use database constraints plus application validation.
21. Use idempotency for operations that may be retried.
22. Destructive migrations require explicit review and recovery plan.
23. Secrets and real medical records must not enter Git.
24. Backups include both database and original files and must be restore-tested.
25. AI failure must not disable core clinical records functionality.
