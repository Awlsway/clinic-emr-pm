# Issue #046: MS5 Phase 2 - Technical Feasibility Study

**Milestone:** MS5 - Visit/Encounter Module  
**Phase:** SDLC Phase 2 - Analysis  
**Created:** 2026-12-06  
**Status:** ✅ Complete  
**Owner:** ANSVK (PM), Claude Code (Developer)

---

## Objective

Assess the technical feasibility of implementing the Visit/Encounter module within the existing system. Evaluate performance, scalability, testing requirements, deployment considerations, and provide effort/timeline estimates.

---

## Performance Analysis

### Database Performance

**Expected Data Volume:**

```
Single Clinic (Assumptions):
- Patients: 2,000-5,000 active
- Daily visits: 50-100
- Visits per year: 18,000-36,000
- After 5 years: 90,000-180,000 visits
- After 10 years: 180,000-360,000 visits

Mid-Size Clinic:
- Patients: 10,000-20,000 active
- Daily visits: 200-400
- After 5 years: 360,000-720,000 visits
```

**Query Performance Estimates:**

| Operation | Expected Time | Confidence |
|-----------|---------------|------------|
| Get visit by ID | <10ms | High |
| List visits for patient (25 results) | <50ms | High |
| List visits with search/filter | <100ms | Medium |
| Create visit (1 table) | <30ms | High |
| Create visit + SOAP + vitals (3 tables in transaction) | <100ms | High |
| Update SOAP notes | <50ms | High |
| FHIR Encounter export | <50ms | Medium |
| Dashboard queries (all in-progress visits) | <200ms | Medium |

**Indexing Strategy:**

```sql
-- Primary indexes (automatically created)
PRIMARY KEY (id) on all tables

-- Foreign key indexes (for joins)
CREATE INDEX idx_visits_patient_id ON visits(patient_id);
CREATE INDEX idx_visits_created_by ON visits(created_by);
CREATE INDEX idx_soap_notes_visit_id ON soap_notes(visit_id);
CREATE INDEX idx_vital_signs_visit_id ON vital_signs(visit_id);

-- Query optimization indexes
CREATE INDEX idx_visits_visit_date ON visits(visit_date DESC);
CREATE INDEX idx_visits_status ON visits(status);
CREATE INDEX idx_visits_patient_date ON visits(patient_id, visit_date DESC);

-- Full-text search (future - Phase 2 or MS6)
-- CREATE INDEX idx_soap_notes_chief_complaint_gin ON soap_notes 
--   USING gin(to_tsvector('english', chief_complaint));
```

**Performance Benchmarks:**

Based on MS1 patient module performance:
- Patient list (25 results): ~30-50ms actual
- Patient detail: ~10-20ms actual
- Patient create: ~20-40ms actual

**Visit module expectations:** Similar or slightly higher due to multi-table joins, but well within acceptable range (<200ms for complex queries).

---

## Scalability Analysis

### Horizontal Scalability

**Current Architecture:**
- Stateless web application (scales horizontally)
- PostgreSQL database (single instance for now)
- Session store in database (can move to Redis if needed)

**Visit Module Impact:**
- ✅ **Stateless:** No impact (handlers remain stateless)
- ✅ **Database:** Standard CRUD operations, no special requirements
- ✅ **Caching:** RBAC permission cache already exists (5-min TTL)
- ⚠️ **Session store:** Visits don't add session data (no impact)

**Bottleneck Analysis:**
- **Database:** Single point of contention (same as Patient module)
- **Mitigation:** Connection pooling, read replicas (future), query optimization
- **Conclusion:** No new bottlenecks introduced

### Vertical Scalability

**Database Growth:**

