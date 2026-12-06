# Issue #060: MS5 Deployment Documentation & Setup Guide

**Phase:** 6 (Deployment)  
**Type:** Documentation  
**Status:** ✅ Complete  
**Created:** 2026-12-06  
**Completed:** 2026-12-06  
**Owner:** Claude Code (Developer)

---

## Objective

Create comprehensive deployment documentation for the MS5 Visit/Encounter module to enable system administrators and DevOps engineers to successfully deploy the module to production or staging environments.

---

## Scope

### Documentation Required

1. **Deployment Guide**
   - Step-by-step deployment instructions
   - Database migration procedures
   - Verification steps
   - Rollback procedures
   - Troubleshooting guide

2. **Setup Guide**
   - Configuration requirements
   - Integration points
   - Post-deployment tasks
   - User training recommendations

3. **Technical Reference**
   - Database schema documentation
   - Permission matrix
   - Performance benchmarks
   - Monitoring guidelines

---

## Deliverables

### Primary Document

**File:** `docs/deployment/visit-module-deployment-guide.md`

**Content Sections:**
1. **Overview** - What's being deployed, time estimates
2. **Prerequisites** - System requirements, current state verification
3. **Migration Steps** - Database migration execution (00006_add_visits.sql)
4. **Verification** - Post-deployment testing procedures
5. **Performance Validation** - Query performance checks
6. **Production Checklist** - Complete verification list (21 items)
7. **Rollback Procedures** - Recovery options if issues arise
8. **Troubleshooting** - Common issues with solutions
9. **Monitoring** - Metrics to track post-deployment
10. **Post-Deployment Tasks** - User training, documentation updates
11. **Appendix A** - Database schema reference (4 tables detailed)
12. **Appendix B** - Permission matrix (7 roles × 5 operations)

**Length:** 550+ lines  
**Format:** Markdown  
**Audience:** System Administrators, DevOps Engineers, Database Administrators

---

## Key Features

### Database Migration Coverage

- **Backup procedures** (before migration)
- **Migration execution** (./emr migrate)
- **Verification steps** (schema version, tables, indexes, permissions)
- **Rollback options** (restore from backup, manual rollback)

### Comprehensive Testing

- **UI testing** (create visit, SOAP notes, vital signs, complete visit)
- **RBAC testing** (verify permissions for all 7 roles)
- **Audit logging verification** (actions logged correctly)
- **FHIR export testing** (valid R4 Encounter resource)
- **Performance testing** (query execution times)

### Production Readiness

- **21-item checklist** covering all deployment aspects
- **Performance targets** (< 200ms response times)
- **Monitoring guidelines** (database metrics, application metrics, audit logs)
- **Post-deployment tasks** (user training, documentation updates)

### Troubleshooting

**Common issues documented:**
- Migration failures (relation already exists)
- Permission errors (not seeded correctly)
- Missing UI elements (templates not loaded)
- Slow queries (indexes not used)
- Optimistic locking conflicts (concurrent edits)
- FHIR export errors (missing converter)

**Solutions provided for each issue**

---

## Technical Details

### Database Schema Reference

**Tables Covered:**
1. **visits** - 11 columns, 6 indexes
2. **soap_notes** - 13 columns, 1 index (1:1 with visits)
3. **vital_signs** - 16 columns, 2 indexes
4. **visit_revisions** - 6 columns, 2 indexes (JSONB audit trail)

**Total:** 4 tables, 12 indexes, 35 RBAC permissions

### Migration Details

- **File:** internal/database/migrations/00006_add_visits.sql
- **Schema version:** 5 → 6
- **Duration:** 5-15 seconds
- **Downtime:** Optional (can run while app running for dev, recommended stop for production)
- **Data impact:** Zero (pure schema addition, no data modification)

### Performance Targets

- **Visit list query:** < 10ms (using idx_visits_patient_date)
- **Status filter query:** < 50ms (using idx_visits_status_date)
- **Web endpoint response:** < 200ms total
- **FHIR export:** < 500ms

---

## Verification Procedures

### Automated Verification

```bash
# Check migration status
./emr status

# Verify tables
psql $DATABASE_URL -c "SELECT table_name FROM information_schema.tables WHERE table_name IN ('visits', 'soap_notes', 'vital_signs', 'visit_revisions');"

# Count permissions
psql $DATABASE_URL -c "SELECT COUNT(*) FROM permissions WHERE resource = 'Visit';"

# Test health endpoint
curl http://localhost:8080/healthz
```

### Manual UI Testing

1. Create test visit
2. Document SOAP notes
3. Record vital signs
4. Complete visit
5. Test RBAC for each role
6. Export FHIR
7. Verify audit logging

### Performance Testing

```sql
-- Query performance
EXPLAIN ANALYZE SELECT * FROM visits WHERE patient_id = 'uuid' ORDER BY visit_date DESC LIMIT 20;

-- Index usage verification
SELECT indexname FROM pg_indexes WHERE tablename = 'visits';
```

