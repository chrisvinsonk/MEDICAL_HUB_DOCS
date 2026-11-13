# Critical Test Scenarios

## Identity and access
- Anonymous user cannot access protected routes.
- User without family membership cannot access family resources.
- Membership without patient grant cannot access patient data.
- Revoked grant blocks patient, case, encounter, search, timeline and document content.
- Cross-family UUID substitution is denied.
- Role downgrade takes effect.
- Disabled account sessions are revoked.

## Case and encounter
- Patient can have multiple cases.
- Case can have multiple specialities and providers.
- Encounter can be linked to a case or remain unassigned where allowed.
- Encounter is distinct from document.
- Multiple documents link to one encounter.
- Closing case preserves historical records.

## Clinical integrity
- Allergy states distinguish unknown, not recorded and no known allergies.
- Prescription is not automatically a current medication statement.
- Lab result retains unit and reference interval.
- Date-only source does not acquire fabricated time.
- Corrections retain previous value, actor and reason.
- Unverified clinical data is visibly distinguished.

## Document lifecycle
- Upload PDF, JPG, PNG.
- Reject unsupported MIME, extension mismatch, oversized and malformed files.
- Retry does not duplicate.
- Original checksum remains stable.
- New version preserves previous version.
- Unassigned document appears in inbox.
- Download and preview enforce access.
- Direct storage path is inaccessible.
- Disk-full failure leaves no corrupt visible record.

## Operational
- Restart all containers.
- Restart host.
- Restore DB and files to clean environment.
- Verify checksum and document references.
- Revoke lost VPN device and app sessions.
- Simulate DB unavailable and document service unavailable.
- Verify AI service failure cannot impact core application (future).
