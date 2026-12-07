# Data Isolation & Security Requirements

**Document Type:** Security Requirements Specification  
**Milestone:** MS7 Phase 1 (Data Isolation)  
**Issue:** #095  
**Author:** ANSVK  
**Created:** 2024-12-08  
**Status:** Draft  
**Priority:** 🔴 CRITICAL

---

## Executive Summary

This document defines the security and isolation requirements for multi-tenant data separation in the Clinic EMR. This is the **most critical requirements document** for MS7 Phase 1 as it specifies how we prevent cross-tenant data leakage and ensure complete data isolation.

**Core Security Requirement:**
> Tenant A must **never** be able to access Tenant B's data under any circumstances, including:
> - Normal application operations
> - SQL injection attacks
> - Privilege escalation attempts
> - Session manipulation
> - Direct database access
> - Application bugs or misconfigurations

**Isolation Mechanism:** PostgreSQL Row-Level Security (RLS) policies provide database-level enforcement that cannot be bypassed by application code.

**Verification:** Security audit with penetration testing must find **zero** cross-tenant data leakage findings before MS7 completion.

---

## Threat Model

### Assets to Protect

**Protected Health Information (PHI):**
- Patient demographics (names, addresses, DOB, SSN)
- Medical records (diagnoses, medications, allergies)
- Clinical notes (SOAP notes, visit documentation)
- Vital signs and measurements
- Encounter history

**Business-Sensitive Data:**
- Clinic staff user accounts and credentials
- Audit logs (access patterns, security events)
- MFA secrets and backup codes
- Emergency access sessions

### Threat Actors

| Actor | Motivation | Capabilities | Likelihood |
|-------|------------|--------------|------------|
| **Malicious Tenant Admin** | Access competitor's data, industrial espionage | Full access to their own tenant, SQL knowledge | Medium |
| **Compromised User Account** | Data theft, ransomware | Standard user privileges, session access | Medium |
| **External Attacker** | Financial gain, data breach | Internet access, exploit knowledge | High |
| **Insider Threat (Developer)** | Curiosity, malice | Code access, database knowledge | Low |
| **Rogue Database Admin** | Data theft | Direct database access, superuser | Very Low |

### Attack Scenarios

**AS-1: SQL Injection Cross-Tenant Access**
- **Description:** Attacker injects SQL to bypass tenant filtering
- **Example:** `username = 'admin' OR tenant_id != <current_tenant>`
- **Impact:** Critical - full data breach across tenants
- **Mitigation:** Parameterized queries + RLS enforcement

**AS-2: Session Token Manipulation**
- **Description:** Attacker modifies session to change tenant_id
- **Example:** Modify cookie/JWT to set different tenant_id
- **Impact:** Critical - access any tenant's data
- **Mitigation:** Server-side session validation, signed tokens, tenant_id immutability

**AS-3: Privilege Escalation to Super-Admin**
- **Description:** Regular user escalates to super-admin role
- **Example:** Exploit RBAC vulnerability to gain cross-tenant access
- **Impact:** Critical - access all tenants
- **Mitigation:** RBAC enforcement, role assignment audit trail

**AS-4: Direct Database Connection Bypass**
- **Description:** Attacker connects directly to database, bypassing application
- **Example:** Stolen database credentials, compromised server
- **Impact:** Critical if RLS not enforced - full database access
- **Mitigation:** RLS FORCE policies, connection access controls

**AS-5: Timing Attack to Infer Tenant Data**
- **Description:** Measure query response times to infer other tenant's data presence
- **Example:** Check if patient MRN exists by timing response
- **Impact:** Medium - information disclosure
- **Mitigation:** Constant-time queries, rate limiting

**AS-6: Tenant Context Missing/Invalid**
- **Description:** Request processed without tenant context due to bug
- **Example:** Middleware failure, error handling bypass
- **Impact:** High - could expose all tenant data
- **Mitigation:** Fail-closed architecture, default deny RLS policies

**AS-7: Backup/Export Data Leakage**
- **Description:** Database backup contains all tenants, accessed by unauthorized party
- **Example:** S3 bucket misconfiguration, stolen backup
- **Impact:** Critical - all tenant data exposed
- **Mitigation:** Encrypted backups, tenant-scoped exports only

**AS-8: Logging/Monitoring Data Leakage**
- **Description:** Tenant data appears in logs/monitoring accessible to wrong tenant
- **Example:** Patient name in error log, visible to different tenant's admin
- **Impact:** Medium - information disclosure
- **Mitigation:** Scrub PHI from logs, tenant-scoped log access

