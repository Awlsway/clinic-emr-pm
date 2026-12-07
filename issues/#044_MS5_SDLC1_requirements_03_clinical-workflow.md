# Issue #044: Clinical Workflow Requirements (SOAP Notes & Vital Signs)

**Milestone:** MS5 - Visit/Encounter Module  
**Phase:** SDLC Phase 1 - Requirements  
**Created:** 2026-12-06  
**Status:** ✅ Complete  
**Owner:** ANSVK (PM), Claude Code (Developer)

---

## Objective

Define detailed requirements for clinical documentation workflows within the Visit/Encounter module, specifically:
1. SOAP notes structure and documentation patterns
2. Vital signs capture and validation
3. Clinical staff workflows and role-specific access
4. Data entry, validation, and history tracking

This document focuses on **how clinicians will use the system** to document patient care.

---

## Background & Context

### SOAP Notes Overview

**SOAP** is a standard clinical documentation format used in healthcare:

- **S - Subjective**: What the patient tells you (symptoms, concerns, history)
- **O - Objective**: What you observe and measure (exam findings, vital signs, test results)
- **A - Assessment**: Your clinical judgment (diagnosis, impressions, differential diagnoses)
- **P - Plan**: What you're going to do (treatment, prescriptions, follow-up, referrals)

**Why SOAP?**
- Industry standard for clinical documentation
- Structured yet flexible (supports free text)
- Logical flow from patient complaint to treatment plan
- Required for medical-legal documentation
- Expected by healthcare professionals

**Our Implementation:**
- Support all four SOAP sections
- Allow free-text entry (multi-line, Unicode)
- Preserve formatting (line breaks, bullets)
- Track who documented each section
- Track when each section was documented
- Allow updates (with audit trail)

---

## Clinical Workflow Requirements

### Workflow 1: New Patient Visit (Receptionist → Nurse → Doctor)

**Step 1: Patient Arrival (Receptionist)**
1. Receptionist creates new visit for patient
2. Selects visit type (Initial, Follow-up, Emergency, Wellness)
3. Sets status to "Scheduled" or "In-Progress"
4. Records visit location (optional)
5. System generates visit ID (UUID)
6. System records created_by (receptionist user)
7. System records visit_date (current timestamp)

**Receptionist Permissions:**
- ✅ Can create visit
- ✅ Can set visit type
- ✅ Can set location
- ❌ Cannot document SOAP notes
- ❌ Cannot record vital signs
- ✅ Can view basic visit info

**Step 2: Triage & Vitals (Nurse)**
1. Nurse opens patient's active visit
2. Nurse records vital signs:
   - Blood Pressure (Systolic/Diastolic)
   - Heart Rate
   - Respiratory Rate
   - Temperature
   - Oxygen Saturation (SpO2)
   - Weight
   - Height (system calculates BMI)
3. System validates numeric ranges
4. System flags abnormal values (warnings only)
5. System saves vitals with nurse's user ID and timestamp
6. Nurse may start Subjective section (chief complaint)

**Nurse Permissions:**
- ✅ Can record vital signs
- ✅ Can document Subjective (chief complaint)
- ✅ Can document Objective (observations)
- ⚠️ Can document Assessment (limited - nursing diagnoses)
- ⚠️ Can document Plan (limited - nursing interventions)
- ✅ Can update visit status to "In-Progress"
- ❌ Cannot delete visit

**Step 3: Clinical Documentation (Doctor)**
1. Doctor opens patient's active visit
2. Doctor reviews vitals recorded by nurse
3. Doctor documents or completes SOAP sections:
   - **Subjective**: Reviews/completes chief complaint, history of present illness
   - **Objective**: Physical exam findings, clinical observations
   - **Assessment**: Diagnosis, clinical impressions, differential diagnoses
   - **Plan**: Treatment plan, prescriptions, follow-up instructions
4. Doctor marks visit status as "Completed"
5. System records completed_at timestamp
6. System prevents further edits (unless reopened)

