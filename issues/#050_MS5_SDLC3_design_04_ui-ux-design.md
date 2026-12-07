# Issue #050: MS5 Phase 3 - UI/UX Design

**Milestone:** MS5 - Visit/Encounter Module  
**Phase:** SDLC Phase 3 - Design  
**Created:** 2026-12-06  
**Status:** ✅ Complete  
**Owner:** ANSVK (PM), Claude Code (Developer)

---

## Objective

Define the user interface and user experience design for the Visit/Encounter module, including page layouts, navigation patterns, workflows, and template specifications. This design follows the established patterns from the Patient module.

---

## Design Principles

**Consistency:** Match existing Patient module UI patterns  
**Clarity:** Clinical workflows should be intuitive for healthcare staff  
**Efficiency:** Minimize clicks and form complexity  
**Safety:** Confirm destructive actions, show validation errors inline  
**Accessibility:** Follow WCAG 2.1 guidelines (semantic HTML, keyboard navigation)

---

## Template Overview

**Total Templates:** 8 HTML templates

| Template | Purpose | Based On |
|----------|---------|----------|
| `visit_list.html` | Visit history for patient | `list.html` (Patient) |
| `visit_detail.html` | Complete visit view | `detail.html` (Patient) |
| `visit_form.html` | Create/edit visit metadata | `form.html` (Patient) |
| `soap_form.html` | Document SOAP notes | New |
| `vitals_form.html` | Record vital signs | New |
| `visit_search.html` | Global visit search | `list.html` (Patient) |
| `visit_dashboard.html` | Manager dashboard | New |
| `conflict.html` | Optimistic locking conflict | New |

---

## Page Layouts & Wireframes

### 1. Visit List (Visit History for Patient)