```
Per Visit Record (Estimated):
- visits table: ~300 bytes (UUID + metadata + TEXT fields)
- soap_notes table: ~2-5 KB (4 TEXT sections with clinical notes)
- vital_signs table: ~200 bytes (numeric values + metadata)
- visit_revisions table: ~3-6 KB (JSONB snapshot of all 3 tables)
- Total per visit: ~6-12 KB

Storage Projections:
- Year 1: 20,000 visits × 10 KB = 200 MB
- Year 5: 100,000 visits × 10 KB = 1 GB
- Year 10: 200,000 visits × 10 KB = 2 GB
```

**Conclusion:** Storage requirements are minimal. Database size will grow linearly but remain manageable for 10+ years.

### Concurrent User Performance

**Expected Concurrent Users:**
- Small clinic: 5-15 staff members
- Mid-size clinic: 20-50 staff members
- Peak concurrent requests: 10-30 simultaneous operations

**Database Connection Pool:**
- Current: Default PostgreSQL connection limit (100)
- Recommended: Set max_connections = 50 for small clinic
- Visit module uses same connection pool as Patient module
- No additional load beyond current capacity

**Locking Concerns:**
- **Optimistic locking:** Prevents concurrent edits (version field)
- **Row-level locking:** PostgreSQL default (fine-grained, minimal contention)
- **No table-level locks:** All operations use transactions with row locks only
- **Conflict resolution:** User sees "record changed" error, reloads, retries

**Conclusion:** Concurrent performance should match or exceed Patient module (proven in MS1).

---

## Testing Strategy

### Unit Tests (Estimated 15-20 tests per file)

**Service Layer Tests (`internal/visit/visit_test.go`):**
- Input validation (required fields, lengths, formats)
- Enum validation (visit_type, status)
- Business logic (status transitions, reopening rules)
- Error handling (ErrNotFound, ErrChanged, ValidationError)
- UUID generation and validation

**Repository Tests (`internal/visit/postgres/repository_test.go`):**
- CRUD operations (Create, Read, Update, List)
- Transaction rollback on error
- Optimistic locking (version conflicts)
- Revision tracking (JSONB snapshots)
- Foreign key constraints
- Query filtering and pagination

**FHIR Converter Tests (`internal/fhir/r4/encounter_test.go`):**
- Visit → Encounter mapping
- Status code mapping
- Class code mapping
- Required fields validation
- JSON serialization
- Edge cases (nil fields, empty strings)

**Estimated Total Unit Tests:** 50-70 tests

### Integration Tests (Estimated 10-15 tests)

**Visit + Patient Integration:**
- Create visit for patient
- List visits for patient
- Navigate patient → visits → patient

**Visit + RBAC Integration:**
- Permission checks (all 7 roles)
- Denied access returns 403
- Audit logging on all operations
- Role-specific UI behavior

**Visit + Auth Integration:**
- Requires authentication
- CSRF protection
- Session-based access
- User ID tracking in created_by

**Multi-Table Transaction Tests:**
- Create visit + SOAP + vitals in single transaction
- Rollback on error (partial data not committed)
- Optimistic locking across tables

**Estimated Total Integration Tests:** 15-20 tests

### User Acceptance Testing (UAT)

**Test Scenarios (Based on MS1-MS3 UAT approach):**

1. **Doctor Documents Visit:**
   - Create new visit for patient
   - Document SOAP notes (all 4 sections)
   - Record vital signs
   - Mark visit complete
   - View visit history
   - Export FHIR Encounter

2. **Nurse Records Vitals:**
   - Create visit for patient arrival
   - Record triage vitals
   - Document chief complaint
   - Leave Assessment/Plan for doctor
   - Verify vitals flagged if abnormal

3. **Receptionist Schedules Visit:**
   - Create scheduled visit
   - Set visit type and location
   - Cannot document SOAP notes (permission denied)
   - Cannot record vitals (permission denied)

4. **Multiple Staff Workflow:**
   - Receptionist creates visit
   - Nurse records vitals + chief complaint
   - Doctor completes SOAP notes
   - Visit marked complete
   - All audit entries present

5. **Visit History Review:**
   - Doctor views patient's previous visits
   - Compares current vitals with previous
   - Views SOAP notes from past visits
   - Searches by chief complaint
   - Filters by date range

