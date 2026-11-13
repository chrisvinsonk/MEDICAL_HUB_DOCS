# Product Requirements — Family Health Records

## 1. Product vision

A private, self-hosted application that gives a family a consolidated, longitudinal view of each member's medical history. It manages family identities, medical cases, specialities, healthcare providers, encounters, structured clinical records and source documents. Later, local AI capabilities provide OCR, extraction proposals, search and grounded conversational access.

## 2. Product principles

1. Patient-centred: the patient profile is the root of an individual's health history.
2. Case-oriented: cases group a medical issue or treatment journey, not merely files.
3. Encounter-aware: visits, admissions, investigations and procedures are events distinct from documents.
4. Source-grounded: clinical facts should link to their source or be explicitly marked as manually reported.
5. Human-controlled: MVP categorisation is manual; future AI extraction requires human verification.
6. Private by default: remote access uses a private network; no public database or document URLs.
7. Portable: users can export their data and original documents.
8. Resilient: backups and restore are part of the product, not optional operations work.
9. Interoperable where useful: use FHIR-inspired concepts without claiming full FHIR compliance.
10. Clinical safety: the product organises information; it does not diagnose or replace clinicians.

## 3. Users and roles

- Family administrator: manages family workspace, memberships, patient profiles, taxonomy and settings.
- Family member: views/updates records for explicitly authorised patients.
- Caregiver: access to assigned patients and permitted actions.
- Read-only user: view permitted records without modifying them.

An account is not a patient. A patient may have no login. A family membership does not automatically grant access to every patient.

## 4. MVP functional scope

### Identity and access
- Individual user accounts.
- Login/logout, secure sessions, password reset/recovery policy.
- Family workspace and membership.
- Role-based permissions plus patient-level access grants.
- Revoke user/device access.
- Audit sensitive reads, downloads and writes.

### Patient profiles
- Name and preferred name.
- Date of birth and demographic fields where needed.
- Blood group (optional, source/verification-aware).
- Emergency contact (optional).
- Known allergies, unknown allergy status, and no-known-allergy status distinguished.
- Medical background and existing conditions.
- Patient-level access list.

### Specialities
- Configurable master list.
- Active/inactive status and aliases.
- Multiple specialities per case.
- No hardcoded enum-only design.

### Case management
- Create, edit, close and reopen.
- Patient association.
- Title, description, start/end dates, status.
- Multiple specialities and providers.
- Primary speciality/provider optional.
- Encounters, documents and clinical records linked to the case.
- Cases retain history when closed.

### Providers and facilities
- Doctors and other care providers.
- Hospitals, clinics, laboratories and imaging centres.
- Provider type, speciality association and optional contact details.
- Reusable across patients/cases/encounters.
- Duplicate candidates surfaced; never silently merged.

### Encounters
- Consultation, admission, investigation, procedure, emergency and follow-up.
- Date/time, provider, facility, patient and optional case.
- One encounter can have many documents and clinical entries.
- Encounter status and notes.

### Clinical records
- Conditions/diagnoses with certainty and verification status.
- Allergies/intolerances with reaction, severity and verification.
- Medication orders/prescriptions.
- Distinguish prescribed medication from patient-confirmed medication use.
- Investigations and observations/lab results with units and reference ranges.
- Procedures and immunisations can be staged if MVP time requires.
- Source/provenance and correction history.

### Documents
- Upload PDFs and images.
- Mobile camera capture and multipage scanning.
- Original files immutable.
- Document metadata, category, document date, patient, speciality, provider/facility, case and encounter links.
- Unassigned documents inbox.
- Preview, download, version history and duplicate warning.
- Upload progress, retry and interrupted upload handling.
- Search by metadata and document title.

### Search and timeline
- Patient-scoped metadata search.
- Full-text search for available text/manual notes where implemented.
- Unified chronological timeline of encounters and clinical events.
- Clinical date is distinct from upload date.
- Every event links to supporting source records/documents.

### Operations
- Encrypted backups of database and originals.
- Demonstrated full restore.
- Health checks and service restart.
- Audit logs and runbooks.

## 5. Explicit MVP non-goals

- Automated OCR or classification.
- Automatic case assignment.
- AI-generated clinical summaries.
- Automated diagnosis/medication extraction.
- Conversational RAG.
- Medical advice, diagnosis or treatment recommendations.
- Drug interaction checking.
- Hospital/EHR integrations.
- Full FHIR implementation.
- Public sharing links.
- Cloud-hosted medical processing.
- Complex appointment reminders and analytics unless explicitly re-scoped.

## 6. Core user journeys

### Journey A: onboard family member
Admin creates patient profile, grants access to one or more users, enters basic medical background and allergy status.

### Journey B: create a case
Authorised user opens patient, creates case, selects one or more specialities, adds providers and sets initial status/date.

### Journey C: record a consultation
User creates encounter, chooses case/provider/facility, records notes and links prescription/report documents.

### Journey D: upload old records
User uploads documents, assigns patient and metadata, optionally associates case/encounter, or leaves them in the unassigned inbox.

### Journey E: create structured clinical entry
User manually enters diagnosis/condition, medication order or investigation result, links encounter/source document and marks verification state.

### Journey F: review history
User views patient overview and chronological timeline, filters by case/speciality/type and opens source documents.

### Journey G: recover system
Operator restores database and document storage to a clean environment and verifies checksums and references.

## 7. Quality attributes

- Privacy: deny by default; patient-level authorisation.
- Availability: host is a home Mac; downtime during sleep/power/network loss is an acknowledged constraint.
- Performance: initial target is responsive for a small family and modest document volume; benchmark rather than promise arbitrary scale.
- Portability: export relational data and original files.
- Maintainability: independent service repositories, OpenAPI contracts, automated tests.
- Accessibility: keyboard-accessible controls, labels, contrast and mobile usability.
- Reliability: uploads are idempotent/retriable; backup restore tested.
