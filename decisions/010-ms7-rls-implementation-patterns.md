# Decision: MS7 Multi-Tenant RLS Implementation Patterns

**Date:** 2024-12-09  
**Branch:** main  
**Decision Maker:** ANSVK  
**Status:** 🚀 Implemented  
**Related Issues:** #105-#110 (MS7 Phase 4 Implementation)  
**Related Milestone:** Milestone 7 (Multi-Tenant Phase 1)  
**Commit:** dcffc62

---

## Context

During MS7 Phase 4 implementation, three critical bugs were discovered that blocked production deployment:

1. **Bug #1 (Severity 10/10): RLS Authentication Deadlock** - Chicken-and-egg problem where authentication middleware needed to query the users table to get tenant_id, but the users table RLS policy required tenant_id to already be set in the session variable.

2. **Bug #2 (Severity 9/10): Repository Tenant Context Missing** - 19 repository methods across 3 files were using regular `BeginTx()` instead of tenant-aware transactions, causing RLS policies to fail because `app.current_tenant_id` session variable was not set.

3. **Bug #3 (Severity 7/10): Tenant API Routes Not Registered** - Tenant management handler was implemented but not wired into the application, making tenant CRUD operations inaccessible.

These bugs revealed the need for standardized architectural patterns for RLS-based multi-tenancy.

---

## Decision

Three architectural patterns were established as mandatory standards for MS7 multi-tenant implementation:

### Pattern 1: SECURITY DEFINER Function for Authentication

**Selected Approach:** Create PostgreSQL SECURITY DEFINER function that bypasses RLS to retrieve tenant_id during authentication.

**Implementation:**
```sql
CREATE OR REPLACE FUNCTION get_user_tenant_id(p_username TEXT)
RETURNS UUID
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
DECLARE
    v_tenant_id UUID;
BEGIN
    SELECT tenant_id INTO v_tenant_id
    FROM users
    WHERE username = p_username;
    RETURN v_tenant_id;
END;
$$;
```

**Rationale:** 
- Breaks the circular dependency: authentication needs tenant_id, but RLS needs authentication
- SECURITY DEFINER runs with elevated privileges to bypass RLS policies
- Maintains security by only exposing tenant_id lookup, not full user data
- Follows PostgreSQL best practices for handling RLS authentication scenarios

---

### Pattern 2: BeginTxWithTenant() Repository Standard

**Selected Approach:** All repository operations MUST use `BeginTxWithTenant()` instead of regular `BeginTx()` to set session variable.

**Implementation:**
```go
// WRONG - Missing tenant context
tx, err := r.db.BeginTx(ctx, nil)

// CORRECT - Sets app.current_tenant_id session variable
tx, err := repository.BeginTxWithTenant(ctx, r.db, tenantID)
```

**Affected Methods:** 19 methods across 3 repositories
- Patient repository: `Get()`, `Update()`, `List()` (3 methods)
- Visit repository: `UpdateVisit()`, `GetVisit()`, `ListVisits()`, etc. (8 methods)
- Auth repository: `Get()`, `Update()`, `SetPassword()`, etc. (8 methods)

**Rationale:**
- RLS policies rely on `app.current_tenant_id` session variable for filtering
- Without this variable set, RLS policies block all queries or return empty results
- Standardizing on `BeginTxWithTenant()` ensures consistent tenant isolation
- Makes tenant-awareness explicit and hard to forget

---

### Pattern 3: Superadmin Middleware Chain for Tenant Management

**Selected Approach:** Tenant management endpoints require auth → RBAC → superadmin middleware chain.

**Implementation:**
```go
// Tenant management routes (superadmin only)
r.Handle("/api/admin/tenants", chain(tenantHandler.List, authMw, rbacMw, superadminMw))
r.Handle("/api/admin/tenants/create", chain(tenantHandler.Create, authMw, rbacMw, superadminMw))
r.Handle("/api/admin/tenants/{id}", chain(tenantHandler.Get, authMw, rbacMw, superadminMw))
r.Handle("/api/admin/tenants/{id}/update", chain(tenantHandler.Update, authMw, rbacMw, superadminMw))
r.Handle("/api/admin/tenants/{id}/deactivate", chain(tenantHandler.Deactivate, authMw, rbacMw, superadminMw))
r.Handle("/api/admin/tenants/{id}/activate", chain(tenantHandler.Activate, authMw, rbacMw, superadminMw))
```