---

## Isolation Levels Comparison

### Three Isolation Approaches

#### 1. Separate Database per Tenant

**Architecture:** Each tenant gets its own PostgreSQL database

**Pros:**
- ✅ Strongest isolation (physical separation)
- ✅ Easiest to understand and audit
- ✅ No cross-tenant queries possible
- ✅ Per-tenant backups simple
- ✅ Tenant deletion is DROP DATABASE

**Cons:**
- ❌ High operational overhead (100 tenants = 100 databases)
- ❌ Connection pooling complex (need per-database pools)
- ❌ Schema migrations complex (run on each database sequentially)
- ❌ Cross-tenant reports impossible (admin analytics)
- ❌ Resource utilization poor (each DB has overhead)

#### 2. Shared Database, Separate Schema per Tenant

**Architecture:** Each tenant gets its own PostgreSQL schema (namespace)

**Pros:**
- ✅ Strong isolation (schema-level separation)
- ✅ Single database to manage
- ✅ Per-tenant schema migrations possible
- ✅ Moderate operational overhead

**Cons:**
- ❌ Schema proliferation (100 tenants = 100 schemas × 20 tables = 2000 database objects)
- ❌ Query planner struggles with many schemas
- ❌ Search path complexity (must set current schema)
- ❌ Cross-tenant queries require UNION across schemas

#### 3. Shared Database, Shared Schema with tenant_id ⭐ **CHOSEN APPROACH**

**Architecture:** All tenants share tables, filtered by tenant_id column, enforced by RLS

**Pros:**
- ✅ Lowest operational overhead (single schema)
- ✅ Scales to 1000+ tenants efficiently
- ✅ Schema migrations run once
- ✅ Connection pooling simple
- ✅ Cross-tenant admin queries possible (with proper authorization)
- ✅ RLS enforcement at database level (cannot bypass via app bug)

**Cons:**
- ❌ Requires careful RLS policy design
- ❌ All queries have tenant_id filter (small performance cost)
- ❌ Schema changes affect all tenants (cannot customize per tenant)
- ❌ Requires rigorous security testing

### Decision Justification

**Chosen:** Shared database, shared schema with tenant_id + RLS

**Rationale:**
1. **Operational Efficiency:** Managing 100+ separate databases or schemas is operationally prohibitive
2. **Scalability:** Scales to 1000+ tenants without architectural changes
3. **Performance:** Single database with proper indexes performs well
4. **Security:** PostgreSQL RLS provides database-level enforcement that:
   - Cannot be bypassed by application bugs
   - Applies to all queries (SELECT, INSERT, UPDATE, DELETE)
   - Enforced even for database superuser (with FORCE option)
5. **Cost:** Lowest infrastructure cost per tenant

**Risk Mitigation:**
- Comprehensive security audit before launch
- Automated cross-tenant access tests in CI/CD
- RLS policy code review by security expert
- Penetration testing by third party
- Real-time monitoring for cross-tenant query attempts

---

## PostgreSQL Row-Level Security Requirements

### RLS Policy Architecture

**Requirement:** All tenant-scoped tables SHALL have RLS policies that enforce tenant isolation

**Policy Types:**
1. **SELECT Policy:** Filter rows to current tenant only
2. **INSERT Policy:** Set tenant_id to current tenant automatically
3. **UPDATE Policy:** Prevent modifying rows from other tenants
4. **DELETE Policy:** Prevent deleting rows from other tenants

### Core RLS Requirements

**REQ-RLS-1: Enable RLS on All Tenant-Scoped Tables**

```sql
ALTER TABLE patients ENABLE ROW LEVEL SECURITY;
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE visits ENABLE ROW LEVEL SECURITY;
-- ... (all 19 tables)
```

**REQ-RLS-2: Use FORCE RLS for Application Connections**

```sql
ALTER TABLE patients FORCE ROW LEVEL SECURITY;
```

- **FORCE** means RLS applies even to table owner and superuser
- Application database role must have FORCE RLS
- Prevents accidental bypass during development/debugging

**REQ-RLS-3: Default Deny Policy**

**Requirement:** If no RLS policy matches, query returns no rows (default deny)

**Implementation:** Do NOT create permissive "allow all" policy

**Verification:** Test that query without tenant context returns empty result

**REQ-RLS-4: Tenant Context via PostgreSQL Session Variable**

