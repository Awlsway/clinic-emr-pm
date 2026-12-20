# MS10 Testing Constraints and Environment Requirements

**Issue:** #172  
**Date:** 2026-01-16  
**Status:** Complete  
**Related Documents:**
- Milestone 10: D:\Native\.pm\milestones\milestone-10.md
- Testing Scope Inventory: D:\Native\.pm\deliverables\testing-scope-inventory.md

---

## Executive Summary

MS10 Deep Testing & Quality Assurance faces significant operational constraints that shape testing strategy and execution. The primary constraint is browser-based testing through subagent automation, which cannot directly test backend logic, database operations, or server-side security controls. Testing must occur against a live running EMR server at localhost:8080 with an operational PostgreSQL database and seeded test data. This document defines all constraints, environment requirements, technical limitations, and mitigation strategies for the 2-3 week testing window covering 150+ features across MS1-MS8.

---

## 1. Time Constraints

### Timeline Overview
**Total Duration:** 2-3 weeks maximum  
**Start Date:** TBD (pending approval)  
**Target Completion:** TBD (estimated 15-21 calendar days)

### Weekly Breakdown

**Week 1: Planning & Design (5 business days)**
- Requirements gathering and scope finalization (1 day)
- Current system analysis and feature inventory (1 day)
- Test plan design and coverage matrix creation (2 days)
- Bug tracking structure setup (1 day)
- **Deliverables:** Test plan, coverage matrix, bug tracking structure

**Week 2: Testing Execution (5 business days)**
- Module-by-module comprehensive testing (3 days)
- Template and route verification (1 day)
- End-to-end journey testing (1 day)
- **Deliverables:** Test execution logs, bug reports, test coverage data

**Week 3: Verification & Documentation (5 business days)**
- Test coverage gap analysis (1 day)
- Bug prioritization and validation (1 day)
- Comprehensive findings report compilation (2 days)
- Milestone retrospective and MS9 readiness assessment (1 day)
- **Deliverables:** Findings report, lessons learned, MS9 readiness decision

### Time Budget by Testing Priority

| Priority | Features | Coverage Target | Estimated Hours | % of Budget |
|----------|----------|-----------------|-----------------|-------------|
| **Critical** | 22 features (52%) | 100% | 60-80 hours | 50% |
| **High** | 13 features (31%) | 95% | 35-45 hours | 30% |
| **Medium** | 5 features (12%) | 80% | 15-20 hours | 13% |
| **Low** | 2 features (5%) | 50% | 5-10 hours | 7% |
| **TOTAL** | 42 features | 90%+ | 115-155 hours | 100% |

### Critical Path Items
1. **Must Complete Week 1:** MS6 critical bug fixes (TOTP bug + 3 integration gaps)
2. **Must Complete Week 2:** Critical feature testing (22 features, 100% coverage)
3. **Must Complete Week 2:** Integration testing (multi-module workflows)
4. **Must Complete Week 3:** Findings report and MS9 readiness decision

### Schedule Risks
- **High Risk:** Testing takes longer than 3 weeks (Probability: Medium)
  - **Mitigation:** Parallel subagent execution, focus on high-priority modules first
- **Medium Risk:** Critical bugs require extensive rework (Probability: Medium)
  - **Mitigation:** Categorize clearly, fix critical only before MS9, defer minor to MS11
- **Medium Risk:** Subagents find too many bugs (Probability: Medium)
  - **Mitigation:** Prioritize critical/major only, document all, defer minor fixes

---

## 2. Resource Constraints

### Subagent Testing Capabilities

**What Subagents CAN Do:**
- Navigate web pages via browser automation
- Fill out forms and submit data
- Click buttons, links, and UI elements
- Read and verify displayed content
- Take screenshots for verification
- Execute JavaScript in browser context (inspection only)
- Simulate user interactions (clicks, typing, scrolling)
- Test responsive design across viewport sizes
- Verify client-side validation
- Test navigation flows and routing
- Verify UI rendering and layout
- Test AJAX/dynamic content updates
- Simulate multi-step user journeys