**Rationale:**
- Tenant management is cross-tenant operation requiring elevated privileges
- Three-layer security: authenticated → authorized → superadmin verified
- Prevents tenant admins from accessing/modifying other tenants
- Consistent with security principle of least privilege

---

## Impact

**Affected Areas:**
- Database: RLS policies, session variables, SECURITY DEFINER functions
- Backend: Repository layer (19 methods), middleware, authentication flow
- Security: Tenant isolation guarantees, privilege escalation controls
- Testing: New test patterns required for RLS scenarios

**Changes Implemented:**
- Added `get_user_tenant_id()` function to migration 00008_add_tenants.sql
- Updated `internal/middleware/tenant_context.go` to use SECURITY DEFINER function
- Refactored 19 repository methods to use `BeginTxWithTenant()`
- Wired tenant handler in `cmd/emr/main.go`
- Registered 6 tenant API endpoints in `internal/web/web.go`
- Updated tests to handle new middleware parameters

**Files Modified:** 10 files (336 insertions, 56 deletions)

**Risks:**
- SECURITY DEFINER functions require careful security review (privilege escalation risk)
- Missing `BeginTxWithTenant()` in future code could break tenant isolation
- Superadmin role must be carefully controlled in production

---

## Standards Going Forward

**Mandatory Patterns for All Future MS7+ Code:**

1. **Authentication Functions:** Use SECURITY DEFINER only for authentication-related queries that must bypass RLS. Document security implications.

2. **Repository Operations:** Always use `BeginTxWithTenant()` for any database operation that touches tenant-scoped tables. Code reviews must verify this.

3. **Cross-Tenant Operations:** Require superadmin middleware. Never expose cross-tenant data to tenant admins.

4. **Session Variable:** `app.current_tenant_id` must be set before any RLS-protected query. Validate in integration tests.

**Code Review Checklist:**
- [ ] All repository methods use `BeginTxWithTenant()`
- [ ] SECURITY DEFINER functions are justified and documented
- [ ] Cross-tenant endpoints have superadmin middleware
- [ ] Tests verify tenant isolation (data leakage prevention)

---

## Success Criteria

**Verification (Completed 2024-12-09):**
- ✅ All 3 bugs resolved and verified by testing
- ✅ Application builds successfully
- ✅ Middleware tests: PASS
- ✅ Web integration tests: PASS (11/11)
- ✅ Core package tests: PASS
- ✅ Test automation created (setup-ms7-test.ps1)
- ✅ Testing guide documented (MS7-TEST-SETUP-GUIDE.md)

**Long-Term Success Indicators:**
- Zero cross-tenant data leakage findings in security audits
- 100% of repository operations use `BeginTxWithTenant()`
- Performance overhead < 5% (to be measured in Phase 5 testing)

---

## Notes

**Lessons Learned:**
- RLS authentication patterns need careful design upfront to avoid deadlocks
- Repository patterns must be standardized early to prevent widespread refactoring
- Integration testing caught these bugs before production (validation of test-first approach)

**Related Documentation:**
- Migration: `internal/database/migrations/00008_add_tenants.sql`
- Repository Utility: `internal/repository/transaction.go` (BeginTxWithTenant)
- Middleware: `internal/middleware/tenant_context.go`
- Testing Guide: `docs/testing/MS7-TEST-SETUP-GUIDE.md`

**Future Considerations:**
- May need additional SECURITY DEFINER functions for other authentication scenarios
- Consider automated linting to enforce `BeginTxWithTenant()` usage
- Monitor performance impact of session variable setting in high-throughput scenarios

---

## Status History

- 2024-12-09: Patterns discovered through bug fixes (Bugs #1-#3)
- 2024-12-09: Implemented and tested (commit dcffc62)
- 2024-12-09: Documented as formal architectural decision (#010)
