# MS10 Master Test Plan and Coverage Matrix

**Issue:** #174  
**Date:** 2025-01-16  
**Status:** Complete  
**Milestone:** MS10 - Deep Testing & Quality Assurance  
**Owner:** ANSVK  
**Version:** 1.0

---

## Executive Summary

This Master Test Plan defines the comprehensive testing strategy for validating 150+ features across MS1-MS8 of the Clinic EMR system before production deployment (MS9). Testing employs a risk-based, browser-driven methodology using parallel subagent automation to achieve 90%+ test coverage within a 2-3 week timeline. The plan prioritizes critical features (patient safety, security, data isolation) first, ensuring zero critical bugs remain before MS9 production deployment with real users.

**Key Metrics:**
- **Total Features:** 42 feature groups across 8 modules
- **Test Scenarios:** 560-750 scenarios
- **Coverage Target:** 90%+ overall (100% critical features)
- **Timeline:** 15 business days (3 weeks)
- **Quality Standard:** Zero critical bugs before MS9

**Testing Philosophy:**
MS10 serves as internal quality assurance before external user acceptance testing (MS9), using subagents to simulate real user interactions through browser automation, supplemented with targeted manual testing for backend verification.

---

## 1. Test Objectives

### Primary Objectives

**1. Validate Feature Completeness**
- Verify all MS1-MS8 features function as designed
- Confirm all user workflows complete successfully
- Validate integration between modules

**2. Ensure Zero Critical Bugs**
- Identify and fix all data integrity issues
- Eliminate all security vulnerabilities
- Resolve all system stability problems
- **Target:** 0 critical bugs before MS9

**3. Achieve 90%+ Test Coverage**
- Critical features: 100% coverage (22 features)
- High-priority features: 95%+ coverage (13 features)
- Medium-priority features: 80%+ coverage (5 features)
- Low-priority features: 50%+ coverage (2 features)

**4. Validate MS9 Readiness**
- Confirm system stability under typical usage
- Verify core clinical workflows end-to-end
- Validate multi-tenant data isolation
- Document known limitations and workarounds

### Secondary Objectives

**5. Browser Compatibility Validation**
- Test on 5 desktop browsers (Chrome, Firefox, Safari, Edge, latest 2 versions)
- Test on 2 mobile browsers (iOS Safari, Android Chrome)
- Verify responsive design (320px - 1920px)

**6. Security Boundary Testing**
- Validate RBAC permission enforcement across all 7 roles
- Confirm tenant isolation (zero cross-tenant data leakage)
- Test authentication and session management
- Verify audit logging completeness

**7. Integration Testing**
- Validate multi-module workflows (Patient → Visit → SOAP)
- Test cross-role scenarios (Receptionist → Nurse → Doctor)
- Verify tenant context propagation throughout system

**8. Lessons Learned Capture**
- Document testing methodology effectiveness
- Record subagent automation insights
- Analyze bug patterns for future prevention
- Create case study on template field mismatch issue

---

## 2. Scope of Testing

### In-Scope Features

**MS1: Patient Management Module (7 features)**
- Patient CRUD operations (Create, Read, Update, Delete)
- Patient search and filtering (name, MRN, DOB, demographics)
- Patient profile management
- Patient status management (activate/deactivate)
- FHIR R4 export
- Concurrent edit protection
- Multi-tenant patient isolation

**MS2: Authentication Module (4 features)**
- User login/logout flows
- Session management (timeout, persistence)
- Security protections (CSRF, throttling, timing attacks)
- Password validation and security

**MS3: RBAC Module (5 features)**
- Role management (7 roles: Admin, Doctor, Nurse, Pharmacist, Receptionist, Manager, Peer Counselor)
- Permission system (CRUDE operations model)
- Access control enforcement
- Audit logging (all events)
- Role assignment workflows

**MS4: Production Readiness Module (5 features)**
- HTTPS/TLS infrastructure
- Monitoring and alerting (Prometheus, Grafana)
- Automated backup system
- Security hardening
- Deployment automation

**MS5: Visit/Encounter Module (5 features)**
- Visit registration and tracking
- SOAP notes documentation
- Vital signs recording (BP, HR, RR, Temp, SpO2, Weight, Height, BMI)
- Clinical workflow integration
- FHIR R4 Encounter export

**MS6: Operational Maturity Module (5 features)**
- Multi-factor authentication (MFA) with TOTP
- Break-glass emergency access
- Audit log UI and dashboard
- Advanced monitoring (OpenTelemetry, Jaeger)
- Health checks and self-healing

**MS7: Multi-Tenant Phase 1 (5 features)**
- Tenant infrastructure
- Data isolation (Row-Level Security)
- Tenant context propagation
- Tenant-scoped authentication
- Tenant management API

**MS8: Multi-Tenant Phase 2 (6 features)**
- Tenant branding configuration
- Dynamic CSS theming
- Logo upload and storage
- Branded email templates
- Branded PDF exports
- Branding admin UI

**Total:** 42 feature groups, 150+ individual features

### Out-of-Scope Items

**Not Included in MS10:**
- Performance/load testing at scale (10,000+ concurrent users)
- Features not yet implemented (prescriptions, lab orders, billing, scheduling)
- Third-party integrations (HL7 v2.x, payment gateways, SMS services)
- Advanced security testing (penetration testing by security firm)
- Full WCAG 2.1 AA/AAA accessibility compliance audit
- Localization/internationalization (English only)
- Platform-specific testing (macOS deployment, container orchestration)

---

## 3. Test Approach

### 3.1 Testing Methodology

**Risk-Based, Browser-Driven Testing**

MS10 employs a hybrid testing approach combining automated browser-based testing (85% of test cases) with targeted manual testing (15%) to achieve comprehensive coverage within timeline constraints.

**Core Principles:**
1. **Risk-Based Prioritization:** Test critical features first (patient safety, security, compliance)
2. **Observable Outcome Testing:** Validate backend behavior through UI interactions
3. **Parallel Execution:** 4-6 subagents testing modules simultaneously
4. **Integration Focus:** End-to-end workflows over isolated unit tests
5. **Zero Critical Bugs:** No production deployment until all critical issues resolved

### 3.2 Browser-Based Automated Testing (85%)

**What Gets Tested:**
- UI functionality (forms, navigation, search, filtering)
- User workflows (login, patient registration, visit documentation)
- Data persistence (create → verify → edit → verify)
- Security boundaries (unauthorized access attempts, role-based hiding)
- Browser compatibility (5 desktop + 2 mobile browsers)
- Responsive design (multiple viewport sizes)

**How It Works:**
- Subagents act as human users navigating EMR through browser automation
- Each subagent executes test scenarios (login → perform actions → verify outcomes)
- Screenshots and logs captured for all test steps
- Findings documented with reproduction steps

