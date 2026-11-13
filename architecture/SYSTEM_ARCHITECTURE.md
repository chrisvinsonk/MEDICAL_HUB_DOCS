# System Architecture

## 1. Overview

Use a small service-oriented architecture with independent repositories and deployable services. Services can initially run as containers on one Mac. Independent deployability does not imply separate physical machines.

### Runtime components

1. Web PWA — presentation only.
2. Clinical API — authoritative clinical and family domain.
3. Document Service — document metadata and file lifecycle.
4. PostgreSQL — one initial database instance, with service-owned schemas and DB roles.
5. Private filesystem — document originals and versions.
6. Private ingress/VPN — remote family access.
7. Deployment/operations repository — Compose, secrets templates, backups and runbooks.
8. API contracts repository — versioned OpenAPI and schemas.
9. AI service — later, independent Python service.

## 2. Logical architecture

Family devices → private VPN → HTTPS ingress → Web PWA  
Web PWA → Clinical API for identity, patient, case, encounter and clinical data  
Web PWA → Document Service for upload, preview and download  
Clinical API ↔ PostgreSQL clinical schema  
Document Service ↔ PostgreSQL document schema and private filesystem  
AI Service (later) → Document Service for scoped content access; submits extraction proposals to Clinical API  
No browser-to-database, browser-to-filesystem or direct public object-store access.

## 3. Service decomposition

Do not split every domain into a microservice. The Clinical API is a modular service containing identity, patient, case, encounter, provider and clinical-record modules. Document lifecycle is separated because binary storage, upload validation, versioning and streaming have distinct operational concerns. AI is separated because it has different runtime dependencies and compute needs.

## 4. Database topology

One PostgreSQL instance is acceptable for the initial family deployment. Create separate database roles and schemas:
- `clinical` schema owned by Clinical API role.
- `documents` schema owned by Document Service role.
- Future `ai` schema owned by AI service role.

No service uses a superuser credential. Each service runs its own migrations for its schema. Cross-service references use opaque IDs and API validation; avoid cross-schema writes. Do not rely on cross-service foreign keys as the only integrity control.

## 5. Deployment topology

Provisional host: MacBook Air M3, 24 GB RAM, pending explicit confirmation and always-on validation. macOS with Colima or Docker Desktop; Docker Compose profiles for local development and home deployment.

Containers:
- web static server or built PWA served by private ingress
- clinical-api
- document-service
- postgres
- optional private reverse proxy
- later ai-service and local model runtime

Persistent data:
- PostgreSQL volume
- private document storage root
- backup repository
- configuration/secrets outside Git

Use pinned image versions. Health checks and restart policies are required. Do not expose Postgres or internal service ports to the internet or general LAN.

## 6. Remote access

Preferred approach: private mesh VPN such as Tailscale, subject to confirmation. Family members install the client and are explicitly invited. The application still performs its own authentication and patient-level authorisation. VPN access is not a substitute for RBAC.

Use Tailscale Serve or a private HTTPS reverse proxy. Browser camera access requires a secure context. Do not configure router port forwarding. Do not publish public share URLs.

## 7. Service-to-service trust

- Use separate service credentials.
- Authenticate internal requests.
- Restrict network reachability to required services.
- Scope document content retrieval to a specific document/version/job.
- Do not trust patient_id or case_id supplied by the browser without authorisation checks.
- Fail closed if the Clinical API cannot validate a document association.
- Include request/correlation IDs in logs.
- Never log document contents, tokens or clinical payloads.

## 8. Failure behaviour

- Clinical API down: patient/case/clinical operations unavailable; do not bypass API via DB.
- Document Service down: existing clinical data remains available; document actions show retryable error.
- PostgreSQL down: services fail readiness and do not accept writes.
- Filesystem full: reject new uploads safely; preserve existing documents; alert operator.
- VPN down: remote access unavailable; local recovery access follows documented admin procedure.
- AI service down (future): core clinical and document functions remain fully operational.
- AI index stale (future): show index freshness; rebuild derived index; never treat stale vectors as authoritative.

## 9. Observability

Minimum:
- health and readiness endpoints
- structured logs with request IDs
- container health checks
- disk usage monitoring
- backup success/failure logs
- failed upload and failed job visibility
- audit logs separated from diagnostic logs

Avoid introducing a large monitoring stack for MVP unless required. Start with reliable logs and host/container health checks.
