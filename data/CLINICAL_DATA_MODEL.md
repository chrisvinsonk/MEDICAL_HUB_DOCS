# Clinical Data Model — Detailed Baseline

## 1. Modelling principles

- Patient is the subject of the record; user is an authenticated actor.
- Family is the tenancy/workspace boundary.
- Case is a longitudinal issue or treatment journey.
- Encounter is a dated clinical interaction/event.
- Document is an original evidence artifact with immutable versions.
- Clinical records are structured facts or statements, each with provenance and verification.
- Speciality, provider and facility are reusable master/reference entities.
- A document can exist without a case or encounter.
- A case can have multiple specialities and providers.
- An encounter can have many documents and clinical records.

## 2. Identity entities

### families
`id UUID PK`, `name`, `created_at`, `updated_at`.

### users
`id UUID PK`, `email` or username (unique), `password_hash`, `status`, `created_at`, `last_login_at`. Never store plaintext passwords.

### family_memberships
`id`, `family_id`, `user_id`, `role`, `status`, `invited_by`, `created_at`, `revoked_at`. Unique active membership constraint.

### patients
`id UUID PK`, `family_id`, `legal_name`, `preferred_name`, `date_of_birth` (nullable), demographic fields only as justified, `blood_group` nullable, emergency contact fields, timestamps, status.

### patient_access_grants
`id`, `patient_id`, `user_id`, permission set, `granted_by`, `created_at`, `revoked_at`. Deny by default. Membership does not imply patient access.

## 3. Taxonomy and providers

### specialities
`id`, `name`, optional code, aliases, active flag, display order.

### providers
`id`, provider type (doctor, nurse, laboratory, imaging centre, other), name, optional registration identifier, contact/address if needed, status.

### provider_specialities
Many-to-many provider-speciality association.

### facilities
`id`, name, facility type, address/contact optional.

## 4. Case and encounter entities

### medical_cases
`id`, `patient_id`, title, description, status, start_date, end_date, primary diagnosis text/reference optional, created_by, updated_by, timestamps.

Suggested statuses: active, monitoring, resolved, closed. Define legal transitions. Closing a case does not delete it.

### case_specialities
`case_id`, `speciality_id`, `is_primary`, created_at. Unique pair.

### case_providers
`case_id`, `provider_id`, role, start/end dates, notes.

### encounters
`id`, `patient_id`, `case_id` nullable, encounter_type, status, start_at/end_at or encounter_date, provider_id nullable, facility_id nullable, reason, notes, created_by, timestamps.

Types: consultation, admission, investigation, procedure, emergency, follow_up, other.

Use date-only fields when source only gives a date. Do not fabricate time or timezone. Use timezone-aware instants for actual appointment/encounter times.

## 5. Clinical records

Every clinical record should include where applicable:
- patient_id
- case_id nullable
- encounter_id nullable
- source_document_id/version nullable
- source type (manual, patient-reported, clinician-document, imported, AI-proposed then approved)
- verification status
- recorded_by
- recorded_at
- effective/observed date
- correction/version metadata

### conditions / diagnoses
Display text, optional terminology code/system, clinical status, verification/certainty, onset and resolution dates. Distinguish suspected, confirmed, historical, resolved and patient-reported. Do not assume a free-text label is a confirmed diagnosis.

### allergies
Substance, category, reaction, severity, status, verification. Represent:
- known allergy/intolerance
- no known allergies (explicitly confirmed)
- unknown
- not recorded
Do not conflate these.

### medication_orders
Medication name/concept, brand if documented, strength, form, dose, dose unit, route, frequency, duration, start/end, prescriber, encounter, source. Preserve raw instruction text. Prescription is not proof of adherence.

### medication_statements (later or staged)
Patient-confirmed medication use, current/historical status, dose, reported period, reported_by and source. Keep separate from medication order.

### investigations
Test name, type (lab/imaging/other), ordered date, performed/observed date, ordering provider, performing facility, encounter/case and source.

### observations / lab_results
Test/analyte name or code, value, value type (numeric/text/boolean), unit, reference range, specimen, observed date, abnormal flag as documented, source document/page. Never discard source unit or reference interval. Avoid cross-unit comparisons unless converted with explicit validated conversion.

### procedures and immunisations
Name, date, provider, facility, outcome/details, source; vaccine dose/date/lot where available.

## 6. Document entities (Document Service)

### documents
Logical record: ID, patient_id, title, category, document_date, uploader, status, created_at, updated_at, optional speciality/provider/facility metadata.

### document_versions
ID, document_id, version_number, storage_key, SHA-256, detected MIME, size, page count if known, upload timestamp, uploader. Immutable after creation.

### document_links
Document ID, target type, target ID, link role, created_by, timestamp. Supports patient/case/encounter/clinical record associations. Validate target and permissions through trusted service contract.

## 7. Provenance and corrections

Do not overwrite a clinical fact silently. Use correction history or version records with:
- prior value
- corrected value
- reason
- actor
- timestamp
- source
- verification state

AI extraction must create proposals with source page/span and confidence. User approval creates a clinical record with provenance; it must not erase the proposal.

## 8. Identifiers and constraints

- UUIDs for externally visible IDs.
- Foreign keys within a service-owned schema.
- Unique constraints for natural keys where appropriate.
- Check constraints for valid dates/statuses.
- Index patient_id, case_id, encounter_id, document_date/effective date and common filters.
- Add tenant/family scoping to queries and indexes.
- Soft delete only where justified; prefer inactive/archived states for clinical history.
- Do not cascade-delete clinical history or original documents from patient deletion without an explicit retention/export policy.

## 9. Search and future FHIR mapping

MVP: PostgreSQL metadata search and full-text search where available. Later: pgvector derived index. Potential FHIR concepts include Patient, Encounter, Condition, AllergyIntolerance, MedicationRequest, MedicationStatement, Observation, Procedure and DocumentReference. This is conceptual alignment, not full FHIR compliance.