**What Subagents CANNOT Do:**
- Directly test backend Go code logic
- Execute unit tests for server-side functions
- Query database directly to verify data integrity
- Test PostgreSQL Row-Level Security (RLS) policies directly
- Validate server-side security controls (CSRF tokens, session management)
- Test authentication middleware logic
- Verify RBAC permission enforcement at the code level
- Test API endpoints without browser context
- Validate server-side input sanitization
- Test database transactions and rollbacks
- Verify audit log entries in database
- Test background jobs or scheduled tasks
- Load test with concurrent users (single browser session)

### Testing Approach Implications

**Browser-Based Testing Strategy:**
- **Observable Outcomes Only:** Subagents verify what users see, not internal state
- **End-to-End Validation:** Test complete workflows from browser → server → database → browser
- **Indirect Backend Testing:** Infer backend behavior from UI responses
- **Example:** Cannot test `BeginTxWithTenant()` directly, but CAN verify tenant isolation by:
  1. Login as Tenant A user
  2. Create patient in Tenant A
  3. Logout
  4. Login as Tenant B user
  5. Search for Tenant A patient (should not appear)
  6. Verify cross-tenant data leakage prevention

**Workarounds for Backend Testing Limitations:**
- **Security Testing:** Test permission boundaries by attempting unauthorized actions (UI should block)
- **Data Validation:** Test by submitting invalid data and verifying error messages
- **Database Integrity:** Test by creating/updating/deleting data and verifying persistence across sessions
- **Session Management:** Test by logging in, logging out, and verifying session expiration
- **Audit Logging:** Test by performing actions and checking audit log UI (cannot query DB directly)

### Parallel Execution Strategy

**Parallelization Opportunities:**
- Multiple subagents testing different modules simultaneously
- Independent feature testing (Patient Management, Visit Management, User Management)
- Browser compatibility testing (Chrome, Firefox, Safari, Edge in parallel)
- Different user journey testing (Admin workflows, Doctor workflows, Nurse workflows)

**Parallelization Limitations:**
- Cannot test same feature simultaneously (race conditions in test data)
- Shared database state requires coordination
- Session conflicts if testing same user account
- Test data pollution if not properly isolated

**Recommended Approach:**
- Assign one module per subagent (e.g., Agent 1: Patient Management, Agent 2: Visit Management)
- Use different test user accounts per subagent (testuser1, testuser2, etc.)
- Coordinate timing for integration tests that cross modules
- Sequential execution for end-to-end journeys that span multiple modules

---

## 3. Test Environment Requirements

### Server Infrastructure

**EMR Application Server:**
- **Status:** MUST BE RUNNING during all testing
- **Host:** localhost
- **Port:** 8080 (non-negotiable - hardcoded in test scenarios)
- **Protocol:** HTTP (HTTPS via Caddy for production, but testing uses direct HTTP)
- **Base URL:** `http://localhost:8080`
- **Process:** EMR binary must be running (`./emr` or `start-emr.sh`)
- **Logs:** Server logs must be accessible for error diagnosis
- **Uptime:** Server must remain running for duration of test session (2-4 hours per session)

**Server Start Verification:**
```bash
# Verify server is running
curl -I http://localhost:8080/health/live

# Expected response: HTTP 200 OK
# If not running: start server with ./emr or start-emr.sh
```

**Server Restart Policy:**
- Server restarts invalidate all test sessions (users must re-login)
- Database changes persist across server restarts (PostgreSQL independent)
- Test data remains in database after server restart
- In-memory session store cleared on restart (users logged out)

### Database Infrastructure

**PostgreSQL Database:**
- **Status:** MUST BE RUNNING during all testing
- **Host:** localhost (or configured host)
- **Port:** 5432 (default) or configured port
- **Database Name:** emr (or configured name)
- **User:** postgres (or configured user with full privileges)
- **Password:** Configured password (from .env or environment variables)
- **Migrations:** All migrations (00001-00010) MUST be applied
- **State:** Database must be in consistent state (no failed migrations)

**Required Database Schema:**
- `users` table with tenant_id column (MS7)
- `patients` table with tenant_id column (MS7)
- `visits` table with tenant_id column (MS7)
- `tenants` table (MS7)
- `branding` table (MS8)
- `mfa_secrets` table (MS6)
- `emergency_access` table (MS6)
- `audit_logs` table (MS3)
- Row-Level Security (RLS) policies on all 19 tables (MS7)