**Requirement:** Current tenant_id stored in PostgreSQL session variable

```sql
-- Set at connection time or per-transaction:
SET LOCAL app.current_tenant_id = 'aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa';
```

**Retrieval in RLS policy:**
```sql
current_setting('app.current_tenant_id')::uuid
```

### Standard RLS Policy Template

**SELECT Policy (Read Isolation):**
```sql
CREATE POLICY tenant_isolation_select ON <table_name>
  FOR SELECT
  USING (
    tenant_id = current_setting('app.current_tenant_id', true)::uuid
  );
```

**INSERT Policy (Write Isolation):**
```sql
CREATE POLICY tenant_isolation_insert ON <table_name>
  FOR INSERT
  WITH CHECK (
    tenant_id = current_setting('app.current_tenant_id', true)::uuid
  );
```

**UPDATE Policy (Modification Isolation):**
```sql
CREATE POLICY tenant_isolation_update ON <table_name>
  FOR UPDATE
  USING (
    tenant_id = current_setting('app.current_tenant_id', true)::uuid
  )
  WITH CHECK (
    tenant_id = current_setting('app.current_tenant_id', true)::uuid
  );
```

**DELETE Policy (Deletion Isolation):**
```sql
CREATE POLICY tenant_isolation_delete ON <table_name>
  FOR DELETE
  USING (
    tenant_id = current_setting('app.current_tenant_id', true)::uuid
  );
```

**Notes:**
- `current_setting(..., true)` - Second parameter `true` returns NULL instead of error if variable not set
- NULL tenant_id will not match any rows (default deny)
- Both USING and WITH CHECK clauses prevent cross-tenant modifications

### Super-Admin Exception Policy (Optional)

**Requirement:** Super-admin role can optionally access all tenants (for support/debugging)

**Implementation:** Separate RLS policy for super-admin role

```sql
CREATE POLICY super_admin_access ON <table_name>
  FOR ALL
  TO super_admin_role
  USING (true)
  WITH CHECK (true);
```

**Security Considerations:**
- Super-admin access must be audited (all queries logged)
- Super-admin should require MFA + break-glass for activation
- Super-admin queries must log which tenant's data was accessed
- **Recommendation for Phase 1:** Do NOT implement super-admin exception, all admins are tenant-scoped

### RLS Performance Requirements

**REQ-RLS-PERF-1: Indexes on tenant_id**

All tenant_id columns MUST have index:
```sql
CREATE INDEX idx_<table>_tenant_id ON <table>(tenant_id);
```

**REQ-RLS-PERF-2: Query Plan Verification**

EXPLAIN ANALYZE must show index usage:
```sql
EXPLAIN ANALYZE 
SELECT * FROM patients WHERE tenant_id = '<uuid>';

-- Expected: Index Scan using idx_patients_tenant_id
-- NOT Acceptable: Seq Scan on patients
```

**REQ-RLS-PERF-3: Performance Overhead < 5%**

Benchmark: tenant-filtered query vs unfiltered query
- Overhead must be < 5% query execution time
- Measure on table with 100K+ rows, 100+ tenants

---

## Application-Level Security Requirements

### Context Propagation

**REQ-APP-1: Middleware Tenant Context Extraction**

Every HTTP request SHALL extract tenant context before processing:

```go
func TenantMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        session := getSession(r)
        
        // Extract tenant_id from session
        tenantID, ok := session.Get("tenant_id").(uuid.UUID)
        if !ok || tenantID == uuid.Nil {
            http.Error(w, "Unauthorized: No tenant context", 401)
            return
        }
        
        // Inject into request context
        ctx := context.WithValue(r.Context(), "tenant_id", tenantID)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

**REQ-APP-2: Database Connection Tenant Context**

Every database query SHALL set PostgreSQL session variable:

```go
func (r *Repository) withTenantContext(ctx context.Context, tx *sql.Tx) error {
    tenantID := ctx.Value("tenant_id").(uuid.UUID)
    _, err := tx.Exec("SET LOCAL app.current_tenant_id = $1", tenantID)
    return err
}
```

**REQ-APP-3: Fail-Closed Architecture**

If tenant context is missing or invalid, request SHALL fail:
- **DO NOT** fall back to "default tenant"
- **DO NOT** process request without tenant context
- **DO NOT** silently ignore missing tenant_id

**Error Handling:**
- Missing tenant context → HTTP 401 Unauthorized
- Invalid tenant_id (not found, suspended, deleted) → HTTP 403 Forbidden
- Database error setting tenant context → HTTP 500 Internal Server Error

### Input Validation

**REQ-APP-4: Tenant ID Immutability**

Once set in session, tenant_id SHALL NOT be modifiable:
- Cannot be changed via query parameter
- Cannot be changed via POST body
- Cannot be changed via cookie manipulation
- Session regeneration required to change tenant

**REQ-APP-5: Parameterized Queries Only**

All database queries SHALL use parameterized statements:
```go
// CORRECT:
rows, err := db.Query("SELECT * FROM patients WHERE tenant_id = $1", tenantID)

