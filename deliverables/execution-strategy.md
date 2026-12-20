# MS10 Parallel/Sequential Execution Strategy

**Issue:** #177  
**Date:** 2025-01-16  
**Status:** Complete  
**Related Documents:**
- Testing Strategy (#173): D:\Native\.pm\deliverables\testing-strategy.md
- Testing Constraints (#172): D:\Native\.pm\deliverables\testing-constraints.md
- Testing Scope Inventory (#168): D:\Native\.pm\deliverables\testing-scope-inventory.md

---

## Executive Summary

This document defines the detailed execution strategy for MS10 Phase 4 Testing Execution, orchestrating 11 parallel subagents to execute 500-800 test scenarios across 42 feature groups within a 5-day window (Days 6-10 of the MS10 timeline). The strategy maximizes parallelism through intelligent grouping of independent modules, sequences dependent integration tests, and provides comprehensive monitoring, validation, and recovery mechanisms to ensure 90%+ test coverage with zero critical bugs.

**Core Strategy:**
- **Parallel Group 1:** 4 independent module subagents (Patient, Visit, User, Auth) - Days 6-8
- **Parallel Group 2:** 3 code analysis subagents (Templates, Routes, Imports) - Days 6-7
- **Sequential Group:** 3 integration subagents (Journey tests) - Days 9-10
- **Total Parallelism:** Up to 7 concurrent subagents, 75% time reduction
- **Coordination:** Centralized orchestration with real-time monitoring and adaptive scheduling

**Expected Outcomes:**
- 11 test execution issues completed in 5 days (vs 15+ days sequential)
- 500-800 test cases executed
- 20-50 bugs identified and documented
- Zero critical bugs blocking MS9 (all resolved or escalated)
- 90%+ test coverage achieved

---

## 1. Test Execution Issue Overview

### Phase 4 Test Execution Issues (#178-#188)

| Issue | Module/Feature | Type | Priority | Est. Test Cases | Est. Hours | Dependencies |
|-------|---------------|------|----------|-----------------|------------|--------------|
| #178 | Patient Management | Functional | Critical | 50-70 | 12-15 | None |
| #179 | Visit Management | Functional | Critical | 50-70 | 12-15 | None |
| #180 | Vitals & SOAP | Functional | Critical | 60-80 | 15-18 | None |
| #181 | User Management | Functional | High | 30-40 | 8-10 | None |
| #182 | Authentication & Sessions | Functional | Critical | 40-50 | 10-12 | None |
| #183 | Template Consistency | Code Analysis | High | 20-30 | 4-6 | None |
| #184 | Route/Handler Mapping | Code Analysis | High | 15-25 | 3-5 | None |
| #185 | Import/Dependency Analysis | Code Analysis | Medium | 15-25 | 3-5 | None |
| #186 | Complete Patient Journey | Integration | Critical | 50-60 | 10-12 | #178, #179, #180 |
| #187 | Multi-Visit Journey | Integration | High | 30-40 | 6-8 | #178, #179, #180 |
| #188 | Error Recovery Testing | Integration | High | 40-50 | 8-10 | #178, #179, #181, #182 |
| **TOTAL** | **11 issues** | **Mixed** | **Mixed** | **400-540** | **91-116 hrs** | **Various** |

**Note:** Browser compatibility testing (Chrome, Firefox, Safari, Edge) adds +100-150 test cases across all modules, bringing total to 500-800 test cases.

---

## 2. Parallel Test Groups

### Parallel Group 1: Independent Module Testing

**Execution Window:** Days 6-8 (3 days)  
**Parallelism:** 4 concurrent subagents  
**Total Hours:** 47-55 hours (sequential) → 12-15 hours (wall-clock, 75% reduction)

#### Subagent A1: Patient Management (#178)
- **Scope:** Patient CRUD, search, filtering, tenant isolation
- **Test User:** testadmin (Tenant A) + testadmin2 (Tenant B)
- **Test Cases:** 50-70 scenarios
- **Duration:** 12-15 hours
- **Priority:** Critical (100% coverage required)
- **Dependencies:** None (fully independent)
- **Outputs:** Test results, bug reports, screenshots
- **Data Namespace:** Patient_A1_001, Patient_A1_002, etc.

**Key Test Scenarios:**
- Create patient (all fields, partial fields, validation errors)
- Search patient (name, MRN, DOB, phone)
- Filter patient (status, demographics)
- Update patient (all fields, concurrent edits)
- Delete patient (soft delete, cascade rules)
- Tenant isolation (Tenant A cannot see Tenant B patients)

#### Subagent A2: Visit Management (#179)
- **Scope:** Visit CRUD, status transitions, tenant isolation
- **Test User:** testdoctor (Tenant A) + testdoctor2 (Tenant B)
- **Test Cases:** 50-70 scenarios
- **Duration:** 12-15 hours
- **Priority:** Critical (100% coverage required)
- **Dependencies:** None (uses pre-seeded patients)
- **Outputs:** Test results, bug reports, screenshots
- **Data Namespace:** Visit_A2_001, Visit_A2_002, etc.

**Key Test Scenarios:**
- Create visit (scheduled, emergency, all statuses)
- Status transitions (Scheduled → Checked In → In Progress → Complete)
- Visit search and filtering
- Visit-patient relationship integrity
- Tenant isolation (Tenant A cannot see Tenant B visits)

#### Subagent A3: User Management (#181)
- **Scope:** User CRUD, role assignment, activation/deactivation
- **Test User:** testadmin (Admin, Tenant A)
- **Test Cases:** 30-40 scenarios
- **Duration:** 8-10 hours
- **Priority:** High (95% coverage required)
- **Dependencies:** None (fully independent)
- **Outputs:** Test results, bug reports, screenshots
- **Data Namespace:** User_A3_001, User_A3_002, etc.

**Key Test Scenarios:**
- Create user (all roles, validation)
- Assign/remove roles
- Activate/deactivate users
- User search and filtering
- Role-based UI visibility

#### Subagent A4: Authentication & Sessions (#182)
- **Scope:** Login/logout, session timeout, CSRF, MFA flows
- **Test User:** All test users (various roles)
- **Test Cases:** 40-50 scenarios
- **Duration:** 10-12 hours
- **Priority:** Critical (100% coverage required)
- **Dependencies:** None (fully independent)
- **Outputs:** Test results, bug reports, screenshots
- **Data Namespace:** N/A (uses existing test users)

**Key Test Scenarios:**
- Login/logout flows (all roles)
- Invalid credentials handling
- Session timeout (30 min idle, 8 hour max)
- Session persistence across server restart
- CSRF protection verification
- MFA enrollment and authentication (if MS6 bugs fixed)

**Group 1 Coordination:**
- **No coordination required** - all tests are fully independent
- **Data isolation:** Each agent uses different test users and namespaced data
- **Conflict prevention:** No shared resources, no race conditions
- **Monitoring:** Real-time progress tracking per agent
- **Completion criteria:** All 4 agents finish OR Day 8 ends (whichever first)

### Parallel Group 2: Code Analysis Testing

**Execution Window:** Days 6-7 (2 days, overlaps with Group 1)  
**Parallelism:** 3 concurrent subagents  
**Total Hours:** 10-16 hours (sequential) → 4-6 hours (wall-clock)

#### Subagent B1: Template Consistency Validation (#183)
- **Scope:** Template field name consistency with handler structs
- **Method:** Manual code review + automated testing
- **Test Cases:** 20-30 scenarios
- **Duration:** 4-6 hours
- **Priority:** High (recent .Input bug fix)
- **Dependencies:** None
- **Outputs:** Code review report, field mismatch list, bug reports

**Approach:**
1. **Static Analysis:**
   - Grep all templates for field references: `\.Input`, `\.VitalsInput`, `\.SOAPInput`
   - Compare with handler struct definitions
   - Identify mismatches

2. **Dynamic Testing:**
   - Submit all forms in Patient, Visit, User modules
   - Verify form submissions succeed
   - Verify data persists correctly

**High-Risk Areas:**
- Visit module templates (recent fix applied)
- Patient form templates
- User management templates
- Any template using nested structs

#### Subagent B2: Route/Handler Mapping Verification (#184)
- **Scope:** Verify all routes have handlers, signatures match
- **Method:** Manual code review + automated testing
- **Test Cases:** 15-25 scenarios
- **Duration:** 3-5 hours
- **Priority:** High
- **Dependencies:** None
- **Outputs:** Route mapping report, broken route list, bug reports

**Approach:**
1. **Static Analysis:**
   - Extract all route definitions from main.go, web.go
   - Verify handler functions exist
   - Check handler signatures match route expectations

2. **Dynamic Testing:**
   - Navigate to all major routes via browser
   - Verify no 404 errors
   - Verify no handler panics

#### Subagent B3: Import/Dependency Analysis (#185)
- **Scope:** Unused imports, missing dependencies, circular imports
- **Method:** Automated static analysis
- **Test Cases:** 15-25 scenarios
- **Duration:** 3-5 hours
- **Priority:** Medium
- **Dependencies:** None
- **Outputs:** Import analysis report, cleanup recommendations

**Approach:**
1. **Static Analysis:**
   - Run `go mod tidy` to verify dependencies
   - Run `goimports -l .` to find unused imports
   - Check for circular dependencies
   - Verify all imports resolve correctly

2. **Build Verification:**
   - Clean build: `go clean && go build`
   - Verify no missing dependencies
   - Verify no compilation errors

**Group 2 Coordination:**
- **No coordination required** - all tests are code-level analysis
- **No browser needed:** Mostly static analysis tools
- **Can run in parallel with Group 1:** No resource conflicts
- **Completion criteria:** All 3 agents finish OR Day 7 ends

---

## 3. Sequential Test Groups

### Sequential Group: Integration & Journey Testing

**Execution Window:** Days 9-10 (2 days, AFTER Group 1 completes)  
**Parallelism:** Sequential execution (one after another)  
**Total Hours:** 24-30 hours (sequential) → Must complete within 2 days

**Why Sequential:**
- These tests validate end-to-end workflows across multiple modules
- Require stable baseline from Group 1 module testing
- Depend on completed Patient, Visit, Auth testing
- Cross-module integration requires careful coordination
- Bug fixes from Group 1 must be applied first

#### Subagent C1: Complete Patient Journey (#186)

**Prerequisites:**
- #178 (Patient Management) complete and bugs fixed
- #179 (Visit Management) complete and bugs fixed
- #180 (Vitals & SOAP) complete and bugs fixed

**Scope:** Receptionist → Nurse → Doctor workflow  
**Test User:** testreceptionist, testnurse, testdoctor  
**Test Cases:** 50-60 scenarios  
**Duration:** 10-12 hours  
**Priority:** Critical (100% coverage required)

**Journey Workflow:**
1. **Receptionist:** Register new patient, schedule visit
2. **Receptionist:** Check in patient (status: Checked In → In Progress)
3. **Nurse:** Record vital signs (BP, HR, RR, Temp, SpO2, Weight, Height)
4. **Nurse:** Verify BMI auto-calculated
5. **Doctor:** Review patient vitals
6. **Doctor:** Document SOAP notes (Subjective, Objective, Assessment, Plan)
7. **Doctor:** Complete visit (status: Completed)
8. **Admin:** Review audit log for all actions
9. **Admin:** Export visit as FHIR R4 Encounter resource

**Validation Points:**
- Data flows correctly between roles
- Status transitions work properly
- All data persists across role changes
- Audit log captures all actions
- FHIR export contains all data

#### Subagent C2: Multi-Visit Journey (#187)

**Prerequisites:**
- #178 (Patient Management) complete and bugs fixed
- #179 (Visit Management) complete and bugs fixed
- #180 (Vitals & SOAP) complete and bugs fixed

**Scope:** Follow-up visits, historical data, continuity of care  
**Test User:** testdoctor (Tenant A)  
**Test Cases:** 30-40 scenarios  
**Duration:** 6-8 hours  
**Priority:** High (95% coverage required)

**Journey Workflow:**
1. **Initial Visit:** Create patient, complete first visit with vitals + SOAP
2. **Follow-up Visit 1:** Create second visit, review historical vitals
3. **Follow-up Visit 2:** Create third visit, compare vital trends
4. **Historical Review:** View all visits for patient, verify data integrity
5. **Tenant Isolation:** Verify Tenant B cannot see Tenant A visit history

**Validation Points:**
- Historical data preserved across visits
- Vital trends visible and correct
- Visit history complete and ordered
- Tenant isolation maintained across multiple visits

#### Subagent C3: Error Recovery Testing (#188)

**Prerequisites:**
- #178 (Patient Management) complete and bugs fixed
- #179 (Visit Management) complete and bugs fixed
- #181 (User Management) complete and bugs fixed
- #182 (Authentication & Sessions) complete and bugs fixed

**Scope:** Form validation, session timeout, error recovery  
**Test User:** All test users  
**Test Cases:** 40-50 scenarios  
**Duration:** 8-10 hours  
**Priority:** High (95% coverage required)

**Error Scenarios:**
1. **Form Validation Errors:** Missing required fields, invalid data, recovery
2. **Session Timeout:** Form entry during session timeout, data preservation
3. **Server Errors:** 500 errors, retry capability, graceful degradation
4. **Concurrent Edits:** Two users edit same record, conflict detection
5. **Network Errors:** Submission failures, retry logic
6. **Duplicate Data:** Prevent duplicate patients, visits, users

**Validation Points:**
- Error messages clear and actionable
- Data not lost on error
- Recovery paths work correctly
- User can fix error and resubmit successfully

**Sequential Execution Order:**
1. **C1 (Complete Patient Journey)** - Most critical, establishes baseline integration
2. **C2 (Multi-Visit Journey)** - Builds on C1, adds historical data complexity
3. **C3 (Error Recovery)** - Final validation, tests edge cases and error handling

---

## 4. Execution Timeline

### Day 6-8: Parallel Execution (Group 1 + Group 2)

**Day 6 (Morning):**
- **09:00:** Launch all 7 subagents simultaneously
  - A1 (Patient), A2 (Visit), A3 (User), A4 (Auth)
  - B1 (Templates), B2 (Routes), B3 (Imports)
- **09:30:** Verify all agents executing correctly
- **10:00:** Monitor progress, check for blockers

**Day 6 (Afternoon):**
- **13:00:** Review morning test results
- **14:00:** Triage any critical bugs found
- **15:00:** Continue monitoring, adjust if needed
- **17:00:** Daily stand-up: Progress review, blockers, next steps

**Day 7 (Full Day):**
- **09:00:** Continue Group 1 testing (A1-A4)
- **09:00:** Group 2 (B1-B3) should complete by end of day
- **13:00:** Group 2 delivers code analysis reports
- **15:00:** Review Group 2 findings, prioritize fixes
- **17:00:** Daily stand-up, assess Group 1 progress

**Day 8 (Full Day):**
- **09:00:** Continue Group 1 testing (A1-A4)
- **13:00:** Target: Group 1 completion
- **14:00:** Compile Group 1 results, bug reports
- **15:00:** Triage all Group 1 bugs, prioritize critical fixes
- **16:00:** Decision point: Ready for sequential testing?
- **17:00:** Daily stand-up, GO/NO-GO for sequential testing

**Day 6-8 Completion Criteria:**
- ✅ All Group 1 agents (A1-A4) complete
- ✅ All Group 2 agents (B1-B3) complete
- ✅ All critical bugs from Group 1 identified and triaged
- ✅ Code analysis findings documented
- ✅ Group 1 test coverage: 90%+ for critical features
- ✅ Ready to proceed to sequential integration testing

### Day 9-10: Sequential Execution (Group C)

**Day 9 (Full Day):**
- **09:00:** Launch C1 (Complete Patient Journey)
- **10:00:** Monitor C1 execution
- **13:00:** C1 mid-day progress review
- **15:00:** Continue C1 execution
- **17:00:** Daily stand-up, C1 status
- **19:00:** Target: C1 completion (may extend to Day 10 morning)

**Day 10 (Morning):**
- **09:00:** Launch C2 (Multi-Visit Journey) if C1 complete, else finish C1
- **11:00:** C2 mid-morning review
- **13:00:** Target: C2 completion

**Day 10 (Afternoon):**
- **14:00:** Launch C3 (Error Recovery Testing)
- **16:00:** C3 mid-afternoon review
- **18:00:** Target: C3 completion
- **19:00:** Final stand-up: All Phase 4 testing complete

**Day 9-10 Completion Criteria:**
- ✅ C1 (Complete Patient Journey) complete
- ✅ C2 (Multi-Visit Journey) complete
- ✅ C3 (Error Recovery Testing) complete
- ✅ All integration bugs identified and documented
- ✅ Sequential test coverage: 90%+ for integration scenarios
- ✅ Phase 4 Testing Execution complete

---

## 5. Subagent Orchestration Plan

### 5.1 Subagent Spawning Strategy

**Launch Mechanism:**
```
start_session({
  title: "[A1] Patient Management Testing (#178)",
  prompt: "[Full test scenario prompt - 500-800 tokens]",
  context: "fresh",
  use_worktree: false,  // Share same checkout
  permission_mode: "auto",  // Minimize user prompts during testing
  model: "sonnet",  // Cost-effective for testing
  effort: "medium",  // Balance speed vs thoroughness
})
```

**Prompt Structure for Each Subagent:**
```
You are Test Subagent A1, assigned to execute Patient Management testing (#178).

OBJECTIVE:
Test all Patient Management features (CRUD, search, filtering, tenant isolation)
Execute 50-70 test scenarios, document all findings, report bugs.

ENVIRONMENT:
- EMR server: http://localhost:8080
- Test user: testadmin / Test123! (Admin, Tenant A)
- Test user: testadmin2 / Test123! (Admin, Tenant B)
- Database: Pre-seeded with 10 patients per tenant

TEST SCENARIOS:
[Detailed list of 50-70 test cases with expected results]

EXECUTION INSTRUCTIONS:
1. Navigate to localhost:8080/login
2. Execute each test scenario sequentially
3. Take screenshots at key points
4. Document all bugs with reproduction steps
5. Report progress every 10 test cases
6. Complete within 12-15 hours

BUG REPORTING FORMAT:
[Standard bug report template]

COMPLETION CRITERIA:
- All 50-70 test cases executed
- Pass/fail status documented
- All bugs reported with screenshots
- Coverage: 100% of Patient Management features
```

### 5.2 Subagent Coordination

**Shared Resources:**
- **Database:** All subagents share same PostgreSQL database
- **Server:** All subagents access same EMR server (localhost:8080)
- **Test Users:** Each subagent uses dedicated test user account

**Resource Conflict Prevention:**
- **User Accounts:** A1=testadmin, A2=testdoctor, A3=testadmin, A4=all users
- **Data Namespace:** Each agent prefixes created data (Patient_A1_001)
- **Session Isolation:** Different user accounts = different sessions
- **No Shared State:** Agents don't share test data or state

**Inter-Agent Communication:**
- **None required for Group 1 & 2:** Fully independent
- **Orchestrator monitors all:** Central tracking of progress
- **Sequential handoff for Group C:** C1 → C2 → C3 explicit dependencies

### 5.3 Monitoring and Progress Tracking

**Real-Time Monitoring:**
```
Monitoring Dashboard (Orchestrator View):

PARALLEL GROUP 1 (Days 6-8):
┌─────────────────────────────────────────────────────────┐
│ A1: Patient Management (#178)                           │
│ Status: RUNNING | Progress: 35/70 (50%) | Bugs: 2      │
│ Est. Completion: Day 7, 14:00                           │
├─────────────────────────────────────────────────────────┤
│ A2: Visit Management (#179)                             │
│ Status: RUNNING | Progress: 42/70 (60%) | Bugs: 3      │
│ Est. Completion: Day 7, 16:00                           │
├─────────────────────────────────────────────────────────┤
│ A3: User Management (#181)                              │
│ Status: RUNNING | Progress: 28/40 (70%) | Bugs: 1      │
│ Est. Completion: Day 7, 12:00                           │
├─────────────────────────────────────────────────────────┤
│ A4: Auth & Sessions (#182)                              │
│ Status: RUNNING | Progress: 30/50 (60%) | Bugs: 0      │
│ Est. Completion: Day 7, 15:00                           │
└─────────────────────────────────────────────────────────┘

PARALLEL GROUP 2 (Days 6-7):
┌─────────────────────────────────────────────────────────┐
│ B1: Template Consistency (#183)                         │
│ Status: COMPLETE | Bugs: 1 (Minor)                     │
├─────────────────────────────────────────────────────────┤
│ B2: Route Mapping (#184)                                │
│ Status: COMPLETE | Bugs: 0                             │
├─────────────────────────────────────────────────────────┤
│ B3: Import Analysis (#185)                              │
│ Status: COMPLETE | Findings: 3 cleanup items           │
└─────────────────────────────────────────────────────────┘

SEQUENTIAL GROUP (Days 9-10):
┌─────────────────────────────────────────────────────────┐
│ C1: Complete Patient Journey (#186)                     │
│ Status: WAITING | Prerequisites: A1, A2, A4 complete   │
├─────────────────────────────────────────────────────────┤
│ C2: Multi-Visit Journey (#187)                          │
│ Status: WAITING | Prerequisites: C1 complete            │
├─────────────────────────────────────────────────────────┤
│ C3: Error Recovery (#188)                               │
│ Status: WAITING | Prerequisites: C2 complete            │
└─────────────────────────────────────────────────────────┘

OVERALL STATUS:
- Phase 4 Progress: 35% (4/11 issues complete)
- Total Test Cases: 185/560 (33%)
- Total Bugs: 7 (0 Critical, 2 Major, 5 Minor)
- Estimated Completion: Day 10, 18:00
```

**Progress Reporting:**
- **Every 2 hours:** Automated progress update from each subagent
- **Every 4 hours:** Orchestrator compiles consolidated report
- **Daily stand-up (17:00):** Full team review, blocker discussion

---

## 6. Validation Checkpoints

### Checkpoint 1: Group 1 & 2 Launch (Day 6, 09:00)
**Validation:**
- ✅ All 7 subagents spawned successfully
- ✅ All subagents connected to localhost:8080
- ✅ All test user logins working
- ✅ Database accessible by all agents
- ✅ Monitoring dashboard operational

**Action if Failed:**
- Restart failed subagents
- Fix environment issues (server, database, users)
- Delay launch until environment ready

### Checkpoint 2: Group 2 Completion (Day 7, 13:00)
**Validation:**
- ✅ B1 (Template Consistency) complete with report
- ✅ B2 (Route Mapping) complete with report
- ✅ B3 (Import Analysis) complete with report
- ✅ All code analysis findings documented
- ✅ Critical code issues identified (if any)

**Action if Failed:**
- Extend Group 2 deadline to Day 7, 17:00
- Prioritize high-risk analysis (Template Consistency)
- Accept partial completion if no critical findings

### Checkpoint 3: Group 1 Completion (Day 8, 16:00)
**Validation:**
- ✅ A1 (Patient Management) complete, 90%+ coverage
- ✅ A2 (Visit Management) complete, 90%+ coverage
- ✅ A3 (User Management) complete, 90%+ coverage
- ✅ A4 (Auth & Sessions) complete, 90%+ coverage
- ✅ All bugs documented and triaged
- ✅ Zero critical bugs OR all critical bugs fixed
- ✅ Ready for integration testing

**Action if Not Met:**
- **If >5 critical bugs:** STOP, fix critical bugs first (extend timeline)
- **If <90% coverage:** Extend to Day 8, 20:00 or Day 9, 10:00
- **If 1-5 critical bugs:** Proceed, but mark as high-risk

**GO/NO-GO Decision for Sequential Testing:**
- GO: Group 1 complete, <5 critical bugs, 90%+ coverage
- NO-GO: >5 critical bugs, <85% coverage, major blockers

### Checkpoint 4: C1 Completion (Day 9, 19:00)
**Validation:**
- ✅ C1 (Complete Patient Journey) complete
- ✅ All journey steps executed successfully
- ✅ Integration bugs documented
- ✅ Audit trail complete and correct
- ✅ FHIR export working

**Action if Failed:**
- Extend C1 to Day 10, 09:00
- Delay C2 start accordingly
- May compress C3 timeline

### Checkpoint 5: C2 Completion (Day 10, 13:00)
**Validation:**
- ✅ C2 (Multi-Visit Journey) complete
- ✅ Historical data integrity verified
- ✅ Tenant isolation maintained across visits
- ✅ Integration bugs documented

**Action if Failed:**
- Compress C3 timeline (must finish by Day 10, 19:00)
- Prioritize C3 critical scenarios only

### Checkpoint 6: Phase 4 Complete (Day 10, 19:00)
**Validation:**
- ✅ All 11 test execution issues complete
- ✅ 500-800 test cases executed
- ✅ 90%+ overall test coverage achieved
- ✅ All bugs documented and triaged
- ✅ Zero critical bugs remaining (or all fixed/escalated)
- ✅ Ready for Phase 5 Verification

**Action if Not Met:**
- **If 85-89% coverage:** Accept with risk assessment, document gaps
- **If <85% coverage:** Extend timeline or reduce scope
- **If critical bugs remain:** BLOCKER for MS9, must fix or NO-GO

---

## 7. Restart Logic and Failure Recovery

### 7.1 Subagent Failure Scenarios

#### Scenario 1: Subagent Crashes Mid-Execution

**Detection:**
- Subagent stops responding for >10 minutes
- No progress updates received
- Monitoring dashboard shows "TIMEOUT"

**Recovery:**
1. **Assess Impact:**
   - Which test cases were completed?
   - Which test cases were in-progress?
   - What data was created?

2. **Restart Decision:**
   - If <25% complete: Restart from beginning
   - If 25-75% complete: Restart from last checkpoint
   - If >75% complete: Resume from last test case

3. **Restart Procedure:**
   ```
   # Restart subagent with checkpoint
   start_session({
     title: "[A1-RESTART] Patient Management Testing (#178)",
     prompt: "[Resume from test case #42, previous results attached]",
     context: "fresh",
     permission_mode: "auto",
   })
   ```

4. **Data Cleanup:**
   - Review test data created by failed agent
   - Clean up partial/corrupted data if needed
   - Avoid duplicate data creation

#### Scenario 2: Server Crashes During Testing

**Detection:**
- All subagents fail simultaneously
- localhost:8080 unreachable
- Monitoring dashboard shows all agents "ERROR"

**Recovery:**
1. **Stop All Subagents:** Immediate halt, preserve state
2. **Restart Server:** `./start-emr.sh` or `./emr`
3. **Verify Database:** Check database integrity, test users still exist
4. **Restart All Subagents:** Resume from last checkpoints
5. **Extend Timeline:** Add 1-2 hours to compensate for downtime

#### Scenario 3: Database Corruption

**Detection:**
- Subagents report database errors
- Data integrity violations
- RLS policy errors

**Recovery:**
1. **STOP ALL TESTING:** Immediate halt
2. **Assess Corruption:** Identify affected tables/data
3. **Database Recovery:**
   - If minor: Fix specific records, resume testing
   - If major: Restore from backup, restart affected tests
   - If catastrophic: Full database reset, restart ALL testing
4. **Root Cause Analysis:** Why did corruption occur?
5. **Prevention:** Adjust test strategy to prevent recurrence

#### Scenario 4: Test Environment Instability

**Detection:**
- Random test failures
- Intermittent errors
- Flaky tests (pass/fail inconsistently)

**Recovery:**
1. **Identify Pattern:** Which tests fail? Under what conditions?
2. **Environment Diagnosis:**
   - Server logs review
   - Database connection issues
   - Network issues
   - Resource exhaustion (memory, CPU)
3. **Stabilization:**
   - Fix root cause (increase resources, fix bugs)
   - Add retry logic to tests
   - Increase timeouts for slow operations
4. **Resume Testing:** After environment stable

### 7.2 Retry Logic

**Automated Retry (Built into Subagent Prompts):**
```
RETRY LOGIC:
- If test case fails: Retry once immediately
- If fails again: Mark as FAIL, document, continue
- If 3 consecutive failures: STOP, report blocker
- If server unreachable: Wait 1 minute, retry, then STOP
```

**Manual Retry (Orchestrator Decision):**
- **Flaky Test:** Retry up to 3 times, then mark as bug
- **Environment Issue:** Fix environment, retry all affected tests
- **Subagent Issue:** Restart subagent, retry from checkpoint

### 7.3 Checkpoint Resume

**Checkpoint Data Stored:**
- Last completed test case number
- Test cases passed/failed so far
- Bugs found so far
- Data created so far (for cleanup if needed)

**Resume Procedure:**
```
Resume from Checkpoint:
1. Load checkpoint data
2. Review what was completed
3. Identify next test case to execute
4. Resume testing from that point
5. Merge results with previous checkpoint
```

---

## 8. Escalation Procedures

### 8.1 When to Escalate

#### Level 1: Notify Orchestrator (Immediate)
- **Trigger:** Any critical bug found
- **Action:** Document bug, notify orchestrator, continue testing
- **Orchestrator:** Triage bug, determine if blocking

#### Level 2: Stop Testing (Within 1 Hour)
- **Trigger:** >5 critical bugs found in single module
- **Trigger:** Server crashes >3 times in single day
- **Trigger:** Database corruption detected
- **Trigger:** Environment completely unstable
- **Action:** STOP all testing, escalate to Level 3
- **Orchestrator:** Assess situation, determine fix timeline

#### Level 3: Escalate to User (Within 4 Hours)
- **Trigger:** Cannot proceed with testing
- **Trigger:** Timeline extension required (>1 day)
- **Trigger:** Major architectural issue found
- **Trigger:** Critical bugs cannot be fixed quickly
- **Action:** Compile full status report, escalate to user
- **User Decision:** Extend timeline, reduce scope, or accept risk

#### Level 4: NO-GO for MS9 (End of Phase 4)
- **Trigger:** >10 critical bugs remaining
- **Trigger:** <85% test coverage achieved
- **Trigger:** Major security vulnerability found
- **Trigger:** System unstable after all fixes
- **Action:** Recommend NO-GO for MS9 production deployment
- **User Decision:** Accept recommendation, or accept risk and proceed

### 8.2 Escalation Communication Template

**Level 1: Critical Bug Notification**
```
CRITICAL BUG FOUND:
- Bug ID: BUG-001
- Severity: CRITICAL
- Module: Patient Management
- Description: Cross-tenant data leakage detected
- Impact: HIPAA violation, production blocker
- Found By: Subagent A1
- Reproduction: [Steps attached]
- Action Required: Immediate investigation and fix
```

**Level 2: Testing Stopped**
```
TESTING STOPPED:
- Reason: >5 critical bugs in Patient Management module
- Status: 6 critical bugs found, testing halted
- Impact: Cannot proceed to integration testing
- Current Progress: 50% of Group 1 complete
- Action Required: Fix critical bugs before resuming
- Estimated Delay: 1-2 days
```

**Level 3: User Escalation**
```
MS10 PHASE 4 ESCALATION:
- Situation: Testing timeline at risk
- Root Cause: 8 critical bugs found, fixes taking longer than expected
- Current Status: Day 8, Group 1 at 75% (target was 100%)
- Options:
  1. Extend timeline +2 days (total 7 days for Phase 4)
  2. Reduce scope (skip medium/low priority features)
  3. Accept 85% coverage (document gaps)
- Recommendation: Option 1 (extend timeline)
- Decision Required: By end of Day 8
```

**Level 4: NO-GO Recommendation**
```
MS10 NO-GO RECOMMENDATION:
- Situation: System not ready for MS9 production deployment
- Reason: 12 critical bugs remaining, 82% test coverage achieved
- Risk Assessment: HIGH - production deployment would be unstable
- Options:
  1. NO-GO: Delay MS9, extend MS10 to fully resolve issues
  2. GO (High Risk): Deploy to production with known issues
- Recommendation: NO-GO
- Rationale: Patient safety and data integrity at risk
- Decision Required: By end of Day 10
```

### 8.3 Decision Points

**Day 8, 16:00: GO/NO-GO for Sequential Testing**
- **GO Criteria:** Group 1 complete, <5 critical bugs, 90%+ coverage
- **NO-GO Action:** Extend Group 1 testing or fix critical bugs

**Day 9, 19:00: Continue or Compress**
- **Decision:** Is C1 complete? If not, compress C2/C3 or extend timeline

**Day 10, 19:00: Phase 4 Complete or Extend**
- **Decision:** Is Phase 4 complete? If not, extend or accept gaps

**End of Phase 4: GO/NO-GO for MS9**
- **GO Criteria:** 90%+ coverage, 0 critical bugs, all issues resolved
- **NO-GO Criteria:** <85% coverage, >10 critical bugs, system unstable

---

## 9. Risk Mitigation Strategies

### Risk 1: Parallel Testing Causes Data Conflicts
**Probability:** Low  
**Impact:** Medium (test failures, false positives)  
**Mitigation:**
- Dedicated test user accounts per subagent
- Data namespacing (Patient_A1_001, Visit_A2_001)
- No shared test data between agents
- Pre-seeded baseline data (10 patients per tenant)

**Contingency:**
- If conflicts detected: Switch to sequential testing
- Clean up conflicting data
- Restart affected tests

### Risk 2: Critical Bugs Found > 5
**Probability:** Medium  
**Impact:** High (timeline extension, MS9 delay)  
**Mitigation:**
- Test critical features first (Group 1)
- Immediate triage and prioritization
- Parallel bug fixing during testing
- Fix critical bugs before proceeding to integration tests

**Contingency:**
- Extend timeline +1-2 days
- Focus on critical bug fixes only
- Defer medium/low bugs to MS11

### Risk 3: Server Instability During Testing
**Probability:** Low  
**Impact:** High (testing blocked)  
**Mitigation:**
- Monitor server health continuously
- Keep server restart script ready
- Database backups every 4 hours
- Server logs monitored for errors

**Contingency:**
- Restart server immediately
- Resume testing from checkpoints
- Extend timeline to compensate for downtime

### Risk 4: Subagent Underperforms or Fails
**Probability:** Medium  
**Impact:** Medium (timeline delay)  
**Mitigation:**
- Clear, detailed subagent prompts (500-800 tokens)
- Checkpoint system (resume from last checkpoint)
- Monitoring dashboard (detect failures quickly)
- Retry logic (automated and manual)

**Contingency:**
- Restart subagent from checkpoint
- Reallocate work to other subagents
- Manual testing as fallback

### Risk 5: Integration Tests Fail Due to Module Bugs
**Probability:** Medium  
**Impact:** High (integration testing blocked)  
**Mitigation:**
- Complete Group 1 testing before integration tests
- Fix all critical bugs from Group 1 first
- Validate prerequisites before launching C1

**Contingency:**
- Fix underlying module bugs
- Restart integration tests
- Extend timeline if needed

### Risk 6: Timeline Overrun (> 5 Days)
**Probability:** Medium  
**Impact:** High (MS9 delay)  
**Mitigation:**
- Aggressive parallelism (7 concurrent agents)
- Prioritized testing (critical first)
- Clear checkpoints and decision points
- Daily progress monitoring

**Contingency:**
- Extend timeline +1-2 days (max 7 days)
- Reduce scope (skip medium/low priority)
- Accept 85-89% coverage with risk assessment

---

## 10. Success Criteria

### Phase 4 Testing Execution Success
MS10 Phase 4 is successful when ALL of the following are true:

**Testing Completeness:**
- ✅ All 11 test execution issues complete (#178-#188)
- ✅ 500-800 test cases executed
- ✅ 90%+ overall test coverage achieved
- ✅ Critical features: 100% coverage (22 features)
- ✅ High-priority features: 95%+ coverage (13 features)

**Bug Resolution:**
- ✅ All bugs documented with reproduction steps
- ✅ All bugs categorized (Critical, Major, Minor)
- ✅ Zero critical bugs remaining (or escalated to user)
- ✅ Major bugs addressed (fixed or deferred with justification)

**Timeline:**
- ✅ Phase 4 completed within 5-7 days (Days 6-12 max)
- ✅ All checkpoints met or mitigated
- ✅ No major timeline extensions (>2 days)

**Quality:**
- ✅ Test results documented with screenshots
- ✅ Bug reports complete and detailed
- ✅ Code analysis findings documented
- ✅ Integration testing validates end-to-end workflows
- ✅ System stability verified (no crashes during testing)

**Handoff to Phase 5:**
- ✅ All test results compiled
- ✅ All bugs documented and triaged
- ✅ Ready for Phase 5 Verification
- ✅ GO decision for MS9 (or documented NO-GO reasons)

---

## 11. Summary

MS10 Phase 4 Testing Execution employs a sophisticated parallel/sequential execution strategy to maximize efficiency while respecting test dependencies:

**Parallel Execution (Days 6-8):**
- 7 concurrent subagents test independent modules
- 75% reduction in wall-clock time (47-55 hrs → 12-15 hrs)
- Group 1 (4 agents): Patient, Visit, User, Auth
- Group 2 (3 agents): Templates, Routes, Imports

**Sequential Execution (Days 9-10):**
- 3 integration subagents test end-to-end workflows
- Must complete AFTER Group 1 (dependency on stable modules)
- C1 → C2 → C3: Patient Journey → Multi-Visit → Error Recovery

**Orchestration:**
- Centralized monitoring dashboard
- Real-time progress tracking
- Checkpoint-based resume capability
- Automated retry logic
- Clear escalation procedures

**Risk Management:**
- 6 validation checkpoints throughout execution
- Comprehensive failure recovery procedures
- Level 1-4 escalation framework
- GO/NO-GO decision points at critical milestones

**Expected Outcome:**
- 500-800 test cases executed in 5-7 days
- 90%+ test coverage achieved
- 20-50 bugs identified and documented
- Zero critical bugs remaining
- GO decision for MS9 production deployment

This strategy balances speed (parallelism), quality (comprehensive coverage), and risk management (validation checkpoints, escalation) to deliver high-confidence MS9 readiness within the constrained 2-3 week MS10 timeline.

---

**Document Version:** 1.0  
**Author:** Claude Code (Subagent)  
**Review Status:** Complete  
**Next Steps:**
1. Obtain stakeholder approval for execution strategy
2. Prepare subagent prompts (500-800 tokens each)
3. Set up monitoring dashboard
4. Begin Phase 4 Testing Execution (Day 6)

---

**Related Documents:**
- Testing Strategy (#173): D:\Native\.pm\deliverables\testing-strategy.md
- Testing Constraints (#172): D:\Native\.pm\deliverables\testing-constraints.md
- Testing Scope Inventory (#168): D:\Native\.pm\deliverables\testing-scope-inventory.md
- Success Criteria (#169): D:\Native\.pm\deliverables\success-criteria-quality-standards.md