**Parallel Execution Strategy:**
- Agent 1: Patient Management module (MS1)
- Agent 2: Visit Management module (MS5)
- Agent 3: User Management and RBAC (MS2, MS3)
- Agent 4: Authentication and session testing (MS2)
- Agent 5: Browser compatibility testing (Chrome, Firefox, Safari, Edge)
- Agent 6: Integration testing (cross-module workflows)

**Expected Time Savings:** 75% reduction (parallel vs sequential execution)

### 3.3 Manual Testing (15%)

**What Gets Tested:**
- Backend code review (template field consistency, import verification)
- Database verification (RLS policies, tenant isolation queries)
- Security deep dive (CSRF tokens, session storage, password hashing)
- Performance profiling (query analysis, metrics review)
- Accessibility compliance (basic WCAG checks)

**Manual Test Procedures:**
1. **Template Consistency Validation:**
   - Search all templates for field name references
   - Verify field names match handler structs
   - Tools: grep, file search

2. **Database RLS Policy Verification:**
   - Query pg_policies to verify all tables have RLS
   - Test tenant isolation with direct SQL queries
   - Validate audit log entries in database

3. **Security Code Review:**
   - Verify CSRF token implementation
   - Check session management mechanisms
   - Validate bcrypt password hashing

### 3.4 Test Types

**Functional Testing:**
- Verify individual features work as designed
- Test all CRUD operations
- Validate form submissions and validations
- Test search and filter operations

**Integration Testing:**
- Verify modules work correctly together
- Test complete user journeys across multiple modules
- Validate data flows between modules
- Test state transitions

**Security Testing:**
- Test authentication bypass attempts
- Validate authorization boundaries
- Attempt SQL injection and XSS attacks
- Verify CSRF protection
- Test tenant isolation

**Browser Compatibility Testing:**
- Test critical features on all browsers
- Verify responsive design at multiple breakpoints
- Document browser-specific issues

**Error Recovery Testing:**
- Test form validation errors with recovery
- Verify error messages are clear and actionable
- Test recovery paths (fix error, resubmit)
- Validate data not lost on error

**User Journey Testing:**
- Simulate real-world clinical workflows
- Multi-role workflows (Receptionist → Nurse → Doctor)
- Complete patient registration and visit documentation
- Admin workflows (user management, audit review)

---

## 4. Test Coverage Matrix

### 4.1 Coverage Summary by Priority

| Priority Level | Features | Coverage Target | Test Scenarios | Status |
|---------------|----------|-----------------|----------------|--------|
| **Critical** | 22 (52%) | 100% | 350-450 | Pending |
| **High** | 13 (31%) | 95% | 150-200 | Pending |
| **Medium** | 5 (12%) | 80% | 50-80 | Pending |
| **Low** | 2 (5%) | 50% | 10-20 | Pending |
| **TOTAL** | 42 (100%) | 90%+ | 560-750 | Pending |

### 4.2 Detailed Coverage Matrix

#### MS1: Patient Management Module

| Module | Feature | Priority | Test Scenarios | Coverage % | Status |
|--------|---------|----------|----------------|-----------|--------|
| MS1 | Patient CRUD Operations | Critical | 50-70 | 100% | Pending |
| MS1 | Patient Search (Name, MRN, DOB) | Critical | 30-40 | 100% | Pending |
| MS1 | Patient Filtering (Status, Demographics) | Critical | 20-30 | 100% | Pending |
| MS1 | Patient Profile Management | Critical | 15-20 | 100% | Pending |
| MS1 | Multi-Tenant Patient Isolation | Critical | 10-15 | 100% | Pending |
| MS1 | FHIR R4 Export | High | 10-15 | 95% | Pending |
| MS1 | Concurrent Edit Protection | Medium | 10-15 | 80% | Pending |

**MS1 Test Scenario Breakdown:**
- Create patient with all required fields → verify success
- Create patient with missing required field → verify error
- Edit patient demographics → verify changes persist
- Delete patient (soft delete) → verify not in active list
- Search by partial name → verify correct results
- Search by MRN → verify exact match
- Filter by status (active/inactive) → verify filtered results
- Multi-tenant: Tenant A user cannot see Tenant B patients
- FHIR export → verify JSON compliance
- Concurrent edit conflict → verify warning displayed

#### MS2: Authentication Module

| Module | Feature | Priority | Test Scenarios | Coverage % | Status |
|--------|---------|----------|----------------|-----------|--------|
| MS2 | User Login/Logout | Critical | 25-30 | 100% | Pending |
| MS2 | Session Management | Critical | 20-25 | 100% | Pending |
| MS2 | Security Protections (CSRF, Throttling) | Critical | 20-25 | 100% | Pending |
| MS2 | Password Validation | High | 15-20 | 95% | Pending |

**MS2 Test Scenario Breakdown:**
- Valid login → verify redirect to dashboard
- Invalid username → verify generic error message
- Invalid password → verify generic error message
- Logout → verify session terminated
- Session timeout (30 min idle) → verify redirect to login
- Session maximum (8 hours) → verify forced logout
- CSRF token validation → verify form submission requires token
- Login throttling → verify exponential backoff on failures
- Password validation (min 8 chars, letter+number) → verify enforced

#### MS3: RBAC Module

| Module | Feature | Priority | Test Scenarios | Coverage % | Status |
|--------|---------|----------|----------------|-----------|--------|
| MS3 | Role Management (7 Roles) | Critical | 60-80 | 100% | Pending |
| MS3 | Permission System (CRUDE) | Critical | 40-50 | 100% | Pending |
| MS3 | Access Control Enforcement | Critical | 30-40 | 100% | Pending |
| MS3 | Audit Logging | Critical | 15-20 | 100% | Pending |
| MS3 | Role Assignment | High | 10-15 | 95% | Pending |

**MS3 Test Scenario Breakdown (7 roles × scenarios each):**
- Admin: Full access → verify can perform all actions
- Doctor: Clinical access → verify can CRUD patients/visits, cannot delete users
- Nurse: Limited clinical → verify can record vitals, cannot delete patients
- Receptionist: Demographics → verify can register patients, cannot view SOAP notes
- Pharmacist: Read-only clinical → verify can view, cannot edit
- Manager: Reporting → verify can view all data, manage users
- Peer Counselor: Limited patients → verify can only access assigned patients
- Attempt unauthorized action → verify blocked (button hidden or error)
- Role assignment → verify user gains correct permissions
- Audit log → verify all actions logged

#### MS4: Production Readiness Module

