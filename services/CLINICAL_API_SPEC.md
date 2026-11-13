# Clinical API — Service Specification

## Responsibility
Authoritative service for family workspace, identity, patient profiles, access grants, specialities, cases, providers/facilities, encounters and structured clinical records.

## Proposed stack
AdonisJS + TypeScript + Lucid ORM + PostgreSQL. Pin versions during M0 and document them.

## Internal modules
- Auth
- Families/Memberships
- Patient Registry
- Patient Access
- Specialities
- Cases
- Providers/Facilities
- Encounters
- Conditions/Diagnoses
- Allergies
- Medication Orders
- Investigations/Observations
- Timeline/Search
- Audit

## Required middleware/policies
- Authentication
- Request ID/correlation
- Rate limiting
- Input validation
- Patient access policy
- Role/permission policy
- Audit context
- Error normalisation

## Required endpoints
Use API contract standards. Exact endpoint schemas must be created in `family-health-api-contracts` before frontend integration.

## Data ownership
Clinical schema only. Do not store document bytes or embeddings here. Store source references and document IDs.

## Critical rules
- Patient-level access checked on every endpoint.
- Clinical facts retain provenance and verification status.
- Medication order differs from medication statement.
- Unknown allergy differs from no known allergies.
- Corrections preserve history.
- No AI service direct write to verified clinical tables.

## Health endpoints
- liveness: process is alive
- readiness: DB and required dependencies usable
- version/build info: non-sensitive release identifier