**Doctor Permissions:**
- ✅ Full CRUDE on all visits
- ✅ Can document all SOAP sections
- ✅ Can update/complete all sections
- ✅ Can mark visit as completed
- ✅ Can reopen completed visit (if needed)
- ✅ Can delete visit (soft delete with audit)

---

### Workflow 2: Same-Role Documentation (Doctor Only)

**Single-Role Visit:**
1. Doctor creates new visit for walk-in patient
2. Doctor records vital signs (optional - may skip if urgent)
3. Doctor documents full SOAP notes
4. Doctor marks visit as completed
5. Total time: 15-30 minutes

**Use Cases:**
- Walk-in clinic
- Emergency visit (skip vitals if critical)
- Follow-up visit (doctor handles everything)
- Small clinic (doctor does triage)

---

### Workflow 3: Review Previous Visits

**Use Case: Doctor Reviews Patient History**
1. Doctor opens patient record
2. System displays visit history (most recent first)
3. Doctor sees list of visits:
   - Visit date
   - Visit type
   - Chief complaint
   - Status
   - Attending staff member
4. Doctor clicks on previous visit to view details
5. System shows full SOAP notes from that visit
6. System shows vital signs from that visit
7. Doctor compares current vitals with previous visit

**Requirements:**
- ✅ Pagination (25 visits per page)
- ✅ Sortable by date (default: most recent first)
- ✅ Filterable by visit type
- ✅ Filterable by date range
- ✅ Searchable by chief complaint
- ✅ Read-only view of previous visits
- ✅ Vital signs trend comparison

---

## SOAP Notes Detailed Requirements

### Subjective Section Requirements

**Purpose:** Capture patient's description of symptoms and concerns

**Fields:**
- **Chief Complaint** (required, max 500 chars)
  - Single-line text
  - What brought patient to clinic today
  - Displayed in visit summaries
  - Example: "Fever and cough for 3 days"

- **History of Present Illness** (optional, multi-line text)
  - Detailed description of symptoms
  - Timeline of symptoms
  - What makes it better/worse
  - Associated symptoms
  - Example: "Patient reports fever started 3 days ago (Tmax 39.2°C). Accompanied by dry cough. No shortness of breath. Tried paracetamol with temporary relief."

- **Review of Systems** (optional, multi-line text)
  - Systematic review of body systems
  - Negative findings are important
  - Example: "Constitutional: Fever, malaise. Respiratory: Cough, no dyspnea. Cardiovascular: No chest pain. GI: No nausea/vomiting."

**Validation:**
- Chief complaint required (cannot be empty)
- Chief complaint max 500 characters
- History and Review of Systems unlimited length
- Unicode support (all languages)
- Preserve line breaks and formatting

**UI Requirements:**
- Chief complaint: Single-line input field
- History/ROS: Multi-line textarea (auto-expanding)
- Character count for chief complaint
- Validation errors shown inline

---

### Objective Section Requirements

**Purpose:** Capture clinical observations and measurements

**Fields:**
- **Vital Signs** (structured data - see Vital Signs section below)
  - Automatically displayed if recorded
  - Can be updated/corrected
  
- **Physical Examination** (optional, multi-line text)
  - General appearance
  - System-specific findings
  - Example: "General: Alert, appears ill. Vitals: See above. HEENT: Pharynx erythematous, no exudates. Lungs: Clear to auscultation bilaterally. Heart: RRR, no murmurs."

- **Laboratory/Test Results** (optional, multi-line text - future: structured)
  - Lab values
  - Imaging results
  - Point-of-care tests
  - Example: "Rapid flu test: Negative. COVID-19 rapid antigen: Negative."

**Validation:**
- All fields optional (vitals may be recorded separately)
- Multi-line text unlimited length
- Unicode support

**UI Requirements:**
- Display vital signs at top of Objective section
- Link to edit vitals
- Multi-line textarea for exam findings
- Multi-line textarea for test results

---

### Assessment Section Requirements

**Purpose:** Capture clinical judgment and diagnoses

**Fields:**
- **Clinical Impressions** (required, multi-line text)
  - Primary diagnosis
  - Secondary diagnoses
  - Differential diagnoses
  - Clinical reasoning
  - Example: "1. Acute viral upper respiratory infection, likely rhinovirus. 2. Consider: Influenza (rapid test negative), COVID-19 (rapid test negative), Early bacterial pharyngitis."