| Module | Feature | Priority | Test Scenarios | Coverage % | Status |
|--------|---------|----------|----------------|-----------|--------|
| MS4 | HTTPS/TLS Infrastructure | Critical | 10-15 | 100% | Pending |
| MS4 | Monitoring & Alerting | High | 15-20 | 95% | Pending |
| MS4 | Automated Backup System | Critical | 10-15 | 100% | Pending |
| MS4 | Security Hardening | High | 15-20 | 95% | Pending |
| MS4 | Deployment Automation | High | 10-15 | 95% | Pending |

**MS4 Test Scenario Breakdown:**
- HTTPS redirect → verify HTTP redirects to HTTPS
- Security headers → verify HSTS, CSP, X-Frame-Options present
- Prometheus metrics → verify metrics endpoint accessible
- Grafana dashboards → verify dashboards load
- Backup system → verify automated backups running
- Restore procedure → verify backup can be restored
- Rate limiting → verify excessive requests blocked

#### MS5: Visit/Encounter Module

| Module | Feature | Priority | Test Scenarios | Coverage % | Status |
|--------|---------|----------|----------------|-----------|--------|
| MS5 | Visit CRUD Operations | Critical | 40-50 | 100% | Pending |
| MS5 | Vital Signs Recording | Critical | 60-80 | 100% | Pending |
| MS5 | SOAP Notes Documentation | Critical | 60-80 | 100% | Pending |
| MS5 | Clinical Workflow Integration | High | 30-40 | 95% | Pending |
| MS5 | FHIR R4 Encounter Export | High | 10-15 | 95% | Pending |

**MS5 Test Scenario Breakdown:**
- Create visit for patient → verify success
- Change visit status (Scheduled → In Progress → Complete) → verify transitions
- Record all vital signs (BP, HR, RR, Temp, SpO2, Weight, Height) → verify saved
- BMI auto-calculation → verify correct calculation
- Document SOAP notes (all 4 sections) → verify saved
- Multi-role workflow: Receptionist creates visit → Nurse records vitals → Doctor documents SOAP
- Multi-tenant: Tenant A user cannot see Tenant B visits
- FHIR export → verify JSON compliance
- **Template field validation:** Verify .VitalsInput and .SOAPInput fields work correctly

#### MS6: Operational Maturity Module

| Module | Feature | Priority | Test Scenarios | Coverage % | Status |
|--------|---------|----------|----------------|-----------|--------|
| MS6 | Multi-Factor Authentication (MFA) | Critical | 50-60 | 100% | Pending |
| MS6 | Break-Glass Emergency Access | Critical | 25-35 | 100% | Pending |
| MS6 | Audit Log UI/Dashboard | High | 25-35 | 95% | Pending |
| MS6 | Advanced Monitoring (APM) | High | 15-20 | 95% | Pending |
| MS6 | Health Checks & Self-Healing | High | 10-15 | 95% | Pending |

**MS6 Test Scenario Breakdown:**
- **PREREQUISITE:** MS6 critical TOTP bug MUST be fixed before testing
- MFA enrollment → scan QR code → verify TOTP codes accepted
- MFA login → verify TOTP code required
- MFA backup codes → verify codes work and are marked used
- MFA recovery → verify recovery process works
- Trusted device → verify 30-day trust works
- Break-glass activation → verify security question verification
- Emergency session → verify time-limited (4 hours)
- Emergency audit trail → verify 100% coverage
- Audit log UI → verify search, filter, export
- Health check endpoints → verify /health/live, /health/ready, /health/startup

#### MS7: Multi-Tenant Phase 1 Module

| Module | Feature | Priority | Test Scenarios | Coverage % | Status |
|--------|---------|----------|----------------|-----------|--------|
| MS7 | Tenant Infrastructure | Critical | 10-15 | 100% | Pending |
| MS7 | Data Isolation (RLS) | Critical | 40-50 | 100% | Pending |
| MS7 | Tenant Context Propagation | Critical | 20-25 | 100% | Pending |
| MS7 | Tenant-Scoped Authentication | Critical | 15-20 | 100% | Pending |
| MS7 | Tenant Management API | High | 10-15 | 95% | Pending |

**MS7 Test Scenario Breakdown:**
- **ZERO TOLERANCE:** Cross-tenant data leakage
- Create data in Tenant A → verify not visible in Tenant B
- Create data in Tenant B → verify not visible in Tenant A
- Login as Tenant A user → verify sees only Tenant A data
- Login as Tenant B user → verify sees only Tenant B data
- Attempt to access other tenant data via URL manipulation → verify blocked
- Database RLS policy verification (manual SQL queries)
- Tenant context in audit logs → verify correct tenant recorded
- Create tenant via API → verify success (superadmin only)
- Tenant activation/deactivation → verify enforced

#### MS8: Multi-Tenant Phase 2 Module

| Module | Feature | Priority | Test Scenarios | Coverage % | Status |
|--------|---------|----------|----------------|-----------|--------|
| MS8 | Tenant Branding Configuration | Medium | 15-20 | 80% | Pending |
| MS8 | Dynamic CSS Theming | Medium | 15-20 | 80% | Pending |
| MS8 | Logo Upload & Storage | Medium | 15-20 | 80% | Pending |
| MS8 | Branding Admin UI | Medium | 10-15 | 80% | Pending |
| MS8 | Branded Email Templates | Low | 5-10 | 50% | Pending |
| MS8 | Branded PDF Exports | Low | 5-10 | 50% | Pending |

**MS8 Test Scenario Breakdown:**
- Upload logo → verify displays in header, footer, login page
- Configure brand colors → verify CSS variables applied
- Customize clinic name → verify appears throughout application
- Branding live preview → verify preview matches actual
- Tenant-specific branding → verify zero branding bleed between tenants
- Reset branding to defaults → verify works
- Email templates → verify branding applied
- PDF exports → verify branding in documents

---

## 5. Entry and Exit Criteria

### 5.1 Entry Criteria (Phase 4: Testing Execution)

**Before testing can begin, ALL of the following must be true:**

