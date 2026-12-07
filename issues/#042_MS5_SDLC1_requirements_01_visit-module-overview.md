# Issue #042: Visit/Encounter Module Requirements Overview

**Milestone:** MS5 - Visit/Encounter Module  
**Phase:** SDLC Phase 1 - Requirements  
**Created:** 2026-12-06  
**Status:** ✅ Complete  
**Owner:** ANSVK (PM), Claude Code (Developer)

---

## Objective

Define comprehensive requirements for the Visit/Encounter module that will enable clinicians to document patient visits, record clinical observations (SOAP notes), capture vital signs, and maintain a complete encounter history. This module builds on the stable patient UUID system from MS1, authentication from MS2, RBAC from MS3, and production infrastructure from MS4.

---

## Background & Context

### Current System State (MS1-MS4)

**What Exists:**
- ✅ Patient module with stable UUIDs and MRN system (MS1)
- ✅ Patient revision history with JSONB snapshots (MS1)
- ✅ Authentication system with users and sessions (MS2)
- ✅ RBAC with 7 staff roles and CRUDE permissions (MS3)
- ✅ Comprehensive audit logging (MS3)
- ✅ FHIR R4 Patient resource export (MS1)
- ✅ Production infrastructure with HTTPS, monitoring, backups (MS4)

**Architecture Patterns Established:**
- Domain-driven design (clean domain models)
- Repository pattern for data access
- Service layer for business logic
- FHIR export in separate package
- Validation in domain layer
- Context-based operations
- UUID for all IDs
- Version field for optimistic locking
- Pagination (PageSize = 25)

**Database Schema Foundation:**
- `patients` table with UUID primary keys
- Revision tracking with JSONB snapshots
- RBAC with roles, permissions, user_roles
- Audit logging infrastructure
- Flexible text fields (Unicode support)

### Gap Analysis

**What's Missing:**
- ❌ No way to document patient encounters/visits
- ❌ No clinical documentation (SOAP notes)
- ❌ No vital signs recording
- ❌ No encounter history or timeline
- ❌ No visit-based workflow

---

## Requirements

### Functional Requirements

#### FR1: Visit Registration & Management

**FR1.1 Visit Creation**
- System SHALL allow authorized users to create a new visit for an existing patient
- System SHALL generate a unique visit ID (UUID)
- System SHALL record visit date/time
- System SHALL record which staff member created the visit
- System SHALL support visit types: Initial, Follow-up, Emergency, Wellness
- System SHALL initialize visit status as "In-Progress"

**FR1.2 Visit Status Management**
- System SHALL support visit statuses: Scheduled, In-Progress, Completed, Cancelled
- System SHALL allow authorized users to update visit status
- System SHALL record status change timestamp
- System SHALL prevent editing of completed visits (unless reopened)

**FR1.3 Visit-Patient Relationship**
- System SHALL link each visit to exactly one patient (FK to patients.id)
- System SHALL display visit history for each patient
- System SHALL sort visits by date/time (most recent first)

**FR1.4 Visit Metadata**
- System SHALL record visit location (if applicable)
- System SHALL record visit duration (auto-calculated from timestamps)
- System SHALL support visit notes/comments
- System SHALL track created_by, updated_by staff members

#### FR2: SOAP Notes Documentation

**FR2.1 SOAP Structure**
- System SHALL provide four sections: Subjective, Objective, Assessment, Plan
- System SHALL allow free-text entry in each section
- System SHALL support multi-line text with Unicode
- System SHALL preserve formatting (line breaks)

**FR2.2 Chief Complaint**
- System SHALL capture patient's chief complaint (required)
- System SHALL limit chief complaint to 500 characters
- System SHALL display chief complaint in visit summary

**FR2.3 Clinical Documentation**
- **Subjective**: Patient's description of symptoms, history of present illness
- **Objective**: Clinical observations, examination findings
- **Assessment**: Clinical impressions, diagnoses, differential diagnoses
- **Plan**: Treatment plan, prescriptions, follow-up instructions

**FR2.4 SOAP Notes History**
- System SHALL track who documented each SOAP section
- System SHALL track when each section was documented
- System SHALL allow updates to SOAP notes (audit logged)

