# Web PWA — Service Specification

## Responsibility
Mobile-first user interface for family administration, patient records, case management, encounters, clinical entry, document upload/scanning, timeline and search.

## Proposed stack
React + TypeScript + Vite; PWA plugin; Tailwind CSS and accessible component library; PDF.js for document preview.

## Main navigation
- Overview
- Family Members
- Medical Cases
- Encounters & Timeline
- Medical Documents
- Clinical Records
- Healthcare Providers
- Health Assistant (future, disabled/labelled future)
- Settings & Administration

## UX requirements
- Patient context is always visible.
- Patient switcher must not leak previously selected patient data.
- Loading, empty, error and permission-denied states are explicit.
- Unassigned document inbox is prominent.
- Clinical values show source and verification status.
- Upload progress, retry and cancel.
- Mobile camera capture with multipage sequence, retake and reorder.
- PDF/image preview and page navigation.
- Accessible forms, keyboard navigation, labels and focus states.

## Security requirements
- No secrets in client bundle.
- Never trust hidden UI fields for authorisation.
- Clear sensitive cached state on logout/patient switch where appropriate.
- Do not persist medical document content in local storage.
- Use secure HTTPS context for camera capture.
