# Document Service — Service Specification

## Responsibility
Own document metadata, upload/download, file validation, private filesystem storage, immutable versions, checksums, duplicate detection and document-to-domain links.

## Proposed stack
Node.js + TypeScript. Framework decision between AdonisJS and Fastify is open; decide in an ADR based on consistency, upload streaming and maintainability.

## Document lifecycle
1. Authenticated upload request.
2. Validate user and patient access through trusted auth/Clinical API contract.
3. Validate size, extension, detected MIME and file signature.
4. Stream to private temporary location.
5. Compute SHA-256.
6. Atomically move to UUID storage key.
7. Persist metadata/version.
8. Validate optional case/encounter links with Clinical API.
9. Return document metadata.
10. Audit upload.

## Storage rules
- Never use user-provided filename as storage path.
- Store outside web root.
- Original bytes immutable.
- New upload/replacement creates new version.
- Checksum verifies integrity.
- No public/static file URLs.
- Download streams only after authorisation.
- Temp files cleaned after failure.
- Handle disk full and interrupted uploads safely.

## Metadata
Document ID, patient ID, title, category, document date, uploader, detected MIME, size, checksum, page count if known, version, storage key, optional provider/facility/speciality, status, timestamps.

## Linking
A document may be unassigned. Links can associate it with patient, case, encounter or clinical record. Validate target and permissions. Audit link/unlink operations.

## AI service internal access
AI service receives scoped access to one immutable document version through `GET /internal/v1/documents/{versionId}/content` and `/metadata`. Both routes require the service token plus server-supplied `x-family-id`/`x-user-id` (and optional `x-job-id`/`x-request-id` for audit); the family ownership and, when auth is enforced, an active delegated membership are checked server-side. The service must not access arbitrary storage paths, and successful reads are audited without document content in logs.
