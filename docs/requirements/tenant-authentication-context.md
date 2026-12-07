# Tenant Authentication & Context Requirements

**Document Type:** Requirements Specification  
**Milestone:** MS7 Phase 1 (Data Isolation)  
**Issue:** #096  
**Author:** ANSVK  
**Created:** 2024-12-08  
**Status:** Draft

---

## Executive Summary

This document defines how users authenticate within a tenant context and how tenant context propagates through the Clinic EMR application. The tenant context (tenant_id) must flow from initial login through every HTTP request, business logic operation, and database query to ensure complete data isolation.

**Key Requirements:**
- Users log in with tenant selection (tenant selector dropdown)
- Session stores tenant_id after successful authentication
- Middleware extracts tenant_id and injects into request context
- Database layer sets PostgreSQL session variable from context
- RLS policies automatically filter queries by tenant_id
- Fail-closed: Missing tenant context = request failure

**Integration Points:**
- **MS2 Authentication:** Extends existing login flow with tenant context
- **MS3 RBAC:** Roles remain tenant-scoped (users.tenant_id already exists in design)
- **MS6 Audit Logs:** All audit entries include tenant_id from context

---

## User Authentication Flow

### Current Single-Tenant Flow (MS2 Baseline)

```
1. User enters username + password
2. Application validates credentials
3. If valid: Create session, store user_id
4. Redirect to dashboard
5. All requests: Session contains user_id
```

### New Multi-Tenant Flow (MS7 Phase 1)

```
1. User enters username + password
2. Application validates credentials
3. If valid: Lookup user's tenant_id from users table
4. Create session, store user_id AND tenant_id
5. Redirect to dashboard
6. All requests: Session contains user_id + tenant_id
7. Middleware extracts tenant_id, injects into context
8. Database queries automatically filtered by tenant_id (RLS)
```

### Login Flow Requirements

**REQ-AUTH-1: Username/Password Login**

Standard login form:
```html
<form action="/login" method="POST">
  <input type="text" name="username" required>
  <input type="password" name="password" required>
  <button type="submit">Log In</button>
</form>
```

**No tenant selector needed** - Tenant is determined from user's account:
- User record has tenant_id (users.tenant_id)
- Authentication success → lookup tenant_id
- Store tenant_id in session alongside user_id

**REQ-AUTH-2: Tenant Association Validation**

After credential validation, verify tenant status:

```go
func (s *AuthService) Login(username, password string) (*Session, error) {
    // Validate credentials
    user, err := s.userRepo.FindByUsername(username)
    if err != nil {
        return nil, ErrInvalidCredentials
    }
    
    if !checkPassword(user.PasswordHash, password) {
        return nil, ErrInvalidCredentials
    }
    
    // Lookup tenant and validate status
    tenant, err := s.tenantRepo.FindByID(user.TenantID)
    if err != nil {
        return nil, ErrInvalidCredentials // Don't reveal tenant doesn't exist
    }
    
    // Check tenant status
    if tenant.Status != "active" {
        return nil, ErrTenantInactive // "Your clinic account is not active"
    }
    
    // Create session with both user_id and tenant_id
    session := &Session{
        UserID:   user.ID,
        TenantID: tenant.ID,
        Roles:    user.Roles, // MS3 RBAC roles
        ExpiresAt: time.Now().Add(8 * time.Hour),
    }
    
    return session, nil
}
```