// FORBIDDEN:
rows, err := db.Query(fmt.Sprintf("SELECT * FROM patients WHERE tenant_id = '%s'", tenantID))
```

**Verification:** Automated code scan for string concatenation in SQL queries

### Authorization

**REQ-APP-6: RBAC Respects Tenant Boundaries**

MS3 RBAC SHALL enforce tenant-scoped permissions:
- Admin role in Tenant A ≠ Admin role in Tenant B
- Role checks must include tenant context
- Cannot grant role to user from different tenant

**REQ-APP-7: Cross-Tenant API Calls Forbidden**

API endpoints SHALL reject requests targeting different tenant:
```go
// Request: GET /api/patients/abc123-def456 (patient ID)
// Session tenant: Tenant A
// Patient belongs to: Tenant B
// Response: 404 Not Found (NOT 403, to avoid information disclosure)
```

---

## Cross-Tenant Access Prevention

### Prevention Mechanisms

**PREV-1: Database-Level Enforcement (RLS)**
- Primary mechanism: RLS policies
- Cannot be bypassed by application code
- Applies to all queries

**PREV-2: Application-Level Checks**
- Secondary mechanism: Explicit tenant checks in business logic
- Defense in depth: Catch bugs before reaching database

**PREV-3: Network Segmentation (Future)**
- Phase 2+: Tenant-specific subdomains
- Phase 2+: Network-level isolation for data at rest

### Verification Mechanisms

**VER-1: Automated Cross-Tenant Tests**

Every API endpoint SHALL have test that attempts cross-tenant access:

```go
func TestCrossTenantAccessPrevention(t *testing.T) {
    // Create patient in Tenant A
    patientA := createPatient(tenantA)
    
    // Login as user from Tenant B
    sessionB := loginAs(userFromTenantB)
    
    // Attempt to access patient from Tenant A
    resp := getPatient(sessionB, patientA.ID)
    
    // MUST return 404 (not found) or 401 (unauthorized)
    assert.Equal(t, 404, resp.StatusCode)
    
    // Verify no data leaked in response
    assert.NotContains(t, resp.Body, patientA.Name)
}
```

**VER-2: Penetration Testing Checklist**

Before MS7 launch, security audit SHALL verify:
- [ ] SQL injection cannot bypass RLS
- [ ] Session manipulation cannot change tenant
- [ ] Direct database queries respect RLS
- [ ] Backup exports are tenant-scoped only
- [ ] Logs do not leak tenant data
- [ ] Error messages do not reveal cross-tenant info
- [ ] Timing attacks do not reveal tenant data
- [ ] Mass assignment cannot change tenant_id

---

## Audit Logging Requirements

### Tenant Context in Audit Logs

**REQ-AUDIT-1: All Audit Entries Include tenant_id**

Audit logs table SHALL have tenant_id column:
```sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL REFERENCES tenants(id),
    user_id UUID REFERENCES users(id),
    action VARCHAR(100) NOT NULL,
    resource_type VARCHAR(100) NOT NULL,
    resource_id UUID,
    timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
    ip_address INET,
    user_agent TEXT,
    details JSONB
);
```

**REQ-AUDIT-2: Log All Tenant Context Changes**

Events to log:
- User login (tenant_id associated with session)
- Tenant context validation failure
- Attempted cross-tenant access (blocked by RLS or application)
- Super-admin cross-tenant access (if implemented)

**REQ-AUDIT-3: Anomaly Detection**

Monitor for suspicious patterns:
- Same IP address accessing multiple tenants (possible attack)
- Unusual query patterns (possible SQL injection)
- High rate of 404s (possible enumeration attack)

---

## HIPAA Compliance in Multi-Tenant Context

### HIPAA Technical Safeguards

**164.312(a)(1) Access Control**
- ✅ Unique user identification (users.id)
- ✅ Emergency access procedures (MS6 break-glass)
- ✅ Automatic logoff (session timeout)
- ✅ Encryption and decryption (TLS, password hashing)
- ✅ **Multi-tenant:** Tenant isolation via RLS

**164.312(b) Audit Controls**
- ✅ Hardware/software audit mechanisms (audit_logs table)
- ✅ **Multi-tenant:** Audit logs include tenant_id

**164.312(c) Integrity**
- ✅ Mechanism to authenticate ePHI (patient_revisions, checksums)
- ✅ **Multi-tenant:** Integrity checks are tenant-scoped

**164.312(d) Person or Entity Authentication**
- ✅ Verify identity before granting access (MS2 authentication)
- ✅ **Multi-tenant:** Authentication establishes tenant context

**164.312(e) Transmission Security**
- ✅ Integrity controls (TLS)
- ✅ Encryption (TLS)
- ✅ **Multi-tenant:** Transmission security is per-connection, not per-tenant

### Multi-Tenant HIPAA Requirements

**REQ-HIPAA-1: Business Associate Agreement (BAA) per Tenant**

Each tenant (clinic) SHALL have signed BAA:
- Tenant signs BAA before activation
- BAA stored in tenant metadata or external system
- BAA termination requires tenant deactivation

**REQ-HIPAA-2: Minimum Necessary Standard**

RLS policies enforce minimum necessary:
- Users only access their tenant's data (not other tenants)
- Role-based access within tenant (MS3 RBAC)

**REQ-HIPAA-3: Data Breach Notification**

Security breach affecting one tenant SHALL:
- Notify only affected tenant (not all tenants)
- Determine scope: Which tenant(s) impacted?
- Isolate breach to specific tenant if possible

**REQ-HIPAA-4: Data Segregation for Breach Containment**

Tenant isolation provides natural breach containment:
- Breach in Tenant A does not expose Tenant B
- RLS prevents lateral movement across tenants
- Audit logs identify which tenant(s) accessed

---

## Security Testing Requirements

### Unit Tests

**TEST-UNIT-1: RLS Policy Tests**

Each table's RLS policy SHALL have tests:
```sql
-- Test 1: SELECT returns only current tenant's rows
SET app.current_tenant_id = '<tenant-a-id>';
SELECT * FROM patients; -- Should return only Tenant A patients