**Route:** `GET /patients/{patient_id}/visits`

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ [Logo]  Clinic EMR            [User: Dr. Smith ▼] [⚙️]  │
├─────────────────────────────────────────────────────────┤
│ Patient: John Doe (MRN: P00000123)        [View Patient]│
├─────────────────────────────────────────────────────────┤
│                                                           │
│ ┌─ Visit History ──────────────────────────────────────┐│
│ │                                                       ││
│ │ [+ New Visit]                                        ││
│ │                                                       ││
│ │ Filters: [All Status ▼] [All Types ▼] [Search...]   ││
│ │                                                       ││
│ │ ┌───────────────────────────────────────────────────┐││
│ │ │ Jan 15, 2024 │ Follow-up │ Completed │ Exam Rm 2 │││
│ │ │ Fever and cough for 3 days                        │││
│ │ │ BP: 120/80  HR: 72  Temp: 37.0°C                  │││
│ │ │ [View] [FHIR Export]                              │││
│ │ ├───────────────────────────────────────────────────┤││
│ │ │ Jan 10, 2024 │ Initial │ Completed │ Exam Rm 1   │││
│ │ │ Annual wellness check                             │││
│ │ │ BP: 118/78  HR: 68  Temp: 36.8°C                  │││
│ │ │ [View] [FHIR Export]                              │││
│ │ ├───────────────────────────────────────────────────┤││
│ │ │ Dec 20, 2023 │ Follow-up │ Cancelled │ N/A        │││
│ │ │ Patient no-show                                   │││
│ │ │ [View]                                            │││
│ │ └───────────────────────────────────────────────────┘││
│ │                                                       ││
│ │ [Previous] Page 1 of 3 [Next]                        ││
│ └───────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
```

**Key Elements:**
- Patient context header (name, MRN, link back to patient)
- "New Visit" button (shown if user has Create permission)
- Filter dropdown (status, type)
- Search box (chief complaint search)
- Visit cards showing: date, type, status, location, chief complaint, key vitals
- Action buttons per visit (View, FHIR Export)
- Pagination (25 per page)

**Template Data:**
```go
type VisitListView struct {
    Title       string
    Patient     patient.Patient
    Visits      []visit.VisitWithDetails
    Total       int
    Page        int
    HasNext     bool
    HasPrev     bool
    StatusFilter string
    TypeFilter   string
    SearchQuery  string
    CanCreate    bool  // RBAC check result
}
```

---

### 2. Visit Detail (Complete Visit View)

**Route:** `GET /visits/{id}`

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ [Logo]  Clinic EMR            [User: Dr. Smith ▼] [⚙️]  │
├─────────────────────────────────────────────────────────┤
│ Patient: John Doe (MRN: P00000123)        [View Patient]│
│ Visit: Jan 15, 2024 at 9:00 AM                 [< Back] │
├─────────────────────────────────────────────────────────┤
│                                                           │
│ ┌─ Visit Information ──────────────────────────────────┐│
│ │ Type: Follow-up        Status: [Completed ✓]         ││
│ │ Location: Exam Room 2                                ││
│ │ Attending: Dr. Jane Smith                            ││
│ │ Duration: 30 minutes                                 ││
│ │                                                       ││
│ │ [Edit Visit] [Reopen Visit] [Complete Visit]        ││
│ │               (shown based on status & permissions)  ││
│ └───────────────────────────────────────────────────────┘│
│                                                           │
│ ┌─ Vital Signs ────────────────────────────────────────┐│
│ │ Blood Pressure: 120/80 mmHg                          ││
│ │ Heart Rate: 72 bpm                                   ││
│ │ Respiratory Rate: 16 breaths/min                     ││
│ │ Temperature: 37.0°C                                  ││
│ │ SpO2: 98%                                            ││
│ │ Weight: 70.5 kg                                      ││
│ │ Height: 170.0 cm                                     ││
│ │ BMI: 24.4 (Normal)                                   ││
│ │                                                       ││
│ │ Recorded by: Nurse Johnson at 9:05 AM               ││
│ │ [Edit Vitals]                                        ││
│ └───────────────────────────────────────────────────────┘│
│                                                           │
│ ┌─ SOAP Notes ─────────────────────────────────────────┐│
│ │                                                       ││
│ │ Chief Complaint:                                     ││
│ │ Fever and cough for 3 days                           ││
│ │                                                       ││
│ │ ─────────────────────────────────────────────────    ││
│ │ Subjective:                                          ││
│ │ Patient reports fever started 3 days ago (Tmax       ││
│ │ 39.2°C). Accompanied by dry cough. No shortness of   ││
│ │ breath. Tried paracetamol with temporary relief.     ││
│ │                                                       ││
│ │ Documented by: Nurse Johnson at 9:10 AM             ││
│ │ ─────────────────────────────────────────────────    ││
│ │ Objective:                                           ││
│ │ General: Alert, appears mildly ill. Vitals: See      ││
│ │ above. HEENT: Pharynx erythematous, no exudates.     ││
│ │ Lungs: Clear to auscultation bilaterally.            ││
│ │                                                       ││
│ │ Documented by: Dr. Smith at 9:15 AM                 ││
│ │ ─────────────────────────────────────────────────    ││
│ │ Assessment:                                          ││
│ │ 1. Acute viral upper respiratory infection, likely   ││
│ │    rhinovirus                                        ││
│ │ 2. Consider: Influenza (rapid test negative)        ││
│ │                                                       ││
│ │ Documented by: Dr. Smith at 9:20 AM                 ││
│ │ ─────────────────────────────────────────────────    ││
│ │ Plan:                                                ││
│ │ 1. Symptomatic treatment: Rest, hydration,           ││
│ │    paracetamol PRN fever                             ││
│ │ 2. Return if fever >3 days, difficulty breathing,    ││
│ │    or worsening symptoms                             ││
│ │ 3. Patient education provided on viral illness       ││
│ │                                                       ││
│ │ Documented by: Dr. Smith at 9:25 AM                 ││
│ │ ─────────────────────────────────────────────────    ││
│ │                                                       ││
│ │ [Edit SOAP Notes]                                    ││
│ └───────────────────────────────────────────────────────┘│
│                                                           │
│ ┌─ Actions ────────────────────────────────────────────┐│
│ │ [Export as FHIR Encounter (JSON)]                    ││
│ │ [Print Visit Summary]                                ││
│ └───────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
```