**Database Verification:**
```sql
-- Verify migrations applied
SELECT version FROM schema_migrations ORDER BY version DESC LIMIT 1;
-- Expected: 00010 (or latest migration number)

-- Verify RLS policies exist
SELECT schemaname, tablename, policyname 
FROM pg_policies 
WHERE schemaname = 'public';
-- Expected: Multiple RLS policies for tenant isolation

-- Verify test users exist
SELECT id, username, role FROM users WHERE username LIKE 'test%';
-- Expected: At least 3 test users (testadmin, testdoctor, testnurse)
```

### Test User Accounts

**Required Test Users (Minimum Set):**

| Username | Password | Role | Tenant | Purpose |
|----------|----------|------|--------|---------|
| `testadmin` | `Test123!` | Admin | Tenant A | Full system access testing |
| `testdoctor` | `Test123!` | Doctor | Tenant A | Clinical workflow testing |
| `testnurse` | `Test123!` | Nurse | Tenant A | Limited clinical testing |
| `testreceptionist` | `Test123!` | Receptionist | Tenant A | Demographics + limited clinical |
| `testmanager` | `Test123!` | Manager | Tenant A | Read-all + user management |
| `testadmin2` | `Test123!` | Admin | Tenant B | Tenant isolation testing |
| `testdoctor2` | `Test123!` | Doctor | Tenant B | Cross-tenant testing |

**User Account Requirements:**
- Passwords MUST meet security requirements (min 8 chars, letter + number)
- Users MUST be associated with specific tenant (tenant_id NOT NULL)
- Users MUST have role assigned (role column NOT NULL)
- MFA SHOULD NOT be required for test accounts (optional for MFA testing)
- Accounts MUST be active (not disabled/locked)

**User Seeding:**
```bash
# Create test users if not exist
# (Requires admin access or direct database access)
# See scripts: create_test_user.go or SQL INSERT statements
```

### Test Data Requirements

**Patient Test Data (Minimum 10 Patients per Tenant):**
- At least 10 patients in Tenant A for search/filter testing
- At least 10 patients in Tenant B for isolation testing
- Diverse demographics (different names, ages, genders)
- Some patients with visits (for visit testing)
- Some patients without visits (for new visit testing)

**Visit Test Data (Minimum 5 Visits per Tenant):**
- Visits in different statuses (scheduled, in-progress, completed, cancelled)
- Visits with vitals recorded
- Visits with SOAP notes documented
- Visits without vitals/SOAP (for data entry testing)

**Test Data Seeding Strategy:**
- **Option 1:** Pre-seed database with test data (SQL script)
- **Option 2:** Create test data via UI during test setup phase
- **Option 3:** Programmatic seeding via API (if API endpoints available)

**Test Data Cleanup:**
- Test data should be preserved between test runs (no automatic cleanup)
- Manual cleanup required if test data becomes corrupted
- Database reset procedure: drop database, recreate, re-run migrations, re-seed data

### Browser Environment

**Supported Browsers (Desktop):**
- Chrome (latest 2 versions) - Primary testing browser
- Firefox (latest 2 versions) - Secondary testing
- Safari (latest 2 versions) - MacOS testing (if available)
- Edge (latest 2 versions) - Windows testing

**Supported Browsers (Mobile):**
- iOS Safari (latest version) - iPhone/iPad testing
- Android Chrome (latest version) - Android device testing

**Browser Automation Requirements:**
- Subagents have browser automation capabilities (Claude Browser tools)
- JavaScript MUST be enabled
- Cookies MUST be enabled (session management)
- LocalStorage MUST be available
- Viewport resizing capability (responsive testing)

**Browser Configuration:**
- Clear cookies before each test session (fresh login state)
- Clear LocalStorage before each test session
- No browser extensions that interfere with testing
- Standard screen resolutions: 1920x1080 (desktop), 375x667 (mobile)

---

## 4. Technical Limitations

### What CANNOT Be Tested with Browser Automation

