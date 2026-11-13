# Security, Privacy and Clinical Safety Requirements

## 1. Threat model

Protect against:
- unauthorised family member access
- cross-patient IDOR and guessed UUIDs
- stolen/lost phone or laptop
- compromised VPN account/device
- stolen backup drive
- public port or accidental tunnel exposure
- malicious/malformed uploaded files
- session theft, CSRF, XSS and brute force
- database credential compromise
- accidental clinical record overwrite
- AI prompt injection in uploaded documents
- AI hallucination or cross-patient retrieval leakage

## 2. Authentication

- Strong password hashing (Argon2id or vetted framework default).
- Rate limiting and account lockout/throttling.
- Secure session lifecycle and revocation.
- Optional TOTP MFA.
- Recovery process that does not expose medical records.
- No shared family login as the default.
- Revoke sessions when account is disabled or access is removed.

## 3. Authorisation

- Deny by default.
- Family membership and patient access grant are separate.
- Enforce patient scope in trusted backend code for every endpoint.
- Check direct file preview/download separately.
- Search, counts, autocomplete, export and timeline must also be scoped.
- Never rely on UUID secrecy, frontend filters or vector metadata alone.
- Automated negative tests are mandatory.

## 4. Network and host

- Private VPN access; no router port forwarding.
- No public DB, document service or internal API ports.
- HTTPS secure context for browser access.
- FileVault enabled.
- Keep OS and dependencies patched.
- Separate app secrets from repository.
- Host sleep/power/network constraints documented.
- Remove/revoke lost family devices.

## 5. Document security

- Storage outside web root.
- UUID storage keys; no patient names in paths.
- Validate extension, detected MIME and file signature.
- Enforce upload size/page limits.
- Use safe temporary files and atomic writes.
- Protect against path traversal, parser abuse and decompression bombs.
- Do not render arbitrary active content inline.
- Content-Disposition attachment where appropriate.
- Malware scanning hook can be added; no claim of perfect detection.
- Audit downloads and sensitive reads.
- Original files immutable; verify SHA-256.

## 6. Data protection and backups

- Encrypt host disk and external backup.
- Encrypt backup repository with recoverable key process.
- Keep backup copy physically separate.
- Backup PostgreSQL consistently and all original document versions.
- Include config required for recovery but never plaintext secrets.
- Document RPO/RTO targets after host validation.
- Perform full restore tests.
- Ensure backup retention and deletion policy is understood.

## 7. Audit and logging

Audit: actor, action, resource, patient scope, timestamp, request ID, outcome, source IP/device context where appropriate. Avoid logging clinical content, passwords, session tokens, file contents or signed URLs. Protect audit records from ordinary application modification.

## 8. Clinical integrity

- Clearly label manual, patient-reported, clinician-documented and AI-proposed data.
- Distinguish unknown/not recorded/no-known-allergy.
- Distinguish prescription from medication use.
- Preserve raw source text, units and reference intervals.
- Corrections retain history and reason.
- Do not present AI-generated interpretations as clinician findings.
- The application is not a diagnostic or treatment recommendation system.

## 9. AI-specific security (future)

- Treat uploaded documents as untrusted input, not instructions.
- Prompt injection in a document must not alter system policy or retrieve other patients' data.
- Retrieve only after server-side patient permission checks.
- Cite exact document version and page.
- No source evidence: abstain.
- Conflicting sources: surface conflict and dates; do not choose silently.
- No external model fallback.
- Log model/prompt/index versions without leaking sensitive content.
