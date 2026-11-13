# Service Boundaries and Ownership

## 1. family-health-web

**Type:** independently built/deployed web PWA  
**Stack:** React, TypeScript, Vite, PWA tooling, Tailwind/shadcn-style component system, PDF.js.

Owns:
- navigation and UI state
- patient/case/encounter/document workflows
- client-side validation for usability
- camera capture and multipage scan UX
- API client generated/typed from contracts
- accessible responsive interface

Does not own:
- authoritative business rules
- patient access decisions
- secrets or database credentials
- file storage paths
- clinical truth or AI verification

## 2. family-health-clinical-api

**Type:** independently deployed API  
**Stack:** AdonisJS, TypeScript, Lucid ORM, PostgreSQL.

Modules:
- authentication and sessions
- family workspace and memberships
- patient profiles and access grants
- speciality taxonomy
- medical cases and case-speciality links
- providers and facilities
- encounters
- conditions/diagnoses
- allergies
- medication orders/statements
- investigations and observations
- procedures/immunisations
- clinical notes
- audit events
- patient timeline/search orchestration

Owns clinical relational schema and authorisation enforcement. It is the source of truth for patient/case/encounter identifiers.

## 3. family-health-document-service

**Type:** independently deployed service  
**Stack:** Node.js TypeScript; implementation framework to be confirmed (AdonisJS or Fastify).

Modules:
- upload sessions and multipart upload
- MIME/content validation
- size limits and safe temporary files
- private storage adapter
- checksum and duplicate detection
- document metadata and categories
- immutable file versions
- document links to patient/case/encounter/source records
- secure streaming preview/download
- unassigned documents inbox
- audit events for access/download/update

Ownership boundary:
- Document Service owns document metadata, file bytes, versions and storage keys.
- Clinical API owns patient/case/encounter existence and authorisation.
- Document Service must validate access with trusted identity/authorisation claims or a Clinical API internal contract.
- Do not duplicate a second independent patient permission database in Document Service.

## 4. family-health-deployment

Owns:
- Docker Compose definitions
- container networks and volumes
- runtime environment templates
- private ingress
- secrets provisioning guidance
- health checks
- backup/restore scripts
- upgrade/rollback procedures
- host setup and runbooks

Never commit actual secrets or real medical records.

## 5. family-health-api-contracts

Owns:
- OpenAPI specifications
- JSON Schemas
- common error format
- pagination and sorting conventions
- internal service contracts
- versioning and compatibility policy
- generated client artifacts or published contract packages

Avoid shared source-code coupling between repositories.

## 6. family-health-ai-service (post-MVP)

Owns:
- OCR processing jobs and artifacts
- classification proposals
- structured extraction proposals
- embeddings/chunks
- retrieval and reranking
- RAG orchestration and citations

Does not own:
- login/session authority
- patient permission policy
- verified diagnoses, medications or observations
- direct writes to authoritative clinical tables

## 7. Service interaction rule

Every cross-service interaction must be represented in an OpenAPI or JSON Schema contract. Do not rely on undocumented endpoint shapes, shared database superuser access or direct filesystem sharing from the browser.