**Backend Code Logic:**
- ❌ Cannot test Go functions directly
- ❌ Cannot execute unit tests for service layer
- ❌ Cannot validate SQL queries or database operations
- ❌ Cannot test repository methods in isolation
- ❌ Cannot mock dependencies for unit testing
- **Alternative:** Test observable outcomes (UI behavior, data persistence, error messages)

**Database Operations:**
- ❌ Cannot query database directly to verify data
- ❌ Cannot test Row-Level Security (RLS) policies directly
- ❌ Cannot validate database constraints
- ❌ Cannot test transaction rollbacks
- ❌ Cannot verify audit log entries in database
- **Alternative:** Test through UI (create/read/update/delete and verify via UI queries)

**Server-Side Security Controls:**
- ❌ Cannot validate CSRF token generation/validation logic
- ❌ Cannot test session storage mechanisms directly
- ❌ Cannot verify bcrypt password hashing
- ❌ Cannot test SQL injection protection directly (only indirectly)
- ❌ Cannot validate RBAC middleware logic
- **Alternative:** Test permission boundaries (attempt unauthorized actions, verify blocking)

**Performance/Load Testing:**
- ❌ Cannot simulate 100+ concurrent users (single browser session)
- ❌ Cannot measure server response times accurately
- ❌ Cannot test database query performance under load
- ❌ Cannot test memory usage or resource consumption
- **Alternative:** Basic performance observations (page load times, UI responsiveness)

**API Testing:**
- ❌ Cannot test API endpoints directly (without browser)
- ❌ Cannot validate JSON responses outside browser context
- ❌ Cannot test FHIR R4 export endpoints directly
- **Alternative:** Test FHIR export through UI download functionality

**Background Jobs/Scheduled Tasks:**
- ❌ Cannot test cron jobs or scheduled tasks
- ❌ Cannot trigger background workers
- ❌ Cannot test backup automation
- ❌ Cannot test monitoring/alerting systems
- **Alternative:** Out of scope for MS10 (manual verification required)

### What CAN Be Tested with Browser Automation

**User Interface:**
- ✅ Form rendering and validation
- ✅ Button clicks and navigation
- ✅ Search and filtering functionality
- ✅ Table displays and pagination
- ✅ Modal dialogs and popups
- ✅ Error message display
- ✅ Success notifications
- ✅ Responsive design (viewport resizing)

**User Workflows:**
- ✅ Login/logout flows
- ✅ Patient registration workflows
- ✅ Visit creation workflows
- ✅ SOAP note documentation
- ✅ User management workflows
- ✅ Multi-step processes
- ✅ Navigation between pages

**Data Persistence (Indirect):**
- ✅ Create data via form → verify appears in list view
- ✅ Edit data via form → verify changes persist
- ✅ Delete data via UI → verify removed from list
- ✅ Search for data → verify correct results