---

## Rollback Strategy

### Option 1: Restore from Backup (Recommended)

```bash
./emr restore --file backups/pre-visit-module-YYYYMMDD.backup.zip
```

**Impact:** Loses all visits created after migration  
**Duration:** 2-5 minutes  
**Risk:** Low (tested backup restore)

### Option 2: Manual Rollback (Advanced)

```sql
-- Drop tables in reverse dependency order
DROP TABLE visit_revisions CASCADE;
DROP TABLE vital_signs CASCADE;
DROP TABLE soap_notes CASCADE;
DROP TABLE visits CASCADE;

-- Remove permissions
DELETE FROM permissions WHERE resource = 'Visit';
```

**Impact:** Manual, high risk  
**Use case:** Preserve other data created after migration  
**Risk:** High (manual SQL, easy to make mistakes)

---

## Post-Deployment Tasks

### Immediate (Day 1)

- [ ] Verify all 21 checklist items
- [ ] Monitor application logs for errors
- [ ] Check database performance metrics
- [ ] Review audit log entries

### Short-term (Week 1)

- [ ] User training sessions (by role)
- [ ] Collect user feedback
- [ ] Monitor query performance
- [ ] Review and tune indexes if needed

### Long-term (Month 1)

- [ ] Analyze visit usage patterns
- [ ] Optimize slow queries if any
- [ ] Update backup retention for visit data
- [ ] Plan for future enhancements

---

## Related Documentation

### MS5 Documentation

- **Issue #042:** Visit Module Requirements
- **Issue #047:** Database Schema Design
- **Issue #056-059:** Testing documentation (unit, integration, UAT, cross-platform)

### Existing Deployment Guides

- **RBAC Setup:** docs/deployment/rbac-setup-guide.md
- **Backup Setup:** docs/deployment/backup-setup-guide.md
- **Monitoring Setup:** docs/deployment/monitoring-setup-guide.md
- **HTTPS Setup:** docs/deployment/https-setup-guide.md

### Code References

- **Migration:** internal/database/migrations/00006_add_visits.sql
- **Domain:** internal/visit/visit.go
- **Repository:** internal/visit/postgres/repository.go
- **Handlers:** internal/web/visits.go
- **Templates:** templates/visit_*.html (8 files)

---

## Success Metrics

### Deployment Success

- ✅ Migration completes without errors
- ✅ All 4 tables created
- ✅ All 12 indexes created
- ✅ 35 permissions seeded
- ✅ Application starts successfully
- ✅ All 20 visit endpoints functional
- ✅ RBAC enforcement working
- ✅ Audit logging operational
- ✅ Performance targets met

### Production Readiness

- ✅ Deployment guide clear and complete
- ✅ Rollback procedures documented and tested
- ✅ Troubleshooting guide covers common issues
- ✅ Monitoring guidelines provided
- ✅ Post-deployment tasks identified

---

## Completion Criteria

**Definition of Done:**

- [x] Deployment guide created (550+ lines)
- [x] All deployment steps documented
- [x] Verification procedures included
- [x] Rollback procedures documented
- [x] Troubleshooting guide complete
- [x] Monitoring guidelines provided
- [x] Database schema reference included
- [x] Permission matrix documented
- [x] Post-deployment tasks identified
- [x] Related documentation cross-referenced
- [x] Document reviewed for completeness
- [x] Committed to repository

---

## Outcome

**Status:** ✅ Complete

**Deliverable:** Comprehensive 550+ line deployment guide covering all aspects of MS5 Visit Module deployment

**Location:** docs/deployment/visit-module-deployment-guide.md

**Quality:** Production-ready, follows established project patterns from MS3-MS4 deployment guides

**Usability:** Step-by-step instructions suitable for system administrators with PostgreSQL and Go experience

**Completeness:** 
- All technical details covered
- 21-item production checklist
- 6 troubleshooting scenarios
- 2 rollback options
- Performance validation procedures
- Monitoring guidelines
- Post-deployment task lists

---

## Notes

### Design Decisions

1. **Format:** Followed existing rbac-setup-guide.md pattern for consistency
2. **Scope:** Comprehensive single document vs. multiple smaller guides
3. **Audience:** System administrators and DevOps engineers (not end users)
4. **Detail Level:** Step-by-step with commands, expected outputs, verification steps
5. **Troubleshooting:** Covered 6 most common deployment issues based on Phase 5 testing

### Future Enhancements

Potential additions in future revisions:
- Docker deployment instructions (if containerization added)
- Kubernetes deployment manifests (if orchestration added)
- Automated deployment scripts (CI/CD integration)
- Load testing procedures (if high-volume deployment)
- Multi-server deployment (if horizontal scaling needed)

---

**Created:** 2026-12-06  
**Completed:** 2026-12-06  
**Duration:** Single session (Phase 6)  
**Next Phase:** Phase 7 (Retrospective)