- **ICD-10 Codes** (optional - future structured field)
  - For billing and coding
  - Deferred to future milestone

**Validation:**
- Clinical impressions required (cannot be empty)
- Multi-line text unlimited length
- Unicode support

**UI Requirements:**
- Multi-line textarea for impressions
- Validation message if empty on save
- Future: ICD-10 code lookup/autocomplete

---

### Plan Section Requirements

**Purpose:** Capture treatment plan and follow-up

**Fields:**
- **Treatment Plan** (required, multi-line text)
  - Medications prescribed
  - Non-pharmacological interventions
  - Follow-up instructions
  - Referrals
  - Patient education
  - Example: "1. Symptomatic treatment: Rest, hydration, paracetamol PRN fever. 2. Return if fever >3 days, difficulty breathing, or worsening symptoms. 3. Patient education provided on viral illness course."

- **Prescriptions** (text for now - future: structured)
  - List medications, doses, duration
  - Deferred to future milestone for structured prescriptions

- **Follow-Up** (optional, text)
  - When to return
  - What to watch for
  - Next appointment

**Validation:**
- Treatment plan required (cannot be empty)
- Multi-line text unlimited length
- Unicode support

**UI Requirements:**
- Multi-line textarea for treatment plan
- Validation message if empty on save
- Future: Prescription builder
- Future: Appointment scheduling link

---

## Vital Signs Detailed Requirements

### Vital Signs Captured

**Standard Vital Signs:**

1. **Blood Pressure (BP)**
   - Systolic: 50-250 mmHg (integer)
   - Diastolic: 30-150 mmHg (integer)
   - Format: "120/80"
   - Normal range: 90-120 / 60-80 mmHg
   - Flag if outside normal range

2. **Heart Rate (HR)**
   - Range: 30-250 beats per minute (integer)
   - Normal range: 60-100 bpm
   - Flag if outside normal range

3. **Respiratory Rate (RR)**
   - Range: 5-60 breaths per minute (integer)
   - Normal range: 12-20 breaths/min
   - Flag if outside normal range

4. **Temperature (Temp)**
   - Range: 30.0-45.0°C (float, 1 decimal)
   - Or: 86.0-113.0°F (float, 1 decimal)
   - Normal range: 36.5-37.5°C (97.7-99.5°F)
   - Flag if outside normal range
   - Store unit (Celsius or Fahrenheit)

5. **Oxygen Saturation (SpO2)**
   - Range: 50-100% (integer)
   - Normal range: 95-100%
   - Flag if <95%

6. **Weight**
   - Range: 1-500 kg (float, 1 decimal)
   - Or: 2-1100 lbs (float, 1 decimal)
   - Store unit (kg or lbs)
   - Use for BMI calculation

7. **Height**
   - Range: 30-250 cm (float, 1 decimal)
   - Or: 12-100 inches (float, 1 decimal)
   - Store unit (cm or inches)
   - Use for BMI calculation

8. **Body Mass Index (BMI)** - Calculated
   - Formula: weight(kg) / (height(m))²
   - Or: weight(lbs) / (height(in))² × 703
   - Displayed but not stored (calculated on-the-fly)
   - Categories:
     - Underweight: <18.5
     - Normal: 18.5-24.9
     - Overweight: 25.0-29.9
     - Obese: ≥30.0

---

### Vital Signs Validation Rules

**Input Validation:**
- All vitals optional (can record partial set)
- Numeric fields only accept numbers
- Range validation per vital sign (see above)
- Out-of-range values rejected with error message
- Must have at least one vital sign to save record

**Normal Range Warnings:**
- Flag values outside normal range
- Display as warning (yellow/orange highlight)
- Do NOT reject out-of-normal values (they may be accurate)
- Show previous value for comparison

