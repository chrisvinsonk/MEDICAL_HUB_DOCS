# API Contract Standards

## 1. Contract source

All public and internal service APIs are documented in the separate `family-health-api-contracts` repository using OpenAPI 3.x and JSON Schema. Implementation must not invent undocumented endpoint payloads.

## 2. Conventions

- Base path: `/v1`.
- JSON request/response except binary upload/download.
- UUID resource identifiers.
- ISO 8601 timestamps with timezone for instants.
- `YYYY-MM-DD` for date-only clinical dates.
- Pagination: cursor preferred for timelines; page/limit acceptable for small admin lists if consistent.
- Sorting/filter parameters documented.
- Standard error envelope with stable machine-readable code, human-readable message, request ID and optional field errors.
- Never expose stack traces or internal SQL errors.
- Use idempotency keys for retriable create/upload operations.
- Use ETags/version fields or explicit conflict handling for concurrent edits where needed.
- All writes return created/updated resource identifiers and version metadata.

## 3. Authentication and authorisation

Browser requests use secure session cookies or an explicitly selected token design. The choice must be captured in an ADR. If cookies are used, apply CSRF protection and secure/same-site settings. Internal service calls use distinct service credentials. Patient access is checked on every patient-scoped endpoint.

## 4. Initial API domains

Clinical API:
- `/auth`
- `/me`
- `/families`
- `/memberships`
- `/patients`
- `/patients/{patientId}/access-grants`
- `/specialities`
- `/cases`
- `/providers`
- `/facilities`
- `/encounters`
- `/conditions`
- `/allergies`
- `/medication-orders`
- `/medication-statements` (later)
- `/investigations`
- `/observations`
- `/procedures` (later)
- `/immunisations` (later)
- `/timeline`
- `/search`
- `/audit` (admin-only)

Document Service:
- `/documents`
- `/documents/{documentId}`
- `/documents/{documentId}/versions`
- `/documents/{documentId}/content`
- `/documents/{documentId}/links`
- `/documents/unassigned`
- internal scoped content endpoint for future AI jobs

AI Service later:
- `/jobs`
- `/jobs/{jobId}`
- `/documents/{documentVersionId}/classification-proposals`
- `/documents/{documentVersionId}/extraction-proposals`
- `/patients/{patientId}/assistant/messages`

## 5. Cross-service association validation

The Document Service must not trust a patient_id/case_id/encounter_id supplied by a browser. It validates the authenticated actor's access and asks the Clinical API to validate patient/case/encounter relationships. If validation service is unavailable, fail closed. Do not create dangling links.

## 6. Contract change policy

- Backward-compatible additions may be released in a minor contract version.
- Breaking changes require a new major API version or migration window.
- Update generated clients and contract tests.
- Record breaking changes in an ADR and migration plan.
