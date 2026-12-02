# Issue #019: Implement RBAC Infrastructure

**Milestone:** Milestone 3 - RBAC Staff Roles  
**Phase:** SDLC Phase 4 - Implementation  
**Status:** 🟡 In Progress  
**Owner:** Claude Code  
**Created:** 2026-11-26  
**Started:** 2026-11-26  
**Completed:** TBD  
**Duration:** 3 days

---

## Objective

Implement the RBAC infrastructure designed in Issue #018, including database migration, permission checking service, audit logging service, and RBAC middleware integration with existing routes.

---

## Scope

**In Scope:**
- Run database migration 00004_add_rbac.sql
- Implement PermissionService with in-memory caching (5-min TTL)
- Implement AuditService with async logging (batched writes)
- Implement RBAC middleware for route protection
- Integrate RBAC middleware with patient endpoints
- Update patient_revisions.actor to use user UUID
- Write unit tests (80%+ coverage target)
- Write integration tests (permission checks, audit logging)
- Performance benchmarks (<50ms permission check)

**Out of Scope:**
- UI for role assignment (Phase 3)
- Testing all 7 roles (Issue #020: Admin role only)
- Other resource types beyond Patient (future milestones)
- Break-glass emergency access (Milestone 4)

---

## Acceptance Criteria

- [ ] Migration 00004 applied successfully to database
- [ ] PermissionService implemented with caching
- [ ] AuditService implemented with async logging
- [ ] RBAC middleware implemented and integrated
- [ ] Patient endpoints protected with permission checks
- [ ] All permission checks logged to audit_log
- [ ] Unit tests written (80%+ coverage)
- [ ] Integration tests pass
- [ ] Performance benchmarks meet targets (<50ms)
- [ ] No regression in existing functionality

---

## Context

**Design (Issue #018):**
- Database schema: roles, permissions, user_roles, audit_log
- RBAC middleware architecture defined
- Permission service interface designed
- Audit logging system designed

**Existing Code (Milestone 2):**
- Authentication system: `internal/auth/`
- Authentication middleware: `internal/auth/middleware.go`
- Session management working
- User repository: `internal/auth/postgres/user_repository.go`

---

## Implementation Tasks

### Task 1: Run Database Migration ✅ (Day 1 - 1 hour)

**Steps:**
1. Run migration 00004_add_rbac.sql using goose or psql
2. Verify tables created: roles, permissions, user_roles, audit_log
3. Verify seed data: 7 roles, 175 permissions
4. Verify existing users assigned to Admin role

**Command:**
```bash
goose -dir internal/database/migrations postgres "user=postgres dbname=clinic_emr sslmode=disable" up
```

**Verification:**
```sql
-- Check roles
SELECT * FROM roles ORDER BY name;

-- Check permissions count
SELECT r.name, COUNT(*) as permission_count
FROM permissions p
JOIN roles r ON p.role_id = r.id
GROUP BY r.name;

-- Check user_roles (all existing users should be Admin)
SELECT u.username, r.name
FROM user_roles ur
JOIN users u ON ur.user_id = u.id
JOIN roles r ON ur.role_id = r.id;
```

---

### Task 2: Implement Permission Service (Day 1 - 4 hours)

**Files to Create:**
- `internal/rbac/service.go` - PermissionService interface and implementation
- `internal/rbac/postgres/permission_repository.go` - Database queries
- `internal/rbac/cache.go` - In-memory permission cache

**Service Interface:**
```go
type PermissionService interface {
    CheckPermission(ctx context.Context, userID uuid.UUID, resourceType string, operation string) (bool, error)
    GetUserRole(ctx context.Context, userID uuid.UUID) (string, error)
    HasPermission(ctx context.Context, roleName string, resourceType string, operation string) (bool, error)
    InvalidateCache()
}
```

**Key Features:**
- In-memory cache with 5-minute TTL
- Thread-safe using sync.RWMutex
- Cache key: `{userID}:{resourceType}:{operation}`
- Fail-secure: deny if error or permission not found

---

### Task 3: Implement Audit Service (Day 1 - 3 hours)

**Files to Create:**
- `internal/rbac/audit.go` - AuditService interface and implementation
- `internal/rbac/postgres/audit_repository.go` - Database inserts

**Service Interface:**
```go
type AuditService interface {
    LogAccess(ctx context.Context, entry AuditLogEntry) error
    LogRoleAssignment(ctx context.Context, adminID, userID uuid.UUID, roleName, ipAddr, sessionID string) error
    GetAuditLogs(ctx context.Context, filters AuditLogFilters, limit, offset int) ([]AuditLogEntry, error)
    Shutdown() // Flush remaining logs
}
```

**Key Features:**
- Async logging using buffered channel (1000 entries)
- Background goroutine batches writes (100 entries or 1 second)
- Graceful shutdown with flush
- Non-blocking writes (<1ms to channel)

---

### Task 4: Implement RBAC Middleware (Day 2 - 4 hours)

**Files to Create:**
- `internal/rbac/middleware.go` - RBAC middleware implementation

**Middleware Function:**
```go
func RequirePermission(permService PermissionService, auditService AuditService, resource, operation string) func(http.Handler) http.Handler
```

**Middleware Flow:**
1. Extract user from context (set by auth middleware)
2. Check permission using PermissionService
3. Log access attempt to audit_log
4. If denied: return 403 Forbidden
5. If granted: call next handler

---

### Task 5: Integrate with Patient Routes (Day 2 - 2 hours)

**Files to Modify:**
- `internal/web/web.go` - Wrap patient routes with RBAC middleware

**Example Integration:**
```go
// Before (Milestone 2):
router.HandleFunc("/patients", authMiddleware(createPatientHandler)).Methods("POST")

// After (Milestone 3):
router.HandleFunc("/patients", 
    authMiddleware(
        rbacMiddleware("Patient", "create")(
            createPatientHandler
        )
    )
).Methods("POST")
```

**Routes to Protect:**
- GET /patients (read)
- POST /patients (create)
- GET /patients/:id (read)
- PUT /patients/:id (update)
- GET /patients/:id/revisions (read)

---

### Task 6: Update patient_revisions.actor (Day 2 - 2 hours)

**Files to Modify:**
- `internal/patient/postgres/repository.go` - Update actor field

**Change:**
```go
// Before:
actor := "system"

// After:
user := auth.GetUserFromContext(ctx)
actor := user.ID.String() // Use actual user UUID
```

---

### Task 7: Write Unit Tests (Day 3 - 4 hours)

**Files to Create:**
- `internal/rbac/service_test.go` - PermissionService tests
- `internal/rbac/audit_test.go` - AuditService tests
- `internal/rbac/middleware_test.go` - Middleware tests
- `internal/rbac/cache_test.go` - Cache tests

**Test Coverage Target:** 80%+

**Key Tests:**
- Permission granted returns true
- Permission denied returns false
- Cache hit vs cache miss
- Cache expiration
- Async audit logging doesn't block
- Batch writing
- Middleware allows granted request
- Middleware blocks denied request

---

### Task 8: Write Integration Tests (Day 3 - 3 hours)

**Files to Create:**
- `internal/rbac/integration_test.go` - End-to-end RBAC tests

**Test Scenarios:**
- Admin can create/read/update patients
- Non-admin user blocked from patient operations (once we have other roles)
- Audit log entries created for all access attempts
- Permission cache works correctly
- Middleware integration with real HTTP requests

---

### Task 9: Performance Benchmarks (Day 3 - 1 hour)

**Files to Create:**
- `internal/rbac/benchmark_test.go` - Performance benchmarks

**Benchmarks:**
- Permission check (cached): <1ms
- Permission check (uncached): <20ms
- Audit log write: <1ms (async)
- Full middleware flow: <50ms

**Command:**
```bash
go test -bench=. -benchmem ./internal/rbac/...
```

---

## Dependencies

**Completed:**
- ✅ Issue #015: RBAC overview requirements
- ✅ Issue #016: Role definitions
- ✅ Issue #017: Permission matrix and RBAC policy
- ✅ Issue #018: Technical design

**Next Phase:**
- 🔴 Issue #020: Admin Role Testing (depends on this issue)

---

## Deliverables

- [ ] `internal/rbac/service.go` - PermissionService
- [ ] `internal/rbac/audit.go` - AuditService
- [ ] `internal/rbac/middleware.go` - RBAC middleware
- [ ] `internal/rbac/cache.go` - Permission cache
- [ ] `internal/rbac/models.go` - RBAC data models
- [ ] `internal/rbac/postgres/permission_repository.go` - Permission queries
- [ ] `internal/rbac/postgres/audit_repository.go` - Audit log inserts
- [ ] Unit tests (80%+ coverage)
- [ ] Integration tests
- [ ] Performance benchmarks
- [ ] Updated patient endpoints with RBAC protection

---

## Implementation Checklist

**Day 1: Database & Core Services**
- [ ] Run migration 00004_add_rbac.sql
- [ ] Verify migration (tables, seed data, existing users)
- [ ] Create `internal/rbac/` package structure
- [ ] Implement PermissionService with caching
- [ ] Implement AuditService with async logging
- [ ] Write unit tests for services

**Day 2: Middleware & Integration**
- [ ] Implement RBAC middleware
- [ ] Integrate middleware with patient routes
- [ ] Update patient_revisions.actor to use user UUID
- [ ] Write middleware unit tests
- [ ] Manual testing of protected routes

**Day 3: Testing & Verification**
- [ ] Write integration tests
- [ ] Run performance benchmarks
- [ ] Verify no regression in existing functionality
- [ ] Code review and cleanup
- [ ] Update documentation

---

## Notes

### Design Decisions

**Decision 1: Middleware Wrapper Pattern**
Use wrapper function that returns middleware: `RequirePermission(resource, operation) func(http.Handler) http.Handler`

**Rationale:** Allows parameterization of resource/operation while maintaining clean middleware chain.

**Decision 2: Context for User Info**
User info passed via context (set by auth middleware, read by RBAC middleware)

**Rationale:** Standard Go pattern, thread-safe, works with existing auth middleware.

**Decision 3: Async Audit Logging**
Audit logs written asynchronously to buffered channel, flushed in background

**Rationale:** Prevents audit logging from blocking request processing. Critical for performance.

### Testing Strategy

**Unit Tests (80%+ coverage):**
- Test each function in isolation
- Mock database calls
- Test cache behavior
- Test error conditions

**Integration Tests:**
- Real database (test database)
- Full middleware chain
- Real HTTP requests
- Verify audit log entries

**Benchmarks:**
- Measure permission check latency
- Measure audit log throughput
- Ensure <50ms total middleware overhead

---

## Status History

- 2026-11-26 19:30: Created (🔴 To Do)
- 2026-11-26 19:45: Started (🟡 In Progress)