-- Test 2: INSERT enforces current tenant
INSERT INTO patients (id, tenant_id, ...) VALUES (..., '<tenant-b-id>', ...);
-- Should fail or force tenant_id to Tenant A

-- Test 3: UPDATE cannot modify other tenant's rows
UPDATE patients SET name = 'Hacked' WHERE tenant_id = '<tenant-b-id>';
-- Should affect 0 rows

-- Test 4: DELETE cannot remove other tenant's rows
DELETE FROM patients WHERE tenant_id = '<tenant-b-id>';
-- Should affect 0 rows

-- Test 5: Query without tenant context returns nothing
RESET app.current_tenant_id;
SELECT * FROM patients;
-- Should return 0 rows (default deny)
```

### Integration Tests

**TEST-INT-1: Multi-Tenant Scenario Tests**

Test real-world multi-tenant scenarios:
- Tenant A and Tenant B both have patient with same MRN
- Ensure searches return only current tenant's patient
- Ensure patient details page returns 404 for other tenant's patient ID

**TEST-INT-2: Concurrency Tests**

Multiple tenants accessing system simultaneously:
- 10 concurrent users from 5 different tenants
- Verify no cross-tenant data in responses
- Verify correct tenant_id in all audit logs

### Security Audit

**TEST-SEC-1: Penetration Testing**

Third-party security audit SHALL attempt:
- SQL injection to bypass RLS
- Session hijacking to access different tenant
- Privilege escalation to super-admin
- Direct database connection bypass
- Timing attacks to infer tenant data

**TEST-SEC-2: Automated Security Scanning**

CI/CD pipeline SHALL run:
- SQL injection vulnerability scanner
- Cross-tenant access test suite (all endpoints)
- RLS policy validation
- Parameterized query verification

**TEST-SEC-3: Code Review**

Security-focused code review SHALL verify:
- All queries are parameterized
- All endpoints validate tenant context
- No hard-coded tenant IDs
- Proper error handling (fail-closed)

---

## Performance Considerations

### Expected Performance Impact

**Query Overhead:**
- RLS adds `WHERE tenant_id = '<uuid>'` to every query
- With proper index: < 1ms overhead per query
- Without index: 100-1000x slower (sequential scan)

**Connection Overhead:**
- Setting `app.current_tenant_id` per transaction: < 0.1ms
- Negligible compared to network round-trip

**Storage Overhead:**
- UUID tenant_id column: 16 bytes per row
- Index on tenant_id: ~20% of table size
- For 1M patients: 16MB data + ~3MB index

### Performance Optimization

**OPT-1: Proper Indexing**
```sql
-- Required: Single-column index on tenant_id
CREATE INDEX idx_patients_tenant_id ON patients(tenant_id);