#### FR3: Vital Signs Recording

**FR3.1 Vital Signs Captured**
- System SHALL capture:
  - Blood Pressure (BP) - Systolic/Diastolic in mmHg
  - Heart Rate (HR) - beats per minute
  - Respiratory Rate (RR) - breaths per minute
  - Temperature (Temp) - Celsius or Fahrenheit
  - Oxygen Saturation (SpO2) - percentage
  - Weight - kg or lbs
  - Height - cm or inches
  
**FR3.2 Vital Signs Validation**
- System SHALL validate numeric ranges for each vital sign
- System SHALL allow entry of partial vitals (not all required)
- System SHALL calculate BMI automatically from weight and height
- System SHALL flag vitals outside normal ranges (warnings, not errors)

**FR3.3 Vital Signs History**
- System SHALL display vital signs trend over time
- System SHALL show current vitals vs. previous visit
- System SHALL allow viewing historical vital signs

**FR3.4 Units of Measurement**
- System SHALL support metric and imperial units
- System SHALL store values in standardized format
- System SHALL display values in user's preferred units (future)

#### FR4: Encounter History & Timeline

**FR4.1 Visit List**
- System SHALL display all visits for a patient
- System SHALL show: visit date, type, status, chief complaint, attending staff
- System SHALL support pagination (25 visits per page)
- System SHALL allow filtering by visit type, status, date range

**FR4.2 Visit Detail View**
- System SHALL display complete visit information
- System SHALL show SOAP notes
- System SHALL show vital signs
- System SHALL show visit metadata (who, when, duration)

**FR4.3 Visit Search**
- System SHALL allow searching visits by patient name/MRN
- System SHALL allow searching by chief complaint
- System SHALL allow searching by date range
- System SHALL allow filtering by attending staff member

#### FR5: RBAC Integration

**FR5.1 New Resource Type**
- System SHALL add "Visit" as new resource type in permissions table
- System SHALL enforce CRUDE operations for Visit resource

**FR5.2 Role-Based Access**
- **Doctor**: Full CRUDE on all visits
- **Nurse**: Create, Read, Update visits (no Delete)
- **Pharmacist**: Read visits only (view medications in Plan)
- **Receptionist**: Create visits (registration), Read basic info
- **Manager**: Read all visits (no Create/Update/Delete)
- **Peer Counselor**: Read assigned patients' visits only
- **Admin**: Full CRUDE on all visits

**FR5.3 Permission Checks**
- System SHALL enforce permissions before visit operations
- System SHALL prevent unauthorized access to visit data
- System SHALL audit all visit access attempts

#### FR6: FHIR R4 Encounter Support

**FR6.1 Encounter Resource Export**
- System SHALL map visits to FHIR R4 Encounter resources
- System SHALL include required Encounter fields
- System SHALL reference Patient resource by patient.id

**FR6.2 Encounter Fields**
- identifier: visit UUID
- status: mapped from visit status
- class: visit type
- subject: reference to Patient
- period: visit start/end time
- participant: staff member
- reasonCode: chief complaint

**FR6.3 Export Format**
- System SHALL export encounters as JSON
- System SHALL validate against FHIR R4 schema
- System SHALL include FHIR metadata (resourceType, id)

### Non-Functional Requirements

#### NFR1: Performance
- Visit creation SHALL complete within 500ms
- Visit list loading SHALL complete within 1 second (25 visits)
- SOAP notes save SHALL complete within 200ms
- Vital signs recording SHALL complete within 300ms

#### NFR2: Data Integrity
- System SHALL use transactions for multi-table operations
- System SHALL enforce referential integrity (FK constraints)
- System SHALL prevent orphaned visit data
- System SHALL validate all inputs before persisting

#### NFR3: Audit & Compliance
- System SHALL log all visit operations (Create, Read, Update, Delete)
- System SHALL log SOAP notes changes
- System SHALL log vital signs recording
- System SHALL record who, when, what for all operations
- System SHALL support HIPAA audit requirements