6. **Concurrent Editing:**
   - Two doctors open same visit
   - First doctor saves changes
   - Second doctor attempts save
   - Conflict detected (version mismatch)
   - Second doctor reloads and re-applies changes

7. **Role-Based Access:**
   - Admin: Full access to all operations
   - Doctor: Create, read, update, delete visits
   - Nurse: Create, read, update (no delete)
   - Pharmacist: Read Plan section only
   - Receptionist: Create, read basic info
   - Manager: Read all (reporting)
   - Peer Counselor: Assigned patients only

**Estimated UAT Execution Time:** 4-6 hours per tester × 2 testers = 8-12 hours

**UAT Pass Criteria:** 95%+ pass rate (same as MS1)

---

## Deployment Considerations

### Database Migration

**Migration File:** `internal/database/migrations/00006_add_visits.sql`

**Tables to Create:**
1. visits (10+ columns)
2. soap_notes (8+ columns)
3. vital_signs (12+ columns)
4. visit_revisions (5+ columns)

**Indexes to Create:** 8-10 indexes (see Performance Analysis)

**Permissions to Seed:** 35 permission records (7 roles × 5 operations)

**Migration Size:** Estimated 250-350 lines of SQL

**Migration Risk:** Low (additive only, no changes to existing tables)

**Rollback Strategy:**
```sql
-- Rollback script (00006_add_visits_down.sql)
DROP TABLE IF EXISTS visit_revisions CASCADE;
DROP TABLE IF EXISTS vital_signs CASCADE;
DROP TABLE IF EXISTS soap_notes CASCADE;
DROP TABLE IF EXISTS visits CASCADE;
DELETE FROM permissions WHERE resource_type = 'Visit';
```

### Deployment Steps

1. **Backup Database:** Full backup before migration
2. **Run Migration:** `goose up` to apply 00006_add_visits.sql
3. **Verify Schema:** Check tables created, indexes present
4. **Verify Permissions:** Check 35 permission records inserted
5. **Test Access:** UAT smoke test (create 1 visit, verify RBAC)
6. **Monitor:** Check logs for errors, monitor database performance

**Estimated Downtime:** None (additive migration, zero downtime)

### Rollback Plan

**If Critical Issue Detected:**
1. Stop application
2. Run rollback migration (`goose down`)
3. Verify tables dropped
4. Redeploy previous version
5. Restart application

**Data Loss:** Visits created between deployment and rollback will be lost (acceptable for first deployment)

---

## Risk Analysis & Mitigation

### Technical Risks

| Risk | Severity | Probability | Mitigation |
|------|----------|-------------|------------|
| **Multi-table transaction failures** | Medium | Low | Follow proven patient+revision pattern; extensive integration tests |
| **FHIR mapping errors** | Low | Medium | Use Issue #043 as reference; unit test all mappings; validate against FHIR spec |
| **UI complexity delays** | Medium | Medium | Iterative development; start with core features; defer advanced UI to future |
| **Performance degradation** | Low | Low | Index all FK columns; pagination on all lists; query optimization |
| **Optimistic locking conflicts** | Low | Medium | Clear error messages; auto-reload on conflict; educate users |
| **RBAC permission bugs** | Medium | Low | Reuse proven middleware; test all 7 roles; audit log verification |

### Schedule Risks

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| **Scope creep** | High | Medium | Strict "Won't Have" list (no prescriptions, no labs); defer to future milestones |
| **Underestimated complexity** | Medium | Low | Detailed design phase (Phase 3); buffer time in estimates |
| **Dependencies on MS1-MS4** | Low | Very Low | MS1-MS4 complete and stable; no blocking issues |
| **Team availability** | Medium | Low | Single developer (Claude Code); no dependency on external teams |