**Examples:**
```
✅ Valid: BP 120/80, HR 72, RR 16, Temp 37.0°C, SpO2 98%
✅ Valid: BP 120/80 only (partial vitals OK)
✅ Valid: BP 160/95 (outside normal but within range - flagged)
❌ Invalid: BP 300/200 (outside allowable range)
❌ Invalid: HR 300 (outside allowable range)
❌ Invalid: Empty form (no vitals entered)
```

---

### Vital Signs History & Trends

**Requirements:**
- Display current vitals vs. previous visit
- Show trend arrows (↑ ↓ →)
- Flag significant changes:
  - BP change >20 mmHg systolic or >10 mmHg diastolic
  - HR change >20 bpm
  - Weight change >5% from previous visit
  - Temperature elevated (>37.5°C) when previous was normal

**UI Requirements:**
- Current vitals shown prominently
- Previous vitals shown for comparison
- Trend indicators (up/down/stable)
- Timeline view: Graph of vitals over time (future: Phase 2 or MS6)

---

## Role-Based Access Requirements

### Permission Matrix for Visit Documentation

| Role | Create Visit | View Visit | Edit SOAP | Record Vitals | Complete Visit | Delete Visit |
|------|--------------|------------|-----------|---------------|----------------|--------------|
| **Admin** | ✅ Full | ✅ All | ✅ All | ✅ Yes | ✅ Yes | ✅ Yes |
| **Doctor** | ✅ Full | ✅ All | ✅ All | ✅ Yes | ✅ Yes | ✅ Soft Delete |
| **Nurse** | ✅ Full | ✅ All | ⚠️ Limited* | ✅ Yes | ⚠️ No | ❌ No |
| **Pharmacist** | ❌ No | ✅ All (Plan focus) | ❌ No | ❌ No | ❌ No | ❌ No |
| **Receptionist** | ✅ Basic** | ✅ Basic info | ❌ No | ❌ No | ❌ No | ❌ No |
| **Manager** | ❌ No | ✅ All (read-only) | ❌ No | ❌ No | ❌ No | ❌ No |
| **Peer Counselor** | ⚠️ Assigned*** | ⚠️ Assigned*** | ⚠️ Plan only*** | ❌ No | ❌ No | ❌ No |

**Notes:**
- *Nurse Limited SOAP: Can document S, O, some A (nursing diagnoses), some P (nursing interventions). Cannot finalize medical diagnosis or prescribe.
- **Receptionist Basic: Can create visit, set type/location, cannot document clinical details
- ***Peer Counselor Assigned: Only for assigned patients, can document notes in Plan section only

---

### RBAC Permission Definitions

**New Resource Type:** `Visit`

**CRUDE Operations for Visit:**
- **C**reate: Create new visit
- **R**ead: View visit details and SOAP notes
- **U**pdate: Edit SOAP notes, vital signs, visit metadata
- **D**elete: Delete visit (soft delete with audit trail)
- **E**xecute: Complete visit, reopen visit, generate reports

**Permission Grants (to be seeded in permissions table):**

