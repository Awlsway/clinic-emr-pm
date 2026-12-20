# MS10 Detailed Test Scenarios Per Feature Module

**Issue:** #175  
**Date:** 2025-01-16  
**Status:** Complete  
**Related Documents:**
- Testing Scope Inventory (#168): D:\Native\.pm\deliverables\testing-scope-inventory.md
- Current Features Analysis (#171): D:\Native\.pm\deliverables\current-features-analysis.md
- Testing Strategy (#173): D:\Native\.pm\deliverables\testing-strategy.md

---

## Executive Summary

This document provides 100+ detailed, actionable test scenarios across 8 feature modules for MS10 Deep Testing & Quality Assurance. Each scenario is designed for execution by AI subagents through browser automation, with observable outcomes that validate backend behavior. Scenarios are prioritized by criticality (Critical/High/Medium/Low), include both happy path and error cases, and focus on integration testing, security boundaries, and end-to-end workflows.

**Test Scenario Distribution:**
- **Patient Management:** 15 scenarios (12 Critical, 3 High)
- **Visit/Encounter Management:** 12 scenarios (9 Critical, 3 High)
- **Vitals Form:** 10 scenarios (8 Critical, 2 High)
- **SOAP Notes:** 10 scenarios (8 Critical, 2 High)
- **User Management:** 10 scenarios (5 Critical, 5 High)
- **Authentication & Sessions:** 12 scenarios (10 Critical, 2 High)
- **Multi-Tenant Isolation:** 15 scenarios (15 Critical)
- **Error Recovery:** 8 scenarios (5 Critical, 3 High)
- **Integration Workflows:** 10 scenarios (8 Critical, 2 High)

**Total:** 102 detailed scenarios (80 Critical, 20 High, 2 Medium)

---

## Test Environment Setup

**Preconditions for All Test Scenarios:**
- EMR server running on `http://localhost:8080`
- PostgreSQL database running with all migrations applied (00001-00010)
- Browser cleared (cookies, localStorage, cache)
- Test data seeded (users, tenants, patients, visits)

**Test Users (All passwords: `Test123!`):**
- `testadmin` - Admin role, Tenant A
- `testdoctor` - Doctor role, Tenant A
- `testnurse` - Nurse role, Tenant A
- `testreceptionist` - Receptionist role, Tenant A
- `testmanager` - Manager role, Tenant A
- `testadmin2` - Admin role, Tenant B
- `testdoctor2` - Doctor role, Tenant B

**Test Tenants:**
- **Tenant A:** UUID: `<tenant_a_uuid>`, Name: "Clinic Alpha"
- **Tenant B:** UUID: `<tenant_b_uuid>`, Name: "Clinic Beta"

---

## 1. Patient Management Module (MS1)

### Scenario PM-001: Create New Patient (Happy Path)
**Priority:** Critical  
**Feature:** Patient Registration  
**Test Type:** Functional

**Preconditions:**
- User testadmin logged in (Admin role, Tenant A)
- On Patients page

**Test Steps:**
1. Click "New Patient" button
2. Fill patient form:
   - First Name: "John"
   - Last Name: "Doe"
   - Date of Birth: "1990-01-15"
   - Gender: "Male"
   - Phone: "555-0123"
   - Email: "john.doe@example.com"
3. Click "Save Patient" button
4. Observe success message
5. Verify patient appears in patient list
6. Click patient name "John Doe"
7. Verify patient details page displays all fields correctly

**Expected Results:**
- Success message "Patient created successfully" appears
- Patient "John Doe" appears in patient list
- Patient details match input data
- Patient has valid MRN (Medical Record Number) assigned
- tenant_id = Tenant A UUID (observable via context)

**Validation Criteria:**
- Patient visible in list within 2 seconds
- All 7 fields match input exactly
- MRN format: Alphanumeric, 8-10 characters
- No error messages displayed

---

### Scenario PM-002: Create Patient with Missing Required Field
**Priority:** Critical  
**Feature:** Patient Registration Validation  
**Test Type:** Error Handling

**Preconditions:**
- User testadmin logged in
- On New Patient form

**Test Steps:**
1. Fill patient form with partial data:
   - First Name: "Jane"
   - Last Name: "Smith"
   - Date of Birth: "1985-05-20"
   - Gender: "" (leave empty)
2. Click "Save Patient" button
3. Observe error message
4. Verify form NOT submitted
5. Fill Gender: "Female"
6. Click "Save Patient" button
7. Verify patient created successfully

**Expected Results:**
- Step 3: Error message "Gender is required" appears
- Form remains on screen with data preserved
- Step 7: Patient created successfully after correction

**Validation Criteria:**
- Error message appears within 1 second
- Form data not lost on error
- Patient NOT created in database (verify list unchanged)
- Recovery successful after correction

---

### Scenario PM-003: Search Patient by Name (Full Match)
**Priority:** Critical  
**Feature:** Patient Search  
**Test Type:** Functional

**Preconditions:**
- User testadmin logged in
- 10+ patients exist in Tenant A
- Patient "John Doe" exists (from PM-001)

**Test Steps:**
1. Navigate to Patients page
2. Enter "John Doe" in search box
3. Click "Search" button or press Enter
4. Observe search results
5. Verify only matching patients displayed
6. Count results

**Expected Results:**
- Search returns 1 result: "John Doe"
- Result displays: Name, DOB, Gender, MRN
- Other patients not visible in results
- Search completes within 2 seconds

**Validation Criteria:**
- Exact match found
- Zero false positives (no other patients shown)
- Result clickable to patient details

---

### Scenario PM-004: Search Patient by Partial Name
**Priority:** Critical  
**Feature:** Patient Search  
**Test Type:** Functional

**Preconditions:**
- Patients exist: "John Doe", "John Smith", "Jane Doe"
- User testadmin logged in

**Test Steps:**
1. Navigate to Patients page
2. Enter "John" in search box
3. Click "Search"
4. Observe results
5. Verify results include "John Doe" AND "John Smith"
6. Verify results do NOT include "Jane Doe"

**Expected Results:**
- 2 results: "John Doe", "John Smith"
- Partial name matching works (first name)
- Case-insensitive search
- Results sorted alphabetically by last name

**Validation Criteria:**
- All "John" first names returned
- Zero false negatives
- Zero false positives

---

### Scenario PM-005: Search Patient by MRN
**Priority:** Critical  
**Feature:** Patient Search  
**Test Type:** Functional

**Preconditions:**
- Patient "John Doe" exists with MRN "MRN12345"
- User testadmin logged in

**Test Steps:**
1. Navigate to Patients page
2. Enter "MRN12345" in search box
3. Click "Search"
4. Observe results
5. Verify only 1 result: "John Doe"

**Expected Results:**
- Exact MRN match returns 1 patient
- MRN search is unique (1 result only)
- Patient details accessible from result

**Validation Criteria:**
- MRN search returns correct patient
- Search completes within 1 second

---

### Scenario PM-006: Edit Patient Demographics
**Priority:** Critical  
**Feature:** Patient Profile Management  
**Test Type:** Functional

**Preconditions:**
- Patient "John Doe" exists
- User testdoctor logged in (Doctor role)

**Test Steps:**
1. Navigate to Patients page
2. Search for "John Doe"
3. Click patient name to open details
4. Click "Edit" button
5. Update Phone: "555-9999"
6. Update Email: "john.doe.new@example.com"
7. Click "Save Changes" button
8. Observe success message
9. Verify updated fields display correctly
10. Logout and login as testadmin
11. View same patient
12. Verify changes persisted

**Expected Results:**
- Phone updated to "555-9999"
- Email updated to "john.doe.new@example.com"
- Other fields unchanged
- Modification history updated (if tracked)
- Changes visible to all users in same tenant

**Validation Criteria:**
- Edits saved within 2 seconds
- Data persistence verified across sessions
- Audit log entry created (if audit enabled)

---

### Scenario PM-007: Delete Patient (Soft Delete)
**Priority:** High  
**Feature:** Patient Status Management  
**Test Type:** Functional

**Preconditions:**
- Patient "Test Patient Delete" exists
- User testadmin logged in (Admin role)

**Test Steps:**
1. Navigate to Patients page
2. Search for "Test Patient Delete"
3. Click patient name
4. Click "Deactivate" or "Delete" button
5. Confirm deletion in confirmation dialog
6. Observe success message
7. Return to patient list
8. Verify patient NOT in active list
9. Apply filter "Show Inactive" or "Show All"
10. Verify patient appears with status "Inactive"

**Expected Results:**
- Patient removed from active list
- Patient visible in inactive list
- Patient data preserved (soft delete)
- Status field updated to "Inactive"

**Validation Criteria:**
- Soft delete (not hard delete from database)
- Patient recoverable if needed
- Confirmation dialog prevents accidental delete

---

### Scenario PM-008: Concurrent Edit Protection
**Priority:** Medium  
**Feature:** Concurrent Edit Protection  
**Test Type:** Functional

**Preconditions:**
- Patient "John Doe" exists
- Two browser sessions (testadmin, testdoctor)

**Test Steps:**
1. **Session 1 (testadmin):** Open patient "John Doe" in edit mode
2. **Session 2 (testdoctor):** Open same patient "John Doe" in edit mode
3. **Session 1:** Update Phone: "555-1111", click "Save"
4. Observe Session 1 success message
5. **Session 2:** Update Phone: "555-2222", click "Save"
6. Observe Session 2 conflict warning or error

**Expected Results:**
- Session 1 save succeeds
- Session 2 receives conflict warning: "Patient has been modified by another user"
- Session 2 given options: Reload or Force Save
- Last-write-wins if Force Save chosen

**Validation Criteria:**
- Conflict detected and user notified
- Data integrity maintained
- User can recover from conflict

---

### Scenario PM-009: Filter Patients by Gender
**Priority:** High  
**Feature:** Patient Filtering  
**Test Type:** Functional

**Preconditions:**
- 10+ patients exist (mix of Male/Female)
- User testadmin logged in

**Test Steps:**
1. Navigate to Patients page
2. Apply filter: Gender = "Male"
3. Observe results
4. Verify only Male patients displayed
5. Apply filter: Gender = "Female"
6. Observe results
7. Verify only Female patients displayed
8. Clear filter
9. Verify all patients displayed

**Expected Results:**
- Filter correctly restricts results by gender
- Result count updates dynamically
- Filter state preserved on page refresh

**Validation Criteria:**
- Zero false positives/negatives
- Filter performance < 2 seconds

---

### Scenario PM-010: Patient Search with Special Characters
**Priority:** High  
**Feature:** Patient Search (Edge Case)  
**Test Type:** Security / Edge Case

**Preconditions:**
- Patient "O'Brien" exists (name with apostrophe)
- User testadmin logged in

**Test Steps:**
1. Navigate to Patients page
2. Enter "O'Brien" in search box
3. Click "Search"
4. Observe results
5. Verify patient "O'Brien" found
6. Enter SQL injection attempt: `' OR '1'='1`
7. Click "Search"
8. Verify NO results or safe error message

**Expected Results:**
- Apostrophe in name handled correctly (not SQL error)
- SQL injection attempt returns zero results (safe)
- No application error or crash

**Validation Criteria:**
- Special characters handled safely
- SQL injection prevented
- Application remains stable

---

### Scenario PM-011: Create Patient with 100-Character Name
**Priority:** High  
**Feature:** Patient Registration (Edge Case)  
**Test Type:** Boundary Testing

**Preconditions:**
- User testadmin logged in
- On New Patient form

**Test Steps:**
1. Fill patient form:
   - First Name: (100 characters: "A" × 100)
   - Last Name: (100 characters: "B" × 100)
   - Date of Birth: "1990-01-01"
   - Gender: "Male"
2. Click "Save Patient" button
3. Observe result (success or error)
4. If successful, verify patient created
5. If error, verify error message indicates max length

**Expected Results:**
- If field limit = 100 chars: Success
- If field limit < 100 chars: Error message "Name exceeds maximum length"
- Application does NOT crash

**Validation Criteria:**
- Field validation enforced
- Clear error message if limit exceeded
- Data truncation NOT silent

---

### Scenario PM-012: Empty Search Behavior
**Priority:** Critical  
**Feature:** Patient Search (Edge Case)  
**Test Type:** Functional

**Preconditions:**
- 20+ patients exist in Tenant A
- User testadmin logged in

**Test Steps:**
1. Navigate to Patients page
2. Leave search box empty
3. Click "Search" button
4. Observe results

**Expected Results:**
- Option A: All patients displayed (default behavior)
- Option B: Message "Please enter search criteria"
- Consistent behavior (not random)

**Validation Criteria:**
- No application error
- Behavior documented and consistent
- Performance acceptable if returning all patients

---

### Scenario PM-013: FHIR R4 Export Validation
**Priority:** High  
**Feature:** FHIR R4 Export  
**Test Type:** Functional

**Preconditions:**
- Patient "John Doe" exists with complete data
- User testdoctor logged in

**Test Steps:**
1. Navigate to patient "John Doe" details page
2. Click "Export FHIR" or "Export JSON" button
3. Observe JSON download or display
4. Verify JSON structure matches FHIR R4 Patient resource
5. Check required fields present:
   - resourceType: "Patient"
   - id: patient UUID
   - name: [{ given: ["John"], family: "Doe" }]
   - gender: "male"
   - birthDate: "1990-01-15"

**Expected Results:**
- Valid FHIR R4 JSON generated
- All patient data included
- JSON parseable and valid

**Validation Criteria:**
- JSON validates against FHIR R4 schema
- Zero validation errors
- Export completes within 3 seconds

---

### Scenario PM-014: Patient Multi-Space Search (Regression Test)
**Priority:** Critical  
**Feature:** Patient Search (Bug Fix Verification)  
**Test Type:** Regression

**Preconditions:**
- Patient "John Doe" exists
- User testadmin logged in
- **Regression for Bug #7 (fixed)**

**Test Steps:**
1. Navigate to Patients page
2. Enter "John    Doe" (multiple spaces between words) in search box
3. Click "Search"
4. Observe results
5. Verify patient "John Doe" found

**Expected Results:**
- Multiple spaces normalized to single space
- Search returns "John Doe" correctly
- Zero false negatives

**Validation Criteria:**
- Bug #7 fix verified
- Multiple spaces handled gracefully

---

### Scenario PM-015: Filter State Preservation (Regression Test)
**Priority:** Critical  
**Feature:** Patient Filtering (Bug Fix Verification)  
**Test Type:** Regression

**Preconditions:**
- 10+ patients exist
- User testadmin logged in
- **Regression for Bug #9 (fixed)**

**Test Steps:**
1. Navigate to Patients page
2. Apply filter: Gender = "Male"
3. Verify only Male patients displayed
4. Click patient "John Doe" to view details
5. Click browser "Back" button to return to list
6. Verify filter still applied (Gender = "Male")
7. Verify results still filtered

**Expected Results:**
- Filter state preserved after navigation
- Results remain filtered after back button
- Filter UI shows "Male" selected

**Validation Criteria:**
- Bug #9 fix verified
- Filter state persistence working

---

## 2. Visit/Encounter Management Module (MS5)

### Scenario VM-001: Create New Visit for Patient
**Priority:** Critical  
**Feature:** Visit Registration  
**Test Type:** Functional

**Preconditions:**
- Patient "John Doe" exists
- User testreceptionist logged in (Receptionist role)

**Test Steps:**
1. Navigate to patient "John Doe" details page
2. Click "New Visit" button
3. Fill visit form:
   - Visit Type: "Initial Consultation"
   - Visit Date: Today's date
   - Visit Time: Current time
   - Chief Complaint: "Headache"
4. Click "Save Visit" button
5. Observe success message
6. Verify visit appears in patient's visit history
7. Verify visit status = "Scheduled"

**Expected Results:**
- Visit created successfully
- Visit linked to patient "John Doe"
- Visit status = "Scheduled" (default)
- Visit visible in patient's visit list

**Validation Criteria:**
- Visit-patient relationship established
- Visit has valid UUID
- tenant_id = Tenant A

---

### Scenario VM-002: Check In Patient (Status Transition)
**Priority:** Critical  
**Feature:** Visit Status Management  
**Test Type:** Functional

**Preconditions:**
- Visit exists with status "Scheduled" for patient "John Doe"
- User testreceptionist logged in

**Test Steps:**
1. Navigate to Visits page or patient "John Doe" details
2. Find visit with status "Scheduled"
3. Click "Check In" button or change status to "In Progress"
4. Observe success message
5. Verify visit status changed to "In Progress"
6. Verify status timestamp updated

**Expected Results:**
- Status transition: Scheduled → In Progress
- Success message appears
- Visit status badge updates visually (color change)
- Timestamp recorded for status change

**Validation Criteria:**
- Status change persists
- Audit log entry created (if enabled)
- Only valid transitions allowed

---

### Scenario VM-003: Complete Visit (Final Status)
**Priority:** Critical  
**Feature:** Visit Status Management  
**Test Type:** Functional

**Preconditions:**
- Visit exists with status "In Progress" for patient "John Doe"
- Vitals recorded for visit
- SOAP notes documented for visit
- User testdoctor logged in (Doctor role)

**Test Steps:**
1. Navigate to visit details page
2. Verify vitals present
3. Verify SOAP notes present
4. Click "Complete Visit" button
5. Observe success message
6. Verify visit status changed to "Completed"
7. Verify visit no longer editable (read-only)

**Expected Results:**
- Status transition: In Progress → Completed
- Visit locked (read-only mode)
- Completion timestamp recorded
- Visit visible in completed visits list

**Validation Criteria:**
- Visit cannot be edited after completion
- Status is final (cannot revert without "Reopen" action)
- All required data present before completion

---

### Scenario VM-004: Cancel Visit
**Priority:** High  
**Feature:** Visit Status Management  
**Test Type:** Functional

**Preconditions:**
- Visit exists with status "Scheduled"
- User testreceptionist logged in

**Test Steps:**
1. Navigate to visit details
2. Click "Cancel Visit" button
3. Enter cancellation reason: "Patient no-show"
4. Click "Confirm Cancellation"
5. Observe success message
6. Verify visit status = "Cancelled"
7. Verify cancellation reason recorded

**Expected Results:**
- Status changed to "Cancelled"
- Cancellation reason stored
- Visit remains in history (not deleted)
- Visit not counted in active visit stats

**Validation Criteria:**
- Cancellation reason required
- Cancelled visits filterable
- Soft cancellation (data preserved)

---

### Scenario VM-005: Reopen Completed Visit
**Priority:** High  
**Feature:** Visit Reopening  
**Test Type:** Functional

**Preconditions:**
- Visit exists with status "Completed"
- User testdoctor logged in (Doctor role)

**Test Steps:**
1. Navigate to completed visit details
2. Click "Reopen Visit" button
3. Observe confirmation dialog
4. Click "Confirm Reopen"
5. Observe success message
6. Verify visit status changed to "In Progress"
7. Verify visit now editable

**Expected Results:**
- Status transition: Completed → In Progress
- Visit unlocked for editing
- Reopening action audited
- Previous completion timestamp preserved

**Validation Criteria:**
- Only authorized roles can reopen (Doctor, Admin)
- Reopening logged in audit trail
- Data integrity maintained

---

### Scenario VM-006: View Visit List (All Visits)
**Priority:** Critical  
**Feature:** Visit List & Filtering  
**Test Type:** Functional

**Preconditions:**
- 10+ visits exist for multiple patients in Tenant A
- User testdoctor logged in

**Test Steps:**
1. Navigate to Visits page
2. Observe all visits listed
3. Verify columns: Patient Name, Visit Date, Status, Visit Type
4. Verify visits sorted by date (newest first)
5. Apply filter: Status = "In Progress"
6. Verify only In Progress visits displayed
7. Clear filter
8. Verify all visits displayed again

**Expected Results:**
- All Tenant A visits visible
- Filtering works correctly
- Pagination if > 20 visits
- Performance < 3 seconds

**Validation Criteria:**
- Only Tenant A visits visible (tenant isolation)
- Accurate visit count
- Clickable rows to visit details

---

### Scenario VM-007: Filter Visits by Date Range
**Priority:** High  
**Feature:** Visit Filtering  
**Test Type:** Functional

**Preconditions:**
- Visits exist spanning last 30 days
- User testmanager logged in

**Test Steps:**
1. Navigate to Visits page
2. Apply date range filter: Last 7 days
3. Observe filtered results
4. Verify only visits from last 7 days displayed
5. Apply date range filter: Custom (specific start/end date)
6. Verify only visits in custom range displayed

**Expected Results:**
- Date range filtering accurate
- Result count updates dynamically
- Date range selection intuitive (calendar picker)

**Validation Criteria:**
- Zero visits outside date range
- Timezone handling correct
- Performance < 2 seconds

---

### Scenario VM-008: Search Visits by Patient Name
**Priority:** Critical  
**Feature:** Visit Search  
**Test Type:** Functional

**Preconditions:**
- Visits exist for patient "John Doe"
- User testdoctor logged in

**Test Steps:**
1. Navigate to Visits page
2. Enter "John Doe" in search box
3. Click "Search"
4. Observe results
5. Verify only visits for patient "John Doe" displayed
6. Verify other patients' visits NOT displayed

**Expected Results:**
- Search returns visits for "John Doe" only
- Visit count accurate
- Results include visit details (date, status, type)

**Validation Criteria:**
- Zero false positives
- Partial name matching works
- Case-insensitive search

---

### Scenario VM-009: Create Visit Without Patient (Error)
**Priority:** Critical  
**Feature:** Visit Validation  
**Test Type:** Error Handling

**Preconditions:**
- User testreceptionist logged in
- On New Visit form (if accessible without patient context)

**Test Steps:**
1. Attempt to access New Visit form without selecting patient
2. If form accessible, fill visit details
3. Attempt to save visit without patient selected
4. Observe error message

**Expected Results:**
- Error: "Patient is required" or similar
- Visit NOT created
- Form validation prevents submission

**Validation Criteria:**
- Referential integrity enforced
- Clear error message
- Visit-patient relationship required

---

### Scenario VM-010: FHIR R4 Encounter Export
**Priority:** High  
**Feature:** FHIR R4 Encounter Export  
**Test Type:** Functional

**Preconditions:**
- Completed visit exists for patient "John Doe"
- User testdoctor logged in

**Test Steps:**
1. Navigate to completed visit details
2. Click "Export FHIR" or "Export Encounter" button
3. Observe JSON download or display
4. Verify JSON structure matches FHIR R4 Encounter resource
5. Check required fields:
   - resourceType: "Encounter"
   - status: "finished"
   - class: { code: "AMB" }
   - subject: { reference: "Patient/<patient_id>" }

**Expected Results:**
- Valid FHIR R4 Encounter JSON
- Status mapping correct (Completed → finished)
- Patient reference included

**Validation Criteria:**
- JSON validates against FHIR R4 schema
- Export completes within 3 seconds

---

### Scenario VM-011: Multi-Role Visit Workflow
**Priority:** Critical  
**Feature:** Clinical Workflow Integration  
**Test Type:** Integration

**Preconditions:**
- Patient "John Doe" exists
- Visit created by testreceptionist with status "Scheduled"

**Test Steps:**
1. **Receptionist:** Create visit, status = "Scheduled"
2. Logout
3. **Nurse (testnurse):** Login, check in patient (status → "In Progress")
4. Record vitals (see Vitals scenarios)
5. Logout
6. **Doctor (testdoctor):** Login, review vitals
7. Document SOAP notes (see SOAP scenarios)
8. Complete visit (status → "Completed")
9. Logout
10. **Manager (testmanager):** Login, view visit audit trail

**Expected Results:**
- Each role can perform their workflow steps
- Status transitions correctly through workflow
- All data persists across role changes
- Audit trail captures all actions

**Validation Criteria:**
- Role-based workflow validated
- RBAC permissions enforced
- Data integrity maintained

---

### Scenario VM-012: Template Field Consistency Validation
**Priority:** Critical  
**Feature:** Visit Forms (Regression)  
**Test Type:** Regression / Code Validation

**Context:** Recent fix (commit de372e5) corrected `.Input` → `.VitalsInput` / `.SOAPInput`

**Test Steps:**
1. Navigate to Visit Details page
2. Verify Vitals section displays correctly
3. Verify SOAP Notes section displays correctly
4. Click "Edit Vitals" (if available)
5. Verify form fields render correctly
6. Click "Edit SOAP Notes" (if available)
7. Verify form fields render correctly
8. Submit forms
9. Verify data saves correctly

**Expected Results:**
- All visit form templates render without errors
- Field references correct (`.VitalsInput`, `.SOAPInput`)
- No template parsing errors in browser console
- Forms submit successfully

**Validation Criteria:**
- Template field fix verified (commit de372e5)
- Zero template errors
- Forms functional end-to-end

---

## 3. Vitals Form Module (MS5)

### Scenario VF-001: Record Complete Vitals (Happy Path)
**Priority:** Critical  
**Feature:** Vital Signs Recording  
**Test Type:** Functional

**Preconditions:**
- Visit exists with status "In Progress" for patient "John Doe"
- User testnurse logged in (Nurse role)

**Test Steps:**
1. Navigate to visit details page
2. Click "Record Vitals" button
3. Fill vitals form:
   - Blood Pressure (Systolic): "120"
   - Blood Pressure (Diastolic): "80"
   - Heart Rate: "72"
   - Respiratory Rate: "16"
   - Temperature: "98.6"
   - SpO2: "98"
   - Weight: "150" (lbs)
   - Height: "68" (inches)
4. Click "Save Vitals" button
5. Observe success message
6. Verify vitals display in visit details
7. Verify BMI auto-calculated: 22.8

**Expected Results:**
- All vitals saved correctly
- BMI calculated: 150 lbs / (68 in)² × 703 = 22.8
- Vitals visible in visit summary
- Normal range indicators shown (green for normal values)

**Validation Criteria:**
- All 8 vital signs saved
- BMI calculation accurate (formula validated)
- Data persists on page refresh

---

### Scenario VF-002: Record Vitals with Missing Optional Field
**Priority:** Critical  
**Feature:** Vital Signs Validation  
**Test Type:** Functional

**Preconditions:**
- Visit exists, User testnurse logged in

**Test Steps:**
1. Navigate to Record Vitals form
2. Fill required vitals:
   - Blood Pressure: "120/80"
   - Heart Rate: "72"
   - Temperature: "98.6"
3. Leave optional fields blank (SpO2, Weight, Height)
4. Click "Save Vitals" button
5. Observe result

**Expected Results:**
- Vitals saved successfully (optional fields allowed blank)
- BMI NOT calculated (requires Weight + Height)
- Partial vitals acceptable

**Validation Criteria:**
- Form accepts partial data
- Required fields enforced (BP, HR, Temp)
- Optional fields truly optional

---

### Scenario VF-003: Record Abnormal Vitals (Out of Range)
**Priority:** Critical  
**Feature:** Vital Signs Validation  
**Test Type:** Functional

**Preconditions:**
- Visit exists, User testnurse logged in

**Test Steps:**
1. Navigate to Record Vitals form
2. Fill vitals with abnormal values:
   - Blood Pressure: "180/110" (high)
   - Heart Rate: "120" (high)
   - Temperature: "103.5" (fever)
   - SpO2: "88" (low)
3. Click "Save Vitals" button
4. Observe warnings or alerts (if implemented)
5. Verify vitals saved
6. Verify abnormal indicators (red highlight or warning icon)

**Expected Results:**
- Vitals saved (even if abnormal)
- Warning shown: "Some vitals outside normal range"
- Visual indicators for abnormal values (red text/icon)
- Clinician alerted to abnormal values

**Validation Criteria:**
- Abnormal vitals accepted (not blocked)
- Visual warnings present
- Data integrity maintained

---

### Scenario VF-004: Edit Vitals After Save
**Priority:** Critical  
**Feature:** Vital Signs Management  
**Test Type:** Functional

**Preconditions:**
- Vitals recorded for visit
- User testnurse logged in

**Test Steps:**
1. Navigate to visit with recorded vitals
2. Click "Edit Vitals" button
3. Update Heart Rate: "72" → "75"
4. Update Temperature: "98.6" → "99.1"
5. Click "Save Changes" button
6. Observe success message
7. Verify updated values displayed
8. Verify BMI recalculated (if Weight/Height changed)

**Expected Results:**
- Vitals updated successfully
- Changes persist
- Modification timestamp updated
- Previous values preserved in history (if versioning enabled)

**Validation Criteria:**
- Edit allowed before visit completion
- Edit blocked after visit completion (unless reopened)
- Audit trail updated

---

### Scenario VF-005: Cancel Vitals Entry
**Priority:** High  
**Feature:** Vitals Form Workflow  
**Test Type:** Functional

**Preconditions:**
- Visit exists, User testnurse logged in
- On Record Vitals form

**Test Steps:**
1. Fill vitals form partially:
   - Blood Pressure: "120/80"
   - Heart Rate: "72"
2. Click "Cancel" button
3. Observe confirmation dialog (if present)
4. Click "Confirm Cancel"
5. Return to visit details page
6. Verify vitals NOT saved

**Expected Results:**
- Vitals NOT saved to database
- User returned to visit details
- No partial data persisted
- Confirmation dialog prevents accidental cancel

**Validation Criteria:**
- Cancel action safe (no data loss risk)
- Form data discarded correctly

---

### Scenario VF-006: BMI Auto-Calculation Validation
**Priority:** Critical  
**Feature:** BMI Calculation  
**Test Type:** Functional

**Preconditions:**
- Visit exists, User testnurse logged in

**Test Steps:**
1. Navigate to Record Vitals form
2. Enter Weight: "180" lbs
3. Enter Height: "72" inches (6 feet)
4. Observe BMI field auto-populate
5. Verify BMI = 24.4 (180 / (72²) × 703)
6. Update Weight: "200" lbs
7. Observe BMI update to 27.1
8. Update Height: "70" inches
9. Observe BMI update to 28.7

**Expected Results:**
- BMI calculated automatically on weight/height entry
- BMI updates dynamically on field change
- Formula: (Weight in lbs / (Height in inches)²) × 703
- BMI rounded to 1 decimal place

**Validation Criteria:**
- BMI calculation accurate (verified with external calculator)
- Dynamic update works (no page refresh needed)
- BMI category shown (Underweight/Normal/Overweight/Obese)

---

### Scenario VF-007: Record Vitals with Invalid Data Type
**Priority:** Critical  
**Feature:** Vitals Validation  
**Test Type:** Error Handling

**Preconditions:**
- Visit exists, User testnurse logged in

**Test Steps:**
1. Navigate to Record Vitals form
2. Enter invalid data:
   - Blood Pressure (Systolic): "abc" (non-numeric)
   - Heart Rate: "72"
   - Temperature: "98.6"
3. Click "Save Vitals" button
4. Observe error message

**Expected Results:**
- Error: "Blood Pressure must be a number"
- Form NOT submitted
- Input field highlighted in red
- Other valid fields preserved

**Validation Criteria:**
- Type validation enforced (numeric only)
- Clear error message
- User can correct and resubmit

---

### Scenario VF-008: Record Vitals with Extreme Values
**Priority:** High  
**Feature:** Vitals Validation (Edge Case)  
**Test Type:** Boundary Testing

**Preconditions:**
- Visit exists, User testnurse logged in

**Test Steps:**
1. Navigate to Record Vitals form
2. Enter extreme values:
   - Blood Pressure (Systolic): "300" (unrealistic high)
   - Heart Rate: "10" (unrealistic low)
   - Temperature: "70" (hypothermia)
3. Click "Save Vitals" button
4. Observe warnings or errors

**Expected Results:**
- Option A: Vitals saved with warning "Values outside expected range"
- Option B: Validation error "Please verify values"
- Clinician prompted to confirm extreme values

**Validation Criteria:**
- System does not silently accept impossible values
- Warning or confirmation required
- Data integrity check in place

---

### Scenario VF-009: View Vitals History (Trends)
**Priority:** High  
**Feature:** Vitals History  
**Test Type:** Functional

**Preconditions:**
- Patient "John Doe" has 3+ visits with vitals recorded
- User testdoctor logged in

**Test Steps:**
1. Navigate to patient "John Doe" details
2. Click "Vitals History" or "Trends" tab
3. Observe vitals over time
4. Verify display: Date, BP, HR, Temp, Weight in table or chart
5. Verify most recent vitals at top

**Expected Results:**
- All historical vitals displayed
- Data sortable by date
- Trends visible (chart or graph if implemented)
- Easy comparison across visits

**Validation Criteria:**
- Accurate historical data
- Performance < 3 seconds for 10+ visits
- Data visualization clear (if charts present)

---

### Scenario VF-010: Template Field Reference Validation (Vitals)
**Priority:** Critical  
**Feature:** Template Consistency (Regression)  
**Test Type:** Regression

**Context:** Verify fix for commit de372e5 (`.Input` → `.VitalsInput`)

**Test Steps:**
1. Navigate to Record Vitals form
2. Inspect page source (browser DevTools)
3. Verify template references `.VitalsInput` (not `.Input`)
4. Fill vitals form completely
5. Click "Save Vitals"
6. Verify data submits correctly
7. Check browser console for JavaScript errors
8. Verify zero template errors

**Expected Results:**
- Template references `.VitalsInput` correctly
- Form renders without errors
- Data submission works
- Zero console errors

**Validation Criteria:**
- Template field fix verified (commit de372e5)
- Regression prevented

---

## 4. SOAP Notes Module (MS5)

### Scenario SN-001: Document Complete SOAP Notes (Happy Path)
**Priority:** Critical  
**Feature:** SOAP Notes Documentation  
**Test Type:** Functional

**Preconditions:**
- Visit exists with status "In Progress", vitals recorded
- User testdoctor logged in (Doctor role)

**Test Steps:**
1. Navigate to visit details page
2. Click "Document SOAP Notes" button
3. Fill all SOAP sections:
   - **Subjective:**
     - Chief Complaint: "Severe headache for 3 days"
     - History of Present Illness: "Patient reports throbbing pain..."
     - Review of Systems: "No fever, no vision changes"
   - **Objective:**
     - Clinical Findings: "Patient alert, oriented x3. Vitals stable."
     - Physical Exam: "HEENT: Normocephalic, no tenderness"
   - **Assessment:**
     - Diagnosis: "Tension headache (ICD-10: G44.209)"
     - Clinical Impression: "Likely stress-related"
   - **Plan:**
     - Treatment Plan: "Ibuprofen 400mg TID x 7 days"
     - Follow-up: "Return in 2 weeks if no improvement"
4. Click "Save SOAP Notes" button
5. Observe success message
6. Verify SOAP notes display in visit summary

**Expected Results:**
- All 4 SOAP sections saved correctly
- SOAP notes visible in visit details
- Notes associated with correct visit
- Timestamp recorded

**Validation Criteria:**
- All sections preserved exactly as entered
- Data persists across sessions
- Notes readable by all authorized users in tenant

---

### Scenario SN-002: Document Partial SOAP Notes
**Priority:** Critical  
**Feature:** SOAP Notes Validation  
**Test Type:** Functional

**Preconditions:**
- Visit exists, User testdoctor logged in

**Test Steps:**
1. Navigate to Document SOAP Notes form
2. Fill only Subjective and Objective sections
3. Leave Assessment and Plan blank
4. Click "Save SOAP Notes" button
5. Observe result (success or validation error)

**Expected Results:**
- Option A: Partial SOAP saved with warning "Assessment and Plan incomplete"
- Option B: Validation error "All sections required"
- Behavior documented in requirements

**Validation Criteria:**
- Required fields enforced (if any)
- Partial documentation allowed or blocked consistently
- Clear messaging to user

---

### Scenario SN-003: Edit SOAP Notes After Save
**Priority:** Critical  
**Feature:** SOAP Notes Management  
**Test Type:** Functional

**Preconditions:**
- SOAP notes documented for visit
- User testdoctor logged in

**Test Steps:**
1. Navigate to visit with SOAP notes
2. Click "Edit SOAP Notes" button
3. Update Plan section: Add "Recommend physical therapy"
4. Click "Save Changes" button
5. Observe success message
6. Verify updated Plan displayed
7. Verify other sections unchanged

**Expected Results:**
- SOAP notes updated successfully
- Changes persist
- Modification timestamp updated
- Audit trail records edit (if enabled)

**Validation Criteria:**
- Edit allowed before visit completion
- Edit blocked after visit completion (unless reopened)
- Previous versions preserved (if versioning enabled)

---

### Scenario SN-004: Cancel SOAP Notes Entry
**Priority:** High  
**Feature:** SOAP Notes Workflow  
**Test Type:** Functional

**Preconditions:**
- Visit exists, User testdoctor logged in
- On Document SOAP Notes form

**Test Steps:**
1. Fill SOAP notes partially (Subjective section only)
2. Click "Cancel" button
3. Observe confirmation dialog
4. Click "Confirm Cancel"
5. Return to visit details
6. Verify SOAP notes NOT saved

**Expected Results:**
- SOAP notes NOT saved
- User returned to visit details
- No partial data persisted
- Confirmation prevents accidental data loss

**Validation Criteria:**
- Cancel action safe
- Form data discarded
- No database entries created

---

### Scenario SN-005: SOAP Notes with Special Characters and Formatting
**Priority:** High  
**Feature:** SOAP Notes Data Handling  
**Test Type:** Functional

**Preconditions:**
- Visit exists, User testdoctor logged in

**Test Steps:**
1. Navigate to Document SOAP Notes form
2. Fill Subjective section with special characters:
   - "Patient reports 'sharp' pain (8/10 severity). States: \"It's unbearable!\""
3. Include newlines and formatting
4. Click "Save SOAP Notes" button
5. Verify SOAP notes saved
6. View SOAP notes
7. Verify special characters preserved

**Expected Results:**
- Quotes, apostrophes, parentheses preserved
- Newlines preserved (or converted to <br> in HTML)
- Text formatting maintained
- No HTML injection if user enters `<script>` tags

**Validation Criteria:**
- Special characters handled safely
- XSS prevention (HTML escaped)
- Formatting preserved for readability

---

### Scenario SN-006: SOAP Notes with 10,000 Characters
**Priority:** High  
**Feature:** SOAP Notes (Edge Case)  
**Test Type:** Boundary Testing

**Preconditions:**
- Visit exists, User testdoctor logged in

**Test Steps:**
1. Navigate to Document SOAP Notes form
2. Fill Subjective section with very long text (10,000 characters)
3. Click "Save SOAP Notes" button
4. Observe result

**Expected Results:**
- Option A: SOAP notes saved successfully (field supports large text)
- Option B: Validation error "Text exceeds maximum length"
- No application crash

**Validation Criteria:**
- Field length limit enforced (if any)
- Clear error message if limit exceeded
- Application remains stable

---

### Scenario SN-007: View SOAP Notes Read-Only (Completed Visit)
**Priority:** Critical  
**Feature:** SOAP Notes Access Control  
**Test Type:** Functional

**Preconditions:**
- Visit completed with SOAP notes documented
- User testnurse logged in (Nurse role)

**Test Steps:**
1. Navigate to completed visit details
2. View SOAP notes
3. Verify SOAP notes displayed
4. Verify "Edit" button NOT present (Nurse lacks edit permission)
5. Logout
6. Login as testdoctor (Doctor role)
7. Navigate to same visit
8. Verify "Edit" button present (if visit reopened)

**Expected Results:**
- Nurse can READ SOAP notes
- Nurse cannot EDIT SOAP notes (RBAC enforced)
- Doctor can READ and EDIT (if visit reopened)
- Completed visits locked by default

**Validation Criteria:**
- RBAC permissions enforced
- Role-based UI rendering (hide edit button for unauthorized)
- Backend enforcement (even if UI bypassed)

---

### Scenario SN-008: SOAP Notes XSS Prevention
**Priority:** Critical  
**Feature:** SOAP Notes Security  
**Test Type:** Security

**Preconditions:**
- Visit exists, User testdoctor logged in

**Test Steps:**
1. Navigate to Document SOAP Notes form
2. Fill Subjective section with XSS attempt:
   - `<script>alert('XSS')</script>`
3. Click "Save SOAP Notes" button
4. Verify SOAP notes saved
5. View SOAP notes
6. Verify script NOT executed (text escaped or sanitized)
7. Verify text displayed as plain text: `<script>alert('XSS')</script>`

**Expected Results:**
- Script NOT executed in browser
- Text displayed as plain string (HTML escaped)
- No JavaScript alert appears
- Application remains secure

**Validation Criteria:**
- XSS vulnerability prevented
- HTML escaping enforced
- Output encoding correct

---

### Scenario SN-009: SOAP Notes SQL Injection Prevention
**Priority:** Critical  
**Feature:** SOAP Notes Security  
**Test Type:** Security

**Preconditions:**
- Visit exists, User testdoctor logged in

**Test Steps:**
1. Navigate to Document SOAP Notes form
2. Fill Subjective section with SQL injection attempt:
   - `' OR '1'='1'; DROP TABLE patients; --`
3. Click "Save SOAP Notes" button
4. Verify SOAP notes saved OR error message
5. Verify no database error
6. Verify patients table intact (search patients)

**Expected Results:**
- Text saved as literal string (not executed as SQL)
- No database error
- Patients table unaffected
- Application remains stable

**Validation Criteria:**
- SQL injection prevented
- Parameterized queries used (backend verification)
- Input sanitization effective

---

### Scenario SN-010: Template Field Reference Validation (SOAP)
**Priority:** Critical  
**Feature:** Template Consistency (Regression)  
**Test Type:** Regression

**Context:** Verify fix for commit de372e5 (`.Input` → `.SOAPInput`)

**Test Steps:**
1. Navigate to Document SOAP Notes form
2. Inspect page source (browser DevTools)
3. Verify template references `.SOAPInput` (not `.Input`)
4. Fill all SOAP sections
5. Click "Save SOAP Notes"
6. Verify data submits correctly
7. Check browser console for JavaScript errors
8. Verify zero template errors

**Expected Results:**
- Template references `.SOAPInput` correctly
- Form renders without errors
- Data submission works
- Zero console errors

**Validation Criteria:**
- Template field fix verified (commit de372e5)
- Regression prevented

---

## 5. User Management Module (MS2, MS3)

### Scenario UM-001: Create New User (Happy Path)
**Priority:** Critical  
**Feature:** User CRUD Operations  
**Test Type:** Functional

**Preconditions:**
- User testadmin logged in (Admin role)
- On User Management page

**Test Steps:**
1. Click "New User" button
2. Fill user form:
   - Username: "testuser1"
   - Password: "Test123!"
   - Confirm Password: "Test123!"
   - Email: "testuser1@example.com"
   - Full Name: "Test User One"
   - Role: "Nurse"
   - Tenant: "Clinic Alpha" (Tenant A)
3. Click "Save User" button
4. Observe success message
5. Verify user appears in user list
6. Verify user status = "Active"

**Expected Results:**
- User created successfully
- Password hashed (bcrypt, never plaintext)
- User assigned to Tenant A
- User assigned Nurse role
- User can login immediately

**Validation Criteria:**
- User has valid UUID
- tenant_id = Tenant A
- role_id = Nurse role ID
- password_hash stored (not plaintext)

---

### Scenario UM-002: Create User with Weak Password (Error)
**Priority:** Critical  
**Feature:** Password Validation  
**Test Type:** Error Handling

**Preconditions:**
- User testadmin logged in
- On New User form

**Test Steps:**
1. Fill user form:
   - Username: "testuser2"
   - Password: "12345" (weak, no letter)
   - Confirm Password: "12345"
   - Email: "testuser2@example.com"
   - Full Name: "Test User Two"
2. Click "Save User" button
3. Observe error message

**Expected Results:**
- Error: "Password must be at least 8 characters and include letter + number"
- User NOT created
- Form validation prevents submission

**Validation Criteria:**
- Password requirements enforced (min 8 chars, letter + number)
- Clear error message
- User can correct and resubmit

---

### Scenario UM-003: Edit User Role Assignment
**Priority:** Critical  
**Feature:** Role Assignment  
**Test Type:** Functional

**Preconditions:**
- User "testuser1" exists with Nurse role
- User testadmin logged in (Admin role)

**Test Steps:**
1. Navigate to User Management page
2. Search for "testuser1"
3. Click user name to view details
4. Click "Edit" button
5. Change Role from "Nurse" to "Doctor"
6. Click "Save Changes" button
7. Observe success message
8. Verify role updated to "Doctor"
9. Logout
10. Login as testuser1
11. Verify permissions match Doctor role

**Expected Results:**
- Role updated successfully
- Audit log entry created for role change
- User permissions immediately reflect new role
- RBAC enforcement updated

**Validation Criteria:**
- Role assignment persists
- Permissions updated without logout/login (or requires logout)
- Audit trail complete

---

### Scenario UM-004: Deactivate User
**Priority:** High  
**Feature:** User Status Management  
**Test Type:** Functional

**Preconditions:**
- User "testuser1" exists with status "Active"
- User testadmin logged in

**Test Steps:**
1. Navigate to User Management page
2. Search for "testuser1"
3. Click user name
4. Click "Deactivate" button
5. Observe confirmation dialog
6. Click "Confirm Deactivation"
7. Observe success message
8. Verify user status = "Inactive"
9. Logout
10. Attempt login as testuser1
11. Verify login DENIED with message "Account is inactive"

**Expected Results:**
- User deactivated (soft delete)
- User data preserved
- Login blocked for inactive user
- User visible in inactive users list

**Validation Criteria:**
- Deactivation reversible (can reactivate)
- Sessions terminated on deactivation
- Security enforced (inactive cannot login)

---

### Scenario UM-005: Delete User (Hard Delete)
**Priority:** High  
**Feature:** User Deletion  
**Test Type:** Functional

**Preconditions:**
- User "testdelete" exists (test user for deletion)
- User testadmin logged in

**Test Steps:**
1. Navigate to User Management page
2. Search for "testdelete"
3. Click user name
4. Click "Delete" button
5. Observe confirmation dialog with warning
6. Enter confirmation (type username to confirm)
7. Click "Confirm Delete"
8. Observe success message
9. Verify user NOT in user list
10. Attempt login as testdelete
11. Verify login DENIED

**Expected Results:**
- User deleted from database (hard delete)
- User cannot login
- Audit log preserved (user_id reference may remain)
- User data removed (GDPR-compliant if required)

**Validation Criteria:**
- Confirmation required (prevents accidental delete)
- User record removed
- Related data handling documented (cascade or preserve)

---

### Scenario UM-006: Search Users by Username
**Priority:** High  
**Feature:** User Search  
**Test Type:** Functional

**Preconditions:**
- 10+ users exist in system
- User testadmin logged in

**Test Steps:**
1. Navigate to User Management page
2. Enter "testuser" in search box
3. Click "Search"
4. Observe results
5. Verify only users with "testuser" in username displayed
6. Verify count accurate

**Expected Results:**
- Search returns matching users only
- Partial username matching works
- Case-insensitive search
- Results display: Username, Role, Status, Email

**Validation Criteria:**
- Zero false positives/negatives
- Performance < 2 seconds

---

### Scenario UM-007: Filter Users by Role
**Priority:** High  
**Feature:** User Filtering  
**Test Type:** Functional

**Preconditions:**
- Users exist with various roles (Admin, Doctor, Nurse, etc.)
- User testadmin logged in

**Test Steps:**
1. Navigate to User Management page
2. Apply filter: Role = "Doctor"
3. Observe results
4. Verify only Doctor role users displayed
5. Apply filter: Role = "Nurse"
6. Verify only Nurse role users displayed
7. Clear filter
8. Verify all users displayed

**Expected Results:**
- Filter correctly restricts by role
- Result count updates dynamically
- Filter state preserved on page refresh

**Validation Criteria:**
- Zero false positives
- All Doctors/Nurses found

---

### Scenario UM-008: Create User with Duplicate Username (Error)
**Priority:** Critical  
**Feature:** User Validation  
**Test Type:** Error Handling

**Preconditions:**
- User "testuser1" already exists
- User testadmin logged in

**Test Steps:**
1. Navigate to New User form
2. Fill form with username: "testuser1" (duplicate)
3. Fill other fields with valid data
4. Click "Save User" button
5. Observe error message

**Expected Results:**
- Error: "Username already exists"
- User NOT created
- Database constraint enforced

**Validation Criteria:**
- Unique constraint on username
- Clear error message
- User can choose different username

---

### Scenario UM-009: User Cannot Edit Other Users in Same Role
**Priority:** Critical  
**Feature:** RBAC Authorization  
**Test Type:** Security

**Preconditions:**
- User testdoctor (Doctor role) logged in
- Another Doctor user "testdoctor2" exists

**Test Steps:**
1. Navigate to User Management page (if accessible)
2. Attempt to view or edit user "testdoctor2"
3. Observe result

**Expected Results:**
- Option A: User Management page NOT accessible to Doctor role (menu hidden)
- Option B: User Management page visible but edit actions blocked
- Error message: "Insufficient permissions"

**Validation Criteria:**
- RBAC enforced (only Admin/Manager can manage users)
- UI hides unauthorized actions
- Backend enforces permissions (even if UI bypassed)

---

### Scenario UM-010: Admin Can View All Users in Tenant
**Priority:** Critical  
**Feature:** Tenant-Scoped User Management  
**Test Type:** Functional

**Preconditions:**
- 10+ users exist in Tenant A
- 10+ users exist in Tenant B
- User testadmin logged in (Admin role, Tenant A)

**Test Steps:**
1. Navigate to User Management page
2. Observe user list
3. Verify only Tenant A users displayed
4. Count users
5. Verify zero Tenant B users visible
6. Logout
7. Login as testadmin2 (Admin role, Tenant B)
8. Navigate to User Management page
9. Verify only Tenant B users displayed

**Expected Results:**
- Tenant isolation enforced (zero cross-tenant visibility)
- testadmin sees only Tenant A users
- testadmin2 sees only Tenant B users
- User count accurate per tenant

**Validation Criteria:**
- Zero data leakage between tenants
- RLS policies enforced
- Tenant context propagated correctly

---

## 6. Authentication & Sessions Module (MS2)

### Scenario AS-001: User Login (Happy Path)
**Priority:** Critical  
**Feature:** User Authentication  
**Test Type:** Functional

**Preconditions:**
- User testdoctor exists (username: testdoctor, password: Test123!)
- EMR server running on http://localhost:8080
- Browser cookies cleared

**Test Steps:**
1. Navigate to http://localhost:8080/login
2. Enter username: "testdoctor"
3. Enter password: "Test123!"
4. Click "Login" button
5. Observe redirect to dashboard
6. Verify welcome message: "Welcome, Dr. Test Doctor"
7. Verify session established (cookie set)
8. Verify user menu shows "Logout" option

**Expected Results:**
- Login successful
- Redirect to dashboard page (/)
- Session cookie set (HttpOnly, Secure flags)
- User authenticated for subsequent requests
- tenant_id = Tenant A in session context

**Validation Criteria:**
- Login completes within 2 seconds
- Session ID cryptographically secure (256-bit)
- Password never sent in plaintext (HTTPS required in production)

---

### Scenario AS-002: User Login with Invalid Credentials
**Priority:** Critical  
**Feature:** Authentication Validation  
**Test Type:** Error Handling

**Preconditions:**
- Browser cookies cleared

**Test Steps:**
1. Navigate to http://localhost:8080/login
2. Enter username: "testdoctor"
3. Enter password: "WrongPassword123"
4. Click "Login" button
5. Observe error message
6. Verify NOT redirected (remain on login page)
7. Verify session NOT established

**Expected Results:**
- Error message: "Invalid username or password" (generic, no username enumeration)
- Login page displayed
- No session cookie set
- Login attempt logged in audit log

**Validation Criteria:**
- Generic error message (security best practice)
- No username enumeration (same message for wrong username or password)
- Timing attack protection (bcrypt + dummy bcrypt for unknown users)

---

### Scenario AS-003: User Logout
**Priority:** Critical  
**Feature:** User Logout  
**Test Type:** Functional

**Preconditions:**
- User testdoctor logged in

**Test Steps:**
1. Click "Logout" button in user menu
2. Observe redirect to login page
3. Verify success message: "Logged out successfully"
4. Verify session cookie deleted
5. Attempt to navigate to protected page (e.g., /patients)
6. Verify redirect to login page

**Expected Results:**
- Logout successful
- Redirect to /login
- Session terminated in database
- Session cookie deleted from browser
- Access to protected pages blocked

**Validation Criteria:**
- Session terminated server-side (not just cookie deleted)
- User must login again to access protected pages
- Logout logged in audit trail

---

### Scenario AS-004: Session Timeout (Idle Timeout)
**Priority:** Critical  
**Feature:** Session Management  
**Test Type:** Functional

**Preconditions:**
- User testdoctor logged in
- Session idle timeout = 30 minutes (configurable)

**Test Steps:**
1. Login as testdoctor
2. Remain idle (no clicks or requests) for 31 minutes
3. Attempt to navigate to protected page (e.g., /patients)
4. Observe result

**Expected Results:**
- Redirect to login page
- Error message: "Session expired due to inactivity"
- User must login again

**Validation Criteria:**
- Idle timeout enforced (30 minutes)
- Session invalidated server-side
- Security measure to protect unattended sessions

---

### Scenario AS-005: Session Maximum Lifetime
**Priority:** Critical  
**Feature:** Session Management  
**Test Type:** Functional

**Preconditions:**
- User testdoctor logged in
- Session max lifetime = 8 hours (configurable)

**Test Steps:**
1. Login as testdoctor at 9:00 AM
2. Keep session active (periodic clicks) until 5:01 PM (8 hours 1 minute)
3. Attempt to navigate to protected page
4. Observe result

**Expected Results:**
- Redirect to login page
- Error message: "Session expired. Please login again."
- User must login again

**Validation Criteria:**
- Maximum lifetime enforced (8 hours)
- Session invalidated regardless of activity
- Security measure to enforce periodic re-authentication

---

### Scenario AS-006: CSRF Protection Validation
**Priority:** Critical  
**Feature:** CSRF Protection  
**Test Type:** Security

**Preconditions:**
- User testdoctor logged in
- Form with CSRF token (e.g., Create Patient form)

**Test Steps:**
1. Navigate to Create Patient form
2. Inspect page source (browser DevTools)
3. Verify CSRF token present in form (hidden input field)
4. Fill patient form
5. Modify CSRF token value (tamper with it)
6. Submit form
7. Observe error

**Expected Results:**
- Error: "Invalid CSRF token" or "Security error"
- Form NOT submitted
- Patient NOT created
- Redirect to error page or form page

**Validation Criteria:**
- CSRF token required for all POST/PUT/DELETE requests
- Token validation uses constant-time comparison
- Invalid token rejected

---

### Scenario AS-007: Login Throttling (Brute Force Protection)
**Priority:** Critical  
**Feature:** Login Security  
**Test Type:** Security

**Preconditions:**
- Browser cookies cleared
- Login throttling enabled (5 failed attempts → lockout)

**Test Steps:**
1. Attempt login with wrong password: Attempt 1
2. Observe error, retry immediately: Attempt 2
3. Continue wrong password attempts: Attempts 3, 4, 5
4. Attempt 6th login with correct password
5. Observe result

**Expected Results:**
- Attempts 1-5: Error "Invalid username or password"
- Attempt 6: Error "Too many login attempts. Please try again in X minutes" (account locked temporarily)
- Lockout duration: 15 minutes (configurable)
- Login blocked even with correct password during lockout

**Validation Criteria:**
- Exponential backoff or temporary lockout enforced
- Brute force attacks mitigated
- Legitimate user can retry after lockout period

---

### Scenario AS-008: Session Persistence Across Server Restart
**Priority:** High  
**Feature:** Session Persistence  
**Test Type:** Functional

**Preconditions:**
- User testdoctor logged in
- Database-backed sessions enabled

**Test Steps:**
1. Login as testdoctor
2. Navigate to Patients page
3. Stop EMR server
4. Restart EMR server
5. Refresh browser page
6. Observe result

**Expected Results:**
- Session persists (user still logged in)
- User NOT redirected to login page
- Session retrieved from database

**Validation Criteria:**
- Database-backed sessions working
- Session data not lost on server restart
- User experience seamless

---

### Scenario AS-009: Concurrent Sessions (Same User, Multiple Devices)
**Priority:** High  
**Feature:** Session Management  
**Test Type:** Functional

**Preconditions:**
- User testdoctor exists

**Test Steps:**
1. **Device 1 (Browser A):** Login as testdoctor
2. Navigate to Patients page
3. **Device 2 (Browser B):** Login as testdoctor (same user)
4. Navigate to Visits page
5. Verify both sessions active
6. **Device 1:** Logout
7. **Device 2:** Attempt to navigate to another page
8. Observe result

**Expected Results:**
- Multiple sessions allowed for same user (or single session only, based on requirements)
- If multiple sessions allowed: Both sessions active independently
- If single session only: Device 2 login invalidates Device 1 session
- Logout on Device 1 does NOT affect Device 2 (if multiple sessions allowed)

**Validation Criteria:**
- Session management behavior documented
- Consistent enforcement
- Security implications considered

---

### Scenario AS-010: Session Cookie Security Flags
**Priority:** Critical  
**Feature:** Cookie Security  
**Test Type:** Security

**Preconditions:**
- User testdoctor logged in
- HTTPS enabled (or localhost testing)

**Test Steps:**
1. Login as testdoctor
2. Open browser DevTools → Application → Cookies
3. Inspect session cookie
4. Verify flags set:
   - HttpOnly: true
   - Secure: true (if HTTPS)
   - SameSite: Strict or Lax
   - Domain: localhost (or emr.example.com)
   - Path: /

**Expected Results:**
- HttpOnly flag prevents JavaScript access to cookie
- Secure flag ensures HTTPS-only transmission (production)
- SameSite flag prevents CSRF attacks
- Cookie properly scoped to domain/path

**Validation Criteria:**
- All security flags correctly configured
- Cookie follows OWASP best practices

---

### Scenario AS-011: Password Change After Login
**Priority:** High  
**Feature:** Password Management  
**Test Type:** Functional

**Preconditions:**
- User testdoctor logged in

**Test Steps:**
1. Navigate to Profile or Settings page
2. Click "Change Password"
3. Fill form:
   - Current Password: "Test123!"
   - New Password: "NewTest456!"
   - Confirm New Password: "NewTest456!"
4. Click "Save Password" button
5. Observe success message
6. Logout
7. Attempt login with old password "Test123!"
8. Verify login DENIED
9. Attempt login with new password "NewTest456!"
10. Verify login SUCCESS

**Expected Results:**
- Password changed successfully
- Old password no longer valid
- New password validated (8+ chars, letter + number)
- Password hashed with bcrypt

**Validation Criteria:**
- Password change requires current password (security)
- New password meets complexity requirements
- Password history maintained (prevent reuse, if implemented)

---

### Scenario AS-012: Unauthorized Access Attempt
**Priority:** Critical  
**Feature:** Authentication Enforcement  
**Test Type:** Security

**Preconditions:**
- User NOT logged in
- Browser cookies cleared

**Test Steps:**
1. Attempt to navigate directly to protected page: http://localhost:8080/patients
2. Observe result
3. Verify redirect to login page
4. Verify error message: "Please login to access this page"

**Expected Results:**
- Redirect to /login
- Access DENIED without authentication
- Original URL preserved (redirect back after login)

**Validation Criteria:**
- Authentication enforced on all protected routes
- No access to data without valid session
- Security boundary verified

---

## 7. Multi-Tenant Isolation Module (MS7, MS8)

### Scenario MT-001: Tenant Isolation - Patient Data
**Priority:** Critical  
**Feature:** Tenant Data Isolation  
**Test Type:** Security

**Preconditions:**
- Tenant A has 10 patients
- Tenant B has 10 patients
- User testadmin logged in (Admin role, Tenant A)

**Test Steps:**
1. Navigate to Patients page
2. Observe patient list
3. Count patients displayed
4. Verify only Tenant A patients visible (10 patients)
5. Search for known Tenant B patient name: "Jane Smith"
6. Verify ZERO results
7. Logout
8. Login as testadmin2 (Admin role, Tenant B)
9. Navigate to Patients page
10. Verify only Tenant B patients visible (10 patients)
11. Search for known Tenant A patient name: "John Doe"
12. Verify ZERO results

**Expected Results:**
- Zero cross-tenant data leakage
- testadmin sees only Tenant A patients
- testadmin2 sees only Tenant B patients
- RLS policies enforced at database level

**Validation Criteria:**
- 100% tenant isolation verified
- Zero false positives (no Tenant B data visible to Tenant A)
- RLS policies functioning correctly

---

### Scenario MT-002: Tenant Isolation - Visit Data
**Priority:** Critical  
**Feature:** Tenant Data Isolation  
**Test Type:** Security

**Preconditions:**
- Tenant A has 5 visits
- Tenant B has 5 visits
- User testdoctor logged in (Doctor role, Tenant A)

**Test Steps:**
1. Navigate to Visits page
2. Observe visit list
3. Verify only Tenant A visits visible (5 visits)
4. Attempt to access Tenant B visit by URL manipulation:
   - Obtain Tenant B visit UUID (from test data)
   - Navigate to http://localhost:8080/visits/<tenant_b_visit_uuid>
5. Observe result

**Expected Results:**
- Visits page shows only Tenant A visits
- Attempt to access Tenant B visit by URL returns:
  - Option A: 404 Not Found
  - Option B: 403 Forbidden "Access Denied"
  - Option C: Redirect to Visits list (visit not visible)
- Tenant B visit data NOT displayed

**Validation Criteria:**
- URL manipulation does NOT bypass tenant isolation
- Database query filters by tenant_id automatically
- Zero data leakage via direct URL access

---

### Scenario MT-003: Tenant Isolation - User Data
**Priority:** Critical  
**Feature:** Tenant Data Isolation  
**Test Type:** Security

**Preconditions:**
- Tenant A has 7 users
- Tenant B has 7 users
- User testadmin logged in (Admin role, Tenant A)

**Test Steps:**
1. Navigate to User Management page
2. Observe user list
3. Verify only Tenant A users visible (7 users)
4. Search for known Tenant B username: "testdoctor2"
5. Verify ZERO results
6. Logout
7. Login as testadmin2 (Admin role, Tenant B)
8. Navigate to User Management page
9. Verify only Tenant B users visible (7 users)

**Expected Results:**
- Zero cross-tenant user visibility
- Each admin sees only their tenant's users
- User isolation enforced

**Validation Criteria:**
- RLS policies on users table enforced
- Tenant context propagated correctly

---

### Scenario MT-004: Tenant Context in Session
**Priority:** Critical  
**Feature:** Tenant Context Propagation  
**Test Type:** Functional

**Preconditions:**
- User testdoctor logged in (Tenant A)

**Test Steps:**
1. Login as testdoctor
2. Open browser DevTools → Application → Session Storage or Cookies
3. Verify tenant_id stored in session context
4. Navigate to multiple pages (Patients, Visits, Users)
5. Verify tenant context propagated to all requests
6. Logout
7. Login as testdoctor2 (Tenant B)
8. Verify tenant_id updated to Tenant B UUID

**Expected Results:**
- tenant_id stored in session on login
- Tenant context available throughout session
- Tenant context updated on tenant switch (if multi-tenant users supported)
- Database queries automatically filtered by session tenant_id

**Validation Criteria:**
- Session-based tenant tracking working
- Tenant context middleware functioning
- Automatic tenant_id injection into queries

---

### Scenario MT-005: RLS Policy Verification (Database Level)
**Priority:** Critical  
**Feature:** Database-Level Isolation  
**Test Type:** Manual / Database Verification

**Preconditions:**
- Database migrations applied (00008_add_tenants.sql)
- RLS policies enabled on all 19 tenant-aware tables

**Test Steps (Manual SQL):**
1. Connect to PostgreSQL database: `psql -U emr_user -d emr_db`
2. Query RLS policies: `SELECT * FROM pg_policies WHERE schemaname = 'public';`
3. Verify policies exist on tables: patients, visits, users, audit_logs, etc.
4. Set tenant context for Tenant A: `SET app.current_tenant_id = '<tenant_a_uuid>';`
5. Query patients: `SELECT * FROM patients;`
6. Verify only Tenant A patients returned
7. Set tenant context for Tenant B: `SET app.current_tenant_id = '<tenant_b_uuid>';`
8. Query patients: `SELECT * FROM patients;`
9. Verify only Tenant B patients returned
10. Unset tenant context: `RESET app.current_tenant_id;`
11. Query patients: `SELECT * FROM patients;`
12. Verify ZERO results (or error, depending on RLS policy)

**Expected Results:**
- RLS policies active on all tenant-aware tables
- Tenant isolation enforced at database level
- Queries automatically filtered by app.current_tenant_id
- No cross-tenant data leakage possible

**Validation Criteria:**
- RLS policies verified functional
- Database-level security independent of application code
- Zero bypass possible (even with SQL injection)

---

### Scenario MT-006: Tenant Branding Isolation
**Priority:** Critical  
**Feature:** Tenant Branding (MS8)  
**Test Type:** Security

**Preconditions:**
- Tenant A has custom branding (logo "clinic-a-logo.png", primary color #FF0000)
- Tenant B has custom branding (logo "clinic-b-logo.png", primary color #0000FF)
- User testadmin logged in (Tenant A)

**Test Steps:**
1. Observe application header
2. Verify logo displayed: "clinic-a-logo.png"
3. Inspect page CSS (browser DevTools)
4. Verify primary color = #FF0000 (red)
5. Logout
6. Login as testadmin2 (Tenant B)
7. Observe application header
8. Verify logo displayed: "clinic-b-logo.png"
9. Inspect page CSS
10. Verify primary color = #0000FF (blue)

**Expected Results:**
- Each tenant sees their own branding only
- Zero branding bleed between tenants
- Logo and CSS theme isolated per tenant

**Validation Criteria:**
- Branding loaded from correct tenant record
- Logo served from tenant-specific path or storage
- CSS variables dynamically generated per tenant

---

### Scenario MT-007: Tenant Branding - Upload Logo
**Priority:** Medium  
**Feature:** Logo Upload (MS8)  
**Test Type:** Functional

**Preconditions:**
- User testadmin logged in (Admin role, Tenant A)

**Test Steps:**
1. Navigate to Admin → Branding Settings
2. Click "Upload Logo" button
3. Select logo file: "clinic-alpha-logo.png" (< 2MB, PNG format)
4. Click "Upload" button
5. Observe success message
6. Verify logo preview updates
7. Navigate to another page (Patients)
8. Verify new logo displayed in header
9. Logout and login again
10. Verify logo persists

**Expected Results:**
- Logo uploaded successfully
- Logo stored securely (filesystem or cloud storage)
- Logo visible immediately after upload
- Logo persists across sessions

**Validation Criteria:**
- File validation enforced (PNG/JPG/SVG only, < 2MB)
- Logo access control (6-layer security)
- Logo served via secure endpoint

---

### Scenario MT-008: Tenant Branding - Update Brand Colors
**Priority:** Medium  
**Feature:** Brand Color Customization (MS8)  
**Test Type:** Functional

**Preconditions:**
- User testadmin logged in (Admin role, Tenant A)

**Test Steps:**
1. Navigate to Admin → Branding Settings
2. Click "Edit Colors" button
3. Update colors using color picker:
   - Primary Color: #00AA00 (green)
   - Secondary Color: #FFFF00 (yellow)
4. Click "Save Colors" button
5. Observe success message
6. Verify live preview updates (if available)
7. Navigate to another page (Patients)
8. Verify new colors applied (buttons, headers, etc.)

**Expected Results:**
- Colors updated successfully
- CSS custom properties regenerated
- New colors visible immediately (or after page refresh)
- Colors persist across sessions

**Validation Criteria:**
- CSS theming working (15 CSS custom properties)
- Theme caching effective (5-minute cache)
- Color contrast validation (accessibility)

---

### Scenario MT-009: Cross-Tenant User Login Prevention
**Priority:** Critical  
**Feature:** Tenant-Scoped Authentication  
**Test Type:** Security

**Preconditions:**
- User testdoctor exists in Tenant A only
- User testdoctor2 exists in Tenant B only

**Test Steps:**
1. Attempt login as testdoctor (Tenant A user)
2. Verify login SUCCESS, redirect to dashboard
3. Verify tenant context = Tenant A
4. Logout
5. Attempt login as testdoctor2 (Tenant B user)
6. Verify login SUCCESS, redirect to dashboard
7. Verify tenant context = Tenant B
8. Verify zero ability to "switch" to Tenant A

**Expected Results:**
- Each user logs into their assigned tenant only
- Zero ability to access other tenant's data
- tenant_id immutable for user (no tenant switching unless superadmin)

**Validation Criteria:**
- Users belong to exactly one tenant
- Tenant association enforced at login
- Cross-tenant authentication prevented

---

### Scenario MT-010: Superadmin Multi-Tenant Access
**Priority:** High  
**Feature:** Superadmin Role (MS7)  
**Test Type:** Functional

**Preconditions:**
- Superadmin user exists (if implemented)
- Tenant A and Tenant B exist

**Test Steps:**
1. Login as superadmin
2. Navigate to Tenant Management page
3. Verify list of all tenants (Tenant A, Tenant B)
4. Click "View Tenant A"
5. Verify ability to view Tenant A data
6. Navigate back to Tenant Management
7. Click "View Tenant B"
8. Verify ability to view Tenant B data

**Expected Results:**
- Superadmin can view all tenants
- Superadmin can switch tenant context
- Superadmin bypasses RLS policies (using SECURITY DEFINER function)

**Validation Criteria:**
- Superadmin role properly implemented
- Tenant switching functional
- Security implications documented

---

### Scenario MT-011: Audit Log Tenant Isolation
**Priority:** Critical  
**Feature:** Audit Log Isolation  
**Test Type:** Security

**Preconditions:**
- Audit logs exist for Tenant A actions
- Audit logs exist for Tenant B actions
- User testmanager logged in (Manager role, Tenant A)

**Test Steps:**
1. Navigate to Audit Logs page
2. Observe audit log entries
3. Verify only Tenant A audit logs visible
4. Search for known Tenant B user action
5. Verify ZERO results
6. Logout
7. Login as testmanager2 (Manager role, Tenant B)
8. Navigate to Audit Logs page
9. Verify only Tenant B audit logs visible

**Expected Results:**
- Audit logs isolated by tenant
- Zero cross-tenant audit log visibility
- RLS policies on audit_logs table enforced

**Validation Criteria:**
- Audit log tenant isolation verified
- Compliance requirements met (tenant data segregation)

---

### Scenario MT-012: Tenant Activation/Deactivation
**Priority:** High  
**Feature:** Tenant Management API (MS7)  
**Test Type:** Functional

**Preconditions:**
- Tenant A active
- Superadmin logged in (or Admin with tenant management permissions)

**Test Steps:**
1. Navigate to Tenant Management page
2. Find Tenant A
3. Click "Deactivate Tenant" button
4. Observe confirmation dialog
5. Click "Confirm Deactivation"
6. Observe success message
7. Logout
8. Attempt login as testdoctor (Tenant A user)
9. Verify login DENIED with message "Tenant is inactive"
10. Login as superadmin
11. Reactivate Tenant A
12. Logout
13. Attempt login as testdoctor
14. Verify login SUCCESS

**Expected Results:**
- Tenant deactivation blocks all users in that tenant
- Tenant reactivation restores access
- Tenant data preserved during deactivation

**Validation Criteria:**
- Tenant status enforced at login
- Inactive tenant users cannot access system
- Tenant activation/deactivation reversible

---

### Scenario MT-013: Tenant-Scoped FHIR Export
**Priority:** High  
**Feature:** FHIR Export Tenant Isolation  
**Test Type:** Security

**Preconditions:**
- Patient "John Doe" exists in Tenant A
- User testdoctor logged in (Doctor role, Tenant A)

**Test Steps:**
1. Navigate to patient "John Doe" details
2. Click "Export FHIR" button
3. Observe JSON export
4. Verify JSON contains patient data
5. Verify JSON does NOT contain data from other Tenant A patients
6. Verify JSON does NOT contain any Tenant B data

**Expected Results:**
- FHIR export scoped to single patient only
- Zero cross-patient data leakage
- Zero cross-tenant data leakage
- Export respects tenant isolation

**Validation Criteria:**
- FHIR export queries filtered by tenant_id
- Export contains only requested patient data
- Security verified

---

### Scenario MT-014: Session Tenant Context Persistence
**Priority:** Critical  
**Feature:** Tenant Context Propagation  
**Test Type:** Functional

**Preconditions:**
- User testdoctor logged in (Tenant A)

**Test Steps:**
1. Login as testdoctor
2. Create patient "Test Patient A" in Tenant A
3. Create visit for patient in Tenant A
4. Record vitals in Tenant A visit
5. Document SOAP notes in Tenant A visit
6. Navigate to Audit Logs
7. Verify all actions logged with tenant_id = Tenant A
8. Logout
9. Login as testdoctor2 (Tenant B)
10. Verify tenant context updated to Tenant B

**Expected Results:**
- Tenant context maintained throughout session
- All database writes include tenant_id = Tenant A
- Audit logs correctly scoped to tenant
- Tenant context switches on user switch

**Validation Criteria:**
- BeginTxWithTenant() repository pattern working (44 methods)
- Tenant context automatically injected into all queries
- Zero queries missing tenant_id

---

### Scenario MT-015: Tenant Isolation Stress Test
**Priority:** Critical  
**Feature:** Tenant Data Isolation  
**Test Type:** Integration / Stress

**Preconditions:**
- 100+ patients in Tenant A
- 100+ patients in Tenant B
- 50+ visits in Tenant A
- 50+ visits in Tenant B

**Test Steps:**
1. Login as testadmin (Tenant A)
2. Perform 20+ actions:
   - Create patient
   - Search patients
   - View patient details
   - Create visit
   - View visits
   - Edit patient
   - View audit logs
3. After each action, verify ZERO Tenant B data visible
4. Query database manually (SQL):
   - Verify all created records have tenant_id = Tenant A
5. Logout
6. Login as testadmin2 (Tenant B)
7. Perform same 20+ actions
8. Verify ZERO Tenant A data visible
9. Query database manually (SQL):
   - Verify all created records have tenant_id = Tenant B

**Expected Results:**
- 100% tenant isolation maintained under load
- Zero cross-tenant data leakage across 40+ actions
- RLS policies never bypassed
- Performance acceptable (< 3 seconds per action)

**Validation Criteria:**
- Comprehensive tenant isolation verified
- Production-ready confidence established
- Zero tolerance for data leakage confirmed

---

## 8. Error Recovery & Edge Cases

### Scenario ER-001: Form Validation Error Recovery
**Priority:** Critical  
**Feature:** Error Handling  
**Test Type:** Error Recovery

**Preconditions:**
- User testadmin logged in
- On Create Patient form

**Test Steps:**
1. Fill patient form with partial data (missing required field)
2. Click "Save Patient" button
3. Observe validation error
4. Verify form data preserved (not lost)
5. Fill missing required field
6. Click "Save Patient" button again
7. Observe success

**Expected Results:**
- Validation error displayed clearly
- Form data NOT lost on error
- User can correct and resubmit successfully
- Patient created after correction

**Validation Criteria:**
- Error recovery graceful
- No data loss on validation error
- User experience acceptable

---

### Scenario ER-002: Network Error During Form Submission
**Priority:** High  
**Feature:** Network Error Handling  
**Test Type:** Error Recovery

**Preconditions:**
- User testadmin logged in
- On Create Patient form

**Test Steps:**
1. Fill patient form completely
2. Open browser DevTools → Network tab
3. Set network throttling to "Offline"
4. Click "Save Patient" button
5. Observe error message
6. Restore network connection (set to "Online")
7. Click "Retry" or "Save" button again
8. Observe result

**Expected Results:**
- Error message: "Network error. Please check connection and retry."
- Patient NOT created (no partial save)
- User can retry after network restored
- Retry successful after network restored

**Validation Criteria:**
- Network error handled gracefully
- Clear error message
- Retry mechanism works
- No duplicate records created

---

### Scenario ER-003: Server Error (500) Handling
**Priority:** High  
**Feature:** Server Error Handling  
**Test Type:** Error Recovery

**Preconditions:**
- User testadmin logged in
- Server configured to return 500 error (simulated)

**Test Steps:**
1. Attempt action that triggers 500 error (e.g., create patient)
2. Observe error message
3. Verify user NOT left on blank page
4. Verify actionable error message displayed
5. Verify "Try Again" button present
6. Fix server issue (remove simulated error)
7. Click "Try Again" button
8. Observe success

**Expected Results:**
- User-friendly error message: "Something went wrong. Please try again."
- NOT technical error stack trace displayed to user
- Retry mechanism available
- User can recover from error

**Validation Criteria:**
- Server errors caught and handled gracefully
- Error message user-friendly (not developer-facing)
- Application remains stable (no crash)

---

### Scenario ER-004: Browser Back Button Behavior
**Priority:** High  
**Feature:** Navigation Error Prevention  
**Test Type:** Functional

**Preconditions:**
- User testadmin logged in
- Patient form filled but not submitted

**Test Steps:**
1. Navigate to Create Patient form
2. Fill patient form completely
3. Click browser "Back" button
4. Observe confirmation dialog (if present): "You have unsaved changes. Leave page?"
5. Click "Cancel" to stay on form
6. Verify form data preserved
7. Click "Save Patient" button
8. Observe success

**Expected Results:**
- Unsaved changes warning shown (browser or app-level)
- User can cancel navigation to preserve data
- Form data NOT lost on accidental back button
- User can complete form submission

**Validation Criteria:**
- Browser back button handling prevents accidental data loss
- User experience protective

---

### Scenario ER-005: Duplicate Form Submission Prevention
**Priority:** Critical  
**Feature:** Duplicate Submission Prevention  
**Test Type:** Error Handling

**Preconditions:**
- User testadmin logged in
- On Create Patient form

**Test Steps:**
1. Fill patient form completely
2. Click "Save Patient" button
3. Immediately click "Save Patient" button again (double-click)
4. Observe result
5. Verify only 1 patient created (not duplicate)

**Expected Results:**
- Only 1 patient created in database
- Double-click handled gracefully (button disabled after first click)
- No duplicate records

**Validation Criteria:**
- Idempotency enforced (or duplicate prevention)
- UI prevents double-submission (button disabled)
- Backend handles duplicate requests safely

---

### Scenario ER-006: Session Expired During Form Entry
**Priority:** Critical  
**Feature:** Session Timeout Recovery  
**Test Type:** Error Recovery

**Preconditions:**
- User testdoctor logged in
- Session idle timeout = 30 minutes

**Test Steps:**
1. Login as testdoctor
2. Navigate to Create Visit form
3. Fill visit form partially
4. Wait 31 minutes (session expires)
5. Click "Save Visit" button
6. Observe redirect to login page
7. Login again
8. Verify form data preserved OR message "Session expired, please re-enter data"

**Expected Results:**
- Session timeout detected on form submission
- User redirected to login with message: "Session expired"
- After login, user either:
  - Option A: Returned to form with data preserved
  - Option B: Returned to form with data lost + message

**Validation Criteria:**
- Session timeout handled gracefully
- User informed of timeout
- Clear recovery path provided

---

### Scenario ER-007: Invalid Date Input Handling
**Priority:** High  
**Feature:** Date Validation  
**Test Type:** Error Handling

**Preconditions:**
- User testadmin logged in
- On Create Patient form

**Test Steps:**
1. Fill patient form
2. Enter invalid date in DOB field: "2025-13-45" (invalid month/day)
3. Click "Save Patient" button
4. Observe error message
5. Correct date to valid: "1990-01-15"
6. Click "Save Patient" button
7. Observe success

**Expected Results:**
- Error: "Invalid date format. Please use YYYY-MM-DD."
- Form NOT submitted
- User can correct and resubmit

**Validation Criteria:**
- Date validation enforced
- Clear error message
- User can recover

---

### Scenario ER-008: Database Connection Error Handling
**Priority:** Critical  
**Feature:** Database Error Handling  
**Test Type:** Error Recovery

**Preconditions:**
- User testadmin logged in
- Database connection interrupted (simulated)

**Test Steps:**
1. Simulate database connection loss (stop PostgreSQL service)
2. Attempt to view Patients page
3. Observe error message
4. Verify error logged (check server logs)
5. Restore database connection (start PostgreSQL service)
6. Click "Retry" or refresh page
7. Observe success (Patients page loads)

**Expected Results:**
- Error message: "Database connection error. Please try again later."
- User NOT left with blank page
- Error logged for administrator investigation
- Retry successful after database restored

**Validation Criteria:**
- Database errors caught and handled
- Application does not crash
- Clear recovery path
- Error logging for ops team

---

## Summary

**Total Scenarios:** 102 detailed test scenarios across 9 modules

**Priority Distribution:**
- **Critical:** 80 scenarios (78%)
- **High:** 20 scenarios (20%)
- **Medium:** 2 scenarios (2%)
- **Low:** 0 scenarios (0%)

**Coverage Focus:**
- Patient safety: 15 scenarios (Patient Management)
- Security: 27 scenarios (Auth, Multi-Tenant, RBAC)
- Clinical workflows: 32 scenarios (Visit, Vitals, SOAP)
- Error handling: 8 scenarios (Error Recovery)
- Integration: 20 scenarios (Multi-Role, Cross-Module)

**Execution Approach:**
- **Week 1:** Critical scenarios (PM, AS, MT, VM, VF, SN modules) - 70 scenarios
- **Week 2:** High-priority + Integration scenarios (UM, ER, Integration) - 25 scenarios
- **Week 3:** Verification, regression, edge cases - 7 scenarios

**Expected Outcomes:**
- 90%+ test coverage achieved
- 20-50 bugs identified and documented
- Zero Critical bugs remaining before MS9
- Production readiness validated

---

**Document Version:** 1.0  
**Author:** Claude Code (Subagent)  
**Review Status:** Complete  
**Next Steps:** 
1. Review scenarios with stakeholders
2. Prioritize test execution order
3. Begin Phase 4 test execution with subagents
4. Document findings in bug tracking system

**Related Documents:**
- Testing Scope Inventory (#168): D:\Native\.pm\deliverables\testing-scope-inventory.md
- Current Features Analysis (#171): D:\Native\.pm\deliverables\current-features-analysis.md
- Testing Strategy (#173): D:\Native\.pm\deliverables\testing-strategy.md
- Master Test Plan (#174): D:\Native\.pm\deliverables\master-test-plan.md (pending)