**Planning Complete:**
- [ ] All Phase 1-3 issues marked complete (10 issues: #168-#177)
- [ ] Testing scope document approved
- [ ] Success criteria document approved
- [ ] Master test plan approved (this document)
- [ ] Test scenarios written and reviewed
- [ ] Bug tracking structure prepared
- [ ] Planning Approval Gate passed

**Environment Ready:**
- [ ] EMR server running on localhost:8080
- [ ] Health check endpoint responds: `curl http://localhost:8080/health/live`
- [ ] PostgreSQL database operational on localhost:5432
- [ ] All migrations applied (verify: `SELECT version FROM schema_migrations;` returns 00010)
- [ ] RLS policies exist on all 19 tables (verify: `SELECT * FROM pg_policies;`)

**Test Data Seeded:**
- [ ] 7+ test user accounts exist (testadmin, testdoctor, testnurse, testreceptionist, testmanager, testadmin2, testdoctor2)
- [ ] All test users have role assigned and belong to tenant
- [ ] At least 10 patients in Tenant A
- [ ] At least 10 patients in Tenant B
- [ ] At least 5 visits in Tenant A (various statuses)
- [ ] Some visits have vitals and SOAP notes recorded

**Tools Ready:**
- [ ] Browser automation tools available
- [ ] Subagent orchestration configured
- [ ] Bug tracking system prepared
- [ ] Reporting templates ready

**Blockers Resolved:**
- [ ] MS6 critical TOTP bug FIXED (cannot test MFA until resolved)
- [ ] MS6 integration gaps in main.go FIXED (3 gaps documented in Issue #087)
- [ ] Server stability verified (no crashes during preliminary testing)

### 5.2 Exit Criteria (Phase 5: Verification Complete)

**Testing can be marked complete when ALL of the following are true:**

**Test Execution Complete:**
- [ ] All 11 test execution issues marked complete (#178-#188)
- [ ] All automated test scenarios executed (560-750 scenarios)
- [ ] All critical manual tests executed (template consistency, RLS verification, security review)
- [ ] Browser compatibility testing complete (5 desktop + 2 mobile browsers)
- [ ] Integration testing complete (multi-module workflows)
- [ ] Security boundary testing complete (RBAC, tenant isolation)

**Coverage Targets Met:**
- [ ] Critical features: 100% coverage achieved (22/22 features tested)
- [ ] High-priority features: ≥95% coverage achieved (12+/13 features tested)
- [ ] Medium-priority features: ≥80% coverage achieved (4+/5 features tested)
- [ ] Low-priority features: ≥50% coverage achieved (1+/2 features tested)
- [ ] Overall coverage: ≥90% achieved

**Bug Resolution:**
- [ ] Zero Critical bugs open (100% resolved and verified)
- [ ] All Major bugs documented with fix/defer decision
- [ ] Maximum 5 Major bugs deferred to future milestones
- [ ] All deferred Major bugs have documented workarounds
- [ ] All fixed bugs verified through re-testing

**Documentation Complete:**
- [ ] Findings report compiled (#191)
- [ ] Milestone retrospective complete (#192)
- [ ] All bugs documented with: Title, Severity, Module, Reproduction Steps, Screenshots, Impact
- [ ] Bug statistics compiled (Critical/Major/Minor counts)
- [ ] Coverage metrics documented (actual coverage per module)
- [ ] Browser compatibility matrix documented

**MS9 Readiness Validated:**
- [ ] All MS9 readiness criteria confirmed (see Section 9)
- [ ] Core workflows validated end-to-end
- [ ] Multi-tenant isolation verified (zero data leakage)
- [ ] System stability confirmed (no crashes)
- [ ] Known limitations documented

**Quality Gates Passed:**
- [ ] Planning Approval Gate ✓
- [ ] Testing Execution Complete Gate ✓
- [ ] Quality Standards Met Gate ✓
- [ ] MS10 Final Completion Gate ✓

**Stakeholder Approval:**
- [ ] Project Owner sign-off obtained
- [ ] Key stakeholders reviewed findings report
- [ ] GO/NO-GO decision for MS9 documented

---

## 6. Resource Requirements

### 6.1 Test Environment

**Server Infrastructure:**
- EMR application server
  - Host: localhost
  - Port: 8080
  - Protocol: HTTP (direct, not via Caddy)
  - Uptime requirement: Running during all test sessions (2-4 hours each)
  - Restart capability: Available for server crash recovery

**Database Infrastructure:**
- PostgreSQL database
  - Host: localhost (or configured host)
  - Port: 5432 (default)
  - Database: emr
  - User: postgres (or configured user with full privileges)
  - Migrations: All 10 migrations applied (00001-00010)
  - RLS policies: Active on all 19 tenant-aware tables

**Browser Environment:**
- Desktop browsers: Chrome, Firefox, Safari, Edge (latest 2 versions each)
- Mobile browsers: iOS Safari, Android Chrome (latest versions)
- JavaScript enabled, cookies enabled, LocalStorage available
- Viewport resizing capability for responsive testing

### 6.2 Test Data

**User Accounts (Minimum 7 accounts):**

| Username | Password | Role | Tenant | Purpose |
|----------|----------|------|--------|---------|
| testadmin | Test123! | Admin | Tenant A | Full system access |
| testdoctor | Test123! | Doctor | Tenant A | Clinical workflows |
| testnurse | Test123! | Nurse | Tenant A | Limited clinical |
| testreceptionist | Test123! | Receptionist | Tenant A | Demographics |
| testmanager | Test123! | Manager | Tenant A | Reporting |
| testadmin2 | Test123! | Admin | Tenant B | Tenant isolation |
| testdoctor2 | Test123! | Doctor | Tenant B | Cross-tenant testing |

**Patient Data (Minimum 20 patients):**
- 10 patients in Tenant A (diverse demographics)
- 10 patients in Tenant B (diverse demographics)
- Various ages, genders, names for search testing

**Visit Data (Minimum 10 visits):**
- 5 visits in Tenant A (various statuses)
- 5 visits in Tenant B (various statuses)
- Some with vitals and SOAP notes
- Some without data for testing data entry

### 6.3 Testing Tools

**Automated Testing:**
- Claude Browser tools (subagent automation)
- Parallel subagent orchestration (4-6 agents)
- Screenshot capture capability
- Log aggregation

**Manual Testing:**
- Code search tools (grep, ripgrep)
- PostgreSQL client (psql) for database queries
- Browser DevTools for inspection
- Static analysis tools (go vet, golint)

**Bug Tracking:**
- Structured bug reporting system
- Severity classification (Critical, Major, Minor)
- Status tracking (Open, In Progress, Fixed, Deferred)
- Traceability to test scenarios

**Reporting:**
- Test coverage tracking
- Bug statistics compilation
- Browser compatibility matrix
- Findings report generation

### 6.4 Human Resources

**Roles and Responsibilities:**

**Project Owner (ANSVK):**
- Approve test plan and strategy
- Review findings report
- Make GO/NO-GO decision for MS9
- Sign off on MS10 completion

**Testing Lead:**
- Execute test scenarios
- Document findings
- Triage bugs
- Coordinate subagent execution
- Compile findings report

**Quality Assurance Lead:**
- Verify test coverage
- Validate bug categorization
- Review critical bug resolutions
- Sign off on quality standards

**Development Team:**
- Fix critical bugs within 24-48 hours
- Fix major bugs as prioritized
- Provide technical clarification on issues
- Verify fixes ready for re-testing

**Subagents (AI-powered automated testers):**
- Execute browser-based test scenarios
- Document findings with screenshots
- Report bugs with reproduction steps
- 4-6 agents operating in parallel

---

## 7. Schedule and Milestones

### 7.1 Three-Week Timeline

**Total Duration:** 15 business days (3 weeks)  
**Estimated Hours:** 115-155 hours (testing + documentation)

### Week 1: Planning & Critical Blocker Resolution

**Days 1-2 (Planning Phase 1-3):**
- Finalize all planning documents (#168-#177)
- Review and approve test plan (this document)
- Set up test environment (server, database, test users)
- Seed test data (20 patients, 10 visits across 2 tenants)
- **Deliverable:** Planning Approval Gate passed

**Days 3-5 (Critical Blocker Resolution):**
- **BLOCKER:** Fix MS6 critical TOTP bug (Issue #086)
- **BLOCKER:** Fix MS6 integration gaps in main.go (Issue #087, 3 gaps)
- Verify fixes with unit + integration tests
- Re-test MFA flows to confirm TOTP bug resolved
- **Deliverable:** Critical bugs resolved, system ready for comprehensive testing
- **Gate:** Cannot proceed to Phase 4 until these blockers resolved

### Week 2: Test Execution (Phase 4)

**Days 6-8 (Critical Features Testing):**

**Day 6: Patient & Visit Management**
- Patient Management tests (#178) - Agent 1
  - Patient CRUD operations
  - Patient search and filtering
  - Multi-tenant patient isolation
- Visit Management tests (#179) - Agent 2
  - Visit CRUD operations
  - Visit status transitions
  - Multi-tenant visit isolation
- **Target:** 100-150 test scenarios executed

**Day 7: Vitals, SOAP & User Management**
- Vitals & SOAP tests (#180) - Agent 2
  - All vital signs recording
  - BMI auto-calculation
  - SOAP notes documentation
  - **Template field validation** (critical: .VitalsInput/.SOAPInput)
- User Management tests (#181) - Agent 3
  - User CRUD operations
  - Role assignment workflows
  - RBAC permission enforcement (all 7 roles)
- **Target:** 120-180 test scenarios executed

**Day 8: Authentication & Code Validation**
- Authentication & session tests (#182) - Agent 4
  - Login/logout flows
  - Session timeout and persistence
  - Security protections (CSRF, throttling)
  - MFA enrollment and authentication (post-TOTP bug fix)
- Template consistency validation (#183) - Manual
  - Search all templates for field name references
  - Verify no .Input vs .VitalsInput/.SOAPInput mismatches
- Route/handler mapping verification (#184) - Manual
  - Verify all routes have handlers
  - Check handler signatures
- Import/dependency analysis (#185) - Manual
  - Check for unused imports
  - Verify no circular dependencies
- **Target:** 80-120 test scenarios executed + manual validation complete

**Days 9-10 (Integration Testing):**

**Day 9: End-to-End Workflows**
- Complete patient journey (#186) - Agent 6
  - Patient registration → first visit → vitals → SOAP → complete
  - Validate Receptionist → Nurse → Doctor workflow
- Multi-visit journey (#187) - Agent 6
  - Follow-up visits, multiple encounter types
  - Multi-role workflows across roles
- **Target:** 10-15 integration scenarios

**Day 10: Error Recovery & Cross-Tenant Testing**
- Error recovery testing (#188) - Agents 1-4
  - Form validation errors with recovery
  - Session timeout during form entry
  - Server errors with retry
- Cross-tenant verification - Agent 5
  - Tenant A/B isolation across all modules
  - **Zero tolerance** for cross-tenant data leakage
- **Target:** 50-80 test scenarios

**Week 2 Deliverable:** All 11 test execution issues complete, findings documented

### Week 3: Verification & Documentation (Phase 5-6)

**Days 11-12 (Verification Phase 5):**

**Day 11: Coverage Verification**
- Test coverage verification (#189)
  - Calculate coverage per priority level
  - Verify critical features 100% coverage
  - Verify overall coverage ≥90%
  - Identify and document gaps
  - Assess risk of gaps
- **Deliverable:** Coverage verification report

**Day 12: Bug Validation**
- Bug report validation (#190)
  - Review all bugs for correct categorization
  - Verify Critical and Major bugs with reproduction
  - Merge duplicate bugs
  - Close invalid bugs
  - Prioritize bug fix order
- Critical bug resolution verification
  - Verify all Critical bugs fixed
  - Re-test Critical bug fixes
  - Ensure ZERO Critical bugs open
- Major bug status documentation
  - Determine fix/defer decision for each Major bug
  - Document workarounds for deferred bugs
  - Verify fixed Major bugs
  - Limit deferred Major bugs to maximum 5
- **Deliverable:** Bug validation report, zero Critical bugs open

**Days 13-14 (Documentation Phase 6):**

**Day 13: Findings Report**
- Compile comprehensive findings report (#191)
  - Executive summary
  - Testing methodology
  - Findings by module (MS1-MS8)
  - Bug lists (Critical, Major, Minor)
  - Coverage analysis (actual vs target)
  - Browser compatibility matrix
  - Security testing results
  - Recommendations for pre-production fixes
- **Deliverable:** Comprehensive findings report

**Day 14: Retrospective & MS9 Readiness**
- Prepare milestone retrospective (#192)
  - Lessons learned from MS10
  - Binary mismatch case study (template field issue)
  - Testing methodology assessment
  - Subagent effectiveness evaluation
  - Recommendations for future milestones
- MS9 readiness assessment
  - Validate all MS9 readiness criteria
  - System stability confirmation
  - Known limitations documentation
  - **GO/NO-GO decision for MS9**
- **Deliverable:** Milestone retrospective, MS9 readiness decision

**Day 15 (Final Approval):**
- Stakeholder review of findings report
- MS10 Final Completion Gate sign-off
- GO/NO-GO decision for MS9 production deployment
- **Deliverable:** MS10 complete, MS9 approved to start (or NO-GO with justification)

### 7.2 Milestones and Checkpoints

**Checkpoint 1 (End of Day 5): Critical Blockers Resolved**
- MS6 critical bugs fixed? YES/NO
- If NO: Cannot proceed, escalate to stakeholders
- If YES: Proceed to test execution

**Checkpoint 2 (End of Day 8): Critical Features Tested**
- 22 Critical features tested? X/22
- Critical bugs found? X bugs (target <5)
- If >5 Critical bugs: Extend timeline or reduce scope
- If ≤5 Critical bugs: Continue on schedule

**Checkpoint 3 (End of Day 10): Test Execution Complete**
- 11 test execution issues complete? X/11
- Test coverage achieved? X% (target ≥90%)
- If <85% coverage: Extend timeline or reduce scope
- If ≥85% coverage: Proceed to verification

**Checkpoint 4 (End of Day 12): Verification Complete**
- Zero Critical bugs open? YES/NO
- Major bugs addressed? X/Y (max 5 deferred)
- If Critical bugs open: MUST FIX before MS10 completion
- If Critical bugs resolved: Proceed to documentation

**Checkpoint 5 (End of Day 15): MS10 Complete**
- Findings report delivered? YES/NO
- MS9 readiness criteria met? YES/NO
- Stakeholder sign-off? YES/NO
- Decision: GO/NO-GO for MS9

---

## 8. Risk Assessment and Mitigation

### 8.1 High-Risk Areas

**Risk 1: MS6 Critical TOTP Bug**
- **Severity:** CRITICAL
- **Probability:** Known issue (100%)
- **Impact:** Cannot test MFA until resolved, production blocker
- **Mitigation:** 
  - Fix during Week 1 (Days 3-5)
  - Assign highest priority to development team
  - Verify fix with comprehensive MFA testing
  - Gate: Cannot proceed to Phase 4 without resolution
- **Contingency:** If fix takes >1 week, test all other modules first, add MFA testing as mini-milestone

**Risk 2: Template Field Consistency Issues**
- **Severity:** CRITICAL
- **Probability:** Medium (recent .Input vs .VitalsInput/.SOAPInput issue)
- **Impact:** Forms may not submit, data loss
- **Mitigation:**
  - Dedicated Issue #183 for template consistency validation
  - Manual code review: Search all templates for field references
  - Test ALL form submissions in all modules
  - Priority: HIGH (before other functional testing)
- **Contingency:** If issues found, fix immediately before continuing

**Risk 3: Multi-Tenant Data Leakage**
- **Severity:** CRITICAL
- **Probability:** Low (MS7 security audit passed, all fixes verified)
- **Impact:** HIPAA violation, production blocker
- **Mitigation:**
  - Extensive cross-tenant testing across ALL modules
  - Database-level RLS policy verification (manual SQL)
  - Attempt to access other tenant data via URL manipulation
  - Zero tolerance: ANY data leakage blocks MS9
- **Contingency:** If leakage found, fix immediately and re-test all modules

**Risk 4: MS6 Integration Gaps**
- **Severity:** CRITICAL
- **Probability:** Known issue (100%)
- **Impact:** Features may not be wired correctly, runtime failures
- **Mitigation:**
  - Fix during Week 1 (Days 3-5) alongside TOTP bug
  - Verify all MS6 features integrated correctly in main.go
  - Integration testing to confirm all features operational
- **Contingency:** If gaps cause failures, fix immediately

### 8.2 Medium-Risk Areas

**Risk 5: Time Budget Insufficient**
- **Severity:** MAJOR
- **Probability:** Medium
- **Impact:** Incomplete testing, reduced coverage
- **Mitigation:**
  - Parallel subagent execution (4-6 agents)
  - Prioritized testing (critical first)
  - 75% time savings through parallelization
- **Contingency:**
  - Option 1: Extend timeline by 1 week (requires approval)
  - Option 2: Reduce scope (test critical + high only)
  - Option 3: Accept 85-89% coverage with risk assessment

**Risk 6: >5 Critical Bugs Found**
- **Severity:** MAJOR
- **Probability:** Medium (based on MS1-MS8 patterns)
- **Impact:** Timeline overrun for bug fixes
- **Mitigation:**
  - Test critical features first (Week 2 Days 6-8)
  - Identify critical bugs early for immediate triage
  - Fix critical bugs within 24-48 hours
- **Contingency:**
  - Pause testing Week 2 end, fix all critical bugs Week 3
  - Resume testing Week 4 (total: 4 weeks)

**Risk 7: Browser Automation Flakiness**
- **Severity:** MINOR
- **Probability:** Medium
- **Impact:** Test retries, time loss
- **Mitigation:**
  - Explicit waits in test scenarios
  - Retry logic for flaky tests
  - Error handling for transient failures
- **Contingency:** Manual re-test of flaky scenarios

### 8.3 Low-Risk Areas

**Risk 8: Test Data Pollution**
- **Severity:** MINOR
- **Probability:** Low
- **Impact:** False positives/negatives in test results
- **Mitigation:**
  - Dedicated test users per subagent
  - Namespace test data by agent (naming convention)
  - Coordinate timing for integration tests
- **Contingency:** Reset test data if corrupted

**Risk 9: Server Instability**
- **Severity:** MINOR
- **Probability:** Low (MS4 health checks operational)
- **Impact:** Testing blocked temporarily
- **Mitigation:**
  - Monitor server health during testing
  - Have restart script ready
  - Review server logs for errors
- **Contingency:** Restart server immediately if crashes, resume testing

**Risk 10: Ubuntu Validation Gap**
- **Severity:** MINOR
- **Probability:** High (no Ubuntu environment available)
- **Impact:** Unknown Linux compatibility issues
- **Mitigation:**
  - Windows testing complete
  - Document Ubuntu validation as deferred
- **Contingency:** Accept gap, plan Ubuntu validation in MS11 or when environment available

---

## 9. MS9 Readiness Criteria

MS9 (User Acceptance Testing & Production Validation) cannot begin until ALL of the following are confirmed:

### 9.1 Critical Requirements (Zero Tolerance)

- [ ] **Zero Critical Bugs Open** - All Critical bugs resolved and verified
- [ ] **Zero Data Integrity Issues** - No data loss, corruption, or cross-tenant bleed
- [ ] **Zero Security Vulnerabilities** - No auth bypass, SQL injection, XSS, CSRF issues
- [ ] **Multi-Tenant Isolation Verified** - Explicit testing confirms zero data leakage
- [ ] **Core Workflows Validated** - All essential clinical workflows work end-to-end:
  - Create patient → view → edit → delete ✓
  - Create visit → record vitals → document SOAP → complete ✓
  - User login → perform role-specific actions → logout ✓
  - Admin assigns roles → permissions enforced ✓
  - Multi-tenant: Switch tenant → see only that tenant's data ✓

### 9.2 Major Requirements (Must Address)

- [ ] **Major Bugs Addressed** - All Major bugs either fixed or deferred with workaround
- [ ] **Maximum 5 Major Bugs Deferred** - No more than 5 Major bugs deferred
- [ ] **Template Consistency Verified** - Zero field name mismatches
- [ ] **Route Mapping Verified** - Zero broken routes
- [ ] **Import Dependencies Clean** - Zero missing imports

### 9.3 Test Coverage Requirements

- [ ] **Critical Features: 100% Coverage** - All 22 critical features tested
- [ ] **High-Priority Features: ≥95% Coverage** - 12+/13 features tested
- [ ] **Overall Coverage: ≥90%** - Across all MS1-MS8 features

### 9.4 System Stability

- [ ] **No Application Crashes** - System stable throughout all test scenarios
- [ ] **Error Handling Verified** - Graceful error recovery, no unhandled exceptions
- [ ] **Session Management Stable** - Login/logout, timeout work correctly

### 9.5 Documentation Requirements

- [ ] **Findings Report Complete** - Comprehensive report delivered
- [ ] **Known Limitations Documented** - Any deferred bugs explicitly documented
- [ ] **Workarounds Documented** - For any deferred Major bugs
- [ ] **Lessons Learned Captured** - Including template mismatch case study

---

## 10. Roles and Responsibilities

### Project Owner (ANSVK)
**Responsibilities:**
- Approve MS10 test plan and strategy
- Review and approve findings report
- Make GO/NO-GO decision for MS9
- Sign off on MS10 completion
- Provide stakeholder communication

**Decisions:**
- Approve timeline extensions if needed
- Approve scope reductions if needed
- Accept deferred Major bugs with justification

### Testing Lead
**Responsibilities:**
- Execute all test scenarios (automated + manual)
- Orchestrate subagent parallel execution
- Document all findings with screenshots
- Triage all bugs (Critical, Major, Minor)
- Track test coverage metrics
- Compile comprehensive findings report
- Coordinate with development team on bug fixes
- Conduct daily progress reviews

**Deliverables:**
- Test execution logs (all 11 issues)
- Bug reports with reproduction steps
- Test coverage report
- Findings report (#191)

### Quality Assurance Lead
**Responsibilities:**
- Verify test coverage calculations
- Validate bug categorization (Critical vs Major vs Minor)
- Review critical bug resolutions
- Conduct gap analysis
- Sign off on quality standards
- Ensure MS9 readiness criteria met

**Deliverables:**
- Coverage verification report (#189)
- Bug validation report (#190)
- Quality standards sign-off
- MS9 readiness assessment

### Development Team
**Responsibilities:**
- Fix critical bugs within 24-48 hours
- Fix major bugs as prioritized by Testing Lead
- Provide technical clarification on issues
- Notify Testing Lead when fixes ready for re-testing
- Document fix details for verification

**Deliverables:**
- Critical bug fixes (all)
- Major bug fixes (prioritized subset)
- Fix verification guidance

### Subagents (AI-Powered Automated Testers)
**Responsibilities:**
- Execute browser-based test scenarios
- Navigate EMR as human users
- Document findings with screenshots
- Report bugs with detailed reproduction steps
- Operate 4-6 agents in parallel
- Coordinate timing for integration tests

**Deliverables:**
- Test execution results (560-750 scenarios)
- Bug reports with evidence
- Screenshots and logs

---

## 11. Quality Gates

### Gate 1: Planning Approval Gate
**When:** Before Phase 4 (Testing Execution) starts
**Criteria:**
- All Phase 1-3 issues complete (#168-#177)
- All planning documents reviewed and approved
- Testing approach validated
**Approver:** Project Owner (ANSVK)

### Gate 2: Testing Execution Complete Gate
**When:** After all Phase 4 testing issues complete (#178-#188)
**Criteria:**
- All 11 test execution issues marked complete
- All findings documented in bug tracking system
- Initial bug count metrics captured
**Approver:** Testing Lead

### Gate 3: Quality Standards Met Gate
**When:** After Phase 5 verification issues complete (#189-#190)
**Criteria:**
- Test coverage ≥90% achieved
- All bugs validated and categorized correctly
- Zero Critical bugs open
- All Major bugs addressed (fixed or deferred with justification)
**Approver:** Quality Assurance Lead

### Gate 4: MS10 Final Completion Gate
**When:** Before marking MS10 complete and approving MS9 start
**Criteria:**
- All 25 MS10 issues complete (100%)
- All quality gates passed
- Zero Critical bugs open
- MS9 readiness criteria validated
- Findings report delivered
- Lessons learned documented
**Approver:** Project Owner + Key Stakeholders

---

## 12. Bug Management Process

### 12.1 Bug Severity Classification

**Critical:**
- Data loss, data corruption, cross-tenant data bleed
- Security vulnerabilities (auth bypass, SQL injection)
- System crashes, application unavailability
- Core workflow blocked (cannot create patient, cannot save visit)
- **Action:** MUST FIX within 24-48 hours, production blocker

**Major:**
- Feature broken (search returns wrong results)
- Incorrect calculations (BMI wrong)
- Permission bypass (Nurse can delete users)
- Template errors (form won't submit)
- **Action:** FIX or DEFER with justification, maximum 5 deferred

**Minor:**
- Cosmetic issues (button alignment)
- Usability annoyances (extra click required)
- Edge cases (empty search shows no message)
- Minor performance issues (<2 second delay)
- **Action:** DOCUMENT, fix if time allows, defer acceptable

### 12.2 Bug Workflow

**1. Bug Discovery:**
- Subagent or manual tester identifies issue
- Take screenshots and document reproduction steps
- Categorize severity (Critical, Major, Minor)
- Log in bug tracking system

**2. Bug Triage (Daily):**
- Review all new bugs from last 24 hours
- Validate severity classification
- Assign priority (P0=Critical, P1=Major, P2=Minor)
- Determine fix timeline

**3. Bug Resolution:**
- **Critical:** Fix within 24-48 hours
  - Stop further testing in affected module
  - Developer fixes bug immediately
  - Tester verifies fix
  - Resume testing
- **Major:** Fix/defer decision within 1 week
  - Continue testing (do not block)
  - Determine: FIX or DEFER?
  - If FIX: Assign to developer, verify when complete
  - If DEFER: Document workaround, add to known limitations
- **Minor:** Document, defer to MS11 acceptable

**4. Bug Verification:**
- Tester re-tests after fix applied
- Verify bug no longer reproducible
- Document verification results
- Update bug status: RESOLVED or REOPENED

### 12.3 Bug Tracking

**Required Fields:**
- Bug ID (e.g., BUG-001)
- Title (short description)
- Severity (Critical, Major, Minor)
- Priority (P0, P1, P2)
- Module (Patient Management, Visit Management, etc.)
- Found By (Agent ID or manual tester)
- Date Found
- Reproduction Steps (detailed, numbered)
- Expected Result
- Actual Result
- Screenshots (attached)
- Impact (who is affected, what functionality broken)
- Workaround (if exists)
- Status (Open, In Progress, Fixed, Deferred, Closed)
- Fix Verified (Yes/No/N/A)
- Resolution Notes (how was it fixed)

---

## 13. Success Metrics

### 13.1 Quantitative Metrics

| Metric | Target | Actual | Status |
|--------|--------|--------|--------|
| Test Coverage - Critical Features | 100% (22/22) | TBD | Pending |
| Test Coverage - High-Priority Features | ≥95% (12+/13) | TBD | Pending |
| Test Coverage - Overall | ≥90% (38+/42) | TBD | Pending |
| Critical Bugs Open | 0 | TBD | Pending |
| Major Bugs Deferred | ≤5 | TBD | Pending |
| Test Scenarios Executed | 560-750 | TBD | Pending |
| Timeline Adherence | ≤15 days | TBD | Pending |
| Bug Detection Rate | ≥50 total bugs | TBD | Pending |

### 13.2 Qualitative Metrics

**System Stability:**
- No application crashes during testing
- Graceful error handling verified
- Session management stable

**Documentation Quality:**
- Findings report comprehensive
- All bugs documented with reproduction steps
- Lessons learned captured
- MS9 readiness criteria validated

**Testing Effectiveness:**
- Subagent automation successful
- Parallel execution achieved time savings
- Observable outcome testing validated backend behavior
- Integration testing caught cross-module issues

---

## 14. Lessons Learned (Binary Mismatch Case Study)

### 14.1 Recent Experience (December 2024)

**Issue:** Template field references inconsistent with handler structs

**What Happened:**
- Visit form templates referenced `.Input` generically
- Handler structs used `.VitalsInput` and `.SOAPInput` specifically
- Mismatch caused forms to not display/submit correctly
- Detected during testing, not during development

**Root Cause:**
- Inconsistent naming between templates and handlers
- No automated template consistency validation
- Issue not caught during code review
- Runtime error only visible through browser testing

**Fix Applied (Commit de372e5):**
- Updated template field references:
  - Changed `.Input` → `.VitalsInput` (vitals form)
  - Changed `.Input` → `.SOAPInput` (SOAP notes form)
- Verified fix works correctly

### 14.2 Lessons for MS10

**1. Browser testing is essential**
- Code review alone missed this issue
- Runtime errors require browser testing to detect

**2. Template-handler consistency is critical**
- Added Issue #183 for systematic template validation
- Manual code review required before functional testing

**3. Systematic validation needed**
- Search all templates for similar patterns
- Test ALL form submissions in ALL modules

**4. MS10 prevents production disasters**
- This issue would have blocked real users
- MS10 catches these issues before MS9 deployment

### 14.3 Impact on MS10 Strategy

**High-Priority Actions:**
- Issue #183: Template consistency validation (manual, Day 8)
- Test ALL form submissions with priority
- Coverage: 100% of all forms must be tested
- Timing: Before other functional testing

**Testing Pattern:**
- For every form:
  1. Verify template field names match handler struct
  2. Test form submission with valid data
  3. Test form submission with invalid data
  4. Verify error messages display correctly
  5. Verify data persists correctly

---

## 15. Appendices

### Appendix A: Test Environment Setup Checklist

**Server Setup:**
- [ ] EMR server binary compiled
- [ ] Server starts on localhost:8080
- [ ] Health check responds: `curl http://localhost:8080/health/live`
- [ ] Server logs accessible

**Database Setup:**
- [ ] PostgreSQL running on localhost:5432
- [ ] Database `emr` exists
- [ ] All migrations applied: `SELECT version FROM schema_migrations;` returns 00010
- [ ] RLS policies exist: `SELECT * FROM pg_policies;` returns policies
- [ ] Test users exist: `SELECT username, role FROM users WHERE username LIKE 'test%';`

**Test Users:**
- [ ] testadmin (Admin, Tenant A)
- [ ] testdoctor (Doctor, Tenant A)
- [ ] testnurse (Nurse, Tenant A)
- [ ] testreceptionist (Receptionist, Tenant A)
- [ ] testmanager (Manager, Tenant A)
- [ ] testadmin2 (Admin, Tenant B)
- [ ] testdoctor2 (Doctor, Tenant B)

**Test Data:**
- [ ] 10+ patients in Tenant A
- [ ] 10+ patients in Tenant B
- [ ] 5+ visits in Tenant A
- [ ] 5+ visits in Tenant B

**Browser Environment:**
- [ ] Browser automation tools ready
- [ ] JavaScript enabled
- [ ] Cookies enabled
- [ ] LocalStorage available

### Appendix B: Related Documents

**Planning Phase Documents:**
- Testing Scope Inventory (#168): D:\Native\.pm\deliverables\testing-scope-inventory.md
- Success Criteria & Quality Standards (#169): D:\Native\.pm\deliverables\success-criteria-quality-standards.md
- Deliverables Specification (#170): D:\Native\.pm\deliverables\ms10-deliverables-specification.md
- Current Features Analysis (#171): D:\Native\.pm\deliverables\current-features-analysis.md
- Testing Constraints (#172): D:\Native\.pm\deliverables\testing-constraints.md
- Testing Strategy (#173): D:\Native\.pm\deliverables\testing-strategy.md

**Execution Phase Documents:**
- Detailed Test Scenarios (#175): TBD
- Bug Tracking Structure (#176): TBD
- Execution Strategy (#177): TBD

**Verification Phase Documents:**
- Coverage Verification (#189): TBD
- Bug Validation (#190): TBD

**Documentation Phase Documents:**
- Findings Report (#191): TBD
- Milestone Retrospective (#192): TBD

### Appendix C: Glossary

**CRUDE:** Create, Read, Update, Delete, Execute (operations model)  
**FHIR:** Fast Healthcare Interoperability Resources (HL7 standard)  
**HIPAA:** Health Insurance Portability and Accountability Act  
**MFA:** Multi-Factor Authentication  
**MRN:** Medical Record Number  
**RBAC:** Role-Based Access Control  
**RLS:** Row-Level Security (PostgreSQL feature)  
**SOAP:** Subjective, Objective, Assessment, Plan (clinical documentation)  
**TOTP:** Time-based One-Time Password (RFC 6238)  
**UAT:** User Acceptance Testing  
**WCAG:** Web Content Accessibility Guidelines

---

## 16. Document Control

**Document Information:**
- **Title:** MS10 Master Test Plan and Coverage Matrix
- **Version:** 1.0
- **Status:** Complete
- **Date:** 2025-01-16
- **Author:** Claude Code (Subagent)
- **Owner:** ANSVK
- **Review Status:** Ready for Approval

**Approval Signatures:**

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Project Owner | ANSVK | _____________ | _______ |
| Testing Lead | TBD | _____________ | _______ |
| QA Lead | TBD | _____________ | _______ |

**Revision History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-16 | Claude Code | Initial document created for Issue #174 |

---

**Next Steps:**
1. Review and approve Master Test Plan (this document)
2. Proceed to Detailed Test Scenarios creation (#175)
3. Begin MS10 Phase 1: Environment setup and critical blocker resolution

---

**END OF DOCUMENT**