```sql
-- Doctor: Full CRUDE on Visit
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Create', true FROM roles WHERE name = 'Doctor';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Read', true FROM roles WHERE name = 'Doctor';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Update', true FROM roles WHERE name = 'Doctor';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Delete', true FROM roles WHERE name = 'Doctor';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Execute', true FROM roles WHERE name = 'Doctor';

-- Nurse: CRU on Visit (no Delete)
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Create', true FROM roles WHERE name = 'Nurse';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Read', true FROM roles WHERE name = 'Nurse';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Update', true FROM roles WHERE name = 'Nurse';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Delete', false FROM roles WHERE name = 'Nurse';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Execute', false FROM roles WHERE name = 'Nurse';

-- Pharmacist: R only (view Plan section for medications)
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Create', false FROM roles WHERE name = 'Pharmacist';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Read', true FROM roles WHERE name = 'Pharmacist';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Update', false FROM roles WHERE name = 'Pharmacist';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Delete', false FROM roles WHERE name = 'Pharmacist';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Execute', false FROM roles WHERE name = 'Pharmacist';

-- Receptionist: CR only (create + view basic info)
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Create', true FROM roles WHERE name = 'Receptionist';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Read', true FROM roles WHERE name = 'Receptionist';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Update', false FROM roles WHERE name = 'Receptionist';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Delete', false FROM roles WHERE name = 'Receptionist';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Execute', false FROM roles WHERE name = 'Receptionist';

-- Manager: R only (all visits, read-only for reporting)
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Create', false FROM roles WHERE name = 'Manager';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Read', true FROM roles WHERE name = 'Manager';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Update', false FROM roles WHERE name = 'Manager';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Delete', false FROM roles WHERE name = 'Manager';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Execute', false FROM roles WHERE name = 'Manager';

-- Peer Counselor: CR on assigned patients only (application-level filter)
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Create', true FROM roles WHERE name = 'Peer Counselor';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Read', true FROM roles WHERE name = 'Peer Counselor';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Update', true FROM roles WHERE name = 'Peer Counselor';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Delete', false FROM roles WHERE name = 'Peer Counselor';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Execute', false FROM roles WHERE name = 'Peer Counselor';

-- Admin: Full CRUDE on Visit
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Create', true FROM roles WHERE name = 'Admin';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Read', true FROM roles WHERE name = 'Admin';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Update', true FROM roles WHERE name = 'Admin';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Delete', true FROM roles WHERE name = 'Admin';
INSERT INTO permissions (role_id, resource_type, operation, granted)
SELECT id, 'Visit', 'Execute', true FROM roles WHERE name = 'Admin';
```

**Total New Permissions:** 7 roles × 5 operations = 35 new permission records

---

## Audit Logging Requirements

### Audit Events for Visit Module

All visit operations must be logged to `audit_log` table:

**Logged Events:**
1. **Visit Created**
   - resource_type: 'Visit'
   - resource_id: visit UUID
   - operation: 'Create'
   - context: { patient_id, visit_type, status, location }

2. **Visit Updated**
   - resource_type: 'Visit'
   - resource_id: visit UUID
   - operation: 'Update'
   - context: { fields_changed: ['status', 'location'], old_values, new_values }

3. **SOAP Section Documented**
   - resource_type: 'Visit'
   - resource_id: visit UUID
   - operation: 'Update'
   - context: { section: 'Subjective', length: 150 } (do not log PHI content)

4. **Vital Signs Recorded**
   - resource_type: 'Visit'
   - resource_id: visit UUID
   - operation: 'Update'
   - context: { vitals_recorded: ['BP', 'HR', 'RR', 'Temp'], recorded_by }

5. **Visit Completed**
   - resource_type: 'Visit'
   - resource_id: visit UUID
   - operation: 'Execute'
   - context: { action: 'complete', completed_at }

6. **Visit Deleted**
   - resource_type: 'Visit'
   - resource_id: visit UUID
   - operation: 'Delete'
   - context: { deleted_by, reason: 'soft_delete' }

7. **Unauthorized Access Attempt**
   - resource_type: 'Visit'
   - resource_id: visit UUID
   - operation: 'Read' (or Create/Update/Delete)
   - outcome: 'Denied'
   - context: { reason: 'Insufficient permissions', role }

**HIPAA Compliance:**
- Do NOT log PHI content (actual SOAP notes text, vital sign values)
- Log metadata only (what was done, who, when)
- Log access attempts (successful and denied)
- Log all modifications (before/after field names, not values)
- Retain audit logs per HIPAA requirements (6 years minimum)

---

## Open Questions for Phase 2 (Analysis)

### Workflow Questions

1. **Can multiple staff members document different sections of same visit?**
   - Scenario: Nurse documents S+O, Doctor documents A+P
   - Requires: Track who documented each section separately
   - Decision needed in Phase 2

2. **Can a visit be reopened after completion?**
   - Scenario: Doctor realizes they forgot to document something
   - Options: A) Allow reopen (audit logged), B) Create addendum, C) No reopening
   - Decision needed in Phase 2

3. **How long can a visit stay "In-Progress"?**
   - Scenario: Visit created but never completed
   - Options: A) No limit, B) Auto-expire after 24 hours, C) Flag stale visits
   - Decision needed in Phase 2