### Quality Risks

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| **Insufficient testing** | High | Low | Comprehensive UAT (all roles); integration tests (multi-table); unit tests (50-70) |
| **Data integrity issues** | High | Low | Foreign key constraints; transactions; optimistic locking; extensive validation |
| **Security vulnerabilities** | High | Very Low | Reuse proven auth/RBAC; CSRF protection; SQL injection prevention (prepared statements) |
| **Usability issues** | Medium | Medium | Iterative UI development; follow established patterns; user feedback |

---

## Effort Estimation

### Development Effort (Person-Days)

**Phase 3: Design (2-3 days)**
- Database schema design: 0.5 days
- Service layer architecture: 0.5 days
- API endpoints design: 0.5 days
- UI/UX design: 1 day
- Review and refinement: 0.5 days

**Phase 4: Implementation (8-12 days)**
- Database migration: 1 day
- Visit domain model + service: 2 days
- Visit repository (PostgreSQL): 1.5 days
- SOAP notes service: 1 day
- Vital signs service: 1 day
- Web handlers (visits.go): 2 days
- HTML templates: 2 days
- FHIR Encounter converter: 1 day
- RBAC integration: 0.5 days

**Phase 5: Testing (4-6 days)**
- Unit tests (50-70 tests): 2 days
- Integration tests (15-20 tests): 1.5 days
- UAT preparation: 0.5 days
- UAT execution: 1 day (2 testers × 4 hours)
- Bug fixes: 1 day

**Phase 6: Deployment (1 day)**
- Deployment documentation: 0.5 days
- Production deployment: 0.5 days

**Phase 7: Review (0.5 days)**
- Retrospective document: 0.5 days

**Total Estimated Effort:** 16-23 person-days

### Timeline Estimates

**Sequential Approach:**
- Phase 3 (Design): 3 days
- Phase 4 (Implementation): 10 days
- Phase 5 (Testing): 5 days
- Phase 6 (Deployment): 1 day
- Phase 7 (Review): 0.5 days
- **Total: 19.5 days (4 weeks)**

**With Parallel Work:**
- Design + early implementation start: -1 day
- Unit tests during implementation: -1 day
- **Optimized: 17-18 days (3.5 weeks)**

**Comparison to Previous Milestones:**
- MS1 (Patient): ~5-7 days actual
- MS2 (Auth): ~3 days actual
- MS3 (RBAC): ~5 days actual
- MS4 (Production): ~3 days actual
- **MS5 (Visit): 17-20 days estimated** (largest milestone so far)

**Confidence Level:** High (based on proven patterns, clear requirements)

---

## Resource Requirements

### Human Resources

**Primary Developer:** Claude Code (AI-assisted development)
- Full-time on MS5
- Estimated: 3-4 weeks
- Availability: Confirmed

**Project Manager:** ANSVK
- Part-time oversight
- Document review and approval
- UAT coordination

**Testers:** ANSVK + 1 additional tester
- UAT execution (1 day each)
- Bug verification

### Infrastructure Resources

**Development Environment:**
- ✅ Existing: Go 1.27+, PostgreSQL 17+
- ✅ No new tools required
- ✅ No new libraries required

**Testing Environment:**
- ✅ Local development database (existing)
- ✅ Test data generation scripts (from MS1 UAT)
- ✅ Cross-platform validation (Windows dev, Ubuntu deploy)

**Production Environment:**
- ✅ MS4 infrastructure ready (HTTPS, monitoring, backups)
- ✅ Deployment pipeline established
- ✅ No additional infrastructure needed

---

## Success Criteria

### Technical Success

- [x] Architecture patterns proven in MS1-MS4 (confirmed feasible)
- [x] Performance targets achievable (<200ms for complex queries)
- [x] Scalability acceptable (10+ years of growth)
- [x] Testing strategy comprehensive (unit, integration, UAT)
- [ ] All tests passing (95%+ UAT pass rate)
- [ ] Zero critical defects
- [ ] Zero blocking issues

### Schedule Success

- [ ] Completed within 4 weeks (target)
- [ ] All 7 SDLC phases complete
- [ ] No scope creep beyond requirements

### Quality Success

