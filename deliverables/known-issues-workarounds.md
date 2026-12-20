# MS10 Known Issues and Workarounds

**Issue:** #190  
**Date:** 2026-12-20  
**Status:** Complete  
**Last Updated:** 2026-12-20

---

## Purpose

This document provides quick reference for all known issues identified during MS10 Deep Testing & Quality Assurance, along with workarounds, mitigation strategies, and resolution status.

---

## Critical Issues (Production Blockers)

### C-001: Multiple main() Functions in Root Package

**Status:** 🔴 OPEN - Must fix before MS9  
**Category:** Build Failure  
**Discovered:** 2026-12-20 (Issue #185 - Import Analysis)  
**Affects:** Build system, CI/CD

**Problem:**
Three utility scripts in root directory all declare `package main` with `func main()`, preventing compilation.

**Files:**
- `/assign_role.go`
- `/create_test_user.go`
- `/test_get_role.go`

**Impact:**
- `go build ./...` fails
- CI/CD pipelines cannot build full project
- Root package cannot be used

**Error Message:**
```
.\create_test_user.go:18:6: main redeclared in this block
.\test_get_role.go:16:6: main redeclared in this block
```

**Workaround:**
Build only specific packages, avoiding root:
```bash
go build ./cmd/emr
go build ./internal/...
```

**Permanent Fix (Recommended):**
Move utility scripts to separate cmd/ subdirectories:
```
D:\Native\cmd\create-test-user\main.go
D:\Native\cmd\assign-role\main.go
D:\Native\cmd\test-get-role\main.go
```

**Alternative Fix:**
Add build tags to exclude from normal builds:
```go
//go:build ignore
// +build ignore

package main
```

**Estimated Effort:** 30 minutes  
**Priority:** P0 - Fix immediately  
**Assignee:** [TBD]  
**Target Date:** Before MS9 deployment

---

### C-002: Login Rate Limiting Too Aggressive

**Status:** 🔴 OPEN - Must fix before production  
**Category:** UX/Security Configuration  
**Discovered:** 2026-12-20 (Issue #182 - Authentication Testing)  
**Affects:** All users, authentication flow

**Problem:**
Rate limiting triggers on FIRST failed login attempt, locking out users after a single typo.

**Expected Behavior:**
- Allow 3-5 failed attempts before throttling
- Industry standard: 5 attempts in 15-minute window

**Actual Behavior:**
- HTTP 429 "Too Many Requests" on first failure
- No retry window

**Impact:**
- Poor user experience
- Support burden from lockout complaints
- Potential accessibility issues
- May frustrate legitimate users

**Error Message:**
```http
HTTP/1.1 429 Too Many Requests
Too Many Requests
```

**Workaround:**
**For Testing:**
- Wait 1-2 minutes between failed login attempts
- Use correct credentials on first try
- Clear browser cookies to reset rate limit

**For Users (Temporary):**
- Document password carefully before attempting login
- Contact support if locked out (manual unlock required)

**Permanent Fix (Required):**
Adjust rate limiting threshold in authentication middleware:

**Location:** Likely in `internal/auth/` or `internal/middleware/`

**Change:**
```go
// Current (assumed):
rateLimiter := NewRateLimiter(RateLimiterConfig{
    MaxAttempts: 1,  // ← TOO AGGRESSIVE
    Window: 15 * time.Minute,
})

// Recommended:
rateLimiter := NewRateLimiter(RateLimiterConfig{
    MaxAttempts: 5,  // ← Industry standard
    Window: 15 * time.Minute,
})
```

**Testing After Fix:**
1. Navigate to http://localhost:8080/login
2. Enter valid username with INCORRECT password
3. Submit 4 times - should NOT throttle
4. Submit 5th time - should still work
5. Submit 6th time - should throttle (HTTP 429)

**Estimated Effort:** 15 minutes  
**Priority:** P0 - Fix before production launch  
**Assignee:** [TBD]  
**Target Date:** Before MS9 deployment

---

## Medium Priority Issues

### M-001: Missing Import in circuit_breaker_test.go

**Status:** 🟡 OPEN - Fix before next test run  
**Category:** Test Code  
**Discovered:** 2026-12-20 (Issue #185 - Import Analysis)  
**Affects:** Health check tests

**Problem:**
Test file references `gobreaker.Counts` without importing the package.

**Location:** `/internal/health/circuit_breaker_test.go` (lines 117, 159)

**Impact:**
- Test compilation fails
- Circuit breaker functionality not tested
- CI/CD test pipeline broken for health package

**Error Message:**
```
internal\health\circuit_breaker_test.go:117:28: undefined: gobreaker
internal\health\circuit_breaker_test.go:159:28: undefined: gobreaker
```

**Workaround:**
Skip health package tests:
```bash
go test $(go list ./... | grep -v '/internal/health')
```

**Permanent Fix:**
Add missing import:
```go
// File: internal/health/circuit_breaker_test.go
import (
    "testing"
    "time"
    "github.com/sony/gobreaker"  // ← ADD THIS
    "github.com/stretchr/testify/assert"
)
```

**Verification:**
```bash
go test ./internal/health
# Should pass without errors
```

**Estimated Effort:** 5 minutes  
**Priority:** P1 - Fix before next test run  
**Assignee:** [TBD]  
**Target Date:** Next sprint

---

### M-002: Migration Missing Rollback Section

**Status:** 🟡 OPEN - Verify source control  
**Category:** Database Migration  
**Discovered:** 2026-12-20 (Issue #179 - Visit Management Setup)  
**Affects:** Migration rollback capability

**Problem:**
Migration `00007_add_mfa.sql` missing `-- +goose Down` section for rollback.

**Location:** `/internal/database/migrations/00007_add_mfa.sql`

**Impact:**
- Cannot rollback MFA feature if needed
- Deployment rollback procedures incomplete
- Database migration consistency issues

**Current State:**
```sql
-- +goose Up
CREATE TABLE totp_secrets (...);
CREATE FUNCTION get_user_mfa_status(uuid) ...;

-- Missing: -- +goose Down section
```

**Workaround:**
**If rollback needed:**
Manual SQL to drop MFA tables/functions:
```sql
DROP TABLE IF EXISTS totp_secrets;
DROP FUNCTION IF EXISTS get_user_mfa_status(uuid);
-- (Additional cleanup as needed)
```

**Permanent Fix:**
Add rollback section to migration file:
```sql
-- +goose Down
DROP TABLE IF EXISTS totp_secrets;
DROP FUNCTION IF EXISTS get_user_mfa_status(uuid);
-- Add any other cleanup needed
```

**Note:** Agent 12 (Visit Management testing) applied a fix during environment setup. Verify this fix is committed to source control.

**Verification:**
```bash
# Check if rollback section exists
grep -A 5 "goose Down" internal/database/migrations/00007_add_mfa.sql
```

**Estimated Effort:** 15 minutes  
**Priority:** P1 - Fix before next migration  
**Assignee:** [TBD]  
**Target Date:** Next sprint

---

### M-003: RLS Policy Blocking Application Startup

**Status:** 🟡 OPEN - Architectural decision needed  
**Category:** Database Configuration  
**Discovered:** 2026-12-20 (Issue #179 - Visit Management Setup)  
**Affects:** Server startup, development environment

**Problem:**
Row-Level Security (RLS) on `clinic_settings` table blocks queries during application initialization before tenant context is established.

**Impact:**
- Server fails to start: "sql: no rows in result set"
- Development and testing blocked
- Cannot initialize application cleanly

**Root Cause:**
Application queries `clinic_settings` during startup before `app.current_tenant_id` session variable is set, causing RLS to block the query.

**Workaround (Current):**
Disable RLS on clinic_settings table:
```sql
ALTER TABLE clinic_settings DISABLE ROW LEVEL SECURITY;
```

**Security Impact:** ⚠️ This workaround bypasses tenant isolation for settings table. Use only in development/testing.

**Permanent Fix Options:**

**Option 1: SECURITY DEFINER Function (Recommended)**
Create function that bypasses RLS for initialization:
```sql
CREATE OR REPLACE FUNCTION get_clinic_settings()
RETURNS TABLE (key TEXT, value TEXT)
LANGUAGE plpgsql
SECURITY DEFINER
AS $$
BEGIN
    RETURN QUERY SELECT key, value FROM clinic_settings;
END;
$$;
```

Update application to use function during startup.

**Option 2: Restructure Startup Sequence**
Establish tenant context before querying settings:
1. Load minimal configuration without database
2. Set `app.current_tenant_id` session variable
3. Then query settings with RLS active

**Option 3: Global Settings Table**
Mark `clinic_settings` as non-tenant-specific (global configuration):
```sql
-- Remove tenant_id from clinic_settings
-- Or create separate global_settings table
```

**Recommendation:** Option 1 (SECURITY DEFINER) maintains RLS security while enabling clean startup.

**Estimated Effort:** 2-4 hours (design + implementation + testing)  
**Priority:** P1 - Architectural decision + implementation  
**Assignee:** [TBD]  
**Target Date:** Before production deployment

---

## Low Priority Issues

### m-001: Unused Variable in checks_test.go

**Status:** 🟢 OPEN - Fix when convenient  
**Category:** Code Quality  
**Discovered:** 2026-12-20 (Issue #185 - Import Analysis)  
**Affects:** Test code quality

**Problem:**
Variable `countingChecker` declared but never used.

**Location:** `/internal/health/checks_test.go:106`

**Impact:**
- Code quality issue
- Compilation warning
- Minor technical debt

**Error Message:**
```
internal\health\checks_test.go:106:2: declared and not used: countingChecker
```

**Workaround:**
Ignore warning (does not block functionality)

**Permanent Fix:**
Remove unused variable or add usage in test:
```go
// Either remove:
// countingChecker := ...

// Or use it:
countingChecker := ...
result := countingChecker.Check()
```

**Estimated Effort:** 5 minutes  
**Priority:** P3 - Clean up during refactoring  
**Assignee:** [TBD]  
**Target Date:** Next code quality sprint

---

### m-002: Invalid Assignment in checks_test.go

**Status:** 🟢 OPEN - Fix when convenient  
**Category:** Code Quality  
**Discovered:** 2026-12-20 (Issue #185 - Import Analysis)  
**Affects:** Test code

**Problem:**
Attempting to assign to `checker.Check` which is a method, not an assignable field.

**Location:** `/internal/health/checks_test.go:111`

**Impact:**
- Test code error
- Test may not compile/run as intended
- Minor functionality gap in test coverage

**Error Message:**
```
internal\health\checks_test.go:111:2: cannot assign to checker.Check
```

**Workaround:**
Skip or comment out problematic test

**Permanent Fix:**
Refactor test to use proper mocking:
```go
// Instead of:
checker.Check = func() error { return nil }

// Use interface or wrapper:
type mockChecker struct {
    checkFunc func() error
}

func (m *mockChecker) Check() error {
    return m.checkFunc()
}
```

**Estimated Effort:** 15 minutes  
**Priority:** P3 - Fix during test refactoring  
**Assignee:** [TBD]  
**Target Date:** Next testing sprint

---

## Configuration Issues (Not Bugs)

### CONF-001: Secure Cookie Flag Not Enabled

**Status:** 🔵 BY DESIGN - Enable in production  
**Category:** Configuration  
**Discovered:** 2026-12-20 (Issue #182 - Authentication Testing)  
**Affects:** Cookie security in production

**Current State:**
Secure flag not set on session cookies (intentional for HTTP development)

**Impact:**
- Cookies transmitted over HTTP (development OK)
- Production HTTPS deployment will need flag enabled

**Configuration:**
Environment variable: `SECURE_COOKIES=false` (current)

**Production Requirement:**
Set `SECURE_COOKIES=true` when deploying to HTTPS environment

**No Action Required:** This is correct for development. Document in deployment guide.

---

### CONF-002: PostgreSQL Non-Default Port

**Status:** 🔵 BY DESIGN - Testing configuration  
**Category:** Configuration  
**Discovered:** 2026-12-20 (Testing Setup)  
**Affects:** Test environment only

**Current State:**
PostgreSQL running on port 54329 (non-default) for testing

**Standard Port:** 5432

**Impact:**
- Test environment uses different port
- DATABASE_URL must specify port explicitly

**No Action Required:** This is intentional for testing isolation. Production should use standard port or configured port.

---

## Issue Tracking Summary

| Priority | Open | In Progress | Resolved | Total |
|----------|------|-------------|----------|-------|
| Critical (P0) | 2 | 0 | 0 | 2 |
| High (P1) | 3 | 0 | 0 | 3 |
| Medium (P2) | 0 | 0 | 0 | 0 |
| Low (P3) | 2 | 0 | 0 | 2 |
| **Total** | **7** | **0** | **0** | **7** |

---

## Resolution Workflow

### For Critical Issues (C-001, C-002)
1. **Assignment:** Assign to developer immediately
2. **Implementation:** Fix code according to recommendations
3. **Testing:** Verify fix resolves issue
4. **Code Review:** Review changes before merge
5. **Deployment:** Deploy to staging first
6. **Validation:** Re-run affected tests
7. **Closure:** Mark as resolved with commit reference

### For Medium Issues (M-001, M-002, M-003)
1. **Prioritization:** Schedule in current/next sprint
2. **Analysis:** Review options and select approach (M-003)
3. **Implementation:** Apply fix
4. **Testing:** Verify resolution
5. **Documentation:** Update relevant docs
6. **Closure:** Mark as resolved

### For Low Issues (m-001, m-002)
1. **Backlog:** Add to technical debt backlog
2. **Batching:** Group with similar cleanup tasks
3. **Implementation:** Fix during code quality sprint
4. **Closure:** Mark as resolved

---

## Deployment Readiness Checklist

Before MS9 deployment, verify:

- [ ] **C-001 Fixed:** `go build ./...` succeeds
- [ ] **C-002 Fixed:** Rate limiting allows 5 attempts
- [ ] **M-001 Fixed:** Health tests pass
- [ ] **M-002 Verified:** Migration rollback section present
- [ ] **M-003 Resolved:** Server starts without RLS workaround
- [ ] **CONF-001:** `SECURE_COOKIES=true` set in production
- [ ] **All Tests Pass:** Re-run test suite after fixes

---

## Support Contacts

**For Issue Resolution:**
- Development Team: [Contact Info]
- Database Team: [Contact Info]
- DevOps Team: [Contact Info]

**For Testing Questions:**
- QA Lead: [Contact Info]
- Test Environment: [Contact Info]

---

## Document History

| Date | Version | Changes | Author |
|------|---------|---------|--------|
| 2026-12-20 | 1.0 | Initial document with 7 known issues | MS10 Testing Team |

---

**Last Updated:** 2026-12-20  
**Next Review:** After Critical issues resolved  
**Maintained By:** MS10 Testing Team