4. **Can nurse complete a visit without doctor review?**
   - Scenario: Nurse-only visit (immunizations, wound care)
   - Options: A) Yes (nurse can complete), B) No (doctor review required)
   - Decision needed in Phase 2

### Data Model Questions

5. **Store each SOAP section separately or as one document?**
   - Option A: Four fields (subjective, objective, assessment, plan) in soap_notes table
   - Option B: One JSONB field with sections
   - Option C: Four separate rows in soap_sections table
   - Decision needed in Phase 3 (Design)

6. **Track who documented each SOAP section?**
   - Option A: Single documented_by for entire SOAP note
   - Option B: Track documented_by per section
   - Option C: Use audit log only
   - Decision needed in Phase 3

7. **Allow partial SOAP notes (incomplete documentation)?**
   - Scenario: Nurse documents S+O, leaves A+P for doctor
   - Validation: Require all sections before marking complete? Or allow partial?
   - Decision needed in Phase 2

---

## Success Criteria

### Must Have (MS5 Core)
- [x] SOAP notes structure defined (S, O, A, P sections)
- [x] Vital signs list defined (BP, HR, RR, Temp, SpO2, Weight, Height, BMI)
- [x] Clinical workflows documented (Receptionist → Nurse → Doctor)
- [x] Role-based access defined (7 roles × Visit permissions)
- [x] Validation rules defined (vitals ranges, required fields)
- [x] Audit logging requirements defined
- [ ] Database schema designed (Phase 3)
- [ ] SOAP documentation UI implemented (Phase 4)
- [ ] Vital signs capture UI implemented (Phase 4)
- [ ] Role permissions enforced (Phase 4)
- [ ] Audit logging implemented (Phase 4)

### Should Have
- [ ] Vital signs trend comparison
- [ ] Previous visit comparison
- [ ] Auto-save drafts (prevent data loss)
- [ ] Templates for common visit types

### Won't Have (MS5)
- ❌ Structured prescriptions - Future milestone
- ❌ ICD-10 code lookup - Future milestone
- ❌ Lab orders integration - Future milestone
- ❌ Vital signs graphing/charting - Future (MS6 or later)
- ❌ Visit templates with pre-filled SOAP - Future
- ❌ Voice dictation - Future
- ❌ Mobile/tablet optimization - Future

---

## References

**Clinical Documentation Standards:**
- SOAP Notes Format: Standard medical documentation method
- Vital Signs Normal Ranges: Clinical references (varies by age, condition)
- HIPAA Audit Requirements: 45 CFR § 164.312(b) - Audit controls

**Existing Documentation:**
- `.pm/issues/#042_MS5_SDLC1_requirements_01_visit-module-overview.md` - Visit module overview
- `.pm/issues/#043_MS5_SDLC1_requirements_02_fhir-encounter-analysis.md` - FHIR mapping
- `internal/database/migrations/00004_add_rbac.sql` - RBAC schema (reference for permissions)
- `internal/rbac/service.go` - Permission checking service

**Medical References:**
- Normal Vital Signs Ranges: Clinical textbooks, WHO guidelines
- SOAP Documentation: Medical education standards
- Clinical Workflow Patterns: Healthcare workflow literature

---

## Next Steps

**Complete Phase 1:**
- [x] Issue #042: Visit module requirements overview
- [x] Issue #043: FHIR R4 Encounter analysis
- [x] Issue #044: Clinical workflow requirements (this document)
- [ ] Update project-board.md (Current Focus)
- [ ] Update milestone-5.md (status, start date)

**Phase 2: Analysis**
- Resolve open workflow questions
- Analyze current patient module for patterns
- Assess impact on existing RBAC system
- Determine data model approach (separate tables vs. JSONB)
- Technical feasibility study

**Phase 3: Design**
- Database schema design (visits, soap_notes, vital_signs tables)
- API endpoints design
- UI/UX design for SOAP documentation
- UI/UX design for vital signs capture
- FHIR export service design

---

**Status:** ✅ Clinical workflow requirements complete  
**Next:** Update project-board.md and milestone-5.md  
**Created By:** Claude Code (Developer)  
**Reviewed By:** ANSVK (Project Manager)  
**Date:** 2026-12-06
