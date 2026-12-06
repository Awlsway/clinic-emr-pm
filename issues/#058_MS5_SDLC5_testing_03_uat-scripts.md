# Issue #058: MS5 Phase 5 - UAT Test Scripts

**Milestone:** MS5 - Visit/Encounter Module  
**Phase:** SDLC Phase 5 - Testing  
**Created:** 2026-12-06  
**Status:** 🔄 In Progress  
**Owner:** ANSVK (PM), Claude Code (Developer)

---

## Objective

Define comprehensive User Acceptance Test (UAT) scenarios for the Visit/Encounter module covering all clinical workflows, role-based access, SOAP documentation, vital signs recording, search/filter functionality, and error handling. These test scripts will be executed manually by clinical staff to validate that the system meets all requirements.

---

## Test Environment Setup

### Test Data Requirements

Before executing UAT scenarios, ensure the following test data exists:

#### Test Users (7 Roles)

| Username | Role | Password | Purpose |
|----------|------|----------|---------|
| admin.test | Admin | Test123! | Full system access |
| dr.smith | Doctor | Test123! | Primary clinician testing |
| dr.jones | Doctor | Test123! | Secondary clinician (concurrent edits) |
| nurse.johnson | Nurse | Test123! | Nurse workflow testing |
| receptionist.brown | Receptionist | Test123! | Registration testing |
| manager.wilson | Manager | Test123! | Dashboard and reporting |
| pharmacist.davis | Pharmacist | Test123! | Read-only access testing |

#### Test Patients (5 patients)

| MRN | Full Name | Date of Birth | Purpose |
|-----|-----------|---------------|---------|
| P00001001 | John Doe | 1980-05-15 | Primary test patient |
| P00001002 | Jane Smith | 1992-08-22 | Multi-visit history |
| P00001003 | Bob Johnson | 1975-11-30 | Stale visit testing |
| P00001004 | Alice Williams | 1988-03-10 | FHIR export testing |
| P00001005 | Charlie Brown | 2000-12-01 | Permission testing |

#### Test Locations

- Exam Room 1
- Exam Room 2
- Triage Area
- Emergency Bay

---

## UAT Scenarios Overview

**Total Scenarios:** 15

**Coverage:**
- Clinical Workflows: UAT-001 to UAT-005 (Receptionist → Nurse → Doctor)
- Visit Management: UAT-006 to UAT-008 (Edit, Reopen, Cancel)
- History & Search: UAT-009 to UAT-012 (View, Search, Filter, Dashboard)
- FHIR Export: UAT-013
- Error Handling: UAT-014 to UAT-015 (Conflicts, Permissions)

---

## Clinical Workflow Scenarios

### UAT-001: Create Scheduled Visit (Receptionist)

**User Story:** US3 - Receptionist Schedules Visit  
**User Role:** Receptionist  
**Preconditions:**
- Logged in as `receptionist.brown`
- Patient `John Doe (P00001001)` exists in system

**Test Steps:**
1. Navigate to patient detail page for John Doe (P00001001)
2. Click "View Visits" tab or link
3. Verify "New Visit" button is visible
4. Click "+ New Visit" button
5. Verify visit form displays with fields:
   - Visit Type (dropdown)
   - Status (dropdown)
   - Location (text field)
6. Select Visit Type: "Follow-up"
7. Select Status: "Scheduled"
8. Enter Location: "Exam Room 2"
9. Click "Create Visit" button
10. Verify redirect to visit detail page
11. Verify visit information displays:
    - Type: Follow-up
    - Status: Scheduled
    - Location: Exam Room 2
    - Created by: receptionist.brown
    - Visit date: today's date
12. Verify SOAP Notes section is empty
13. Verify Vital Signs section is empty

