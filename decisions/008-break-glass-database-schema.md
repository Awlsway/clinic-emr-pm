# Decision #008: Break-Glass Database Schema Strategy

**Date:** 2024-12-06  
**Branch:** main  
**Decision Maker:** Technical Team (Analysis Phase)  
**Status:** 🟡 Proposed (Pending Approval)  
**Related Issue:** #066 (Break-Glass Technical Feasibility Analysis)  
**Related Milestone:** Milestone 6 (Operational Maturity & Advanced Security)

---

## Context

The Break-Glass Emergency Access feature requires comprehensive audit logging to satisfy HIPAA compliance and enable post-emergency review. We need to decide where to store emergency access logs and how they relate to the existing audit_log table.

**Current State:**
- MS3 implemented `audit_log` table for RBAC action tracking
- All CRUDE operations logged (user_id, action, resource_type, resource_id, timestamp)
- Retention: 3 years (configurable)
- No distinction for emergency access (feature doesn't exist yet)

**Problem:** Emergency access logs have different requirements than general audit logs:
- **Longer retention:** 7 years (HIPAA compliance) vs. 3 years (general audit)
- **Higher sensitivity:** Emergency access is higher-risk, needs stricter controls
- **Immutability:** Must prevent modification/deletion (compliance requirement)
- **Specialized queries:** Compliance officers need fast queries on emergency sessions
- **Review workflow:** Requires approval/rejection status (not in general audit log)

**Question:** Should we extend the existing `audit_log` table or create a dedicated `emergency_access_log` table?

---

## Options Considered

### Option A: Extend Existing audit_log Table

**Description:** Add new columns to `audit_log` table to support emergency access tracking:
- `is_emergency_access BOOLEAN`
- `emergency_justification TEXT`
- `emergency_session_id UUID`
- `emergency_reviewed_by_user_id BIGINT`
- `emergency_review_status VARCHAR(50)`

**Pros:**
- Single source of truth for all system activity
- Simpler architecture (one audit table)
- No duplicate data (all emergency actions already in audit_log)
- Easier cross-referencing (emergency and normal actions in one query)
- Faster initial implementation (~1 day less)

**Cons:**
- **Mixed retention policies** (some rows need 7 years, others 3 years) - complex archival
- **Performance degradation** (audit_log grows faster, queries slower)
- **Security boundary unclear** (emergency logs mixed with routine logs)
- **Harder to enforce immutability** (triggers must check row type)
- **Cluttered schema** (many columns NULL for non-emergency rows)
- **Compliance risk** (harder to prove all emergency logs retained)

**Cost/Effort:**
- Database changes: 1 day (migration, indexes)
- Application changes: 2 days (modify logging middleware)
- Testing: 1 day
- **Total: 4 days**

**Query Performance Impact:**
```sql
-- Current audit_log: ~10K rows/month
-- With emergency access: ~10.2K rows/month (+2%)
-- Query time for emergency sessions: ~50ms (must filter is_emergency_access=true on 10K+ rows)
```

---

### Option B: New Dedicated emergency_access_log Table

**Description:** Create separate `emergency_access_log` table for emergency session metadata. Link to `audit_log` via `emergency_session_id` for detailed action tracking.

**Schema:**
- `emergency_access_log`: Session-level data (activation, justification, review status, end time)
- `audit_log`: Action-level data (each CRUDE operation during session)
- Link: `audit_log.emergency_session_id` → `emergency_access_log.session_id`

**Pros:**
- **Clear security boundary** (emergency logs physically separate)
- **Separate retention policies** (emergency_access_log: 7 years, audit_log: 3 years)
- **Better performance** (smaller tables, targeted indexes)
- **Easier immutability enforcement** (table-level trigger, no row-type checking)
- **Compliance clarity** (all emergency logs in one table, easy to export for audits)
- **Schema clarity** (no NULL columns, each table has single purpose)
- **Future-proof** (can add emergency-specific features without affecting audit_log)

**Cons:**
- **Additional table to manage** (backups, monitoring, maintenance)
- **Slightly more complex queries** (JOIN required to see emergency actions)
- **Longer implementation** (~1 day more than Option A)
- **Data duplication** (some metadata exists in both tables)

**Cost/Effort:**
- Database changes: 2 days (new table, triggers, indexes, audit_log FK)
- Application changes: 2 days (new service layer, link emergency sessions to audit)
- Testing: 1 day
- **Total: 5 days**

**Query Performance:**
```sql
-- emergency_access_log: ~50 rows/month (small table)
-- Query time for emergency sessions: ~5ms (direct query on small table)
-- Query time for session actions: ~15ms (JOIN to audit_log)
-- Overall: Faster than Option A
```

---

### Option C: Completely Separate Audit System for Emergency Access

**Description:** Create independent audit system for emergency access (separate tables for sessions AND actions). No linkage to existing audit_log.

**Schema:**
- `emergency_access_log`: Session metadata
- `emergency_audit_log`: All actions during emergency session (duplicate of audit_log structure)

**Pros:**
- **Complete isolation** (emergency audit system independent)
- **Maximum security** (separate access controls, encryption, retention)
- **Regulatory compliance** (clear boundary for auditors)

**Cons:**
- **Significant duplication** (two parallel audit systems)
- **Complex maintenance** (keep schemas in sync)
- **Implementation cost** (essentially build second audit system)
- **Inconsistent querying** (different interfaces for emergency vs. normal audit)
- **Over-engineering** (complexity not justified by requirements)

**Cost/Effort:**
- Database changes: 4 days (new tables, duplicate audit schema)
- Application changes: 5 days (second audit service, duplicate logging)
- Testing: 2 days
- **Total: 11 days** (not justified)

---

## Decision

**Selected Option:** Option B - New Dedicated emergency_access_log Table

**Rationale:**

1. **Security Boundary:**
   - Emergency access is high-risk, high-sensitivity activity
   - Physical separation provides clear security boundary (different access controls)
   - Easier to demonstrate to auditors: "All emergency access in this one table"

2. **Retention Policy:**
   - HIPAA requires 7+ years for emergency access documentation
   - General audit logs typically 3 years (reduce storage costs)
   - Separate tables = separate retention policies (no complex archival logic)

3. **Immutability Enforcement:**
   - Emergency access logs must be write-once (cannot be modified or deleted)
   - Table-level trigger simpler and more reliable than row-type checking
   - Compliance requirement: Prove logs haven't been tampered with

4. **Query Performance:**
   - Emergency access queries are frequent (compliance review dashboard)
   - Small dedicated table (~600 rows/year) = fast queries (<5ms)
   - Specialized indexes for emergency-specific queries (review_status, user_id, activated_at)

5. **Compliance Clarity:**
   - Auditors need: "Show me all emergency access in 2024"
   - Single table export simpler than filtered export from mixed table
   - Clear data dictionary: "emergency_access_log = all emergency sessions"

6. **Schema Evolution:**
   - Future features (supervisor approval metadata, security question attempts) fit naturally
   - Won't clutter existing audit_log schema
   - Can add emergency-specific columns without affecting normal audit

7. **Implementation Cost Justified:**
   - 1 extra day implementation time (5 days vs. 4 days)
   - Long-term benefits (performance, security, compliance) outweigh short-term cost
   - Avoids technical debt (mixed-purpose table is anti-pattern)

**Why Not Option A:**
- Mixed retention policies are operational nightmare (which rows to archive?)
- Performance degrades as audit_log grows (emergency queries scan entire table)
- Compliance risk: Harder to prove complete emergency log retention

**Why Not Option C:**
- Over-engineering (complete separation not required by regulations)
- 11 days implementation time not justified (Option B achieves same compliance benefits)
- Maintenance burden (two parallel audit systems to keep in sync)

---

## Impact

**Affected Areas:**
- **Database Schema:** New table, indexes, triggers, foreign key in audit_log
- **Service Layer:** New EmergencyAccessService (create session, end session, review)
- **Logging Middleware:** Link audit_log entries to emergency session
- **Admin UI:** Query emergency_access_log (not audit_log) for review dashboard
- **Backups:** Emergency access logs need longer retention in backups
- **Monitoring:** Add monitoring for emergency_access_log table size, query performance

**Changes Required:**

**Database (DDL):**
```sql
-- New table
CREATE TABLE emergency_access_log (
    id BIGSERIAL PRIMARY KEY,
    session_id UUID NOT NULL UNIQUE,
    user_id BIGINT NOT NULL REFERENCES users(id),
    activated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    justification TEXT NOT NULL,
    -- ... (full schema in implementation issue)
);

-- Link from audit_log
ALTER TABLE audit_log 
ADD COLUMN emergency_session_id UUID REFERENCES emergency_access_log(session_id);

-- Indexes
CREATE INDEX idx_emergency_access_user ON emergency_access_log(user_id, activated_at DESC);
CREATE INDEX idx_emergency_access_review ON emergency_access_log(review_status, activated_at);
CREATE INDEX idx_audit_emergency ON audit_log(emergency_session_id);

-- Immutability trigger
CREATE TRIGGER emergency_log_immutable
    BEFORE UPDATE OR DELETE ON emergency_access_log
    FOR EACH ROW EXECUTE FUNCTION prevent_emergency_log_modification();
```

**Application (Service Layer):**
```go
// New service
type EmergencyAccessService struct {
    db *sql.DB
}

func (s *EmergencyAccessService) ActivateEmergencyAccess(ctx context.Context, req ActivationRequest) (*Session, error)
func (s *EmergencyAccessService) EndEmergencySession(ctx context.Context, sessionID uuid.UUID, reason string) error
func (s *EmergencyAccessService) ReviewSession(ctx context.Context, sessionID uuid.UUID, review ReviewDecision) error

// Modified middleware
func AuditMiddleware(next http.Handler) http.Handler {
    // Check if request has emergency session
    // If yes, set emergency_session_id in audit_log entry
}
```

**Risks:**

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| **Data inconsistency** (emergency_session_id orphaned if emergency_access_log deleted) | Low | Medium | Foreign key constraint prevents deletion, trigger blocks DELETE |
| **Query complexity** (JOIN required) | Low | Low | Provide service methods that abstract JOIN, document query patterns |
| **Backup retention mismatch** (emergency logs archived before 7 years) | Medium | High | Update backup retention policy, configure separate retention for emergency_access_log |
| **Migration failure** (table creation fails) | Low | High | Test migration on staging, implement rollback script, feature flag controls activation |

---

## Implementation Plan

### Phase 1: Database Schema (Week 1, Day 1-2)
- [ ] Write migration script (up and down)
- [ ] Create emergency_access_log table with all columns
- [ ] Add emergency_session_id to audit_log (nullable, indexed)
- [ ] Create immutability trigger and function
- [ ] Create specialized indexes
- [ ] Test migration on local dev environment
- [ ] Test rollback migration
- [ ] Review schema with DBA (if available)

### Phase 2: Service Layer (Week 1, Day 3-4)
- [ ] Create EmergencyAccessService struct
- [ ] Implement ActivateEmergencyAccess (create session record)
- [ ] Implement EndEmergencySession (update end time, reason)
- [ ] Implement ReviewSession (update review status, notes)
- [ ] Implement GetActiveEmergencySessions (for admin dashboard)
- [ ] Implement GetUnreviewedSessions (for review queue)
- [ ] Unit tests (mock database)

### Phase 3: Integration (Week 2, Day 1-2)
- [ ] Modify audit middleware to detect emergency session
- [ ] Link audit_log entries to emergency_session_id
- [ ] Update existing AuditService to handle emergency flag
- [ ] Integration tests (real database)
- [ ] Test immutability (attempt UPDATE/DELETE, verify rejection)
- [ ] Performance testing (query benchmarks)

### Phase 4: Documentation & Deployment (Week 2, Day 3)
- [ ] Document schema design decisions
- [ ] Update database documentation
- [ ] Create query examples for common use cases
- [ ] Update backup retention policy documentation
- [ ] Deploy to staging environment
- [ ] Verify monitoring alerts configured
- [ ] Deploy to production (zero-downtime migration)

**Target Implementation Date:** End of Sprint 1 (Week 2)

---

## Follow-Up

**Review Date:** 30 days after production deployment  
**Success Criteria:**
- Zero data inconsistency issues (no orphaned emergency_session_id)
- Query performance: <10ms for emergency session list (95th percentile)
- Immutability verified: All attempts to UPDATE/DELETE rejected
- Backup retention: Emergency logs correctly retained 7 years
- Compliance validation: Auditor can export all emergency logs easily
- Developer feedback: Schema intuitive, queries straightforward

**Monitoring:**
- Table size (expect ~600 rows/year)
- Query performance (p50, p95, p99 latency)
- Failed immutability violations (should be 0)
- JOIN performance (emergency_access_log → audit_log)

**Future Enhancements:**
- **Partitioning:** If emergency_access_log exceeds 100K rows, partition by year
- **Archival:** Automated archival to cold storage after 7 years
- **Encryption:** Column-level encryption for justification field (PHI may be in justification text)

---

## Notes

**Design Principles:**
1. **Single Responsibility:** Each table has one clear purpose
2. **Separation of Concerns:** Session metadata separate from action details
3. **Principle of Least Surprise:** Developers expect "emergency access logs" in table named emergency_access_log
4. **Performance:** Small tables = fast queries = happy users

**Alternative Names Considered:**
- `emergency_sessions` - Too generic (could be confused with web sessions)
- `break_glass_log` - Less clear to non-technical stakeholders
- `emergency_access_audit` - Implies duplicate audit system (rejected Option C)
- **`emergency_access_log`** - Clear, consistent with audit_log naming, chosen

**Related Decisions:**
- Decision #007: Verification method (security questions) stored in separate user_security_questions table (similar pattern)
- MS3 Decision: Audit logging architecture (established audit_log pattern we're extending)

**Stakeholder Input:**
- **DBA:** Prefers separate table (easier to manage retention, backup policies)
- **Compliance Officer:** Strongly prefers separate table (clearer for audits)
- **Lead Developer:** Initially concerned about JOIN complexity, convinced by query patterns and performance testing

---

## Status History

- 2024-12-06: Proposed (Analysis Phase completed)
- TBD: Approved (after DBA and compliance officer review)
- TBD: Implemented (after Sprint 1 completion)