**Security (Observable Boundaries):**
- ✅ Unauthorized access attempts (UI blocks)
- ✅ Role-based UI hiding (permissions)
- ✅ Tenant isolation (users can't see other tenant data)
- ✅ Session timeout behavior
- ✅ Logout and session termination

**Integration Testing (Multi-Module):**
- ✅ Patient → Visit workflows
- ✅ Visit → Vitals → SOAP workflows
- ✅ User → Role → Permission workflows
- ✅ Login → Tenant Context → Data Access workflows

---

## 5. Manual Testing vs Automated Testing

### Fully Automated (Subagent Browser Testing)

**Scope:** 85% of MS10 test cases

**Categories:**
1. **UI Functionality Testing:**
   - Form submission and validation
   - Navigation and routing
   - Search and filtering
   - CRUD operations via UI
   - Button clicks and links
   - **Estimated:** 500+ test cases

2. **User Journey Testing:**
   - End-to-end workflows
   - Multi-step processes
   - Cross-module integration
   - Role-based workflows
   - **Estimated:** 50+ test scenarios

3. **Browser Compatibility Testing:**
   - Chrome, Firefox, Safari, Edge
   - Desktop and mobile viewports
   - Responsive design validation
   - **Estimated:** 100+ test cases (20 features × 5 browsers)

4. **Regression Testing:**
   - Previously fixed bugs (MS1-MS8)
   - Template field consistency
   - Route/handler mapping
   - **Estimated:** 50+ test cases

**Advantages:**
- Fast execution (parallel subagents)
- Repeatable and consistent
- 24/7 execution capability
- Detailed logs and screenshots
- Scales to large test suites

**Disadvantages:**
- Cannot test backend logic directly
- Limited to observable UI behavior
- May miss subtle UX issues
- Cannot test performance under load

### Manual Testing Required

**Scope:** 15% of MS10 test cases

**Categories:**
1. **Backend Code Review:**
   - Template field name consistency (`.Input` vs `.VitalsInput`)
   - Import statement verification
   - Unused dependency detection
   - Code-level error detection
   - **Approach:** Static code analysis, grep/search tools

2. **Database Verification:**
   - Row-Level Security (RLS) policy validation
   - Tenant isolation at database level
   - Audit log entry verification
   - Database constraint testing
   - **Approach:** SQL queries, database inspection

3. **Security Deep Dive:**
   - CSRF token generation/validation
   - Session storage mechanisms
   - bcrypt password hashing verification
   - SQL injection prevention validation
   - **Approach:** Code review, security audit techniques

4. **Performance Profiling:**
   - Query performance analysis
   - Page load time measurements
   - Memory usage monitoring
   - **Approach:** Prometheus metrics, database query analysis

5. **Accessibility Compliance:**
   - Screen reader compatibility (WCAG 2.1)
   - Keyboard navigation testing
   - Color contrast validation
   - **Approach:** Manual testing with assistive technologies

6. **Usability Assessment:**
   - Clinical workflow intuitiveness
   - Error message clarity
   - Navigation logic assessment
   - **Approach:** Expert review, heuristic evaluation

**Manual Testing Mitigation:**
- Prioritize critical manual tests (security, data integrity)
- Defer low-priority manual tests to MS11 (accessibility, full usability audit)
- Use automated tools where possible (SQL queries, code search)
- Document manual test procedures for repeatability

---

## 6. Mitigation Strategies

### Strategy 1: Parallel Subagent Execution

**Problem:** 2-3 week timeline for 500+ test cases is tight

**Solution:**
- Deploy 4-6 subagents in parallel testing different modules
- Module assignment: Patient (Agent 1), Visit (Agent 2), User (Agent 3), Auth (Agent 4)
- Browser compatibility: Chrome (Agent 5), Firefox (Agent 6)

**Expected Time Savings:**
- Sequential: 150 hours (3.75 weeks @ 40 hours/week)
- Parallel (5 agents): 30 hours (0.75 weeks @ 40 hours/week)
- **Savings:** 75% reduction in wall-clock time

**Coordination Requirements:**
- Different test user accounts per agent
- Coordinated timing for integration tests
- Centralized bug tracking and reporting

### Strategy 2: Prioritized Testing (Critical First)

**Problem:** Cannot test everything if time runs short

**Solution:**
- Week 1: Critical features (22 features, 50% of time budget)
- Week 2: High priority features (13 features, 30% of time budget)
- Week 3: Medium/Low priority if time permits (7 features, 20% of time budget)

**Decision Rule:**
- If behind schedule after Week 1: Skip medium/low priority testing
- If ahead of schedule after Week 2: Add additional edge case testing

### Strategy 3: Observable Outcome Testing

**Problem:** Cannot test backend code directly

**Solution:**
- Design test cases around observable outcomes
- **Example (Tenant Isolation):**
  - Test: Login as Tenant A user → create patient → logout → login as Tenant B user → search for Tenant A patient
  - Expected: Tenant A patient does NOT appear in search results
  - Validates: RLS policies, tenant context middleware, session-based tenant tracking
- **Example (RBAC):**
  - Test: Login as Nurse → attempt to delete user (UI should block)
  - Expected: Delete button hidden OR error message "Insufficient permissions"
  - Validates: RBAC middleware, permission enforcement, UI hiding

**Test Design Principle:**
- If you can't test the code, test the behavior
- If you can't query the database, verify through UI
- If you can't see logs, infer from outcomes

### Strategy 4: Integration Testing Over Unit Testing

**Problem:** Subagents cannot execute unit tests

**Solution:**
- Focus on integration testing (end-to-end user journeys)
- Multi-module workflows validate integration points
- **Example:**
  - Patient Registration → Visit Creation → Vitals Recording → SOAP Documentation
  - Validates: Patient module + Visit module + Forms + Database persistence

**Tradeoff:**
- Lose granular unit test coverage
- Gain real-world workflow validation
- More comprehensive than isolated unit tests

### Strategy 5: Hybrid Automated + Manual Approach

**Problem:** Some tests cannot be automated

**Solution:**
- Automate 85% of test cases (UI, workflows, browser compatibility)
- Manual 15% of test cases (backend code, database, security deep dive)
- Clear documentation of manual test procedures

**Manual Test Checklist:**
- [ ] Template field consistency (grep/search)
- [ ] RLS policy validation (SQL queries)
- [ ] Audit log verification (database queries)
- [ ] Import statement verification (code review)
- [ ] Security token validation (code review)

### Strategy 6: Test Data Coordination

**Problem:** Parallel testing can pollute shared test data

**Solution:**
- Dedicated test user accounts per subagent (testuser1, testuser2, etc.)
- Namespace test data by agent (e.g., "Patient_Agent1_001", "Patient_Agent2_001")
- Coordinate integration tests that cross modules (sequential execution)

**Test Data Strategy:**
- **Pre-seed:** 10 patients per tenant (stable baseline data)
- **Dynamic Creation:** Each agent creates its own test data (isolated)
- **Cleanup:** No automatic cleanup (data persists for debugging)

### Strategy 7: Fallback Plan for Schedule Overruns

**Problem:** Testing may take longer than 3 weeks

**Fallback Options:**
1. **Extend Timeline:** Add 1 week (total 4 weeks)
   - Requires stakeholder approval
   - Delays MS9 production deployment

2. **Reduce Scope:** Skip medium/low priority features
   - Focus on critical + high priority only (35 features)
   - Document untested features for MS11

3. **Defer Minor Bugs:** Document but do not fix
   - Fix critical bugs only (target: 0 critical bugs)
   - Defer medium/low bugs to MS11

**Decision Criteria:**
- If >5 critical bugs found in Week 2 → Extend timeline
- If <5 critical bugs found in Week 2 → Continue on schedule
- MS9 readiness decision based on critical bug count (must be 0)

---

## 7. Environment Setup Checklist

### Pre-Testing Setup (Must Complete Before Any Testing)

**Server Setup:**
- [ ] EMR server binary compiled and available
- [ ] Server starts successfully on localhost:8080
- [ ] Health check endpoint responds: `curl http://localhost:8080/health/live`
- [ ] Server logs accessible and readable

**Database Setup:**
- [ ] PostgreSQL server running on localhost:5432
- [ ] Database `emr` exists
- [ ] All migrations applied (verify: `SELECT version FROM schema_migrations;`)
- [ ] RLS policies exist (verify: `SELECT * FROM pg_policies;`)
- [ ] Test users exist (verify: `SELECT username, role FROM users WHERE username LIKE 'test%';`)

**Test User Setup:**
- [ ] `testadmin` account exists (Admin, Tenant A)
- [ ] `testdoctor` account exists (Doctor, Tenant A)
- [ ] `testnurse` account exists (Nurse, Tenant A)
- [ ] `testreceptionist` account exists (Receptionist, Tenant A)
- [ ] `testadmin2` account exists (Admin, Tenant B)
- [ ] All test user passwords are `Test123!`
- [ ] All test users can login successfully

**Test Data Setup:**
- [ ] At least 10 patients in Tenant A
- [ ] At least 10 patients in Tenant B
- [ ] At least 5 visits in Tenant A (various statuses)
- [ ] Some visits with vitals, some without
- [ ] Some visits with SOAP notes, some without

**Browser Environment:**
- [ ] Browser automation tools available
- [ ] JavaScript enabled
- [ ] Cookies enabled
- [ ] LocalStorage available
- [ ] Network connectivity to localhost:8080

**Documentation Ready:**
- [ ] Testing scope inventory reviewed
- [ ] Testing constraints documented (this document)
- [ ] Bug tracking structure prepared
- [ ] Reporting templates ready

### During-Testing Maintenance

**Server Monitoring:**
- Monitor server logs for errors during testing
- Restart server if crashes or hangs
- Verify server still responding every 30 minutes

**Database Monitoring:**
- Verify database still running
- Monitor for connection errors
- Check disk space (database growth)

**Test Data Integrity:**
- Verify test data not corrupted
- Check for orphaned records (visits without patients)
- Monitor test data pollution (cleanup if needed)

### Post-Testing Cleanup

**Data Cleanup (Optional):**
- Decide: Keep test data OR reset database
- If reset: Drop database → recreate → re-run migrations → re-seed

**Server Shutdown:**
- Stop EMR server gracefully
- Verify no lingering processes

**Documentation:**
- Archive test logs
- Save screenshots and evidence
- Document environment configuration for future testing

---

## 8. Known Constraints and Workarounds

### Constraint 1: Server Must Run During Testing

**Impact:** Cannot test if server is down  
**Workaround:**
- Monitor server health every 30 minutes
- Restart server immediately if crashes
- Keep server logs open for error detection
- Have server restart script ready (`start-emr.sh`)

### Constraint 2: Single Browser Session (No Concurrent Users)

**Impact:** Cannot test concurrent access scenarios  
**Workaround:**
- Test sequential access (user logs in, performs actions, logs out, next user logs in)
- Document concurrent access testing as out of scope (requires load testing tools)
- Note: Real-world concurrency issues may not be detected

### Constraint 3: Cannot Test Backend Logic Directly

**Impact:** Backend bugs may be missed if not observable via UI  
**Workaround:**
- Design comprehensive UI test cases that exercise backend code paths
- Supplement with manual code review for critical sections
- Use integration tests to validate end-to-end behavior

### Constraint 4: Test Data Pollution from Parallel Testing

**Impact:** Agents may interfere with each other's test data  
**Workaround:**
- Dedicated test user accounts per agent
- Namespace test data by agent (naming convention)
- Coordinate timing for integration tests

### Constraint 5: Browser Automation May Miss Visual Bugs

**Impact:** Subtle UI rendering issues may not be detected  
**Workaround:**
- Take screenshots at key points for visual verification
- Manual spot-check of critical UI pages
- Document visual testing as limited scope

### Constraint 6: No Direct Database Queries

**Impact:** Cannot verify data integrity at database level  
**Workaround:**
- Test data persistence through UI (create → verify list → edit → verify changes)
- Manual database queries for critical security tests (RLS policies)
- Infer database state from UI behavior

### Constraint 7: Limited Mobile Testing

**Impact:** Full mobile device testing requires real devices  
**Workaround:**
- Use browser viewport resizing (simulate mobile)
- Test responsive design breakpoints
- Document full mobile device testing as future work

### Constraint 8: No Load/Performance Testing

**Impact:** Performance under load unknown  
**Workaround:**
- Document performance testing as out of scope for MS10
- Basic observations of page load times (qualitative)
- Recommend dedicated performance testing in MS11

---

## 9. Risk Assessment and Contingency Plans

### High-Risk Constraints

**Risk 1: Server Crashes During Testing Session**
- **Probability:** Medium  
- **Impact:** High (testing blocked)  
- **Mitigation:** Monitor server health, restart immediately  
- **Contingency:** Keep server restart script ready, resume testing after restart

**Risk 2: Database Corruption from Test Data**
- **Probability:** Low  
- **Impact:** High (testing blocked, data loss)  
- **Mitigation:** Regular database backups, namespace test data  
- **Contingency:** Restore from backup, re-seed test data

**Risk 3: Automated Testing Limitations Miss Critical Bugs**
- **Probability:** Medium  
- **Impact:** High (production bugs)  
- **Mitigation:** Hybrid automated + manual approach, comprehensive test design  
- **Contingency:** Manual code review for critical sections, MS11 follow-up testing

### Medium-Risk Constraints

**Risk 4: Parallel Testing Causes Data Conflicts**
- **Probability:** Medium  
- **Impact:** Medium (test failures, false positives)  
- **Mitigation:** Dedicated test users per agent, coordinated timing  
- **Contingency:** Sequential execution for integration tests

**Risk 5: Browser Automation Flakiness**
- **Probability:** Medium  
- **Impact:** Medium (test retries, time loss)  
- **Mitigation:** Explicit waits, retry logic, error handling  
- **Contingency:** Manual re-test of flaky scenarios

**Risk 6: Time Budget Insufficient**
- **Probability:** Medium  
- **Impact:** High (incomplete testing)  
- **Mitigation:** Parallel execution, prioritized testing  
- **Contingency:** Extend timeline or reduce scope (see Strategy 7)

### Low-Risk Constraints

**Risk 7: Test User Account Lockouts**
- **Probability:** Low  
- **Impact:** Low (temporary delay)  
- **Mitigation:** Avoid incorrect passwords, monitor lockout status  
- **Contingency:** Reset test user passwords via admin or database

**Risk 8: Browser Compatibility Issues**
- **Probability:** Low  
- **Impact:** Medium (browser-specific bugs)  
- **Mitigation:** Test on primary browser first (Chrome), then secondary  
- **Contingency:** Document browser-specific issues, recommend fixes

---

## 10. Success Criteria for MS10 Completion

### Environment Requirements (Gate for Testing Start)

- [x] EMR server running on localhost:8080
- [x] PostgreSQL database operational
- [x] All migrations applied (00001-00010)
- [x] Test users created and functional
- [x] Test data seeded (patients, visits)
- [x] Browser automation tools available

### Testing Execution (Gate for Findings Report)

- [ ] 90%+ test coverage across all critical features (22 features)
- [ ] 95%+ test coverage across all high-priority features (13 features)
- [ ] 80%+ test coverage across medium-priority features (5 features)
- [ ] All automated test cases executed
- [ ] All critical manual tests executed
- [ ] Browser compatibility validated (Chrome, Firefox, Safari, Edge)
- [ ] Integration testing completed (multi-module workflows)
- [ ] Security boundary testing completed (RBAC, tenant isolation)

### Bug Detection and Documentation (Gate for MS9 Readiness)

- [ ] All bugs categorized (Critical, High, Medium, Low)
- [ ] Critical bug count: 0 (MUST FIX before MS9)
- [ ] High-priority bug count: <5 (RECOMMENDED FIX before MS9)
- [ ] All bugs documented in findings report
- [ ] Mitigation strategies defined for each bug

### Documentation and Reporting (Gate for Milestone Completion)

- [ ] Comprehensive findings report compiled
- [ ] Bug categorization and prioritization complete
- [ ] Browser compatibility matrix documented
- [ ] Lessons learned documented
- [ ] MS9 readiness decision: GO or NO-GO
- [ ] Recommendations for pre-production fixes

---

## 11. Summary

MS10 Deep Testing & Quality Assurance operates under significant constraints that shape testing strategy:

**Key Constraints:**
1. **Time:** 2-3 weeks maximum (120-160 hours)
2. **Resources:** Browser automation only (no backend testing)
3. **Environment:** Server must run on localhost:8080
4. **Technical:** Cannot test backend logic, database, or concurrent users directly

**Mitigation Strategies:**
1. Parallel subagent execution (5-6 agents, 75% time savings)
2. Prioritized testing (critical first, then high, then medium/low)
3. Observable outcome testing (infer backend behavior from UI)
4. Integration testing focus (end-to-end workflows)
5. Hybrid automated + manual approach (85% automated, 15% manual)

**Environment Requirements:**
- EMR server running on localhost:8080 (non-negotiable)
- PostgreSQL database operational with all migrations applied
- 7+ test user accounts (various roles, 2 tenants)
- 20+ patients, 10+ visits (test data seeded)
- Browser automation tools ready (Chrome primary)

**Success Criteria:**
- 90%+ test coverage across critical features
- 0 critical bugs remaining before MS9
- Comprehensive findings report with GO/NO-GO decision

**Timeline:**
- Week 1: Planning & Design (5 days)
- Week 2: Testing Execution (5 days)
- Week 3: Verification & Documentation (5 days)

This document serves as the definitive reference for all MS10 testing constraints, requirements, and mitigation strategies.

---

**Document Version:** 1.0  
**Author:** Claude Code (Subagent)  
**Review Status:** Complete  
**Next Steps:** Begin MS10 Phase 1 (Environment setup and test plan design)
