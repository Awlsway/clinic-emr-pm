# MS10 Bug Tracking Structure and Reporting Templates

**Issue:** #176  
**Date:** 2025-01-16  
**Status:** Complete  
**Milestone:** MS10 - Deep Testing & Quality Assurance  
**Phase:** Phase 3 - Design  

---

## Executive Summary

This document defines the bug tracking structure, categorization system, reporting templates, and workflow processes for MS10 Deep Testing & Quality Assurance. All bugs discovered during Phase 4 testing will be documented using standardized templates and tracked in the comprehensive findings report. This structure ensures consistent bug classification, complete documentation, and clear traceability from discovery through resolution.

**Key Elements:**
- Three-tier severity classification (Critical/Major/Minor) with objective criteria
- Standardized bug ID numbering scheme (C-XXX, M-XXX, m-XXX)
- Comprehensive bug report template with 14 required fields
- Four-stage bug lifecycle (New → Verified → Fixed → Closed)
- Clear severity and priority assignment guidelines
- Structured bug triage process
- Ready-to-use templates for Phase 4 subagents

---

## Table of Contents

1. [Bug Categorization System](#bug-categorization-system)
2. [Bug ID Numbering Scheme](#bug-id-numbering-scheme)
3. [Bug Report Template](#bug-report-template)
4. [Bug Lifecycle and Workflow](#bug-lifecycle-and-workflow)
5. [Severity Assignment Guidelines](#severity-assignment-guidelines)
6. [Priority Assignment Guidelines](#priority-assignment-guidelines)
7. [Bug Triage Process](#bug-triage-process)
8. [Quick Reference Templates](#quick-reference-templates)
9. [Example Bug Reports](#example-bug-reports)
10. [Best Practices](#best-practices)

---

## Bug Categorization System

### Overview

All bugs are categorized into one of three severity levels based on objective criteria. Severity classification determines fix priority, resolution timeline, and impact on MS9 deployment readiness.

**Severity Levels:**
- **Critical (C):** System-breaking issues requiring immediate resolution
- **Major (M):** Significant functional issues requiring resolution or documented workaround
- **Minor (m):** Cosmetic or low-impact issues acceptable to defer

---

### Critical Bugs (C-XXX)

**Definition:** Issues that prevent core functionality, cause data loss/corruption, create security vulnerabilities, or make the system unusable for its primary purpose.

#### Objective Criteria

A bug is classified as **Critical** if it meets **at least ONE** of the following criteria:

| Category | Criteria | Examples |
|----------|----------|----------|
| **Data Integrity** | Causes data loss, data corruption, or cross-tenant data bleed | Patient records deleted unintentionally, database constraint violations, Tenant A sees Tenant B data |
| **Security** | Introduces security vulnerability, authentication bypass, authorization bypass, or information disclosure | SQL injection, XSS vulnerability, password stored in plaintext, session hijacking |
| **System Stability** | Causes application crash, infinite loop, or system unavailability | Unhandled exception crashes server, memory leak causes OOM, deadlock freezes application |
| **Core Workflow Blocked** | Prevents completion of essential clinical workflows | Cannot create patient, cannot save SOAP notes, cannot record visit, cannot login |
| **Regulatory Compliance** | Violates HIPAA technical safeguards or audit requirements | Audit logs not recording actions, PHI exposed without authorization, encryption not applied |

#### Specific Examples

**Data Integrity:**
- Cross-tenant data leakage (Clinic A sees Clinic B's patients)
- Patient records corrupted after update
- Database foreign key constraint violation
- Duplicate patient MRNs created violating uniqueness

**Security:**
- Authentication bypass allowing unauthorized access
- RBAC policy failure allowing unauthorized actions
- SQL injection vulnerability in search
- Session token doesn't expire
- Password reset token predictable
- Sensitive data logged in plaintext

**System Stability:**
- Application crash when saving patient records
- Infinite loop in visit status transitions
- Memory leak in template rendering
- Database connection pool exhausted

**Core Workflow Blocked:**
- Cannot create new patient (form submission fails)
- Cannot save SOAP notes (data not persisted)
- Cannot record vitals (validation always fails)
- Cannot complete visit (status transition blocked)

**Regulatory Compliance:**
- Audit log entries not being recorded
- PHI displayed without proper authentication
- User actions not traceable to individual

#### Action Required

- **MUST** be fixed before MS10 completion
- **MUST** be fixed before MS9 deployment
- Testing cannot proceed to next phase until resolved
- Immediate triage and assignment required
- **Zero tolerance** - no Critical bugs can be deferred

#### Resolution Timeline

**24-48 hours maximum** from discovery to fix verification

---

### Major Bugs (M-XXX)

**Definition:** Issues that significantly impact functionality, block non-critical workflows, cause incorrect behavior in important features, or severely degrade user experience.

#### Objective Criteria

A bug is classified as **Major** if it meets **at least ONE** of the following criteria:

| Category | Criteria | Examples |
|----------|----------|----------|
| **Feature Broken** | Core feature doesn't work as designed | Search returns wrong results, filters don't apply, sorting broken |
| **Workflow Degraded** | Alternative path exists but is significantly more difficult or time-consuming | Must use 5 clicks instead of 1, requires manual workaround |
| **Data Quality** | Incorrect calculations, wrong data displayed, or validation rules not enforced | BMI calculated incorrectly, patient age wrong, required field not validated |
| **Performance Impact** | Feature unusable due to performance | >10 seconds response time for critical operations, page load timeout |
| **Multi-User Issues** | Concurrent user scenarios fail or produce incorrect results | Two users editing same record causes conflict, session interference |
| **Template Errors** | Field name mismatches preventing form submission or data display | `.Input` vs `.VitalsInput` mismatch, template references non-existent field |
| **Route Errors** | Navigation broken, 404 errors on valid routes, incorrect redirects | Link goes to wrong page, back button breaks workflow |

#### Specific Examples

**Feature Broken:**
- Patient search returns incorrect results when using multiple search terms
- Visit filter by date range doesn't filter correctly
- Role-based permissions incorrectly applied (Nurse can delete patients)
- Pagination broken on patient list (shows same results on all pages)

**Workflow Degraded:**
- Must navigate through 5 screens to accomplish task that should be 1 screen
- Cannot edit visit directly, must delete and recreate
- Required to logout and login to see updated data

**Data Quality:**
- Vitals form calculates BMI incorrectly (wrong formula)
- Patient age displayed as negative number
- Required field validation not enforced (can submit empty form)
- Date format incorrect causing misinterpretation

**Performance Impact:**
- Patient list takes >15 seconds to load with 100 patients
- Visit form submission times out after 30 seconds
- Search takes >10 seconds making it impractical to use

**Multi-User Issues:**
- Two doctors editing same SOAP note causes one to overwrite the other
- Session timeout in one tab logs out all tabs
- Concurrent visit creation causes duplicate records

**Template Errors:**
- Visit form fields don't map correctly to database (field name mismatch)
- Template references `.Input.PatientID` but handler passes `.VisitInput.PatientID`
- Form submission fails with "field not found" error

**Route Errors:**
- Clicking "Edit Patient" navigates to 404
- After saving visit, redirected to wrong page
- Back button causes form data loss

#### Action Required

- **MUST** be documented with reproduction steps
- **MUST** receive fix/defer decision before MS10 completion
- If deferred, **MUST** document workaround and impact assessment
- If fixed, **MUST** be verified through re-testing
- **Maximum 5 Major bugs** can be deferred to future milestones

#### Resolution Timeline

- **1 week** for fix/defer decision
- **2 weeks** for implementation if approved for fixing

---

### Minor Bugs (m-XXX)

**Definition:** Issues that cause cosmetic problems, minor usability inconveniences, or affect edge cases without blocking workflows.

#### Objective Criteria

A bug is classified as **Minor** if it meets **at least ONE** of the following criteria:

| Category | Criteria | Examples |
|----------|----------|----------|
| **Cosmetic** | Visual inconsistencies, alignment issues, color problems, spacing issues | Button misaligned, inconsistent fonts, color contrast slightly off |
| **Usability** | Minor UX annoyances that don't block workflows | Extra click required, unclear label, tooltip missing |
| **Edge Cases** | Issues that only occur under unusual or rare conditions | Error only with 100+ character names, issue only on leap years |
| **Documentation** | Missing or incorrect help text, tooltips, or labels | Tooltip has typo, help text outdated, label unclear |
| **Performance (Non-Critical)** | Slight delays that don't prevent task completion | <2 seconds delay, slight animation lag |

#### Specific Examples

**Cosmetic:**
- Button alignment inconsistent across pages
- Table column width too narrow requiring horizontal scroll
- Font size inconsistent between forms
- Minor color contrast issue (still readable)
- Icon slightly misaligned

**Usability:**
- Tooltip text has typo or grammatical error
- Form validation message wording unclear
- Success message disappears too quickly (3 seconds instead of 5)
- Dropdown menu position slightly off on mobile
- Filter state not preserved when navigating back (non-critical filters)

**Edge Cases:**
- Empty search shows no "no results" message (but doesn't break anything)
- Error message unclear when entering 1000+ character note (edge case)
- Date picker issue only on February 29th

**Documentation:**
- Help icon missing on form field
- Tooltip text outdated (refers to old field name)
- Label says "Patient ID" but means "MRN"

**Performance (Non-Critical):**
- Page transition animation slightly slow (1 second)
- Icon loading has slight delay (<1 second)
- Table sorting takes 1-2 seconds with large dataset

#### Action Required

- Document in findings report with screenshots
- Fix if time allows during MS10
- Acceptable to defer to MS11 (Future Enhancements)
- No workaround documentation required
- No impact on MS9 deployment decision

#### Resolution Timeline

**No required timeline** - can be deferred indefinitely

---

## Bug ID Numbering Scheme

### Format

Bug IDs follow a strict format: `[Severity]-[Number]`

**Components:**
- **Severity Prefix:** Single letter indicating severity level
  - `C` = Critical
  - `M` = Major
  - `m` = Minor (lowercase to distinguish from Major)
- **Number:** Sequential three-digit number starting from 001

### Numbering Rules

1. **Separate sequences per severity level**
   - Critical: C-001, C-002, C-003, ...
   - Major: M-001, M-002, M-003, ...
   - Minor: m-001, m-002, m-003, ...

2. **Numbers are assigned sequentially** in order of discovery

3. **Numbers are never reused** even if bug is closed as duplicate or invalid

4. **Zero-padded to three digits** (001, not 1)

5. **No gaps in sequence** - if C-003 is a duplicate, still assign C-004 to next bug

### ID Assignment Process

**During Testing (Phase 4):**
1. Subagent discovers issue
2. Subagent performs initial severity assessment
3. Subagent assigns next available ID in that severity level
4. Subagent documents bug with assigned ID

**During Verification (Phase 5):**
1. Main session reviews all bugs
2. If severity classification changes, bug gets NEW ID in correct category
3. Old ID marked as "Reclassified to [NEW-ID]"
4. Original ID preserved in findings report with reclassification note

### Example Sequence

```
C-001: Cross-tenant data leakage in patient search
C-002: SQL injection in visit filter
C-003: [DUPLICATE of C-001] - Cross-tenant issue in different module
C-004: Authentication bypass in password reset

M-001: BMI calculation incorrect
M-002: Patient search returns wrong results
M-003: [RECLASSIFIED to C-005] - Was assessed as Major, but actually Critical
M-004: Visit form validation not enforcing required fields

m-001: Button alignment issue on patient form
m-002: Tooltip typo on vitals page
m-003: Success message disappears too quickly
```

### Tracking Conventions

**In Documentation:**
- Always reference bugs by full ID: "C-001" not "1" or "Critical-1"
- Use ID in all cross-references, traceability matrices, and reports
- Include ID in screenshot filenames: `C-001-patient-search-leak.png`

**Status Tracking:**
- Bug ID remains constant regardless of status changes
- Status is separate field that updates: Open → Fixed → Closed
- Closed bugs retain their ID for historical reference

---

## Bug Report Template

### Complete Template

Every bug documented during MS10 must include all 14 required fields:

```markdown
### Finding [ID]: [Descriptive Title]

- **Module:** [Module Name]
- **Severity:** [Critical/Major/Minor]
- **Description:** [Clear description of what is broken]
- **Steps to Reproduce:**
  1. [Step 1]
  2. [Step 2]
  3. [Step 3]
  4. [Expected result at this step vs actual result]
- **Expected Behavior:** [What should happen]
- **Actual Behavior:** [What actually happens]
- **Impact:** [Why this matters - business/clinical/technical impact]
- **Evidence:** [Screenshot references, log files, error messages]
- **Recommendation:** [How to fix - specific actionable steps]
- **Status:** [New/Verified/Fixed/Closed]
- **Discovered By:** [Subagent ID or Test Scenario ID]
- **Date Found:** [YYYY-MM-DD]
- **Priority:** [P1-Immediate/P2-High/P3-Medium/P4-Low]
```

### Field Descriptions and Requirements

#### 1. Finding ID
- **Format:** [Severity]-[Number] (e.g., C-001, M-023, m-045)
- **Required:** Yes, assigned at time of discovery
- **Purpose:** Unique identifier for tracking and cross-referencing

#### 2. Descriptive Title
- **Format:** Concise description, <100 characters
- **Required:** Yes
- **Guidelines:**
  - Start with noun or location: "Patient Search...", "Visit Form..."
  - Be specific: "Returns wrong results" not "Doesn't work"
  - Avoid vague terms: "broken", "issue", "problem"
- **Good Examples:**
  - "Patient Search Returns Cross-Tenant Results"
  - "BMI Calculation Uses Incorrect Formula"
  - "Visit Form Submit Button Misaligned"
- **Bad Examples:**
  - "Search Broken" (too vague)
  - "Issue with the patient search functionality when using multiple filters" (too long)

#### 3. Module
- **Format:** Module name from testing scope
- **Required:** Yes
- **Valid Values:**
  - Patient Management
  - Visit Management
  - Vitals & SOAP Forms
  - User Management
  - Authentication & Session Management
  - Multi-Tenant Features
  - RBAC & Permissions
  - Audit Logging
  - Template System
  - Route/Handler Mapping

#### 4. Severity
- **Format:** One of: Critical, Major, Minor
- **Required:** Yes
- **Guidelines:** Use objective criteria from Bug Categorization System section
- **Note:** May be revised during Phase 5 verification

#### 5. Description
- **Format:** 2-4 sentences, clear and complete
- **Required:** Yes
- **Guidelines:**
  - Describe what is broken, not how you discovered it
  - Include relevant context (which user role, which tenant, which conditions)
  - Avoid assumptions - state what you observed
  - Technical accuracy required
- **Example:**
  ```
  When searching for patients by last name as a user in Tenant A, the search 
  results include patients from other tenants (Tenant B and C). This violates 
  the multi-tenant isolation security model and exposes PHI across tenant 
  boundaries.
  ```

#### 6. Steps to Reproduce
- **Format:** Numbered list, detailed and specific
- **Required:** Yes
- **Guidelines:**
  - Start from known state (after login, from specific page)
  - Include exact values entered (use test data, not real PHI)
  - Number each step sequentially
  - Be specific: "Click 'Save' button" not "Save the form"
  - Include expected vs actual at key steps if helpful
  - Should be reproducible by anyone following steps
- **Quality Check:** Another person should be able to reproduce bug exactly from these steps

#### 7. Expected Behavior
- **Format:** 1-3 sentences describing correct behavior
- **Required:** Yes
- **Guidelines:**
  - Describe what SHOULD happen according to requirements/design
  - Reference specification if available
  - Be specific and testable
  - Focus on observable behavior
- **Example:**
  ```
  Search should only return patients belonging to the current user's tenant 
  (Tenant A). Query should include WHERE clause filtering by tenant_id.
  ```

#### 8. Actual Behavior
- **Format:** 1-3 sentences describing observed behavior
- **Required:** Yes
- **Guidelines:**
  - Describe exactly what you observed
  - Include error messages (exact text)
  - Include unexpected UI behavior
  - Note system state after the issue
- **Example:**
  ```
  Search returns 15 patients: 5 from Tenant A, 7 from Tenant B, and 3 from 
  Tenant C. No tenant filtering is applied to the query.
  ```

#### 9. Impact
- **Format:** 2-4 sentences explaining why this matters
- **Required:** Yes
- **Guidelines:**
  - Explain business/clinical/technical impact
  - Justify severity classification
  - Consider security, compliance, usability, data integrity
  - Be specific about consequences
- **Critical Impact Examples:**
  - "HIPAA violation - PHI exposed across tenants"
  - "Data corruption risk - duplicate MRNs violate database constraints"
  - "Core workflow blocked - cannot record patient visits"
- **Major Impact Examples:**
  - "Incorrect clinical data - BMI miscalculation could affect treatment decisions"
  - "Workflow severely degraded - requires manual workaround taking 5 extra minutes per patient"
- **Minor Impact Examples:**
  - "Cosmetic issue - slightly unprofessional appearance"
  - "Minor inconvenience - requires one extra click"

#### 10. Evidence
- **Format:** References to screenshots, logs, error messages
- **Required:** Yes (at minimum, describe what you observed)
- **Guidelines:**
  - Screenshot filenames: `[BUG-ID]-brief-description.png`
  - Log file excerpts: Include relevant lines with timestamps
  - Error messages: Exact text, full stack trace if available
  - Browser console errors: Include full error
  - Network requests: Include request/response if relevant
- **Example:**
  ```
  - Screenshot: C-001-cross-tenant-search-results.png
  - Server log: Error at 2025-01-18 14:32:15 - Query missing tenant_id filter
  - Browser console: No errors
  - Database query log: SELECT * FROM patients WHERE last_name='Smith' (missing tenant filter)
  ```

#### 11. Recommendation
- **Format:** Specific, actionable fix suggestion
- **Required:** Yes
- **Guidelines:**
  - Provide specific code change location if possible
  - Suggest fix approach, not just "fix it"
  - Consider root cause, not just symptoms
  - Mention testing needed to verify fix
- **Good Examples:**
  ```
  Add WHERE tenant_id = $current_tenant_id to patient search query in 
  internal/patient/postgres/repository.go SearchPatients() function, line 145. 
  Add integration test to verify tenant isolation in search with multi-tenant 
  test data.
  ```
  ```
  Update BMI calculation in internal/visit/vitals.go CalculateBMI() function 
  to use correct formula: weight(kg) / (height(m))^2. Current code divides 
  by height instead of height squared. Add unit test with known BMI values.
  ```
- **Bad Examples:**
  - "Fix the search" (not specific)
  - "Make it work correctly" (not actionable)

#### 12. Status
- **Format:** One of: New, Verified, Fixed, Closed
- **Required:** Yes
- **Initial Value:** New (when first discovered)
- **Updates:** Status changes as bug moves through lifecycle
- **Guidelines:** See Bug Lifecycle section for state transitions

#### 13. Discovered By
- **Format:** Subagent ID or Test Scenario ID
- **Required:** Yes
- **Valid Values:**
  - `Subagent-[Issue#]-[Module]` (e.g., Subagent-178-Patient-Module)
  - `Test-Scenario-[ID]` (e.g., Test-Scenario-TS-023)
  - `Manual-Testing` (if discovered outside subagent execution)
- **Purpose:** Traceability and credit for discovery

#### 14. Date Found
- **Format:** YYYY-MM-DD
- **Required:** Yes
- **Purpose:** Timeline tracking, metrics calculation

#### 15. Priority
- **Format:** P1-Immediate, P2-High, P3-Medium, P4-Low
- **Required:** Yes
- **Guidelines:** See Priority Assignment Guidelines section
- **Note:** Priority is assigned based on severity + other factors

---

## Bug Lifecycle and Workflow

### Four-Stage Lifecycle

Every bug moves through a defined lifecycle from discovery to closure:

```
NEW → VERIFIED → FIXED → CLOSED
  ↓       ↓         ↓       ↓
  └───────┴─────────┴───────┘
      (May loop back for re-work)
```

### Stage Definitions

#### Stage 1: NEW

**Entry Criteria:**
- Bug discovered during testing
- Initial assessment completed
- Bug report documented with all required fields

**Characteristics:**
- Status = "New"
- Has not been reviewed by main session yet
- Severity assigned by discoverer (subject to verification)
- May contain duplicates or misclassifications

**Activities:**
- Subagent documents bug using template
- Assigns initial severity and ID
- Captures evidence (screenshots, logs)
- Submits to interim findings report

**Exit Criteria:**
- Bug submitted to interim findings or main session
- Ready for verification review

**Responsible Party:** Test executor (subagent)

---

#### Stage 2: VERIFIED

**Entry Criteria:**
- Bug reviewed by main session or verification team
- Severity classification confirmed or corrected
- Reproduction steps validated
- Not a duplicate of existing bug

**Characteristics:**
- Status = "Verified"
- Severity confirmed as accurate
- Reproduction steps validated (someone else can reproduce)
- Unique (not duplicate)
- Properly categorized and prioritized

**Activities:**
- Main session reviews bug report
- Attempts to reproduce using documented steps
- Confirms severity classification (may reclassify)
- Checks for duplicates (merges if found)
- Assigns priority (P1/P2/P3/P4)
- Triages for fix/defer decision

**Exit Criteria:**
- Severity confirmed or corrected
- Reproduction confirmed
- Priority assigned
- Fix/defer decision made

**Responsible Party:** Main session / QA Lead

**Possible Outcomes:**
- **Confirmed as Verified:** Moves to fix queue
- **Reclassified:** New severity, new ID assigned, old ID marked as reclassified
- **Duplicate:** Marked as duplicate, merged with original, ID preserved for reference
- **Invalid/Cannot Reproduce:** Closed with explanation, documented in findings
- **Deferred:** Marked for future milestone with justification

---

#### Stage 3: FIXED

**Entry Criteria:**
- Bug verified and approved for fixing
- Fix implemented in code
- Developer believes issue is resolved

**Characteristics:**
- Status = "Fixed"
- Code changes made to address root cause
- Fix committed to repository
- Ready for verification testing

**Activities:**
- Developer implements fix
- Code review (if required)
- Fix committed to appropriate branch
- Developer marks bug as Fixed
- Fix verification test executed

**Exit Criteria:**
- Fix verified through re-testing
- Original reproduction steps no longer produce bug
- No new issues introduced by fix (regression testing)
- Ready for closure

**Responsible Party:** Development team, then verification tester

**Possible Outcomes:**
- **Fix Verified:** Moves to Closed
- **Fix Failed:** Returns to Verified (needs re-work)
- **Regression Introduced:** New bug created, original returns to Verified

---

#### Stage 4: CLOSED

**Entry Criteria:**
- Bug fix verified and confirmed working
- OR Bug determined invalid/duplicate/deferred with documentation

**Characteristics:**
- Status = "Closed"
- Issue fully resolved OR intentionally closed with reason
- Documented in final findings report
- Part of historical record

**Activities:**
- Final verification complete
- Bug marked as Closed in tracking
- Closure reason documented
- Metrics updated

**Exit Criteria:**
- None (terminal state)
- Bug remains in Closed state permanently

**Responsible Party:** Main session / QA Lead

**Closure Reasons:**
- **Fixed-Verified:** Bug fixed and verification confirmed
- **Duplicate:** Merged with another bug (reference original)
- **Invalid:** Cannot reproduce or not actually a bug
- **Deferred:** Intentionally not fixing, moving to future milestone
- **Won't Fix:** Decision made not to fix (with justification)

---

### Workflow Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                     BUG DISCOVERED                          │
│                           ↓                                 │
│                      [Document]                             │
│                           ↓                                 │
│                    ┌──────────┐                            │
│                    │   NEW    │                            │
│                    └──────────┘                            │
│                           ↓                                 │
│                   [Main Session Review]                     │
│                           ↓                                 │
│         ┌─────────────────┼─────────────────┐             │
│         ↓                 ↓                 ↓               │
│    [Duplicate]      [Verified]         [Invalid]           │
│         ↓                 ↓                 ↓               │
│    ┌────────┐      ┌──────────┐      ┌────────┐          │
│    │ CLOSED │      │ VERIFIED │      │ CLOSED │          │
│    └────────┘      └──────────┘      └────────┘          │
│                           ↓                                 │
│                   [Triage Decision]                         │
│                           ↓                                 │
│         ┌─────────────────┼─────────────────┐             │
│         ↓                 ↓                 ↓               │
│    [Defer]           [Fix Now]         [Won't Fix]         │
│         ↓                 ↓                 ↓               │
│    ┌────────┐      [Implement Fix]    ┌────────┐          │
│    │ CLOSED │             ↓            │ CLOSED │          │
│    └────────┘      ┌──────────┐       └────────┘          │
│                    │  FIXED   │                            │
│                    └──────────┘                            │
│                           ↓                                 │
│                  [Verification Test]                        │
│                           ↓                                 │
│         ┌─────────────────┼─────────────────┐             │
│         ↓                 ↓                 ↓               │
│   [Fix Verified]    [Fix Failed]     [Regression]          │
│         ↓                 ↓                 ↓               │
│    ┌────────┐      [Return to Dev]   [New Bug+Return]     │
│    │ CLOSED │             ↓                 ↓               │
│    └────────┘      ┌──────────┐      ┌──────────┐         │
│                    │ VERIFIED │      │ VERIFIED │         │
│                    └──────────┘      └──────────┘         │
└─────────────────────────────────────────────────────────────┘
```

### Status Transition Rules

| From Status | To Status | Trigger | Required Actions |
|-------------|-----------|---------|------------------|
| NEW | VERIFIED | Main session review confirms | Severity confirmed, priority assigned, reproduction validated |
| NEW | CLOSED | Determined invalid or duplicate | Document reason, reference original if duplicate |
| VERIFIED | FIXED | Fix implemented | Code committed, ready for verification |
| VERIFIED | CLOSED | Deferred or won't fix decision | Document decision and justification |
| FIXED | CLOSED | Fix verification successful | Re-test passes, no regression |
| FIXED | VERIFIED | Fix verification failed | Document why fix didn't work, return to development |

### Tracking in MS10

**During Phase 4 (Testing Execution):**
- All discovered bugs start in NEW status
- Documented in interim findings reports
- Accumulate in module-specific findings

**During Phase 5 (Verification):**
- Main session reviews all NEW bugs
- Transition to VERIFIED (or CLOSED if duplicate/invalid)
- Priority assigned
- Triage decisions made

**During Phase 6 (Documentation):**
- Bug status updated based on fix progress
- Final status recorded in comprehensive findings report
- Metrics calculated (count by status, severity, module)

**Post-MS10:**
- Critical bugs must be CLOSED (Fixed-Verified)
- Major bugs must be CLOSED or CLOSED (Deferred with workaround)
- Minor bugs acceptable in any status

---

## Severity Assignment Guidelines

### Decision Tree

Use this decision tree to determine severity classification:

```
START: Bug discovered
   ↓
Q1: Does it cause data loss, corruption, or cross-tenant data bleed?
   YES → CRITICAL
   NO → Continue
   ↓
Q2: Does it introduce security vulnerability or bypass authentication/authorization?
   YES → CRITICAL
   NO → Continue
   ↓
Q3: Does it cause application crash or system unavailability?
   YES → CRITICAL
   NO → Continue
   ↓
Q4: Does it prevent completion of essential clinical workflow with no workaround?
   YES → CRITICAL
   NO → Continue
   ↓
Q5: Does it violate HIPAA requirements or prevent audit logging?
   YES → CRITICAL
   NO → Continue to Major assessment
   ↓
Q6: Is a core feature completely unusable or returning incorrect results?
   YES → MAJOR
   NO → Continue
   ↓
Q7: Is there a workaround but it's significantly more difficult (5+ extra minutes)?
   YES → MAJOR
   NO → Continue
   ↓
Q8: Does it involve incorrect calculations or wrong data display affecting decisions?
   YES → MAJOR
   NO → Continue
   ↓
Q9: Is performance so poor the feature is impractical to use (>10 seconds)?
   YES → MAJOR
   NO → Continue
   ↓
Q10: Does it involve template/route errors preventing normal operation?
   YES → MAJOR
   NO → Continue to Minor
   ↓
Q11: Is it cosmetic, minor usability issue, edge case, or documentation?
   YES → MINOR
   NO → Re-evaluate (might have missed something)
```

### Severity Assessment Checklist

When assigning severity, check against these criteria:

#### Critical Checklist

Is it **at least ONE** of these?
- [ ] Data loss or corruption
- [ ] Cross-tenant data bleed
- [ ] Security vulnerability (SQL injection, XSS, auth bypass)
- [ ] Application crash or system unavailability
- [ ] Core workflow completely blocked (cannot create patient, cannot save visit)
- [ ] HIPAA violation or regulatory non-compliance
- [ ] Audit logging failure

**If YES to any:** Severity = CRITICAL

#### Major Checklist

Is it **at least ONE** of these?
- [ ] Core feature broken (search wrong results, filter doesn't work)
- [ ] Workflow severely degraded (alternative exists but takes 5+ extra minutes)
- [ ] Incorrect calculations (BMI wrong, age wrong)
- [ ] Wrong data displayed affecting clinical decisions
- [ ] Performance >10 seconds making feature impractical
- [ ] Template field mismatch preventing form submission
- [ ] Route/navigation broken (404s, wrong redirects)
- [ ] Multi-user scenario fails (concurrent edit loses data)

**If YES to any:** Severity = MAJOR

#### Minor Checklist

Is it **at least ONE** of these?
- [ ] Cosmetic issue (alignment, color, spacing)
- [ ] Minor usability inconvenience (extra click, unclear label)
- [ ] Edge case (rare condition, unusual input)
- [ ] Documentation issue (typo, missing tooltip)
- [ ] Slight performance delay (<2 seconds, doesn't prevent completion)

**If YES to any:** Severity = MINOR

### Common Misclassifications

#### Often Incorrectly Classified as Critical

**These are usually MAJOR, not Critical:**
- Feature doesn't work but system stays stable → MAJOR
- Workaround exists even if inconvenient → MAJOR
- Performance is bad but not completely unusable → MAJOR
- Form validation missing but can still submit → MAJOR
- Data displayed incorrectly but not corrupted → MAJOR

**When they become Critical:**
- If wrong data display causes incorrect clinical decisions AND no way to verify → CRITICAL
- If performance is so bad it times out (>30s) and fails → CRITICAL
- If missing validation allows data corruption → CRITICAL

#### Often Incorrectly Classified as Major

**These are usually MINOR, not Major:**
- Button slightly misaligned → MINOR
- Tooltip typo → MINOR
- Success message timing off → MINOR
- Minor color inconsistency → MINOR
- One extra click required → MINOR

**When they become Major:**
- If misalignment makes button unclickable → MAJOR
- If typo creates serious confusion affecting workflow → MAJOR
- If extra click is required hundreds of times per day → MAJOR

### Severity Modifiers

Consider these factors when borderline:

#### Upgrade Severity If:
- **Frequency:** Occurs on every use vs rarely
- **Impact Scope:** Affects all users vs one role
- **Data Sensitivity:** Involves PHI vs non-sensitive data
- **Workaround:** No workaround vs inconvenient workaround
- **Detectability:** Silent failure vs obvious error

#### Downgrade Severity If:
- **Edge Case:** Only happens under very specific rare conditions
- **Easy Workaround:** Simple alternative path exists
- **Low Usage:** Feature rarely used
- **Non-Critical Data:** Doesn't affect clinical decisions
- **Obvious to User:** User immediately notices and can avoid

### Examples by Severity

#### Critical Examples

| Issue | Why Critical |
|-------|--------------|
| Tenant A user can see Tenant B patients in search results | Cross-tenant data bleed, HIPAA violation |
| SQL injection in patient search field | Security vulnerability |
| Application crashes when saving SOAP notes | System crash, core workflow blocked |
| Password stored in plaintext in database | Security vulnerability, compliance violation |
| Audit log doesn't record user deletions | Regulatory compliance failure |

#### Major Examples

| Issue | Why Major |
|-------|-----------|
| BMI calculation uses height instead of height² | Incorrect calculation, affects clinical decisions |
| Patient search returns results in wrong order | Feature broken, displays wrong data |
| Visit form submit takes 15 seconds | Performance makes feature impractical |
| Template references .Input but handler passes .VisitInput | Template error, form won't submit |
| Nurse role can delete patients (should not be allowed) | RBAC incorrectly enforced |

#### Minor Examples

| Issue | Why Minor |
|-------|-----------|
| Submit button on patient form slightly misaligned | Cosmetic issue, doesn't affect function |
| Tooltip on vitals page has typo "weigth" instead of "weight" | Documentation typo |
| Success message after save disappears in 2 seconds (should be 5) | Minor usability inconvenience |
| Date format inconsistent (some pages MM/DD, some DD/MM) | Cosmetic inconsistency |
| Filter state not preserved when clicking back button | Minor UX issue, easy to reapply filter |

---

## Priority Assignment Guidelines

### Priority Levels

Priority is assigned AFTER severity verification, considering additional factors beyond severity:

| Priority | Label | Description | Resolution Target |
|----------|-------|-------------|-------------------|
| **P1** | Immediate | Must be fixed immediately, blocks all progress | 24-48 hours |
| **P2** | High | Must be fixed before MS10 completion | 1 week |
| **P3** | Medium | Should be fixed but can be deferred with documentation | 2-4 weeks |
| **P4** | Low | Nice to fix, acceptable to defer indefinitely | No target |

### Priority Assignment Matrix

Use severity + additional factors to determine priority:

| Severity | Default Priority | Factors that Raise Priority | Factors that Lower Priority |
|----------|------------------|---------------------------|---------------------------|
| **Critical** | P1 (Immediate) | • Affects all tenants<br>• Blocks testing progress<br>• Data loss risk<br>• Security exploit risk | • Only affects specific edge case<br>• Workaround exists (rare for Critical) |
| **Major** | P2 (High) | • Affects primary workflow<br>• No workaround<br>• Used frequently<br>• Affects multiple roles | • Workaround available<br>• Low-frequency feature<br>• Affects single role<br>• Plan to redesign area in MS11 |
| **Minor** | P4 (Low) | • High-visibility issue<br>• Easy to fix<br>• Affects all users<br>• Professional appearance | • Affects edge case<br>• Difficult to fix<br>• Low visibility<br>• Affects single page |

### Priority Decision Tree

```
START: Bug severity determined
   ↓
Is Severity = CRITICAL?
   YES → Check blocking factors
      ↓
      Blocks all tenants or blocks testing progress?
         YES → P1 (Immediate)
         NO → Check if workaround exists
            ↓
            Workaround exists? (rare for Critical)
               YES → P2 (High) [with justification]
               NO → P1 (Immediate)
   NO → Continue
   ↓
Is Severity = MAJOR?
   YES → Check workflow impact
      ↓
      Affects primary workflow with no workaround?
         YES → P2 (High)
         NO → Check usage frequency
            ↓
            Used frequently (daily) or affects multiple roles?
               YES → P2 (High)
               NO → Check workaround difficulty
                  ↓
                  Simple workaround exists?
                     YES → P3 (Medium)
                     NO → P2 (High)
   NO → Continue
   ↓
Is Severity = MINOR?
   YES → Check visibility and fix difficulty
      ↓
      High visibility AND easy to fix?
         YES → P3 (Medium)
         NO → P4 (Low)
```

### Priority Examples

#### P1 (Immediate) - Critical bugs that must be fixed NOW

| Bug | Severity | Why P1 |
|-----|----------|---------|
| C-001: Cross-tenant data leak in patient search | Critical | Affects all tenants, HIPAA violation, blocks MS9 deployment |
| C-002: SQL injection in visit filter | Critical | Active security vulnerability, exploitable, compliance risk |
| C-003: Application crashes on SOAP note save | Critical | Blocks core clinical workflow, affects all users daily |

#### P2 (High) - Major bugs or less-urgent Critical bugs

| Bug | Severity | Why P2 |
|-----|----------|---------|
| C-004: Session timeout doesn't work (edge case condition) | Critical | Security issue but only under specific conditions, workaround: manual logout |
| M-001: BMI calculation incorrect | Major | Affects clinical decisions, used frequently, no workaround |
| M-002: Patient search returns wrong results | Major | Primary feature broken, affects all users, no workaround |

#### P3 (Medium) - Major bugs with workarounds or high-visibility Minor bugs

| Bug | Severity | Why P3 |
|-----|----------|---------|
| M-010: Visit filter by date broken | Major | Workaround exists (use search instead), affects reporting workflow |
| M-011: Template field mismatch on rarely-used form | Major | Low-frequency feature, simple workaround (use different form) |
| m-015: Patient form submit button misaligned | Minor | High visibility (all users see it), easy fix, professional appearance |

#### P4 (Low) - Minor bugs acceptable to defer

| Bug | Severity | Why P4 |
|-----|----------|---------|
| m-001: Tooltip typo on vitals page | Minor | Low visibility, cosmetic, low priority |
| m-002: Date format inconsistent across pages | Minor | Minor inconsistency, doesn't affect function |
| m-003: Success message timing slightly off | Minor | Minor UX issue, low impact |

### Priority Override Rules

**Can only raise priority, not lower:**
- Project owner can raise any bug priority
- Cannot lower Critical bug below P2
- Cannot lower Major bug affecting primary workflow below P2
- Security/compliance bugs default to higher priority

**Requires justification:**
- Lowering Critical bug to P2 (must document why not P1)
- Raising Minor bug to P2 or P1 (must explain business justification)
- Any deviation from default priority matrix

---

## Bug Triage Process

### Triage Overview

Bug triage is the process of reviewing, validating, categorizing, and prioritizing bugs discovered during testing. Triage occurs during Phase 5 (Verification) after Phase 4 (Testing Execution) completes.

**Triage Goals:**
1. Validate all bugs are legitimate and reproducible
2. Confirm severity classifications are accurate
3. Identify and merge duplicate bugs
4. Assign priorities for fix scheduling
5. Make fix/defer decisions for each bug
6. Create fix plan for P1/P2 bugs

### Triage Team

**Triage Lead:** Main session / QA Lead  
**Participants:**
- Development lead (for technical assessment)
- Product owner (for business impact assessment)
- Security lead (for security-related bugs)

### Triage Schedule

**Phase 5, Day 1-2:**
- Review all bugs from Phase 4 testing
- Validate Critical bugs first (highest priority)
- Then Major bugs
- Finally Minor bugs if time allows

**Triage Sessions:**
- Session 1: All Critical bugs (immediate attention)
- Session 2: All Major bugs (high priority)
- Session 3: All Minor bugs (lower priority, may defer)

### Triage Process Steps

#### Step 1: Gather All Bugs

**Input:** Interim findings reports from all Phase 4 subagents

**Activities:**
1. Collect all bug reports from subagent interim findings
2. Compile into single master list
3. Sort by severity (Critical first, then Major, then Minor)
4. Initial count: Total bugs by severity

**Output:** Master bug list ready for review

---

#### Step 2: Review Each Bug

For each bug in the master list (starting with Critical):

**Review Checklist:**
- [ ] Bug report complete (all 14 required fields present)
- [ ] Description is clear and specific
- [ ] Steps to reproduce are detailed enough
- [ ] Expected vs actual behavior clearly stated
- [ ] Evidence provided (screenshots/logs referenced)
- [ ] Severity assessment has justification

**Actions:**
- If incomplete: Request additional information from discoverer
- If unclear: Schedule reproduction attempt
- If complete: Proceed to reproduction

---

#### Step 3: Attempt Reproduction

**Purpose:** Verify bug is legitimate and reproducible

**Process:**
1. Follow reproduction steps exactly as documented
2. Verify expected behavior doesn't occur
3. Verify actual behavior matches description
4. Capture additional evidence if helpful

**Outcomes:**
- **Reproduced:** Bug confirmed, proceed to severity validation
- **Cannot Reproduce:** 
  - Return to discoverer for clarification
  - Attempt reproduction again with updated steps
  - If still cannot reproduce after 2 attempts, close as "Cannot Reproduce"
- **Different Result:**
  - Update bug description with actual findings
  - Adjust severity if needed
  - Proceed to severity validation

**Documentation:**
Add reproduction verification note to bug:
```markdown
**Reproduction Verified:** [YYYY-MM-DD] by [Name]
- Followed steps 1-5 as documented
- Confirmed: [describe what you confirmed]
- Result matches reported actual behavior
```

---

#### Step 4: Validate Severity

**Purpose:** Confirm severity classification is accurate using objective criteria

**Process:**
1. Review severity criteria from Bug Categorization System
2. Check bug against Critical criteria (data loss, security, crash, etc.)
3. If not Critical, check against Major criteria
4. If not Major, classify as Minor
5. Document justification for classification

**Outcomes:**
- **Severity Confirmed:** Retain current severity and ID
- **Severity Changed:** 
  - Assign new ID in correct severity category
  - Mark old ID as "Reclassified to [NEW-ID]"
  - Document reason for reclassification
  - Update bug report with new severity

**Reclassification Example:**
```markdown
### Finding M-003: [RECLASSIFIED to C-005]

**Original Assessment:** Major - Feature broken
**New Assessment:** Critical - Causes data corruption
**Reclassification Reason:** Further investigation revealed this bug causes 
database constraint violation leading to data corruption, meeting Critical 
criteria for data integrity impact.
**See:** C-005 for current bug tracking
```

---

#### Step 5: Check for Duplicates

**Purpose:** Identify duplicate bugs and merge into single record

**Process:**
1. Compare bug description with all previously reviewed bugs
2. Check if same root cause even if different symptoms
3. If duplicate found, determine which report is more complete
4. Merge duplicate into primary bug report
5. Mark duplicate ID with reference to primary

**Duplicate Identification:**
- Same module + same feature + same behavior = likely duplicate
- Different discovery path but same root cause = duplicate
- Similar symptoms but different root cause = NOT duplicate

**Merge Process:**
1. Keep the more complete/detailed report as primary
2. Add note to primary: "Also reported as [duplicate-ID] by [discoverer]"
3. Mark duplicate with status: "Duplicate of [primary-ID]"
4. Preserve duplicate ID in tracking (don't reuse)

**Duplicate Example:**
```markdown
### Finding C-003: [DUPLICATE of C-001]

**Original Report:** Cross-tenant data leak in visit search
**Primary Report:** C-001 - Cross-tenant data leak in patient search
**Merge Reason:** Same root cause - missing tenant_id filter in base 
repository SearchBase() function affects both patient and visit search.
**See:** C-001 for tracking and resolution
**Discovered By:** Subagent-179-Visit-Module (reported separately but same issue)
```

---

#### Step 6: Assign Priority

**Purpose:** Determine fix priority using Priority Assignment Guidelines

**Process:**
1. Start with default priority for severity level
2. Consider priority modifiers (frequency, impact scope, workarounds)
3. Use priority decision tree if borderline
4. Assign P1/P2/P3/P4
5. Document priority justification

**Priority Documentation:**
Add priority with justification:
```markdown
**Priority:** P1 (Immediate)
**Priority Justification:** Critical security vulnerability affecting all 
tenants, exploitable via public search interface, no workaround exists, 
blocks MS9 deployment until resolved.
```

---

#### Step 7: Make Fix/Defer Decision

**Purpose:** Decide whether to fix during MS10 or defer to future milestone

**Decision Criteria:**

**MUST FIX (No choice):**
- All P1 bugs (Critical, immediate)
- All Critical bugs (zero tolerance)

**SHOULD FIX (Strong preference):**
- P2 bugs (Major affecting primary workflows)
- Major bugs with no workaround
- Bugs blocking MS9 deployment

**CAN DEFER (With justification):**
- P3/P4 bugs (Major with workaround, Minor bugs)
- Maximum 5 Major bugs can be deferred
- Must document workaround and impact for deferred Major bugs

**Decision Documentation:**
```markdown
**Fix Decision:** Fix Now
**Target Timeline:** 48 hours
**Assigned To:** [Developer name]
**Verification Test:** Rerun TS-012 patient search with multi-tenant data

OR

**Fix Decision:** Defer to MS11
**Defer Reason:** Major bug but simple workaround exists (use advanced search 
instead of quick search). Low frequency usage (5% of searches). Fix requires 
significant refactoring of search architecture planned for MS11.
**Workaround:** Use Advanced Search page instead of Quick Search widget. 
Advanced Search has correct date range filtering.
**Impact:** Minor inconvenience - requires 2 extra clicks, adds ~10 seconds 
per search. Affects approximately 5 searches per day across all users.
```

---

#### Step 8: Update Bug Status

**Purpose:** Set correct status based on triage outcome

**Status Updates:**

| Triage Outcome | New Status | Actions Required |
|----------------|------------|------------------|
| Confirmed, fix approved | VERIFIED | Add to fix queue, assign developer |
| Confirmed, deferred | CLOSED (Deferred) | Document workaround and defer reason |
| Duplicate | CLOSED (Duplicate) | Reference primary bug, merge details |
| Cannot reproduce | CLOSED (Invalid) | Document reproduction attempts |
| Won't fix | CLOSED (Won't Fix) | Document justification |

---

#### Step 9: Create Fix Plan

**Purpose:** For all P1/P2 bugs approved for fixing, create action plan

**Fix Plan Template:**
```markdown
## Fix Plan for [BUG-ID]: [Title]

**Priority:** P1/P2
**Target Resolution:** [Date]
**Assigned To:** [Developer]

**Root Cause:**
[Technical analysis of what causes the bug]

**Proposed Fix:**
1. [Step 1 - specific code change]
2. [Step 2 - specific code change]
3. [Step 3 - testing approach]

**Files to Change:**
- [file1.go] - [what changes]
- [file2.go] - [what changes]

**Testing Required:**
- Unit test: [describe test]
- Integration test: [describe test]
- Regression test: [which existing tests to rerun]

**Verification:**
- Rerun test scenario [TS-XXX]
- Verify reproduction steps no longer produce bug
- Confirm no regression in related features

**Estimated Effort:** [hours/days]
**Risk Level:** [Low/Medium/High]
```

---

### Triage Outputs

At the end of triage process, produce:

1. **Validated Bug List**
   - All bugs reviewed and status updated
   - Duplicates merged
   - Severity confirmed
   - Priority assigned

2. **Fix Plan**
   - P1 bugs: Fix plan and assignments
   - P2 bugs: Fix plan and timeline
   - P3/P4 bugs: Defer decisions documented

3. **Triage Summary Report**
   ```markdown
   ## Triage Summary - [Date]
   
   **Total Bugs Reviewed:** [number]
   
   **By Severity:**
   - Critical: [count] ([X] confirmed, [Y] reclassified, [Z] duplicates)
   - Major: [count] ([X] confirmed, [Y] reclassified, [Z] duplicates)
   - Minor: [count] ([X] confirmed, [Y] reclassified, [Z] duplicates)
   
   **By Status After Triage:**
   - Verified (fix approved): [count]
   - Closed (duplicate): [count]
   - Closed (cannot reproduce): [count]
   - Closed (deferred): [count]
   
   **By Priority:**
   - P1 (Immediate): [count] - [must fix in 48 hours]
   - P2 (High): [count] - [must fix before MS10 completion]
   - P3 (Medium): [count] - [deferred to MS11]
   - P4 (Low): [count] - [deferred indefinitely]
   
   **Fix Plan:**
   - Bugs assigned for immediate fix: [count]
   - Estimated fix completion: [date]
   - Deferred bugs: [count] ([X] with documented workarounds)
   
   **MS9 Blockers:**
   - Critical bugs remaining: [count] - [MUST BE ZERO]
   - Major bugs remaining: [count] - [Max 5 allowed if deferred with workarounds]
   
   **MS9 Readiness:** [GO / NO-GO / CONDITIONAL]
   ```

---

## Quick Reference Templates

### Template 1: Critical Bug Report (Full Detail Required)

```markdown
### Finding C-XXX: [Descriptive Title Under 100 Chars]

- **Module:** [Patient Management / Visit Management / Vitals & SOAP / User Management / Authentication / Multi-Tenant / RBAC / Audit / Template / Route]
- **Severity:** Critical
- **Description:** [2-4 sentences: What is broken, under what conditions, why it's critical]
- **Steps to Reproduce:**
  1. [Step 1 - start from known state]
  2. [Step 2 - specific action with exact values]
  3. [Step 3 - specific action]
  4. [Step 4 - observe result]
- **Expected Behavior:** [1-3 sentences: what should happen]
- **Actual Behavior:** [1-3 sentences: what actually happens, include error messages]
- **Impact:** [2-4 sentences: Why this is Critical - data loss, security, crash, workflow blocked, compliance]
- **Evidence:** 
  - Screenshot: [filename.png]
  - Log: [log excerpt or file reference]
  - Error: [exact error message]
  - [Other evidence]
- **Recommendation:** [Specific fix: which file, which function, what change, what testing]
- **Status:** New
- **Discovered By:** [Subagent-###-Module-Name or Test-Scenario-TS-###]
- **Date Found:** YYYY-MM-DD
- **Priority:** [P1-Immediate / P2-High]
```

---

### Template 2: Major Bug Report (Detailed)

```markdown
### Finding M-XXX: [Descriptive Title Under 100 Chars]

- **Module:** [Module Name]
- **Severity:** Major
- **Description:** [2-4 sentences: What feature is broken, impact on workflow]
- **Steps to Reproduce:**
  1. [Step 1]
  2. [Step 2]
  3. [Step 3]
- **Expected Behavior:** [What should happen]
- **Actual Behavior:** [What actually happens]
- **Impact:** [Why this is Major - feature broken, workflow degraded, data wrong, performance]
- **Evidence:** 
  - Screenshot: [filename.png]
  - [Other evidence]
- **Recommendation:** [Specific fix approach]
- **Status:** New
- **Discovered By:** [Subagent or Test Scenario]
- **Date Found:** YYYY-MM-DD
- **Priority:** [P2-High / P3-Medium]
```

---

### Template 3: Minor Bug Report (Concise)

```markdown
### Finding m-XXX: [Descriptive Title]

- **Module:** [Module Name]
- **Severity:** Minor
- **Description:** [1-2 sentences: cosmetic/usability issue]
- **Impact:** [Brief impact statement]
- **Evidence:** [Screenshot if applicable]
- **Recommendation:** [Brief fix suggestion]
- **Status:** New
- **Discovered By:** [Subagent or Test Scenario]
- **Date Found:** YYYY-MM-DD
- **Priority:** P4-Low
```

---

### Template 4: Bug Discovered During Testing (Quick Capture)

Use this template during active testing to quickly capture bugs, then fill in complete template later:

```markdown
## QUICK BUG CAPTURE - [Module] - [Timestamp]

**What:** [One sentence - what's broken]

**Where:** [Which page/feature/form]

**How to reproduce:** [Quick steps]

**Screenshot:** [filename]

**Severity guess:** [Critical / Major / Minor - will verify later]

**Notes:** [Any other observations]

---
TO DO: Fill in complete bug report template after testing session
```

---

### Template 5: Duplicate Bug Reference

```markdown
### Finding [ID]: [DUPLICATE of [PRIMARY-ID]]

**Original Report:** [Brief description of this duplicate report]
**Primary Report:** [PRIMARY-ID] - [Primary bug title]
**Merge Reason:** [Why these are the same bug - same root cause]
**See:** [PRIMARY-ID] for tracking and resolution
**Discovered By:** [Subagent] (reported separately but same issue)
**Date Found:** YYYY-MM-DD
```

---

### Template 6: Reclassified Bug Reference

```markdown
### Finding [OLD-ID]: [RECLASSIFIED to [NEW-ID]]

**Original Assessment:** [Old Severity] - [Brief reason]
**New Assessment:** [New Severity] - [Brief reason]
**Reclassification Reason:** [Detailed explanation of why severity changed]
**See:** [NEW-ID] for current bug tracking
**Date Reclassified:** YYYY-MM-DD
```

---

### Template 7: Fix Plan

```markdown
## Fix Plan for [BUG-ID]: [Title]

**Priority:** [P1/P2/P3/P4]
**Target Resolution:** YYYY-MM-DD
**Assigned To:** [Developer name]

**Root Cause:**
[Technical analysis]

**Proposed Fix:**
1. [Specific change 1]
2. [Specific change 2]
3. [Testing approach]

**Files to Change:**
- [file1] - [what changes]
- [file2] - [what changes]

**Testing Required:**
- Unit test: [describe]
- Integration test: [describe]
- Regression: [what to retest]

**Verification:**
- Rerun [Test Scenario ID]
- Verify [specific checks]

**Estimated Effort:** [hours/days]
**Risk Level:** [Low/Medium/High]
```

---

### Template 8: Deferred Bug Documentation

```markdown
### Finding [BUG-ID]: [Title] - DEFERRED to MS11

- **Module:** [Module Name]
- **Severity:** [Major/Minor]
- **Description:** [What's broken]
- **Status:** Closed (Deferred)
- **Priority:** [P3/P4]

**Defer Decision:**
**Defer Reason:** [Why deferring - workaround exists, low priority, planned refactor, etc.]

**Workaround:** [Step-by-step workaround users can follow]
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Impact of Deferral:** [What users will experience, how often, severity of inconvenience]

**Recommended Fix Timeline:** [MS11 / MS12 / Future]
**Deferred By:** [Name]
**Date Deferred:** YYYY-MM-DD
```

---

## Example Bug Reports

### Example 1: Critical Bug - Cross-Tenant Data Leak

```markdown
### Finding C-001: Patient Search Returns Cross-Tenant Results

- **Module:** Patient Management
- **Severity:** Critical
- **Description:** When searching for patients by last name as a user logged into Tenant A, the search results include patients from other tenants (Tenant B and Tenant C). This violates the multi-tenant isolation security model and exposes PHI across tenant boundaries, constituting a HIPAA violation.
- **Steps to Reproduce:**
  1. Login as user "doctor@clinica.com" (Tenant A - "Clinic A")
  2. Navigate to Patients page (http://localhost:8080/patients)
  3. Enter "Smith" in the search field
  4. Click "Search" button
  5. Observe results list
- **Expected Behavior:** Search should only return patients belonging to Tenant A. Query should include WHERE clause filtering by tenant_id = 'tenant-a'. For test data: should return only 3 patients (John Smith, Jane Smith, Bob Smith from Clinic A).
- **Actual Behavior:** Search returns 15 patients named Smith: 5 from Tenant A, 7 from Tenant B (Clinic B), and 3 from Tenant C (Clinic C). Database query executed: SELECT * FROM patients WHERE last_name = 'Smith' (missing tenant_id filter).
- **Impact:** CRITICAL - PHI exposure across tenants. HIPAA technical safeguards violation. Complete failure of multi-tenant isolation security model. Tenant A users can view sensitive patient data belonging to Tenant B and C including names, DOB, MRN, addresses, phone numbers. This is a data breach requiring notification under HIPAA. System cannot be deployed to production with this vulnerability. Affects all search operations across the application.
- **Evidence:** 
  - Screenshot: C-001-cross-tenant-search-results.png (shows 15 results from 3 different tenants)
  - Server log: 2025-01-18 14:32:15 - Query executed: SELECT * FROM patients WHERE last_name = $1 (missing tenant filter)
  - Database query log: No tenant_id in WHERE clause
  - Browser console: No errors (silent security failure)
- **Recommendation:** Add WHERE tenant_id = $current_tenant_id to patient search query in internal/patient/postgres/repository.go SearchPatients() function at line 145. The base repository SearchBase() function also needs tenant filter added as this affects all entity searches. Add integration test file: internal/patient/postgres/repository_multitenant_test.go to verify tenant isolation with multi-tenant test data. Test must verify: (1) Tenant A search returns only Tenant A patients, (2) Tenant B search returns only Tenant B patients, (3) Cross-tenant query fails with error.
- **Status:** New
- **Discovered By:** Subagent-178-Patient-Module
- **Date Found:** 2025-01-18
- **Priority:** P1-Immediate

**Priority Justification:** Critical security vulnerability affecting all tenants, exploitable via public search interface, no workaround exists, HIPAA violation, blocks MS9 deployment until resolved. Must fix within 24-48 hours.
```

---

### Example 2: Critical Bug - SQL Injection

```markdown
### Finding C-002: SQL Injection Vulnerability in Visit Filter

- **Module:** Visit Management
- **Severity:** Critical
- **Description:** The visit list filter by status is vulnerable to SQL injection. User input from status dropdown is concatenated directly into SQL query without parameterization or sanitization. Attacker can inject arbitrary SQL to extract data, modify records, or execute administrative commands.
- **Steps to Reproduce:**
  1. Login as any user
  2. Navigate to Visits page (http://localhost:8080/visits)
  3. Open browser developer console
  4. Modify the status dropdown value using console: 
     `document.getElementById('status-filter').value = "complete' OR '1'='1"`
  5. Click "Filter" button
  6. Observe query returns all visits regardless of status
  7. More malicious payload: `complete'; DROP TABLE visits; --`
- **Expected Behavior:** Filter should use parameterized query: SELECT * FROM visits WHERE status = $1 AND tenant_id = $2. User input should be treated as data parameter, not executable SQL. Malicious input should be safely escaped and return no results.
- **Actual Behavior:** Filter concatenates user input directly: SELECT * FROM visits WHERE status = '" + userInput + "' AND tenant_id = '" + tenantId + "'. Payload `complete' OR '1'='1` returns all visits (bypasses filter). Payload with DROP TABLE would execute (tested in read-only environment, not executed in live database).
- **Impact:** CRITICAL - Active SQL injection vulnerability. Attacker can: (1) Extract all patient/visit data from database, (2) Modify or delete records, (3) Bypass authentication and authorization, (4) Execute administrative database commands, (5) Potentially access operating system through database functions. This is a severe security vulnerability that could lead to complete system compromise and data breach. Exploitable by any authenticated user. Blocks production deployment.
- **Evidence:**
  - Screenshot: C-002-sql-injection-proof-of-concept.png (shows OR 1=1 bypassing filter)
  - Code: internal/visit/postgres/repository.go line 89: `query := "SELECT * FROM visits WHERE status = '" + status + "'"`
  - Server log: SQL query logged showing unsanitized user input
  - Database query log: Shows dangerous query structure
- **Recommendation:** IMMEDIATE fix required. Replace string concatenation with parameterized query in internal/visit/postgres/repository.go FilterByStatus() function line 89. Change from: `query := "SELECT * FROM visits WHERE status = '" + status + "'"` to: `query := "SELECT * FROM visits WHERE status = $1 AND tenant_id = $2"` with `db.Query(query, status, tenantID)`. Review ALL database queries in codebase for similar vulnerabilities (grep for string concatenation in queries). Add SQL injection test to security test suite. Consider implementing query builder or ORM to prevent future SQL injection.
- **Status:** New
- **Discovered By:** Subagent-179-Visit-Module
- **Date Found:** 2025-01-18
- **Priority:** P1-Immediate

**Priority Justification:** Active exploitable SQL injection vulnerability. Severe security risk. Could lead to complete system compromise. Must fix immediately before any further testing or deployment.
```

---

### Example 3: Major Bug - Incorrect Calculation

```markdown
### Finding M-001: BMI Calculation Uses Incorrect Formula

- **Module:** Vitals & SOAP Forms
- **Severity:** Major
- **Description:** The BMI calculation in the vitals form uses an incorrect formula. Current code divides weight by height instead of weight by height-squared, resulting in grossly incorrect BMI values that could affect clinical decision-making.
- **Steps to Reproduce:**
  1. Login as doctor
  2. Navigate to any visit
  3. Click "Record Vitals"
  4. Enter: Weight = 70 kg, Height = 1.75 m
  5. Submit form
  6. Observe calculated BMI
- **Expected Behavior:** BMI should be calculated as: weight (kg) / height (m)². For 70kg and 1.75m: BMI = 70 / (1.75 × 1.75) = 70 / 3.0625 = 22.86 (normal weight range). This is the standard BMI formula used by CDC and WHO.
- **Actual Behavior:** BMI is calculated as: weight / height. For 70kg and 1.75m: BMI = 70 / 1.75 = 40.0 (displayed as obese when patient is actually normal weight). Severely overestimates BMI for all patients.
- **Impact:** MAJOR - Incorrect clinical data displayed to physicians. BMI is used for clinical decision-making including medication dosing, surgery risk assessment, and health counseling. All BMI values in system are approximately 2.5x higher than correct values, causing all patients to appear overweight or obese. This could lead to unnecessary interventions, incorrect diagnoses, or inappropriate treatment plans. Affects every vitals entry since feature launch.
- **Evidence:**
  - Screenshot: M-001-incorrect-bmi-calculation.png (shows BMI=40.0 for normal weight patient)
  - Code: internal/visit/vitals.go line 234: `bmi := weight / height` (should be `weight / (height * height)`)
  - Test: Manual calculation confirms incorrect formula
  - Database: SELECT bmi FROM vitals shows all BMI values ~2.5x too high
- **Recommendation:** Fix BMI formula in internal/visit/vitals.go CalculateBMI() function line 234. Change from: `bmi := weight / height` to: `bmi := weight / (height * height)`. Add unit test with known BMI values to prevent regression. Consider batch update to recalculate all existing BMI values in database (optional, could leave historical data as-is with note). Add validation to ensure height > 0 to prevent division by zero.
- **Status:** New
- **Discovered By:** Subagent-180-Vitals-SOAP-Module
- **Date Found:** 2025-01-18
- **Priority:** P2-High

**Priority Justification:** Affects clinical decision-making, used frequently (every vitals entry), no workaround, incorrect data already in database, must fix before MS9 deployment.
```

---

### Example 4: Major Bug - Template Field Mismatch

```markdown
### Finding M-002: Visit Form Template Field Mismatch Prevents Submission

- **Module:** Template System
- **Severity:** Major
- **Description:** Visit form template references field `.Input.VisitDate` but the handler passes data as `.VisitInput.Date`, causing template rendering to fail and form submission to return "field not found" error. This prevents visit creation through the web interface.
- **Steps to Reproduce:**
  1. Login as doctor
  2. Navigate to Patients page
  3. Select any patient
  4. Click "New Visit" button
  5. Fill in visit form: Date = 2025-01-18, Type = "Follow-up", Status = "Scheduled"
  6. Click "Create Visit" button
  7. Observe error message
- **Expected Behavior:** Form should submit successfully, visit should be created in database, user redirected to visit detail page with success message "Visit created successfully".
- **Actual Behavior:** Form submission fails with error: "Template execution error: field 'VisitDate' not found in .Input". Page reloads with blank form, no visit created, no data saved.
- **Impact:** MAJOR - Core feature completely broken. Cannot create visits through web interface, which is the primary method for visit creation. Affects all users (doctors, nurses, receptionists) attempting to schedule or record visits. No workaround via UI (must use direct database INSERT which is not acceptable for production). Blocks primary clinical workflow.
- **Evidence:**
  - Screenshot: M-002-visit-form-error.png (shows "field not found" error)
  - Template: internal/web/templates/visit_form.html line 45: `<input name="{{.Input.VisitDate}}">`
  - Handler: internal/web/visits.go line 123: `data := PageData{VisitInput: visitInput}`
  - Server log: Template execution error logged
  - Expected: Template should reference `{{.VisitInput.Date}}` to match handler struct
- **Recommendation:** Update template field references in internal/web/templates/visit_form.html. Change from: `{{.Input.VisitDate}}` to: `{{.VisitInput.Date}}`. Review all visit templates for similar mismatches (visit_detail.html, visit_list.html). Run template validation test to catch field mismatches before deployment. Consider implementing template linter as part of CI/CD pipeline to prevent future mismatches.
- **Status:** New
- **Discovered By:** Subagent-183-Template-Consistency-Module
- **Date Found:** 2025-01-18
- **Priority:** P2-High

**Priority Justification:** Core feature completely broken, affects all users, no UI workaround exists, blocks primary clinical workflow, must fix before MS9 deployment.
```

---

### Example 5: Minor Bug - Cosmetic Issue

```markdown
### Finding m-001: Submit Button Misaligned on Patient Form

- **Module:** Patient Management
- **Severity:** Minor
- **Description:** The "Save Patient" submit button on the patient edit form is misaligned, appearing 10 pixels to the left compared to other form buttons across the application. This is a cosmetic inconsistency that doesn't affect functionality.
- **Impact:** Minor visual inconsistency creates slightly unprofessional appearance. Does not affect functionality - button is still clickable and form submission works correctly. Low priority cosmetic issue.
- **Evidence:** Screenshot m-001-button-misalignment.png (shows button position compared to cancel button)
- **Recommendation:** Update CSS for submit button in internal/web/templates/patient_form.html or corresponding stylesheet. Add margin-left: 10px to align with other buttons. Quick fix, 5 minutes.
- **Status:** New
- **Discovered By:** Subagent-178-Patient-Module
- **Date Found:** 2025-01-18
- **Priority:** P4-Low
```

---

### Example 6: Minor Bug - Documentation Error

```markdown
### Finding m-002: Tooltip Typo on Vitals Form

- **Module:** Vitals & SOAP Forms
- **Severity:** Minor
- **Description:** The tooltip for the Weight field on the vitals form has a typo: "Enter patient weigth in kg" (missing 'h' in weight). Minor documentation/text error.
- **Impact:** Minor typo in help text. Slightly unprofessional but doesn't affect functionality or understanding. Users can still understand the field purpose.
- **Evidence:** Screenshot m-002-tooltip-typo.png
- **Recommendation:** Fix typo in internal/web/templates/vitals_form.html line 67. Change "weigth" to "weight". 1-minute fix.
- **Status:** New
- **Discovered By:** Subagent-180-Vitals-SOAP-Module
- **Date Found:** 2025-01-18
- **Priority:** P4-Low
```

---

## Best Practices

### For Bug Discovery (During Testing)

1. **Capture Immediately**
   - Document bug as soon as you discover it
   - Don't rely on memory - write it down now
   - Use quick capture template if in middle of testing

2. **Be Specific**
   - Use exact values: "Patient ID 123" not "some patient"
   - Use exact text: "Error: null pointer" not "some error"
   - Include exact steps: "Click Save button" not "save the form"

3. **Gather Evidence**
   - Screenshot immediately (before state changes)
   - Copy error messages (full text)
   - Note browser console errors
   - Save relevant log excerpts

4. **Test Reproducibility**
   - Try to reproduce bug yourself before documenting
   - If can reproduce 2+ times, it's reproducible
   - If intermittent, note conditions when it occurs

5. **Assess Severity Carefully**
   - Use objective criteria, not gut feeling
   - When in doubt, assess higher and let triage adjust
   - Document why you chose that severity

### For Bug Documentation

1. **Complete All Fields**
   - Every required field must have content
   - No "TBD" or "TODO" markers
   - If information unavailable, explain why

2. **Write for Others**
   - Assume reader has no context
   - Don't reference "above" or "earlier"
   - Make bug report self-contained

3. **Be Objective**
   - State facts, not opinions
   - Avoid "seems like" or "appears to"
   - If unsure, say "unable to confirm"

4. **Use Consistent Format**
   - Follow templates exactly
   - Use standard field names
   - Follow date format (YYYY-MM-DD)
   - Use proper ID format (C-001, M-001, m-001)

5. **Link Related Items**
   - Reference test scenario that found it
   - Link to related bugs if applicable
   - Cross-reference module/feature IDs

### For Severity Assessment

1. **Use Decision Tree**
   - Start with Critical criteria
   - Work down to Minor
   - Don't skip levels

2. **Check Multiple Criteria**
   - Bug may meet multiple criteria
   - Most severe classification wins
   - Document which criteria it meets

3. **Consider Impact**
   - Data loss/corruption → Critical
   - Security vulnerability → Critical
   - Feature broken → Major
   - Cosmetic issue → Minor

4. **Think About Workarounds**
   - No workaround → Higher severity
   - Easy workaround → May lower severity
   - Document workaround if exists

5. **When In Doubt**
   - Assess higher severity
   - Let triage process adjust
   - Document uncertainty

### For Bug Triage

1. **Review Systematically**
   - Start with Critical bugs first
   - Review in severity order
   - Don't skip validation steps

2. **Attempt Reproduction**
   - Follow steps exactly as written
   - Use same test data if possible
   - Document reproduction result

3. **Check for Duplicates**
   - Compare with all reviewed bugs
   - Look for same root cause
   - Merge early to avoid confusion

4. **Be Consistent**
   - Apply same criteria to all bugs
   - Don't let bug fatigue lower standards
   - Document decisions

5. **Communicate Decisions**
   - Document fix/defer decision
   - Explain reasoning
   - Update stakeholders on Critical bugs

### For Writing Recommendations

1. **Be Specific**
   - Name the file to change
   - Identify the function/line number
   - Describe the exact change needed

2. **Consider Root Cause**
   - Fix the cause, not the symptom
   - Think about why bug exists
   - Prevent similar bugs

3. **Include Testing**
   - Recommend verification approach
   - Suggest regression tests
   - Identify what to retest

4. **Assess Risk**
   - Note if fix could break other things
   - Identify dependencies
   - Suggest careful testing approach

5. **Provide Options**
   - If multiple fix approaches, list them
   - Note pros/cons of each
   - Recommend best approach

### Common Mistakes to Avoid

**❌ Don't:**
- Use vague descriptions: "it's broken", "doesn't work"
- Skip reproduction steps: "just try it"
- Forget screenshots/evidence
- Mix multiple bugs in one report
- Assign severity based on "how annoyed I am"
- Skip fields in template
- Write reproduction steps that only you can follow
- Assume everyone knows the context
- Over-classify everything as Critical
- Under-classify security issues

**✅ Do:**
- Use specific, concrete descriptions
- Provide detailed, numbered reproduction steps
- Capture screenshots and logs
- One bug per report
- Use objective severity criteria
- Complete all template fields
- Write steps anyone can follow
- Make each bug report self-contained
- Use severity criteria objectively
- Escalate all security concerns

---

## Document Status

**Status:** ✅ Complete  
**Date Completed:** 2025-01-16  
**Author:** Main Session  
**Phase:** Phase 3 - Design  
**Issue:** #176  

**Next Action:** This document will be used by Phase 4 subagents during testing execution to document all bugs discovered.

**Related Documents:**
- Success Criteria and Quality Standards (#169)
- Deliverables Specification (#170)
- Master Test Plan (#174)
- Detailed Test Scenarios (#175)

---

**Document Version:** 1.0  
**Last Updated:** 2025-01-16  
**Review Date:** At start of Phase 4 (before testing begins)