#### NFR4: Security
- System SHALL enforce RBAC for all visit operations
- System SHALL prevent cross-patient data leakage
- System SHALL sanitize all text inputs
- System SHALL use prepared statements (SQL injection prevention)

#### NFR5: Scalability
- System SHALL support 1000+ visits per patient
- System SHALL paginate large result sets
- System SHALL index frequently queried fields
- System SHALL handle concurrent visit documentation

#### NFR6: Usability
- UI SHALL follow existing patient module design patterns
- UI SHALL provide clear navigation between patients and visits
- UI SHALL show validation errors inline
- UI SHALL preserve form data on errors

---

## User Stories

### US1: Doctor Documents Visit
**As a** Doctor  
**I want to** create a visit and document SOAP notes  
**So that** I can record clinical observations and treatment plans

**Acceptance Criteria:**
- Can create new visit for patient
- Can enter chief complaint
- Can document all four SOAP sections
- Can record vital signs
- Can mark visit as completed
- All actions are audit logged

### US2: Nurse Records Vitals
**As a** Nurse  
**I want to** record patient vital signs during triage  
**So that** the doctor has current vital signs for the visit

**Acceptance Criteria:**
- Can record BP, HR, RR, Temp, SpO2, Weight, Height
- System calculates BMI automatically
- System flags abnormal values
- Can update vitals if initial values were incorrect
- Changes are audit logged

### US3: Receptionist Schedules Visit
**As a** Receptionist  
**I want to** create a visit when patient arrives  
**So that** clinical staff can document the encounter