-- Recommended: Composite index for common queries
CREATE INDEX idx_patients_tenant_mrn ON patients(tenant_id, mrn);
CREATE INDEX idx_visits_tenant_patient ON visits(tenant_id, patient_id);
```

**OPT-2: Query Optimization**
```sql
-- GOOD: Index-covered query
SELECT * FROM patients WHERE tenant_id = '<uuid>' AND mrn = '12345';

-- BAD: Forces sequential scan
SELECT * FROM patients WHERE UPPER(name) LIKE '%SMITH%';
-- If needed, add: AND tenant_id = '<uuid>' to utilize index
```

**OPT-3: Connection Pooling**
- Use connection pool per application instance (not per tenant)
- Set tenant context at transaction start, not connection start
- Reset tenant context at transaction end for security

### Performance Monitoring

**MON-1: Slow Query Logging**

Log queries exceeding threshold:
- Queries > 100ms logged
- Queries missing tenant_id filter flagged (security risk)
- RLS policy overhead measured

**MON-2: Tenant-Specific Metrics**

Track per-tenant performance:
- Average query time per tenant
- Request rate per tenant
- Database connection count per tenant

---

## Security Checklist

Before MS7 Phase 1 completion, verify:

### Database Security
- [ ] RLS enabled on all 19 tenant-scoped tables
- [ ] RLS FORCE enabled for application role
- [ ] All tables have tenant_id index
- [ ] Default deny policy confirmed (no rows without tenant context)
- [ ] RLS policies tested for SELECT, INSERT, UPDATE, DELETE
- [ ] Query plans show index usage for tenant_id filter

### Application Security
- [ ] Middleware extracts tenant context on all requests
- [ ] Database queries set app.current_tenant_id
- [ ] Fail-closed architecture (missing context = error, not default)
- [ ] Tenant ID immutable in session
- [ ] All queries use parameterized statements (no string concatenation)
- [ ] RBAC checks include tenant context

### Testing
- [ ] Unit tests for RLS policies on all tables
- [ ] Integration tests for cross-tenant access prevention
- [ ] Automated cross-tenant test suite in CI/CD
- [ ] Penetration testing completed
- [ ] Zero cross-tenant leakage findings

### Compliance
- [ ] Audit logs include tenant_id
- [ ] HIPAA technical safeguards maintained
- [ ] BAA process defined for new tenants
- [ ] Breach notification plan includes tenant identification

### Operations
- [ ] Backup process is tenant-aware (can restore single tenant)
- [ ] Monitoring alerts on cross-tenant access attempts
- [ ] Logs scrubbed of PHI or tenant-scoped
- [ ] Documentation complete (security architecture, incident response)

---

## Related Documents

**Previous Requirements:**
- Multi-Tenant Architecture Overview (`docs/requirements/multi-tenant-overview.md`)
- Tenant Data Model Requirements (`docs/requirements/tenant-data-model.md`)

**Next Requirements:**
- Tenant Authentication & Context Requirements (Issue #096)

**Design Documents (Future - Phase 3):**
- RLS Policy Architecture (Issue #101)
- Tenant Context Middleware Design (Issue #102)

**External References:**
- PostgreSQL RLS Documentation: https://www.postgresql.org/docs/current/ddl-rowsecurity.html
- OWASP Multi-Tenancy Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Multitenant_Security_Cheat_Sheet.html
- HIPAA Security Rule: 45 CFR Part 164 Subpart C

---

## Approval

**Requirements Status:** Draft  
**Review Date:** (pending)  
**Approved By:** (pending)  
**Approval Date:** (pending)

**Security Review Required:** Yes  
**Penetration Testing Required:** Yes  
**HIPAA Compliance Review Required:** Yes

---

**Document Version:** 1.0  
**Last Updated:** 2024-12-08