- [ ] Code follows established patterns
- [ ] Database schema normalized
- [ ] FHIR export validates against spec
- [ ] RBAC permissions enforced correctly
- [ ] Audit logging captures all operations
- [ ] Documentation complete (user guide, setup guide)

---

## Recommendations

### Proceed with Implementation ✅

**Rationale:**
1. **Proven Patterns:** MS1-MS4 provide battle-tested patterns for all aspects
2. **Clear Requirements:** Phase 1 requirements comprehensive and unambiguous
3. **Low Technical Risk:** No new technologies, libraries, or complex algorithms
4. **Feasible Timeline:** 3-4 weeks realistic based on MS1-MS3 velocity
5. **Dependencies Met:** MS1-MS4 complete and stable
6. **Resource Availability:** Development and testing resources confirmed

### Phased Approach

**Phase 3 (Design):** Complete database schema and API design before coding
- **Why:** Prevents rework during implementation
- **Duration:** 2-3 days (don't rush this)

**Phase 4 (Implementation):** Incremental development with continuous testing
- **Why:** Catch issues early, maintain code quality
- **Order:** Database → Domain → Repository → Service → Handlers → Templates

**Phase 5 (Testing):** Parallel unit testing during implementation, UAT at end
- **Why:** Faster feedback loop, higher quality

### Suggested Optimizations

1. **Reuse Templates:** Leverage patient module templates for consistency
2. **Copy-Paste Patterns:** Use patient repository as template for visit repository
3. **Batch Similar Work:** All handlers in one session, all templates in one session
4. **Early FHIR Validation:** Test FHIR export against online validators early

### Deferred Features (Future Milestones)

**Keep Out of Scope for MS5:**
- ❌ Prescription management (requires medication database)
- ❌ Lab orders integration (requires lab system integration)
- ❌ Visit templates (nice-to-have, not core)
- ❌ Auto-save drafts (UX enhancement, not critical)
- ❌ Vital signs graphing (reporting feature, defer to MS6)
- ❌ Full-text search on SOAP notes (optimization, defer)
- ❌ Mobile/tablet optimization (UX enhancement)

**Revisit After MS5:**
- These features can be added in MS6, MS7, or later
- MS5 delivers core clinical documentation capability
- Future enhancements build on solid foundation

---

## Conclusion

**Feasibility Assessment: ✅ FEASIBLE**

The Visit/Encounter module is technically feasible within the existing system architecture. All technical risks are low-to-medium with clear mitigation strategies. The 3-4 week timeline is realistic based on previous milestone velocity. All dependencies are met, and the team is ready to proceed.

**Recommendation: Proceed to Phase 3 (Design)**

**Confidence Level:** High (90%+)

---

## References

**Analysis Documents:**
- `.pm/issues/#045_MS5_SDLC2_analysis_01_current-state-impact.md` - Architecture patterns
- `.pm/issues/#042_MS5_SDLC1_requirements_01_visit-module-overview.md` - Requirements
- `.pm/issues/#043_MS5_SDLC1_requirements_02_fhir-encounter-analysis.md` - FHIR mapping
- `.pm/issues/#044_MS5_SDLC1_requirements_03_clinical-workflow.md` - Workflows

**Previous Milestones (Performance Reference):**
- Milestone 1: Patient module (~5-7 days actual, 92.5% UAT pass rate)
- Milestone 2: Authentication (~3 days actual, 100% pass rate)
- Milestone 3: RBAC (~5 days actual, 100% pass rate)
- Milestone 4: Production (~3 days actual, 90-95% complete)

**Industry Standards:**
- PostgreSQL performance documentation
- FHIR R4 performance best practices
- Healthcare workflow patterns

---

**Status:** ✅ Technical feasibility confirmed - Proceed to Phase 3 (Design)  
**Next:** Issue #047 - Database Schema Design  
**Created By:** Claude Code (Developer)  
**Reviewed By:** ANSVK (Project Manager)  
**Date:** 2026-12-06
