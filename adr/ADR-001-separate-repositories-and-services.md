# ADR-001: Separate Repositories and Independently Deployable Services

- Status: Accepted
- Decision: No monorepo. Use separate repositories for web, clinical API, document service, deployment/operations, API contracts and future AI service.

## Context
The product has distinct frontend, clinical domain, document binary lifecycle and AI processing concerns. The user explicitly rejected a monorepo and requested services.

## Decision
Each deployable service has its own repository, CI, versioning and deployment artifact. Contracts are versioned separately. Deployment repository pins service versions. A documentation repository maintains product and architecture source of truth.

## Consequences
- More repository and release coordination.
- API contracts and compatibility tests become essential.
- No shared relative source imports.
- Independent deployment is possible while all containers initially run on one Mac.
- Avoid excessive microservice decomposition; Clinical API remains modular.

## Alternatives rejected
- Monorepo: explicitly rejected.
- One backend containing all file and clinical functionality: rejected as target architecture because document lifecycle has distinct storage/security concerns.
- Many microservices per clinical module: rejected as premature operational complexity.
