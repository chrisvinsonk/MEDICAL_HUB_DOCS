# Quality, Testing and Acceptance Strategy

## 1. Test layers

### Unit
Domain rules, status transitions, date parsing, validation, access policy functions, checksum handling.

### Integration
PostgreSQL repositories, migrations, transactions, filesystem adapter, upload/download, service-to-service authorisation.

### Contract
OpenAPI validation, request/response schema tests, compatibility checks and generated-client compilation.

### End-to-end
Full workflows through UI and APIs on desktop and mobile browsers.

### Security
IDOR, cross-patient access, revoked grants, CSRF/XSS, injection, brute force, file upload abuse, direct URL access, secrets leakage.

### Operational
Container restart, host reboot, disk-full simulation, database restore, document restore, full recovery and rollback.

## 2. Minimum critical test scenarios

1. User without membership cannot access family.
2. Family member without patient grant cannot read patient.
3. Revoked patient grant immediately blocks API, search, timeline and document download.
4. User cannot change patient_id in request to access another patient.
5. Document direct URL cannot bypass authorisation.
6. Upload rejects unsupported, oversized and malformed files.
7. Upload retry does not create duplicate document versions.
8. Document version preserves original checksum.
9. Document can remain unassigned.
10. Case supports multiple specialities and providers.
11. Encounter is distinct from document and can have multiple documents.
12. Clinical record retains provenance and verification state.
13. Unknown allergy is not rendered as no known allergies.
14. Prescription is not displayed as confirmed medication adherence.
15. Timeline sorts by clinical event date, not upload timestamp.
16. Clinical API outage does not cause Document Service to accept unvalidated links.
17. AI outage in future does not affect core application.
18. Full backup restore reconstructs DB, file bytes and document references.

## 3. Definition of Done

- Acceptance criteria met.
- Tests added and passing.
- Lint/type/build pass.
- Migrations checked.
- Security implications reviewed.
- Contracts and documentation updated.
- Evidence recorded in roadmap.
- No unresolved critical/high security issue introduced.
- Commit/PR reference recorded.

## 4. MVP release gates

- Patient-level access isolation proven.
- No public internal service/database/storage ports.
- HTTPS remote access and mobile capture tested.
- Upload validation and immutable versioning tested.
- Audit coverage for sensitive reads/downloads/writes.
- Encrypted database and document backups configured.
- Full restore to a clean environment demonstrated.
- Operational runbooks and rollback ready.
- Known limitations and host availability risk accepted.