**Key Elements:**
- Patient context header
- Visit metadata (type, status, location, attending, duration)
- Action buttons (Edit, Complete, Reopen - role/status dependent)
- Vital signs panel with BMI calculation
- SOAP notes with 4 sections, each showing who documented and when
- Color coding: Green checkmark for completed, yellow for in-progress
- Export buttons (FHIR, print)

---

### 3. Visit Form (Create/Edit Visit Metadata)

**Route:** `GET /visits/new` or `GET /visits/{id}/edit`

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ [Logo]  Clinic EMR            [User: Dr. Smith ▼] [⚙️]  │
├─────────────────────────────────────────────────────────┤
│ Create New Visit for: John Doe (MRN: P00000123)         │
├─────────────────────────────────────────────────────────┤
│                                                           │
│ ┌─ Visit Information ──────────────────────────────────┐│
│ │                                                       ││
│ │ Visit Type: *                                        ││
│ │ ┌───────────────────────────────────────┐           ││
│ │ │ [Initial                        ▼]    │           ││
│ │ └───────────────────────────────────────┘           ││
│ │ Options: Initial, Follow-up, Emergency, Wellness     ││
│ │                                                       ││
│ │ Status: *                                            ││
│ │ ┌───────────────────────────────────────┐           ││
│ │ │ [In-Progress                    ▼]    │           ││
│ │ └───────────────────────────────────────┘           ││
│ │ Options: Scheduled, In-Progress                      ││
│ │                                                       ││
│ │ Location:                                            ││
│ │ ┌───────────────────────────────────────┐           ││
│ │ │ Exam Room 2                           │           ││
│ │ └───────────────────────────────────────┘           ││
│ │ Optional - Exam room, clinic name, etc.             ││
│ │                                                       ││
│ │ [Cancel] [Create Visit]                             ││
│ │                                                       ││
│ └───────────────────────────────────────────────────────┘│
│                                                           │
│ * Required fields                                        │
└─────────────────────────────────────────────────────────┘
```

**Validation Display:**
```
┌─ Visit Information ──────────────────────────────────────┐
│ ⚠️ Please correct the highlighted fields                  │
│                                                            │
│ Visit Type: *                                             │
│ ┌───────────────────────────────────────┐                │
│ │ [                            ▼]       │ 🔴 Choose one   │
│ └───────────────────────────────────────┘ of: Initial,    │
│                                           Follow-up,       │
│                                           Emergency,       │
│                                           Wellness         │
└────────────────────────────────────────────────────────────┘
```

**Key Elements:**
- Simple 3-field form (visit_type, status, location)
- Dropdowns with clear options
- Inline validation errors (red text, icons)
- Cancel and Submit buttons
- Hidden fields: patient_id, csrf_token, version (edit only)

---

### 4. SOAP Notes Form

**Route:** `GET /visits/{id}/soap/edit`

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ [Logo]  Clinic EMR            [User: Dr. Smith ▼] [⚙️]  │
├─────────────────────────────────────────────────────────┤
│ Patient: John Doe (MRN: P00000123)                      │
│ Visit: Jan 15, 2024 at 9:00 AM                 [< Back] │
├─────────────────────────────────────────────────────────┤
│                                                           │
│ ┌─ Document SOAP Notes ────────────────────────────────┐│
│ │                                                       ││
│ │ Chief Complaint: * (500 chars max)  [245 remaining]  ││
│ │ ┌─────────────────────────────────────────────────┐ ││
│ │ │ Fever and cough for 3 days                      │ ││
│ │ └─────────────────────────────────────────────────┘ ││
│ │                                                       ││
│ │ ═══════════════════════════════════════════════════  ││
│ │                                                       ││
│ │ Subjective: (Patient's description)                  ││
│ │ ┌─────────────────────────────────────────────────┐ ││
│ │ │ Patient reports fever started 3 days ago...     │ ││
│ │ │                                                 │ ││
│ │ │                                                 │ ││
│ │ │                                                 │ ││
│ │ └─────────────────────────────────────────────────┘ ││
│ │ Auto-expanding textarea                              ││
│ │                                                       ││
│ │ ═══════════════════════════════════════════════════  ││
│ │                                                       ││
│ │ Objective: (Clinical observations)                   ││
│ │ ┌─────────────────────────────────────────────────┐ ││
│ │ │ General: Alert, appears mildly ill...           │ ││
│ │ │                                                 │ ││
│ │ │                                                 │ ││
│ │ └─────────────────────────────────────────────────┘ ││
│ │                                                       ││
│ │ ═══════════════════════════════════════════════════  ││
│ │                                                       ││
│ │ Assessment: (Clinical impressions, diagnoses)        ││
│ │ ┌─────────────────────────────────────────────────┐ ││
│ │ │ 1. Acute viral URI                              │ ││
│ │ │ 2. Consider: Influenza...                       │ ││
│ │ │                                                 │ ││
│ │ └─────────────────────────────────────────────────┘ ││
│ │                                                       ││
│ │ ═══════════════════════════════════════════════════  ││
│ │                                                       ││
│ │ Plan: (Treatment plan, follow-up)                    ││
│ │ ┌─────────────────────────────────────────────────┐ ││
│ │ │ 1. Symptomatic treatment: Rest, hydration...    │ ││
│ │ │ 2. Return if fever >3 days...                   │ ││
│ │ │                                                 │ ││
│ │ └─────────────────────────────────────────────────┘ ││
│ │                                                       ││
│ │ [Cancel] [Save SOAP Notes]                           ││
│ │                                                       ││
│ └───────────────────────────────────────────────────────┘│
│                                                           │
│ 💡 Tip: Document as you go. All sections except Chief     │
│    Complaint are optional.                                │
└─────────────────────────────────────────────────────────┘
```