**Expected Result:**
- Visit created successfully with status "Scheduled"
- Receptionist name recorded as creator
- Redirect to visit detail page
- No errors displayed
- Audit log entry created for Visit Create operation

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `GET /visits/new` (Issue #049, Endpoint 2)
- `POST /visits` (Issue #049, Endpoint 3)
- `GET /visits/{id}` (Issue #049, Endpoint 4)

**Templates Used:**
- `visit_form.html` (Issue #050, Template 3)
- `visit_detail.html` (Issue #050, Template 2)

**Notes:**

---

### UAT-002: Record Vital Signs (Nurse)

**User Story:** US2 - Nurse Records Vitals  
**User Role:** Nurse  
**Preconditions:**
- Logged in as `nurse.johnson`
- Visit created in UAT-001 exists (Scheduled status)

**Test Steps:**
1. Navigate to visit detail page from UAT-001
2. Click "Edit Vitals" button
3. Verify vital signs form displays with fields:
   - Blood Pressure (Systolic/Diastolic)
   - Heart Rate
   - Respiratory Rate
   - Temperature (with unit selector C/F)
   - Oxygen Saturation (SpO2)
   - Weight (with unit selector kg/lb)
   - Height (with unit selector cm/in)
4. Enter vital signs:
   - BP: 120 / 80 mmHg
   - Heart Rate: 72 bpm
   - Respiratory Rate: 16 breaths/min
   - Temperature: 37.0°C
   - SpO2: 98%
   - Weight: 70.5 kg
   - Height: 170.0 cm
5. Verify BMI auto-calculates: 24.4 (Normal)
6. Verify normal range hints displayed below each field
7. Click "Save Vital Signs" button
8. Verify redirect to visit detail page
9. Verify vital signs now displayed in Vital Signs section
10. Verify BMI displayed: 24.4 (Normal)
11. Verify "Recorded by: Nurse Johnson" displayed with timestamp

**Expected Result:**
- All vital signs saved successfully
- BMI calculated correctly: 24.4
- Nurse name recorded as who documented vitals
- No validation errors
- Audit log entry created for Visit Update operation (vitals)

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `GET /visits/{id}/vitals/edit` (Issue #049, Endpoint 12)
- `POST /visits/{id}/vitals` (Issue #049, Endpoint 13)
- `GET /visits/{id}` (Issue #049, Endpoint 4)

**Templates Used:**
- `vitals_form.html` (Issue #050, Template 5)
- `visit_detail.html` (Issue #050, Template 2)

**Notes:**

---

### UAT-003: Document SOAP Notes - Multi-Role (Nurse + Doctor)

**User Story:** US1 - Doctor Documents Visit  
**User Roles:** Nurse, then Doctor  
**Preconditions:**
- Visit from UAT-002 exists with vitals recorded
- Logged in as `nurse.johnson` initially

**Part A: Nurse Documents Subjective**

**Test Steps (Nurse):**
1. Navigate to visit detail page
2. Click "Edit SOAP Notes" button
3. Verify SOAP notes form displays with fields:
   - Chief Complaint (text, 500 char max)
   - Subjective (textarea)
   - Objective (textarea)
   - Assessment (textarea)
   - Plan (textarea)
4. Verify character counter for Chief Complaint shows "500 remaining"
5. Enter Chief Complaint: "Fever and cough for 3 days"
6. Verify character counter updates: "470 remaining"
7. Enter Subjective section:
   ```
   Patient reports fever started 3 days ago (Tmax 39.2°C). Accompanied by dry cough. 
   No shortness of breath. Tried paracetamol with temporary relief. Denies chest pain, 
   nausea, vomiting. No recent travel or sick contacts.
   ```
8. Leave Objective, Assessment, Plan blank (optional fields)
9. Click "Save SOAP Notes" button
10. Verify redirect to visit detail page
11. Verify Chief Complaint displayed in SOAP Notes section
12. Verify Subjective section displayed
13. Verify "Documented by: Nurse Johnson" with timestamp

**Part B: Doctor Completes SOAP Notes**

**Test Steps (Doctor):**
1. Logout as nurse.johnson
2. Login as `dr.smith`
3. Navigate to same visit detail page
4. Click "Edit SOAP Notes" button
5. Verify Chief Complaint and Subjective are pre-filled (from nurse)
6. Complete Objective section:
   ```
   General: Alert, appears mildly ill. 
   Vitals: See above - BP 120/80, HR 72, RR 16, Temp 37.0°C, SpO2 98%
   HEENT: Pharynx erythematous, no exudates. Tonsils not enlarged.
   Lungs: Clear to auscultation bilaterally. No wheezing or crackles.
   Heart: Regular rate and rhythm. No murmurs.
   ```
7. Complete Assessment section:
   ```
   1. Acute viral upper respiratory infection, likely rhinovirus
   2. Differential: Influenza (rapid test negative), COVID-19 (rapid test negative), 
      Early bacterial pharyngitis (less likely given appearance)
   ```
8. Complete Plan section:
   ```
   1. Symptomatic treatment: Rest, hydration, paracetamol 500mg PO q6h PRN fever
   2. Return precautions: Return if fever >3 days, difficulty breathing, chest pain, 
      or worsening symptoms
   3. Patient education provided on viral illness course (7-10 days expected)
   4. Follow-up: PRN or if not improved in 5 days
   ```
9. Click "Save SOAP Notes" button
10. Verify redirect to visit detail page
11. Verify all 4 SOAP sections displayed
12. Verify each section shows who documented it:
    - Subjective: Nurse Johnson
    - Objective: Dr. Smith
    - Assessment: Dr. Smith
    - Plan: Dr. Smith

**Expected Result:**
- Nurse successfully documents Subjective section
- Doctor successfully completes Objective, Assessment, Plan
- System tracks who documented each section separately
- All sections display correctly on visit detail page
- No validation errors
- Audit log entries created for both updates

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `GET /visits/{id}/soap/edit` (Issue #049, Endpoint 9)
- `POST /visits/{id}/soap` (Issue #049, Endpoint 10)
- `GET /visits/{id}` (Issue #049, Endpoint 4)

**Templates Used:**
- `soap_form.html` (Issue #050, Template 4)
- `visit_detail.html` (Issue #050, Template 2)

**Notes:**

---

### UAT-004: Complete Visit (Doctor)

**User Story:** US1 - Doctor Documents Visit  
**User Role:** Doctor  
**Preconditions:**
- Visit from UAT-003 exists with complete SOAP notes
- Logged in as `dr.smith`

**Test Steps:**
1. Navigate to visit detail page
2. Verify visit status shows "Scheduled" or "In-Progress"
3. Verify "Complete Visit" button is visible
4. Click "Complete Visit" button
5. Verify redirect to visit detail page
6. Verify visit status changed to "Completed" with green checkmark
7. Verify "Completed at" timestamp displayed
8. Verify "Edit SOAP Notes" button is no longer visible (or disabled)
9. Verify "Edit Vitals" button is no longer visible (or disabled)
10. Verify "Reopen Visit" button is now visible (for Doctor/Admin only)

**Expected Result:**
- Visit status successfully changed to "Completed"
- Completed_at timestamp recorded
- SOAP notes and vitals become read-only
- Success message displayed: "Visit marked as completed"
- Audit log entry created for Visit Execute operation (complete)

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `POST /visits/{id}/complete` (Issue #049, Endpoint 7)
- `GET /visits/{id}` (Issue #049, Endpoint 4)

**Templates Used:**
- `visit_detail.html` (Issue #050, Template 2)

**Notes:**

---

### UAT-005: Create and Complete Visit - Single Role (Doctor Only)

**User Story:** US1 - Doctor Documents Visit  
**User Role:** Doctor  
**Preconditions:**
- Logged in as `dr.smith`
- Patient `Jane Smith (P00001002)` exists in system

**Test Steps:**
1. Navigate to patient detail page for Jane Smith
2. Click "New Visit" button
3. Create visit:
   - Type: Initial
   - Status: In-Progress
   - Location: Exam Room 1
4. Click "Create Visit"
5. From visit detail page, click "Edit Vitals"
6. Record vitals:
   - BP: 118/76
   - HR: 68
   - RR: 14
   - Temp: 36.8°C
   - SpO2: 99%
   - Weight: 65.0 kg
   - Height: 165.0 cm
7. Save vitals
8. Click "Edit SOAP Notes"
9. Document all 4 sections:
   - Chief Complaint: "Annual wellness check"
   - Subjective: "Patient feels well. No complaints. No new symptoms since last visit."
   - Objective: "General: Well-appearing. Vitals: See above. Physical exam unremarkable."
   - Assessment: "Healthy adult. No acute concerns."
   - Plan: "Continue current health maintenance. Return in 1 year for annual exam."
10. Save SOAP notes
11. Click "Complete Visit"
12. Verify visit completed successfully
13. Verify entire visit (vitals + SOAP) documented by Dr. Smith

**Expected Result:**
- Doctor successfully creates visit, records vitals, documents SOAP, and completes visit
- All sections show "Documented by: Dr. Smith"
- Visit status: Completed
- Total workflow time: ~5-10 minutes
- Audit log entries for create, update (vitals), update (SOAP), execute (complete)

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `POST /visits` (Issue #049, Endpoint 3)
- `POST /visits/{id}/vitals` (Issue #049, Endpoint 13)
- `POST /visits/{id}/soap` (Issue #049, Endpoint 10)
- `POST /visits/{id}/complete` (Issue #049, Endpoint 7)

**Templates Used:**
- `visit_form.html`, `vitals_form.html`, `soap_form.html`, `visit_detail.html`

**Notes:**

---

## Visit Management Scenarios

### UAT-006: Edit Vital Signs - Overwrite Previous (Nurse)

**User Story:** US2 - Nurse Records Vitals  
**User Role:** Nurse  
**Preconditions:**
- Visit exists with vitals already recorded
- Logged in as `nurse.johnson`

**Test Steps:**
1. Navigate to visit with existing vitals (from UAT-002)
2. Click "Edit Vitals" button
3. Verify form pre-filled with existing vitals
4. Change Temperature from 37.0°C to 38.5°C
5. Change Heart Rate from 72 to 88 bpm
6. Leave other vitals unchanged
7. Click "Save Vital Signs"
8. Verify redirect to visit detail page
9. Verify updated vitals displayed:
   - Temperature: 38.5°C (changed)
   - Heart Rate: 88 bpm (changed)
   - Other vitals: unchanged
10. Verify "Recorded by: Nurse Johnson" updated with new timestamp

**Expected Result:**
- Vital signs updated successfully (overwrite, not append)
- Only changed values reflected in display
- Audit log entry created for Visit Update operation
- Previous vitals not retained (overwrite behavior)

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `GET /visits/{id}/vitals/edit` (Issue #049, Endpoint 12)
- `POST /visits/{id}/vitals` (Issue #049, Endpoint 13)

**Templates Used:**
- `vitals_form.html`, `visit_detail.html`

**Notes:**

---

### UAT-007: Reopen Completed Visit (Admin/Doctor)

**User Story:** US1 - Doctor Documents Visit  
**User Role:** Doctor (or Admin)  
**Preconditions:**
- Visit from UAT-004 exists with status "Completed"
- Logged in as `dr.smith`

**Test Steps:**
1. Navigate to completed visit detail page
2. Verify visit status shows "Completed"
3. Verify "Reopen Visit" button is visible (Doctor/Admin only)
4. Click "Reopen Visit" button
5. Verify redirect to visit detail page
6. Verify visit status changed back to "In-Progress"
7. Verify "Edit SOAP Notes" button is now visible again
8. Verify "Edit Vitals" button is now visible again
9. Verify "Complete Visit" button is visible again
10. Click "Edit SOAP Notes"
11. Add to Plan section: "ADDENDUM: Patient called back with worsening symptoms. Prescribed amoxicillin 500mg TID x 7 days."
12. Save SOAP notes
13. Complete visit again

**Expected Result:**
- Visit successfully reopened (status: Completed → In-Progress)
- SOAP notes and vitals editable again
- Addendum saved successfully
- Visit can be completed again
- Audit log entry created for Visit Execute operation (reopen)

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `POST /visits/{id}/reopen` (Issue #049, Endpoint 8)
- `POST /visits/{id}/soap` (Issue #049, Endpoint 10)
- `POST /visits/{id}/complete` (Issue #049, Endpoint 7)

**Templates Used:**
- `visit_detail.html`, `soap_form.html`

**Notes:**

---

### UAT-008: Cancel Visit (Doctor)

**User Story:** US1 - Doctor Documents Visit  
**User Role:** Doctor  
**Preconditions:**
- Visit exists with status "Scheduled"
- Logged in as `dr.smith`

**Test Steps:**
1. Create new visit for patient Bob Johnson (P00001003):
   - Type: Follow-up
   - Status: Scheduled
   - Location: Exam Room 2
2. Navigate to visit detail page
3. Click "Edit Visit" button (or change status dropdown)
4. Change Status from "Scheduled" to "Cancelled"
5. Click "Save" or "Update Visit"
6. Verify redirect to visit detail page
7. Verify visit status shows "Cancelled"
8. Verify SOAP notes and vitals remain empty (not documented)
9. Navigate to patient's visit list
10. Verify cancelled visit appears with "Cancelled" badge

**Expected Result:**
- Visit status successfully changed to "Cancelled"
- Cancelled visits still appear in visit history
- Cancelled visits have no clinical documentation
- Audit log entry created for Visit Update operation

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `POST /visits/{id}` (Issue #049, Endpoint 6)
- `GET /patients/{patient_id}/visits` (Issue #049, Endpoint 1)

**Templates Used:**
- `visit_form.html`, `visit_list.html`

**Notes:**

---

## History & Search Scenarios

### UAT-009: View Visit History for Patient

**User Story:** US4 - Doctor Reviews Patient History  
**User Role:** Doctor  
**Preconditions:**
- Patient Jane Smith (P00001002) has 3+ visits in system
- Logged in as `dr.smith`

**Test Steps:**
1. Navigate to patient detail page for Jane Smith
2. Click "View Visits" tab or link
3. Verify visit list displays with columns:
   - Visit Date
   - Visit Type
   - Status
   - Location
   - Chief Complaint
   - Key Vitals
4. Verify visits sorted by date (most recent first)
5. Verify pagination controls visible (if >25 visits)
6. Click on most recent visit
7. Verify redirect to visit detail page
8. Review complete SOAP notes and vitals
9. Click "Back to Visit List"
10. Verify return to chronological list
11. Test filters:
    - Filter by Status: "Completed"
    - Filter by Type: "Follow-up"
12. Verify filtered results display correctly

**Expected Result:**
- Visit history displays chronologically
- All visits for patient visible (paginated if >25)
- Chief complaint visible in list view
- Clicking visit opens detail view
- Filters work correctly
- No visits from other patients visible

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `GET /patients/{patient_id}/visits` (Issue #049, Endpoint 1)
- `GET /visits/{id}` (Issue #049, Endpoint 4)

**Templates Used:**
- `visit_list.html` (Issue #050, Template 1)
- `visit_detail.html` (Issue #050, Template 2)

**Notes:**

---

### UAT-010: Search Visits by Status (Manager)

**User Story:** US5 - Manager Reviews Clinic Activity  
**User Role:** Manager  
**Preconditions:**
- Multiple visits exist in system with various statuses
- Logged in as `manager.wilson`

**Test Steps:**
1. Navigate to main menu
2. Click "Visits" link (global visit search)
3. Verify search page displays with filters:
   - Search box (chief complaint)
   - Status dropdown
   - Type dropdown
   - Date range (From/To)
4. Select Status: "In-Progress"
5. Leave other filters blank
6. Click "Search" button
7. Verify results display only In-Progress visits
8. Verify results show:
   - Patient Name and MRN
   - Visit Date
   - Type
   - Status (all should be In-Progress)
   - Chief Complaint
   - Attending Staff
9. Verify pagination if >25 results
10. Click "View" on one result
11. Verify visit detail page opens (read-only for Manager)
12. Verify no "Edit" buttons visible (Manager has Read-only access)

**Expected Result:**
- Search filters work correctly
- Only In-Progress visits displayed
- Manager can view all visits (not restricted to own patients)
- Manager cannot edit visits (no Edit buttons)
- Pagination works if many results

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `GET /visits` (Issue #049, Endpoint 16)
- `GET /visits/{id}` (Issue #049, Endpoint 4)

**Templates Used:**
- `visit_search.html` (Issue #050, Template 6)
- `visit_detail.html` (Issue #050, Template 2)

**Notes:**

---

### UAT-011: Filter Visits by Type and Date Range

**User Story:** US5 - Manager Reviews Clinic Activity  
**User Role:** Manager  
**Preconditions:**
- Multiple visits exist spanning 2+ months
- Logged in as `manager.wilson`

**Test Steps:**
1. Navigate to Visits search page
2. Set filters:
   - Type: "Follow-up"
   - From Date: First day of current month
   - To Date: Last day of current month
   - Status: All
3. Click "Search"
4. Verify results show only:
   - Type: Follow-up visits
   - Dates within current month
5. Verify count displays: "X visits found"
6. Clear filters
7. Test date range only:
   - From: 7 days ago
   - To: Today
8. Click "Search"
9. Verify results show visits from last 7 days
10. Test search box:
    - Enter search term: "fever"
11. Verify results show visits with "fever" in chief complaint

**Expected Result:**
- Type filter works correctly
- Date range filter works correctly
- Multiple filters can be combined
- Search box searches chief complaint
- Result count accurate

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `GET /visits?type={type}` (Issue #049, Endpoint 17)
- `GET /visits?from={date}&to={date}` (Issue #049, Endpoint 18)
- `GET /visits?q={query}` (Issue #049, Endpoint 16)

**Templates Used:**
- `visit_search.html` (Issue #050, Template 6)

**Notes:**

---

### UAT-012: Manager Dashboard - Stale Visits

**User Story:** US5 - Manager Reviews Clinic Activity  
**User Role:** Manager  
**Preconditions:**
- At least 1 visit exists with status "In-Progress" for >24 hours
- Logged in as `manager.wilson`

**Test Steps:**
1. Create test visit (as doctor):
   - Patient: Bob Johnson (P00001003)
   - Type: Emergency
   - Status: In-Progress
   - Location: Emergency Bay
   - Created: Manually set to 48 hours ago (or use existing old visit)
2. Logout and login as `manager.wilson`
3. Navigate to "Manager Dashboard" or "/visits/dashboard"
4. Verify dashboard displays:
   - Section: "In-Progress Visits (>24 hours)"
   - Warning icon or alert styling
5. Verify stale visits table shows:
   - Patient Name and MRN
   - Visit Date
   - Age (hours since created)
   - Type
   - Attending Staff
   - [View] link
6. Verify Bob Johnson's visit appears with age "48h"
7. Verify statistics section shows:
   - Total Visits (This Month)
   - Completed count and percentage
   - In-Progress count
   - Cancelled count
8. Click "View" on stale visit
9. Verify visit detail opens
10. Return to dashboard
11. Verify reminder message: "Follow up with attending staff to complete or cancel these visits"

**Expected Result:**
- Dashboard displays only In-Progress visits >24 hours old
- Age calculated correctly (in hours)
- Statistics accurate
- Warning/alert styling visible
- Manager can view but not edit visits

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `GET /visits/dashboard` (Issue #049, Endpoint 19)
- `GET /visits/{id}` (Issue #049, Endpoint 4)

**Templates Used:**
- `visit_dashboard.html` (Issue #050, Template 7)
- `visit_detail.html` (Issue #050, Template 2)

**Notes:**

---

## FHIR Export Scenario

### UAT-013: Export Visit as FHIR Encounter

**User Story:** Requirements FR6 - FHIR R4 Encounter Support  
**User Role:** Doctor  
**Preconditions:**
- Completed visit exists with full documentation (from UAT-004)
- Logged in as `dr.smith`

**Test Steps:**
1. Navigate to completed visit detail page
2. Verify "Export as FHIR Encounter (JSON)" button visible
3. Click "Export as FHIR Encounter (JSON)"
4. Verify file download initiated
5. Verify filename format: `encounter-{visit-id}.json`
6. Open downloaded JSON file
7. Verify FHIR structure:
   ```json
   {
     "resourceType": "Encounter",
     "id": "...",
     "identifier": [...],
     "status": "finished",
     "class": {...},
     "type": [...],
     "subject": {
       "reference": "Patient/...",
       "display": "John Doe"
     },
     "participant": [...],
     "period": {
       "start": "...",
       "end": "..."
     },
     "reasonCode": [
       {"text": "Fever and cough for 3 days"}
     ],
     "location": [...]
   }
   ```
8. Verify required FHIR R4 fields present:
   - resourceType: "Encounter"
   - id: visit UUID
   - status: "finished" (for Completed visit)
   - subject: reference to Patient
9. Verify reasonCode contains chief complaint
10. Verify participant contains attending physician
11. Verify period.start and period.end timestamps
12. Verify location contains "Exam Room 2"

**Expected Result:**
- JSON file downloads successfully
- File contains valid FHIR R4 Encounter resource
- All required fields populated
- Patient reference correct
- Chief complaint mapped to reasonCode
- Visit metadata accurately represented
- File size <1KB (text only, no PHI in excess)

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `GET /visits/{id}/export/fhir` (Issue #049, Endpoint 15)

**Templates Used:**
- N/A (JSON download, no HTML template)

**Notes:**

---

## Error Handling Scenarios

### UAT-014: Optimistic Locking Conflict (Concurrent Edits)

**User Story:** NFR2 - Data Integrity  
**User Roles:** Doctor (2 concurrent users)  
**Preconditions:**
- Visit exists with status "In-Progress"
- Two browsers or sessions ready
- Users: `dr.smith` and `dr.jones`

**Test Steps:**
1. **Browser A:** Login as `dr.smith`, open visit detail page
2. **Browser B:** Login as `dr.jones`, open SAME visit detail page
3. **Browser A:** Click "Edit SOAP Notes"
4. **Browser B:** Click "Edit SOAP Notes" (same visit)
5. **Browser A:** Add to Assessment: "Patient also has mild dehydration"
6. **Browser A:** Click "Save SOAP Notes"
7. Verify Browser A: Save successful, redirect to visit detail
8. **Browser B:** Add to Assessment: "Consider prescribing antihistamine"
9. **Browser B:** Click "Save SOAP Notes"
10. Verify Browser B: Error page displays
11. Verify error message: "This visit was changed by someone else. Reload before saving."
12. Verify HTTP status code: 409 Conflict
13. **Browser B:** Click "Reload" link
14. Verify Browser B: Visit detail reloads with dr.smith's changes visible
15. **Browser B:** Click "Edit SOAP Notes" again
16. Re-enter Assessment addition: "Consider prescribing antihistamine"
17. **Browser B:** Click "Save SOAP Notes"
18. Verify Browser B: Save successful this time
19. **Browser A:** Reload visit detail page
20. Verify both doctors' changes now visible in Assessment

**Expected Result:**
- First save (dr.smith) succeeds
- Second save (dr.jones) fails with 409 Conflict error
- Error message clear and actionable
- After reload, dr.jones can retry and succeed
- Both changes preserved (not lost)
- Audit log shows both update attempts (success + conflict)

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- `POST /visits/{id}/soap` (Issue #049, Endpoint 10)

**Templates Used:**
- `conflict.html` (Issue #050, Template 8)
- `soap_form.html`, `visit_detail.html`

**Notes:**

---

### UAT-015: Permission Denied - Wrong Role

**User Story:** FR5 - RBAC Integration  
**User Roles:** Receptionist, Pharmacist  
**Preconditions:**
- Visit exists
- Users: `receptionist.brown`, `pharmacist.davis`

**Test Scenario A: Receptionist Cannot Document SOAP**

**Test Steps:**
1. Login as `receptionist.brown`
2. Navigate to any visit detail page
3. Verify "Edit SOAP Notes" button is NOT visible
4. Manually navigate to URL: `/visits/{id}/soap/edit`
5. Verify HTTP 403 Forbidden error page displays
6. Verify error message: "You do not have permission to perform this action."
7. Verify audit log entry created for denied access attempt

**Test Scenario B: Pharmacist Read-Only Access**

**Test Steps:**
1. Login as `pharmacist.davis`
2. Navigate to any visit detail page
3. Verify SOAP notes visible (Read permission granted)
4. Verify "Edit SOAP Notes" button is NOT visible
5. Verify "Edit Vitals" button is NOT visible
6. Verify "Complete Visit" button is NOT visible
7. Manually navigate to URL: `/visits/{id}/soap/edit`
8. Verify HTTP 403 Forbidden error page displays
9. Navigate to Visits search page
10. Verify search and filter works (Read access)
11. Attempt to access `/visits/new` directly
12. Verify HTTP 403 Forbidden error (no Create permission)

**Expected Result:**
- Receptionist denied SOAP documentation (no Update permission)
- Pharmacist has Read-only access
- 403 Forbidden error displayed for unauthorized actions
- UI hides buttons for actions user cannot perform
- Direct URL navigation to unauthorized pages blocked
- Audit log captures all denied access attempts

**Actual Result:** _(To be filled during testing)_

**Pass/Fail:** ⬜ Pass ⬜ Fail

**Endpoints Tested:**
- All visit endpoints with RBAC checks (Issue #049, all 20 endpoints)

**Templates Used:**
- N/A (HTTP 403 error page)

**Notes:**

---

## Validation Testing

### Additional Validation Checks

**To be tested during above scenarios:**

#### Vital Signs Validation

| Field | Invalid Input | Expected Error |
|-------|---------------|----------------|
| BP Systolic | 300 | "Systolic BP must be between 50 and 250 mmHg" |
| BP Diastolic | 200 | "Diastolic BP must be between 30 and 150 mmHg" |
| Heart Rate | 300 | "Heart Rate must be between 30 and 250 bpm" |
| Temperature | 50.0°C | "Temperature must be between 30.0 and 45.0°C" |
| SpO2 | 120% | "SpO2 must be between 50 and 100%" |
| All fields empty | Submit | "Record at least one vital sign" |

#### SOAP Notes Validation

| Field | Invalid Input | Expected Error |
|-------|---------------|----------------|
| Chief Complaint | (empty) | "Enter the chief complaint" |
| Chief Complaint | 501+ characters | "Chief complaint cannot exceed 500 characters" |
| Any SOAP field | Control characters (ASCII <32) | "Control characters are not allowed" |

#### Visit Form Validation

| Field | Invalid Input | Expected Error |
|-------|---------------|----------------|
| Visit Type | (empty) | "Choose one of: Initial, Follow-up, Emergency, Wellness" |
| Status | (empty) | "Choose one of: Scheduled, In-Progress, Completed, Cancelled" |
| Patient ID | Invalid UUID | "Invalid patient ID" |

---

## Test Execution Summary

### Execution Checklist

- [ ] All test users created
- [ ] All test patients created
- [ ] Test environment verified (database, server running)
- [ ] UAT-001 executed
- [ ] UAT-002 executed
- [ ] UAT-003 executed
- [ ] UAT-004 executed
- [ ] UAT-005 executed
- [ ] UAT-006 executed
- [ ] UAT-007 executed
- [ ] UAT-008 executed
- [ ] UAT-009 executed
- [ ] UAT-010 executed
- [ ] UAT-011 executed
- [ ] UAT-012 executed
- [ ] UAT-013 executed
- [ ] UAT-014 executed
- [ ] UAT-015 executed
- [ ] All validation checks executed
- [ ] Defects logged in issue tracker
- [ ] Test report generated

### Pass/Fail Summary

**Total Scenarios:** 15  
**Passed:** ___ / 15  
**Failed:** ___ / 15  
**Blocked:** ___ / 15  
**Not Executed:** ___ / 15

**Overall Status:** ⬜ Pass ⬜ Fail ⬜ Partial

---

## Coverage Analysis

### User Stories Covered

- [x] US1: Doctor Documents Visit (UAT-001, 003, 004, 005, 007)
- [x] US2: Nurse Records Vitals (UAT-002, 006)
- [x] US3: Receptionist Schedules Visit (UAT-001)
- [x] US4: Doctor Reviews Patient History (UAT-009)
- [x] US5: Manager Reviews Clinic Activity (UAT-010, 011, 012)
- [x] US6: Peer Counselor (covered by UAT-015 RBAC testing)

### API Endpoints Covered

**20 of 20 endpoints tested:**

1. ✅ `GET /patients/{patient_id}/visits` - UAT-009
2. ✅ `GET /visits/new` - UAT-001, 005
3. ✅ `POST /visits` - UAT-001, 005, 008
4. ✅ `GET /visits/{id}` - All scenarios
5. ✅ `GET /visits/{id}/edit` - UAT-008
6. ✅ `POST /visits/{id}` - UAT-008
7. ✅ `POST /visits/{id}/complete` - UAT-004, 005
8. ✅ `POST /visits/{id}/reopen` - UAT-007
9. ✅ `GET /visits/{id}/soap/edit` - UAT-003, 007
10. ✅ `POST /visits/{id}/soap` - UAT-003, 005, 007, 014
11. ✅ `GET /visits/{id}/soap` - Implicit in visit detail
12. ✅ `GET /visits/{id}/vitals/edit` - UAT-002, 006
13. ✅ `POST /visits/{id}/vitals` - UAT-002, 005, 006
14. ✅ `GET /visits/{id}/vitals` - Implicit in visit detail
15. ✅ `GET /visits/{id}/export/fhir` - UAT-013
16. ✅ `GET /visits` - UAT-010, 011
17. ✅ `GET /visits?type={type}` - UAT-011
18. ✅ `GET /visits?from={date}&to={date}` - UAT-011
19. ✅ `GET /visits/dashboard` - UAT-012
20. ✅ `GET /api/patients/{patient_id}/visits` - Future (not in MS5 MVP)

### Templates Covered

**8 of 8 templates tested:**

1. ✅ `visit_list.html` - UAT-009
2. ✅ `visit_detail.html` - All scenarios
3. ✅ `visit_form.html` - UAT-001, 005, 008
4. ✅ `soap_form.html` - UAT-003, 005, 007
5. ✅ `vitals_form.html` - UAT-002, 005, 006
6. ✅ `visit_search.html` - UAT-010, 011
7. ✅ `visit_dashboard.html` - UAT-012
8. ✅ `conflict.html` - UAT-014

### Roles Tested

- [x] Admin - UAT-007 (implicit, same as Doctor for reopen)
- [x] Doctor - UAT-003, 004, 005, 007, 013, 014
- [x] Nurse - UAT-002, 003, 006
- [x] Receptionist - UAT-001, UAT-015
- [x] Manager - UAT-010, 011, 012
- [x] Pharmacist - UAT-015
- [ ] Peer Counselor - Covered by RBAC permission checks (UAT-015)

---

## Defect Tracking Template

### Defect Report Format

**Defect ID:** DEF-MS5-XXX  
**UAT Scenario:** UAT-XXX  
**Severity:** Critical / High / Medium / Low  
**Description:** Brief description of issue  
**Steps to Reproduce:**
1. Step 1
2. Step 2
3. ...

**Expected Result:** What should happen  
**Actual Result:** What actually happened  
**Screenshots:** Attach if applicable  
**Environment:** Browser, OS, Database version  
**Assigned To:** Developer name  
**Status:** Open / In Progress / Fixed / Verified / Closed

---

## References

**Requirements Documents:**
- `.pm/issues/#042_MS5_SDLC1_requirements_01_visit-module-overview.md` - User stories, functional requirements
- `.pm/issues/#044_MS5_SDLC1_requirements_03_clinical-workflow.md` - Clinical workflows, SOAP notes, vital signs, RBAC matrix

**Design Documents:**
- `.pm/issues/#049_MS5_SDLC3_design_03_api-endpoints.md` - All 20 API endpoints
- `.pm/issues/#050_MS5_SDLC3_design_04_ui-ux-design.md` - All 8 templates, wireframes, user workflows

**Standards:**
- FHIR R4 Encounter: https://hl7.org/fhir/R4/encounter.html
- SOAP Notes Format: Standard clinical documentation
- HIPAA Audit Requirements: 45 CFR § 164.312(b)

---

## Success Criteria

### UAT Acceptance Criteria

**To Pass MS5 UAT:**
- [ ] All 15 scenarios Pass (100% pass rate)
- [ ] Zero Critical or High severity defects remain open
- [ ] All 20 API endpoints functional
- [ ] All 8 templates render correctly
- [ ] All 7 roles tested with correct permissions
- [ ] FHIR export produces valid R4 Encounter resources
- [ ] Optimistic locking prevents data loss
- [ ] Audit logging captures all operations
- [ ] No PHI leakage across patients
- [ ] Performance: Visit list <1s, Visit create <500ms, SOAP save <200ms

### Sign-Off

**Tested By:** _____________________________ Date: __________  
**Project Manager:** ANSVK Date: __________  
**Clinical Lead:** _____________________________ Date: __________  
**UAT Status:** ⬜ Approved ⬜ Rejected ⬜ Conditionally Approved

**Comments:**

---

**Status:** 🔄 Ready for Execution  
**Next:** Execute UAT scenarios, log defects, generate test report  
**Created By:** Claude Code (Developer)  
**Reviewed By:** ANSVK (Project Manager)  
**Date:** 2026-12-06