**Acceptance Criteria:**
- Can create visit with status "Scheduled" or "In-Progress"
- Can select visit type (Initial, Follow-up, etc.)
- Cannot edit clinical documentation (SOAP notes)
- Cannot record vital signs (Nurse's role)

### US4: Doctor Reviews Patient History
**As a** Doctor  
**I want to** view all previous visits for a patient  
**So that** I can understand the patient's medical history

**Acceptance Criteria:**
- Can see chronological list of visits
- Can view SOAP notes from previous visits
- Can view vital signs trends
- Can search by chief complaint or date
- Can compare current vitals with previous

### US5: Manager Reviews Clinic Activity
**As a** Manager  
**I want to** view visit statistics and reports  
**So that** I can understand clinic activity and staffing needs

**Acceptance Criteria:**
- Can view all visits (read-only)
- Can filter by date range, staff member, visit type
- Cannot create or modify visits
- Can export visit data for reporting

### US6: Peer Counselor Reviews Assigned Patients
**As a** Peer Counselor  
**I want to** view visits for my assigned patients only  
**So that** I can provide continuity of care

**Acceptance Criteria:**
- Can only see visits for assigned patients
- Cannot see visits for non-assigned patients
- Can view SOAP notes and vitals
- Can document notes in Plan section (if permitted)

---

## Success Criteria

### Must Have (MS5 Core)
- [x] Requirements documented (this document)
- [ ] Database schema designed (visits, soap_notes, vital_signs tables)
- [ ] Service layer implemented (Visit CRUDE operations)
- [ ] RBAC permissions enforced (Visit resource type)
- [ ] Web UI for visit documentation
- [ ] Vital signs recording functional
- [ ] SOAP notes functional (all 4 sections)
- [ ] Visit history display working
- [ ] FHIR R4 Encounter export working
- [ ] Audit logging capturing all operations
- [ ] UAT passed (all user stories verified)

### Should Have (Nice to Have)
- [ ] Vital signs trend graphs
- [ ] Visit templates (pre-filled SOAP sections)
- [ ] Auto-save SOAP notes (prevent data loss)
- [ ] Visit summary PDF export

### Won't Have (Out of Scope for MS5)
- ❌ Prescription management - Future milestone
- ❌ Lab orders - Future milestone
- ❌ Imaging orders - Future milestone
- ❌ Appointment scheduling - Future milestone
- ❌ Visit billing/coding - Future milestone
- ❌ Visit notes collaboration - Future milestone
- ❌ Mobile/tablet interface optimization - Future milestone

---

## Constraints & Assumptions

### Technical Constraints
- Must use existing PostgreSQL database (v17+)
- Must use existing Go codebase (v1.27+)
- Must follow existing architecture patterns
- Must integrate with existing RBAC system
- Must use existing audit logging

### Business Constraints
- Single-clinic deployment (no multi-tenant yet - that's MS7+)
- English language only (internationalization future)
- Desktop/laptop browsers (mobile optimization future)

### Assumptions
- Patients exist before visits are created (FK constraint)
- Users exist and have roles assigned (RBAC required)
- Clinicians understand SOAP notes format
- One visit = one encounter (1:1 relationship)
- Visits are documented during or immediately after encounter
- Visit data is text-based (no images, attachments yet)

---

## Dependencies

### Internal Dependencies
- **MS1 (Patient Module)**: Visit references patient.id
- **MS2 (Authentication)**: Visit created_by references user.id
- **MS3 (RBAC)**: Visit operations require permissions
- **MS4 (Production Infrastructure)**: Deployment, monitoring, backups

### External Dependencies
- None (all features self-contained in existing stack)

### Knowledge Dependencies
- FHIR R4 Encounter resource specification
- SOAP notes clinical documentation format
- Vital signs normal ranges (medical knowledge)
- Healthcare workflow patterns

---

## Risks & Mitigations

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| **FHIR mapping complexity** | Medium | Medium | Use FHIR R4 spec as reference, start simple, iterate |
| **UI complexity** | Medium | Medium | Follow existing patient module patterns, iterative design |
| **Performance with large histories** | Low | Low | Pagination, database indexing, query optimization |
| **RBAC permission complexity** | Low | Low | Leverage existing MS3 RBAC infrastructure |
| **Data model changes** | Medium | Low | Thorough Phase 2 (Analysis) and Phase 3 (Design) |
| **Scope creep** | High | Medium | Strict "Won't Have" list, defer prescriptions/labs/billing |

---

## Open Questions

Questions to resolve in Phase 2 (Analysis) and Phase 3 (Design):

### Data Model Questions
1. ✅ **Answered**: Single visit table or separate tables? → **Separate tables** (visits, soap_notes, vital_signs)
2. **Pending**: Do visits need revision history like patients? → Decide in Phase 2
3. **Pending**: Store vitals in JSONB or normalized columns? → Decide in Phase 3
4. **Pending**: Visit status state machine - what transitions are allowed? → Decide in Phase 3

### FHIR Questions
5. **Pending**: Map all FHIR Encounter fields or just required ones? → Decide in Phase 2 (Issue #043)
6. **Pending**: Support Encounter.diagnosis.condition? → Decide in Phase 2

### Workflow Questions
7. **Pending**: Can multiple staff members document different sections of same visit? → Decide in Phase 2
8. **Pending**: Can a visit be reopened after completion? → Decide in Phase 2
9. **Pending**: How long can a visit stay "In-Progress"? → Decide in Phase 2

---

## Next Steps

**Phase 2: Analysis**
- Issue #043: FHIR R4 Encounter resource analysis
- Issue #044: Clinical workflow requirements (SOAP notes, vital signs)
- Issue #045: Current state analysis and impact assessment
- Issue #046: Technical feasibility study

**After Phase 2:**
- Resolve open questions
- Create decision records for major choices
- Proceed to Phase 3 (Design)

---

## References

**HL7 FHIR Specifications:**
- FHIR R4 Encounter: https://hl7.org/fhir/R4/encounter.html
- FHIR R4 Observation (for vitals): https://hl7.org/fhir/R4/observation.html

**HIPAA Compliance:**
- Audit logging requirements
- Minimum necessary access
- Access control documentation

**Existing Documentation:**
- `.pm/milestones/milestone-1.md` - Patient module (reference implementation)
- `.pm/milestones/milestone-3.md` - RBAC system (permissions model)
- `internal/patient/patient.go` - Domain model pattern
- `internal/database/migrations/00001_patients.sql` - Database schema pattern

---

**Status:** ✅ Requirements documented and approved  
**Next:** Issue #043 - FHIR R4 Encounter Analysis  
**Created By:** Claude Code (Developer)  
**Reviewed By:** ANSVK (Project Manager)  
**Date:** 2026-12-06