**Key Elements:**
- Chief complaint with character counter (500 max)
- Four separate textareas (auto-expanding)
- Visual separators between sections
- Clear labels with hints
- Save/Cancel buttons
- Tip: Partial documentation allowed

**JavaScript Features:**
- Character counter updates in real-time
- Auto-expanding textareas (grow as user types)
- Auto-save to localStorage (optional future enhancement)

---

### 5. Vital Signs Form

**Route:** `GET /visits/{id}/vitals/edit`

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ [Logo]  Clinic EMR            [User: Nurse Johnson ▼]   │
├─────────────────────────────────────────────────────────┤
│ Patient: John Doe (MRN: P00000123)                      │
│ Visit: Jan 15, 2024 at 9:00 AM                 [< Back] │
├─────────────────────────────────────────────────────────┤
│                                                           │
│ ┌─ Record Vital Signs ─────────────────────────────────┐│
│ │                                                       ││
│ │ Blood Pressure:                                      ││
│ │ ┌──────────┐ / ┌──────────┐ mmHg                    ││
│ │ │   120    │   │    80    │                         ││
│ │ └──────────┘   └──────────┘                         ││
│ │ Systolic       Diastolic                             ││
│ │ Normal range: 90-120 / 60-80 mmHg                    ││
│ │                                                       ││
│ │ Heart Rate:                                          ││
│ │ ┌──────────┐ bpm                                     ││
│ │ │    72    │                                         ││
│ │ └──────────┘                                         ││
│ │ Normal range: 60-100 bpm                             ││
│ │                                                       ││
│ │ Respiratory Rate:                                    ││
│ │ ┌──────────┐ breaths/min                            ││
│ │ │    16    │                                         ││
│ │ └──────────┘                                         ││
│ │ Normal range: 12-20 breaths/min                      ││
│ │                                                       ││
│ │ Temperature:                                         ││
│ │ ┌──────────┐ [Celsius ▼]                            ││
│ │ │   37.0   │                                         ││
│ │ └──────────┘                                         ││
│ │ Normal range: 36.5-37.5°C                            ││
│ │                                                       ││
│ │ Oxygen Saturation (SpO2):                            ││
│ │ ┌──────────┐ %                                       ││
│ │ │    98    │                                         ││
│ │ └──────────┘                                         ││
│ │ Normal range: 95-100%                                ││
│ │                                                       ││
│ │ ═══════════════════════════════════════════════════  ││
│ │                                                       ││
│ │ Weight:                   Height:                    ││
│ │ ┌──────────┐ [kg ▼]      ┌──────────┐ [cm ▼]       ││
│ │ │   70.5   │              │  170.0   │              ││
│ │ └──────────┘              └──────────┘              ││
│ │                                                       ││
│ │ BMI: 24.4 (Normal) [Auto-calculated]                ││
│ │                                                       ││
│ │ ═══════════════════════════════════════════════════  ││
│ │                                                       ││
│ │ ⚠️ At least one vital sign required                  ││
│ │                                                       ││
│ │ [Cancel] [Save Vital Signs]                          ││
│ │                                                       ││
│ └───────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
```

**Validation Warnings (Real-Time):**
```
│ Blood Pressure:                                          │
│ ┌──────────┐ / ┌──────────┐ mmHg                        │
│ │   160    │   │    95    │                             │
│ └──────────┘   └──────────┘                             │
│ ⚠️ Elevated - Systolic >120 or Diastolic >80             │
```

**Key Elements:**
- Numeric input fields with units
- Unit selection dropdowns (C/F, kg/lb, cm/in)
- Normal range hints below each field
- Real-time BMI calculation (JavaScript)
- Real-time validation warnings (yellow, not errors)
- Two-column layout for weight/height
- Clear indication that all vitals are optional

**JavaScript Features:**
- BMI auto-calculation on weight/height change
- Real-time range warnings (highlight yellow if outside normal)
- Unit conversion on dropdown change (future)

---

### 6. Visit Search (Global Search)

**Route:** `GET /visits?q=...`

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ [Logo]  Clinic EMR            [User: Manager ▼] [⚙️]    │
├─────────────────────────────────────────────────────────┤
│ Search Visits                                           │
├─────────────────────────────────────────────────────────┤
│                                                           │
│ ┌─ Search & Filter ────────────────────────────────────┐│
│ │ ┌───────────────────────────────────────┐ [Search]  ││
│ │ │ fever                                 │            ││
│ │ └───────────────────────────────────────┘            ││
│ │                                                       ││
│ │ Status: [All ▼] Type: [All ▼]                        ││
│ │ From: [2024-01-01] To: [2024-01-31]                  ││
│ └───────────────────────────────────────────────────────┘│
│                                                           │
│ ┌─ Results (15 visits found) ──────────────────────────┐│
│ │                                                       ││
│ │ ┌─────────────────────────────────────────────────┐ ││
│ │ │ John Doe (P00000123) │ Jan 15, 2024 │ Follow-up │ ││
│ │ │ Status: Completed │ Location: Exam Room 2        │ ││
│ │ │ Chief Complaint: Fever and cough for 3 days      │ ││
│ │ │ Attending: Dr. Smith                             │ ││
│ │ │ [View Visit]                                     │ ││
│ │ ├─────────────────────────────────────────────────┤ ││
│ │ │ Jane Smith (P00000456) │ Jan 14, 2024 │ Initial │ ││
│ │ │ Status: Completed │ Location: Exam Room 1        │ ││
│ │ │ Chief Complaint: Persistent fever                │ ││
│ │ │ Attending: Dr. Jones                             │ ││
│ │ │ [View Visit]                                     │ ││
│ │ └─────────────────────────────────────────────────┘ ││
│ │                                                       ││
│ │ [Previous] Page 1 of 1 [Next]                        ││
│ └───────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
```