**Tenant Status Handling:**
- **active:** Login succeeds normally
- **pending:** Login blocked, message: "Your clinic is being set up"
- **suspended:** Login blocked, message: "Your clinic account is suspended. Contact support."
- **deleted:** Login blocked, message: "Invalid credentials" (don't reveal deletion)

**REQ-AUTH-3: Tenant Identification (Future - MS8)**

**Phase 1:** Username uniqueness is global (no tenant prefix)
- User "john.doe" is globally unique
- Username collision between tenants not possible

**Phase 2 (MS8):** Optional tenant-specific usernames
- Tenant A can have "admin", Tenant B can have "admin"
- Requires tenant identification BEFORE username entry
- Options:
  - Subdomain routing: `tenanta.emr.com`, `tenantb.emr.com`
  - Tenant selector: Dropdown before username/password
  - Email-based: `user@clinic-a.com` → Tenant A
- **Deferred to MS8** (branding phase)

---

## Tenant Context Storage

### Session Structure

**REQ-SESSION-1: Session Contains Tenant ID**

Extend MS2 session structure to include tenant_id:

```go
type Session struct {
    ID        uuid.UUID
    UserID    uuid.UUID
    TenantID  uuid.UUID  // NEW: Tenant context
    Roles     []string   // MS3 RBAC roles
    CreatedAt time.Time
    ExpiresAt time.Time
    IPAddress string
    UserAgent string
}
```

**Storage:** Server-side session store (database or Redis)
- Session ID in HTTP-only cookie
- Session data stored server-side
- tenant_id never exposed to client

**REQ-SESSION-2: Tenant ID Immutability**

Once set in session, tenant_id SHALL NOT change:
- Cannot be modified via query parameter
- Cannot be modified via POST body
- Cannot be modified via cookie manipulation
- Requires logout + re-login to change tenant

**Security Rationale:**
- Prevents session hijacking to access different tenant
- Tenant context bound to authentication event
- Changes to session.TenantID trigger audit alert

**REQ-SESSION-3: Session Validation**

Every request SHALL validate session:

```go
func ValidateSession(sessionID uuid.UUID) (*Session, error) {
    session, err := sessionStore.Get(sessionID)
    if err != nil {
        return nil, ErrInvalidSession
    }
    
    // Check expiration
    if time.Now().After(session.ExpiresAt) {
        return nil, ErrSessionExpired
    }
    
    // Validate tenant still active
    tenant, err := tenantRepo.FindByID(session.TenantID)
    if err != nil || tenant.Status != "active" {
        return nil, ErrTenantInactive
    }
    
    return session, nil
}
```

---

## Tenant Context Propagation

### Propagation Architecture

**Layer Flow:**
```
HTTP Request
    ↓
Middleware (extract tenant_id from session)
    ↓
context.Context (inject tenant_id)
    ↓
HTTP Handler (read tenant_id from context)
    ↓
Service Layer (pass context through)
    ↓
Repository Layer (read tenant_id, set DB session var)
    ↓
Database Query (RLS policies filter by tenant_id)
```

### Middleware Layer

**REQ-PROP-1: Tenant Context Middleware**

Middleware SHALL extract tenant context and inject into request:

```go
func TenantContextMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Get session from cookie
        sessionID, err := getSessionID(r)
        if err != nil {
            http.Error(w, "Unauthorized", http.StatusUnauthorized)
            return
        }
        
        // Validate session
        session, err := validateSession(sessionID)
        if err != nil {
            http.Error(w, "Unauthorized", http.StatusUnauthorized)
            return
        }
        
        // Inject tenant_id into context
        ctx := context.WithValue(r.Context(), contextKeyTenantID, session.TenantID)
        ctx = context.WithValue(ctx, contextKeyUserID, session.UserID)
        
        // Continue request with enriched context
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

**Middleware Placement:**
- Applied to all authenticated routes
- Runs AFTER authentication middleware
- Runs BEFORE authorization (RBAC) middleware
- Runs BEFORE all business logic handlers

**Public Endpoints (No Tenant Context):**
- `/login` - No tenant context required (establishes it)
- `/health` - System health check
- `/public/*` - Public resources (if any)
- All other endpoints require tenant context

### Context Layer

**REQ-PROP-2: Go context.Context Pattern**

Use Go's context.Context to propagate tenant_id:

```go
// Context keys (unexported)
type contextKey string

const (
    contextKeyTenantID contextKey = "tenant_id"
    contextKeyUserID   contextKey = "user_id"
)

// Helper functions (exported)
func GetTenantID(ctx context.Context) (uuid.UUID, error) {
    tenantID, ok := ctx.Value(contextKeyTenantID).(uuid.UUID)
    if !ok {
        return uuid.Nil, errors.New("tenant context missing")
    }
    return tenantID, nil
}

func MustGetTenantID(ctx context.Context) uuid.UUID {
    tenantID, err := GetTenantID(ctx)
    if err != nil {
        panic("tenant context required but missing")
    }
    return tenantID
}
```

**Usage in Handlers:**
```go
func GetPatientHandler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    tenantID, err := GetTenantID(ctx)
    if err != nil {
        http.Error(w, "Forbidden", http.StatusForbidden)
        return
    }
    
    patientID := getPatientIDFromURL(r)
    patient, err := patientService.GetPatient(ctx, patientID)
    // ... tenant_id automatically applied via RLS
}
```

### Repository Layer

**REQ-PROP-3: Database Tenant Context**

Repository SHALL set PostgreSQL session variable before queries:

```go
func (r *PatientRepository) GetByID(ctx context.Context, id uuid.UUID) (*Patient, error) {
    // Extract tenant_id from context
    tenantID, err := GetTenantID(ctx)
    if err != nil {
        return nil, err
    }
    
    // Start transaction
    tx, err := r.db.BeginTx(ctx, nil)
    if err != nil {
        return nil, err
    }
    defer tx.Rollback()
    
    // Set PostgreSQL session variable
    _, err = tx.ExecContext(ctx, 
        "SET LOCAL app.current_tenant_id = $1", 
        tenantID.String(),
    )
    if err != nil {
        return nil, fmt.Errorf("failed to set tenant context: %w", err)
    }
    
    // Execute query (RLS automatically filters by tenant_id)
    var patient Patient
    err = tx.QueryRowContext(ctx,
        "SELECT id, tenant_id, mrn, name, dob FROM patients WHERE id = $1",
        id,
    ).Scan(&patient.ID, &patient.TenantID, &patient.MRN, &patient.Name, &patient.DOB)
    
    if err != nil {
        return nil, err
    }
    
    // Verify tenant_id matches (defense in depth)
    if patient.TenantID != tenantID {
        return nil, errors.New("tenant mismatch - should not happen with RLS")
    }
    
    tx.Commit()
    return &patient, nil
}
```

**REQ-PROP-4: Transaction-Scoped Tenant Context**

`SET LOCAL app.current_tenant_id` SHALL be set per transaction:
- `SET LOCAL` - Reverts at transaction end (security)
- Not `SET SESSION` - Would persist across transactions (security risk)
- Each transaction explicitly sets tenant context

---

## Context Validation Requirements

### Validation Points

**REQ-VAL-1: Middleware Validation**

Middleware SHALL validate tenant context before allowing request:
- Session contains tenant_id (not NULL)
- tenant_id references existing tenant
- Tenant status is 'active' (not pending, suspended, deleted)

**REQ-VAL-2: Handler Validation**

Handlers SHALL check tenant context available:
```go
tenantID, err := GetTenantID(ctx)
if err != nil {
    // Fail-closed: Missing tenant context is error
    http.Error(w, "Forbidden", http.StatusForbidden)
    return
}
```

**REQ-VAL-3: Repository Validation**

Repository SHALL verify tenant context before database query:
- tenant_id extracted from context successfully
- Database session variable set successfully
- Query result tenant_id matches request tenant_id (defense in depth)

### Fail-Closed Architecture

**REQ-VAL-4: Default Deny**

If tenant context is missing, invalid, or cannot be determined:
- **DO NOT** fall back to "default tenant"
- **DO NOT** process request without tenant isolation
- **DO NOT** allow query without tenant context

**Error Response:**
- Missing session → HTTP 401 Unauthorized
- Invalid/expired session → HTTP 401 Unauthorized
- Tenant suspended/deleted → HTTP 403 Forbidden
- Missing tenant in context → HTTP 500 Internal Server Error (bug)

---

## Error Handling

### Error Scenarios

**ERR-1: Missing Session Cookie**
- **Status:** 401 Unauthorized
- **Message:** "Authentication required"
- **Action:** Redirect to login page

**ERR-2: Invalid/Expired Session**
- **Status:** 401 Unauthorized
- **Message:** "Session expired. Please log in again."
- **Action:** Clear session cookie, redirect to login

**ERR-3: Tenant Suspended**
- **Status:** 403 Forbidden
- **Message:** "Your clinic account is suspended. Contact support at support@emr.com"
- **Action:** Log out user, display message

**ERR-4: Tenant Deleted**
- **Status:** 403 Forbidden
- **Message:** "Account no longer active"
- **Action:** Log out user (don't reveal deletion details)

**ERR-5: Tenant Context Missing (Application Bug)**
- **Status:** 500 Internal Server Error
- **Message:** "An internal error occurred"
- **Action:** Log error with stack trace, alert developers
- **Audit:** Log as potential security incident

**ERR-6: Failed to Set Database Tenant Context**
- **Status:** 500 Internal Server Error
- **Message:** "An internal error occurred"
- **Action:** Transaction rollback, log error
- **Audit:** Critical error - queries without tenant context

### Error Response Format

**JSON API Error Response:**
```json
{
  "error": {
    "code": "TENANT_INACTIVE",
    "message": "Your clinic account is suspended",
    "details": "Please contact support at support@emr.com"
  }
}
```

**HTML Error Page:**
- User-friendly error page
- No technical details exposed
- Contact information for support

---

## Super-Admin Role Requirements

### Phase 1 Decision: Tenant-Scoped Admin Only

**REQ-ADMIN-1: No Cross-Tenant Super-Admin in Phase 1**

**Decision:** All admins are tenant-scoped:
- Admin role exists within tenant (MS3 RBAC)
- Admin can access all data within their tenant
- Admin CANNOT access other tenants' data
- No "global super-admin" role in Phase 1

**Rationale:**
- Simpler security model
- Clearer audit trail
- Reduces attack surface
- Easier to reason about permissions

**Future (MS8+):** Global Support Role
- For customer support / debugging
- Requires explicit break-glass activation (MS6)
- All cross-tenant access audited
- Time-limited sessions
- Out of scope for Phase 1

### Admin Capabilities (Within Tenant)

**Tenant Admin can:**
- Create/edit/deactivate users in their tenant
- Assign roles to users in their tenant
- View all patients in their tenant
- View audit logs for their tenant
- Configure tenant settings (future - MS8)

**Tenant Admin cannot:**
- Create/delete tenants (system-level operation)
- Access other tenants' data
- Change their own tenant_id
- Bypass RLS policies

---

## Development Mode Requirements

### Local Development

**REQ-DEV-1: Default Tenant for Development**

Development environment SHALL have default tenant:

```go
const DefaultTenantID = "00000000-0000-0000-0000-000000000000"
```

**Migration:** Create default tenant in first migration
```sql
INSERT INTO tenants (id, name, status, created_at, updated_at)
VALUES (
  '00000000-0000-0000-0000-000000000000',
  'Development Clinic',
  'active',
  NOW(),
  NOW()
);
```

**REQ-DEV-2: Seed Data Uses Default Tenant**

Development seed data (patients, users, visits) SHALL use default tenant:
- All seed users have tenant_id = DefaultTenantID
- All seed patients have tenant_id = DefaultTenantID
- Allows local development without multi-tenant complexity

**REQ-DEV-3: Multi-Tenant Testing in Development**

Developers CAN create additional test tenants:
```sql
-- Create test tenant
INSERT INTO tenants (id, name, status)
VALUES (
  gen_random_uuid(),
  'Test Clinic A',
  'active'
);

-- Create test user for that tenant
INSERT INTO users (id, tenant_id, username, ...)
VALUES (...);
```

**Testing Tool:** Script to create tenant + admin user for testing

---

## Integration with Existing Systems

### MS2 Authentication Integration

**Changes to MS2:**
1. ✅ Login flow already validates credentials
2. ⭐ ADD: Lookup user's tenant_id after validation
3. ⭐ ADD: Validate tenant status before session creation
4. ⭐ CHANGE: Store tenant_id in session alongside user_id
5. ✅ Session validation already exists
6. ⭐ ADD: Validate tenant status on each request

**Minimal Changes:**
- MS2 authentication flow largely unchanged
- Add tenant_id to session structure
- Add tenant status check

### MS3 RBAC Integration

**Current MS3 State:**
- users table has tenant_id column (single-tenant, all same value)
- user_roles table links users to roles
- Roles are global definitions (Admin, Doctor, Nurse, etc.)
- Permissions are global definitions (read_patient, write_visit, etc.)

**Changes to MS3:**
1. ✅ users.tenant_id already exists (needs to be properly set)
2. ⭐ ADD: tenant_id to user_roles table (role assignments are tenant-scoped)
3. ✅ Role checks already use user_id
4. ⭐ ADD: Verify role assignments match user's tenant
5. ⭐ ADD: Prevent cross-tenant role assignments

**Permission Check:**
```go
func (r *RBACService) HasPermission(ctx context.Context, userID uuid.UUID, permission string) (bool, error) {
    // Extract tenant context
    tenantID, err := GetTenantID(ctx)
    if err != nil {
        return false, err
    }
    
    // Get user's roles (automatically filtered by tenant via RLS)
    roles, err := r.getUserRoles(ctx, userID)
    if err != nil {
        return false, err
    }
    
    // Check if any role grants permission
    for _, role := range roles {
        if roleHasPermission(role, permission) {
            return true, nil
        }
    }
    
    return false, nil
}
```

**Key Point:** RLS policies on user_roles table automatically filter by tenant_id, so RBAC naturally becomes tenant-scoped

### MS6 Audit Log Integration

**Changes to MS6:**
1. ✅ audit_logs table needs tenant_id column ⭐ ADD in MS7
2. ⭐ CHANGE: All audit log entries include tenant_id from context
3. ⭐ CHANGE: Audit log queries filtered by tenant (via RLS)
4. ✅ Audit log UI already exists
5. ⭐ ADD: Tenant filter in audit log UI (show only current tenant's logs)

**Audit Entry Creation:**
```go
func (a *AuditService) Log(ctx context.Context, action string, resource string, details map[string]interface{}) error {
    tenantID, err := GetTenantID(ctx)
    if err != nil {
        // Cannot audit without tenant context - critical error
        return fmt.Errorf("audit failed: no tenant context")
    }
    
    userID, _ := GetUserID(ctx)
    
    entry := &AuditLogEntry{
        ID:           uuid.New(),
        TenantID:     tenantID,
        UserID:       userID,
        Action:       action,
        ResourceType: resource,
        Details:      details,
        Timestamp:    time.Now(),
        IPAddress:    getIPAddress(ctx),
        UserAgent:    getUserAgent(ctx),
    }
    
    return a.repo.Create(ctx, entry)
}
```

---

## Security Considerations

### Tenant Context Security

**SEC-1: Session Security**
- HTTP-only cookies (prevent XSS)
- Secure flag (HTTPS only)
- SameSite=Strict (prevent CSRF)
- Server-side session storage (tenant_id never in cookie)

**SEC-2: Context Immutability**
- context.Context is immutable
- Cannot modify tenant_id once set
- Must create new context to change tenant (not done in application)

**SEC-3: Defense in Depth**
- RLS policies: Primary defense (database level)
- Application checks: Secondary defense (business logic level)
- Explicit validation: Verify query results match tenant

**SEC-4: Audit All Tenant Context Events**
- Login (tenant context established)
- Tenant validation failure
- Missing tenant context (potential bug/attack)
- Database tenant context set failure

---

## API Examples

### Login API

**Request:**
```http
POST /api/auth/login HTTP/1.1
Content-Type: application/json

{
  "username": "dr.smith",
  "password": "SecurePassword123!"
}
```

**Response (Success):**
```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Strict

{
  "user": {
    "id": "uuid-user",
    "username": "dr.smith",
    "tenant": {
      "id": "uuid-tenant",
      "name": "City Health Clinic"
    },
    "roles": ["doctor"]
  }
}
```

**Response (Tenant Suspended):**
```http
HTTP/1.1 403 Forbidden

{
  "error": {
    "code": "TENANT_INACTIVE",
    "message": "Your clinic account is suspended",
    "details": "Please contact support"
  }
}
```

### Authenticated Request

**Request:**
```http
GET /api/patients/uuid-patient-123 HTTP/1.1
Cookie: session_id=abc123
```

**Processing:**
1. Middleware extracts session_id from cookie
2. Validates session, gets tenant_id
3. Injects tenant_id into request context
4. Handler processes request
5. Repository sets `app.current_tenant_id` in database
6. RLS policy filters query to current tenant only
7. If patient belongs to different tenant → 404 Not Found

---

## Related Documents

**Previous Requirements:**
- Multi-Tenant Architecture Overview (`docs/requirements/multi-tenant-overview.md`)
- Tenant Data Model Requirements (`docs/requirements/tenant-data-model.md`)
- Data Isolation & Security Requirements (`docs/requirements/data-isolation-security.md`)

**Existing Systems:**
- MS2 Authentication (`internal/auth/`)
- MS3 RBAC (`internal/rbac/`)
- MS6 Audit Logs (`internal/audit/`)

**Design Documents (Future - Phase 3):**
- Tenant Context Middleware Design (Issue #102)
- Tenant-Scoped Authentication Implementation (Issue #104)

---

## Approval

**Requirements Status:** Draft  
**Review Date:** (pending)  
**Approved By:** (pending)  
**Approval Date:** (pending)

---

**Document Version:** 1.0  
**Last Updated:** 2024-12-08