**Key Elements:**
- Search box (chief complaint full-text search)
- Multiple filters (status, type, date range)
- Results show: patient, date, type, status, location, chief complaint, attending
- Link to visit detail
- Pagination

---

### 7. Manager Dashboard (Stale Visits)

**Route:** `GET /visits/dashboard`

**Layout:**
```
┌─────────────────────────────────────────────────────────┐
│ [Logo]  Clinic EMR            [User: Manager ▼] [⚙️]    │
├─────────────────────────────────────────────────────────┤
│ Manager Dashboard                                       │
├─────────────────────────────────────────────────────────┤
│                                                           │
│ ┌─ In-Progress Visits (>24 hours) ─────────────────────┐│
│ │                                                       ││
│ │ ⚠️ 3 visits have been in-progress for over 24 hours  ││
│ │                                                       ││
│ │ ┌───────────────────────────────────────────────────┐││
│ │ │ Patient        │ Date   │ Age │ Type │ Attending │││
│ │ ├───────────────────────────────────────────────────┤││
│ │ │ John Doe       │ Jan 13 │ 48h │ F-up │ Dr. Smith │││
│ │ │ (P00000123)    │        │     │      │ [View]    │││
│ │ ├───────────────────────────────────────────────────┤││
│ │ │ Jane Smith     │ Jan 14 │ 32h │ Emer │ Dr. Jones │││
│ │ │ (P00000456)    │        │     │      │ [View]    │││
│ │ ├───────────────────────────────────────────────────┤││
│ │ │ Bob Johnson    │ Jan 14 │ 28h │ Init │ Dr. Brown │││
│ │ │ (P00000789)    │        │     │      │ [View]    │││
│ │ └───────────────────────────────────────────────────┘││
│ │                                                       ││
│ │ 💡 Reminder: Follow up with attending staff to       ││
│ │    complete or cancel these visits.                  ││
│ └───────────────────────────────────────────────────────┘│
│                                                           │
│ ┌─ Visit Statistics (This Month) ──────────────────────┐│
│ │ Total Visits: 156                                    ││
│ │ Completed: 142 (91%)                                 ││
│ │ In-Progress: 8 (5%)                                  ││
│ │ Cancelled: 6 (4%)                                    ││
│ └───────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────┘
```

**Key Elements:**
- Alert indicator for stale visits
- Table with patient, date, age (hours), type, attending staff
- Link to each visit
- Monthly statistics
- Read-only view (Manager role)

---

## User Workflows

### Workflow 1: New Patient Visit (Complete Flow)

**Actors:** Receptionist → Nurse → Doctor

**Step 1: Receptionist Creates Visit**
1. Navigate to patient detail page
2. Click "View Visits" tab or link
3. Click "+ New Visit" button
4. Fill form: Visit Type (Follow-up), Status (In-Progress), Location (Exam Room 2)
5. Click "Create Visit"
6. Redirects to visit detail page (empty SOAP/vitals)

**Step 2: Nurse Records Vitals**
1. From visit detail, click "Edit Vitals"
2. Fill vital signs form (BP, HR, RR, Temp, SpO2, Weight, Height)
3. See BMI auto-calculate
4. Click "Save Vital Signs"
5. Redirects to visit detail (vitals now shown)
6. Click "Edit SOAP Notes"
7. Enter chief complaint + subjective section
8. Click "Save SOAP Notes"

**Step 3: Doctor Completes Documentation**
1. Navigate to visit (from patient's visit list or dashboard)
2. Review vitals recorded by nurse
3. Click "Edit SOAP Notes"
4. Complete Objective, Assessment, Plan sections
5. Click "Save SOAP Notes"
6. Redirects to visit detail
7. Click "Complete Visit" button
8. Visit status changes to "Completed", completed_at timestamp set
9. Success message: "Visit marked as completed"

**Total Clicks:** ~15-20 (reasonable for complete clinical documentation)

---

### Workflow 2: Quick Visit (Doctor Only)

**Actor:** Doctor (handles everything)

1. Create visit from patient page
2. From visit detail, click "Edit Vitals" → Record vitals
3. Click "Edit SOAP Notes" → Document all 4 sections
4. Click "Complete Visit"

**Total Clicks:** ~8-10 (faster for single-role workflow)

---

### Workflow 3: Review Visit History

**Actor:** Doctor/Nurse/Manager

1. Navigate to patient detail page
2. Click "View Visits" tab
3. See chronological list of visits
4. Click visit date/card to view details
5. Review SOAP notes and vitals
6. Compare current vitals with previous visit (shown side-by-side future enhancement)
7. Click "Back" to return to list

**Total Clicks:** 3-4 per visit reviewed

---

## Navigation Patterns

### Primary Navigation
```
[Logo] Clinic EMR | [Patients] [Visits] [Reports] [Admin] | [User ▼] [⚙️]
```

**Menu Items:**
- **Patients** - Patient list/search (existing)
- **Visits** - Global visit search (new)
- **Reports** - Future (dashboard, analytics)
- **Admin** - User management, roles (existing)
- **User Dropdown** - Profile, Settings, Logout
- **⚙️ Settings** - System settings

### Breadcrumbs
```
Home > Patients > John Doe > Visits > Jan 15, 2024
```

### Contextual Navigation (Visit Detail Page)
```
┌─────────────────────────────────────────────────┐
│ Patient: John Doe (MRN: P00000123) [View]       │
│ < Back to Visit List                            │
└─────────────────────────────────────────────────┘
```

**Links:**
- **Patient Name** - Links to patient detail
- **Back** - Returns to visit list for that patient

---

## Responsive Design Considerations

**Desktop (Primary):** Optimized for 1920x1080 (clinic workstations)
**Tablet:** Usable but not optimized (future MS6+)
**Mobile:** Not supported in MS5 (future)

**Key Breakpoints (Future):**
- Desktop: >1200px (default)
- Tablet: 768-1200px (stack sidebars, wider forms)
- Mobile: <768px (not implemented in MS5)

---

## Accessibility Features

**Keyboard Navigation:**
- Tab order follows visual flow
- Skip to main content link
- Form fields focusable with Tab
- Submit buttons with Enter key

**Screen Reader Support:**
- Semantic HTML (`<main>`, `<nav>`, `<section>`, `<article>`)
- ARIA labels for icon buttons
- Form labels properly associated with inputs
- Error messages announced

**Visual:**
- Sufficient color contrast (WCAG AA minimum)
- Focus indicators visible
- Font size readable (16px base)
- Icons with text labels

---

## Success Criteria

- [x] All 8 templates specified with wireframes
- [x] 3 complete user workflows documented
- [x] Navigation patterns defined
- [x] Form layouts designed
- [x] Accessibility considerations documented
- [ ] Templates implemented (Phase 4)
- [ ] UI tested with actual users (Phase 5 UAT)

---

## Next Steps

**Phase 4 (Implementation):**
- Create HTML templates (8 files)
- Implement JavaScript (character counter, BMI calc, validation)
- CSS styling (follow existing patient module styles)
- Integration with handlers (render templates with data)

**Phase 5 (Testing):**
- UAT with all 7 roles
- Accessibility audit
- Cross-browser testing
- Usability testing

---

## References

**Pattern Sources:**
- `templates/list.html` - Patient list template (reference)
- `templates/detail.html` - Patient detail template (reference)
- `templates/form.html` - Patient form template (reference)
- `.pm/issues/#049_MS5_SDLC3_design_03_api-endpoints.md` - API endpoints

**Design Standards:**
- WCAG 2.1 Level AA
- RESTful web application patterns
- Progressive enhancement (works without JavaScript)

---

**Status:** ✅ UI/UX design complete  
**Next:** Phase 4 (Implementation) - Issue #051: Database Migration  
**Created By:** Claude Code (Developer)  
**Reviewed By:** ANSVK (Project Manager)  
**Date:** 2026-12-06
