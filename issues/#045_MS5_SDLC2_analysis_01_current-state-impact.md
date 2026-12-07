# Issue #045: MS5 Phase 2 - Current State Analysis & Impact Assessment

**Milestone:** MS5 - Visit/Encounter Module  
**Phase:** SDLC Phase 2 - Analysis  
**Created:** 2026-12-06  
**Status:** ✅ Complete  
**Owner:** ANSVK (PM), Claude Code (Developer)

---

## Objective

Analyze the current system architecture (MS1-MS4) to understand existing patterns, identify integration points, and assess the impact of adding the Visit/Encounter module. This analysis ensures the Visit module follows established patterns and integrates seamlessly with existing code.

---

## Current System Architecture (MS1-MS4)

### Package Structure

```
internal/
├── patient/              # Domain package (MS1)
│   ├── patient.go        # Domain model + Service layer
│   ├── patient_test.go   # Unit tests
│   └── postgres/
│       └── repository.go # PostgreSQL implementation
├── auth/                 # Authentication (MS2)
│   └── [auth files]
├── rbac/                 # Role-based access control (MS3)
│   ├── models.go         # Domain models + constants
│   ├── service.go        # Permission checking service
│   ├── middleware.go     # HTTP middleware
│   ├── audit.go          # Audit logging service
│   └── postgres/
│       ├── permission_repository.go
│       └── audit_repository.go
├── fhir/                 # FHIR export (MS1)
│   └── r4/
│       └── patient.go    # Patient → FHIR R4 converter
└── web/                  # HTTP handlers (MS1)
    ├── web.go            # Patient handlers
    ├── admin.go          # Admin handlers
    └── metrics.go        # Metrics endpoint
```

**Pattern Observations:**
- Domain packages self-contained (patient, auth, rbac)
- Repository pattern for persistence (postgres subfolder)
- Service layer in domain package (not separate)
- FHIR export in separate package
- Web layer depends on all services

---

## Domain Layer Patterns (Patient Module)

### Domain Model Structure

**File:** `internal/patient/patient.go`

```go
// Domain Model
type Patient struct {
    ID        string
    MRN       string
    Name      string
    BirthDate string
    Gender    string
    Phone     string
    Email     string
    Address   string
    Active    bool
    Version   int64      // Optimistic locking
    CreatedAt time.Time
    UpdatedAt time.Time
}

// Input struct (no ID/version/timestamps)
type Input struct {
    Name      string
    BirthDate string
    Gender    string
    Phone     string
    Email     string
    Address   string
    Active    bool
}

// Query struct for search/filter
type Query struct {
    Search          string
    IncludeInactive bool
    Page            int
}

// Pagination result
type Page struct {
    Patients []Patient
    Total    int
    Number   int
}

// Field-specific validation errors
type ValidationError map[string]string
```

**Key Patterns:**
- Separate Input struct (user input) from domain model
- Query struct for search parameters
- Page struct for paginated results
- ValidationError as map[field]message
- Domain errors (ErrNotFound, ErrChanged)
- PageSize constant (25)

### Service Layer Structure

```go
type Service struct{ repo Repository }

// Repository interface (defined in domain package)
type Repository interface {
    Create(context.Context, Patient) (Patient, error)
    Update(context.Context, Patient, int64) (Patient, error)
    Get(context.Context, string) (Patient, error)
    List(context.Context, Query) (Page, error)
}

// Service methods
func (s *Service) Create(ctx context.Context, in Input) (Patient, error) {
    // 1. Validate input
    // 2. Generate ID (UUID)
    // 3. Call repository
}

func (s *Service) Update(ctx context.Context, id string, version int64, in Input) (Patient, error) {
    // 1. Validate ID
    // 2. Validate version
    // 3. Validate input
    // 4. Call repository with optimistic locking
}
```

**Service Responsibilities:**
- Input validation (required fields, lengths, formats)
- Business logic (defaults, transformations)
- ID generation (UUID v4)
- Repository coordination
- Error handling (domain errors)

**Validation Approach:**
- Trim whitespace
- Check UTF-8 validity
- Check length limits per field
- Check for control characters
- Enum validation
- Format validation (email, dates)
- Returns ValidationError map

---

## Repository Layer Patterns

### Repository Implementation

**File:** `internal/patient/postgres/repository.go`

```go
type Repository struct{ db *sql.DB }

func (r *Repository) Create(ctx context.Context, p patient.Patient) (patient.Patient, error) {
    tx, err := r.db.BeginTx(ctx, nil)
    if err != nil {
        return p, err
    }
    defer tx.Rollback()
    
    // Insert patient
    p, err = scan(tx.QueryRowContext(ctx, `INSERT INTO patients ...`))
    if err != nil {
        return p, err
    }
    
    // Create revision snapshot
    if err = revision(ctx, tx, p.ID); err != nil {
        return p, err
    }
    
    err = tx.Commit()
    return p, err
}
```

**Transaction Pattern:**
1. Begin transaction
2. Deferred Rollback (safety net)
3. Execute operations (insert + revision)
4. Explicit Commit
5. Return result

**Key Features:**
- **Optimistic Locking:** `UPDATE ... WHERE id=$1 AND version=$2`
- **Version Increment:** `version=version+1`
- **Conflict Detection:** Returns `patient.ErrChanged` on version mismatch
- **Revision Tracking:** Inserts JSONB snapshot into patient_revisions
- **RETURNING Clause:** Gets inserted/updated row in single query
- **Error Mapping:** Converts sql.ErrNoRows to domain.ErrNotFound

---

## Web Layer Patterns

### Handler Structure

**File:** `internal/web/web.go`

```go
type Handler struct {
    patients          *patient.Service
    authService       auth.Service
    permissionService rbac.PermissionService
    auditService      rbac.AuditService
    templates         map[string]*template.Template
    logger            *slog.Logger
    db                *sql.DB
    identifierSystem  string
    secureCookies     bool
}

type view struct {
    Title     string
    CSRFToken string
    UserID    string
    UserRole  string
    // Page-specific fields
    Page      patient.Page
    Patient   patient.Patient
    Input     patient.Input
    Errors    map[string]string
    Message   string
    Version   int64
    NextURL   string
    PrevURL   string
}
```

### RBAC Integration Pattern

```go
// RBAC wrapper function
rbacWrap := func(resource, operation string, handler http.HandlerFunc) http.Handler {
    if h.permissionService != nil && h.auditService != nil {
        enrich := rbac.EnrichUserContext(h.permissionService)
        checkPerm := rbac.RequirePermission(h.permissionService, h.auditService, resource, operation)
        return enrich(checkPerm(http.HandlerFunc(handler)))
    }
    return http.HandlerFunc(handler)
}

// Route registration with RBAC
mux.Handle("GET /patients", 
    authMiddleware.Require(
        csrfMiddleware.Protect(
            rbacWrap(rbac.ResourcePatient, rbac.OperationRead, h.list))))
```

**Middleware Chain:**
1. authMiddleware.Require - Ensures user is authenticated
2. csrfMiddleware.Protect - CSRF token validation
3. rbacWrap - Permission check + audit logging
4. Handler function

### Handler Method Patterns

**List (GET /patients):**
```go
func (h *Handler) list(w http.ResponseWriter, r *http.Request) {
    // 1. Parse query params (page, search, filters)
    // 2. Call service.List()
    // 3. Handle ValidationError (search too long)
    // 4. Render template with pagination links
}
```

**Create (POST /patients):**
```go
func (h *Handler) create(w http.ResponseWriter, r *http.Request) {
    // 1. Parse form (MaxBytesReader 16KB limit)
    // 2. Call service.Create()
    // 3. On ValidationError: Re-render form with errors (422)
    // 4. On success: Redirect to detail page (303)
    // 5. On error: Show error page
}
```

**Update (POST /patients/{id}):**
```go
func (h *Handler) update(w http.ResponseWriter, r *http.Request) {
    // 1. Parse form + get version
    // 2. Call service.Update(id, version, input)
    // 3. On ValidationError: Re-render form (422)
    // 4. On ErrChanged: Show conflict message (409)
    // 5. On success: Redirect to detail page (303)
}
```

**Form Rendering Pattern:**
```go
func (h *Handler) render(w http.ResponseWriter, status int, page string, data view) {
    var buffer bytes.Buffer
    if err := h.templates[page].ExecuteTemplate(&buffer, "layout", data); err != nil {
        h.logger.Error("render page failed")
        http.Error(w, "Could not display this page.", http.StatusInternalServerError)
        return
    }
    w.Header().Set("Content-Type", "text/html; charset=utf-8")
    w.WriteHeader(status)
    w.Write(buffer.Bytes())
}
```

**Key Pattern:** Buffer render prevents partial page writes on error

---

## RBAC System (MS3)

### Resource & Operation Constants

**File:** `internal/rbac/models.go`

```go
// CRUDE Operations
const (
    OperationCreate  = "create"
    OperationRead    = "read"
    OperationUpdate  = "update"
    OperationDelete  = "delete"
    OperationExecute = "execute"
)

// Resource Types
const (
    ResourcePatient        = "Patient"
    ResourceMedicalHistory = "MedicalHistory"
    ResourcePrescription   = "Prescription"
    ResourceUser           = "User"
    ResourceAuditLog       = "AuditLog"
    ResourceSystemConfig   = "SystemConfig"
    ResourceReport         = "Report"
)

// Roles
const (
    RoleAdmin         = "Admin"
    RoleDoctor        = "Doctor"
    RoleNurse         = "Nurse"
    RolePharmacist    = "Pharmacist"
    RoleReceptionist  = "Receptionist"
    RolePeerCounselor = "Peer Counselor"
    RoleManager       = "Manager"
)
```

**⚠️ Note:** ResourceVisit is NOT defined yet - must be added in MS5

### Permission Checking Flow

1. **EnrichUserContext Middleware:**
   - Extracts user ID from auth session
   - Fetches user's role from database
   - Adds role to request context

2. **RequirePermission Middleware:**
   - Gets user from context (injected by EnrichUserContext)
   - Checks permission: CheckPermission(userID, resourceType, operation)
   - On denied: Logs audit entry, returns 403
   - On granted: Calls next handler

3. **Permission Caching:**
   - Service layer caches permissions (5-minute TTL)
   - Cache key: (userID, resourceType, operation) → boolean
   - InvalidateCache() called when permissions change

### Audit Logging

**Entry Structure:**
```go
type AuditLogEntry struct {
    ID           uuid.UUID
    Timestamp    time.Time
    UserID       *uuid.UUID
    Role         string
    Action       string        // e.g., "access_patient", "create_visit"
    ResourceType string        // e.g., "Patient", "Visit"
    ResourceID   string        // UUID of the resource
    Outcome      string        // "granted", "denied", "success", "failure"
    Reason       string
    IPAddress    string
    SessionID    string
}
```

**Logged Events:**
- Permission checks (granted/denied)
- Resource access (read operations)
- Resource modifications (create/update/delete)
- Role assignments
- Authentication events

---

## Database Schema Patterns

### Patient Table (Reference)

```sql
CREATE TABLE patients (
    id         UUID PRIMARY KEY,
    mrn        TEXT NOT NULL UNIQUE,  -- Auto-generated P00000001 format
    name       TEXT NOT NULL,
    birth_date TEXT,                   -- Flexible: YYYY, YYYY-MM, or YYYY-MM-DD
    gender     TEXT NOT NULL,
    phone      TEXT,
    email      TEXT,
    address    TEXT,
    active     BOOLEAN NOT NULL DEFAULT TRUE,
    version    BIGINT NOT NULL DEFAULT 1,  -- Optimistic locking
    created_at TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp()
);

CREATE TABLE patient_revisions (
    patient_id UUID NOT NULL REFERENCES patients(id),
    version    BIGINT NOT NULL,
    recorded_at TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp(),
    actor      TEXT NOT NULL,          -- User ID (future: FK to users)
    snapshot   JSONB NOT NULL,         -- Full patient record as JSON
    PRIMARY KEY (patient_id, version)
);
```

**Schema Patterns:**
- UUID primary keys
- TEXT for flexible strings (Unicode support)
- Timestamps with timezone (TIMESTAMPTZ)
- clock_timestamp() for server time
- Version column for optimistic locking
- Revision table with JSONB snapshot
- Foreign keys with ON DELETE RESTRICT (default)

### RBAC Tables (Reference)

```sql
CREATE TABLE roles (
    id          UUID PRIMARY KEY,
    name        VARCHAR(50) NOT NULL UNIQUE,
    description TEXT,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp()
);

CREATE TABLE permissions (
    id            UUID PRIMARY KEY,
    role_id       UUID NOT NULL REFERENCES roles(id),
    resource_type VARCHAR(50) NOT NULL,
    operation     VARCHAR(20) NOT NULL,
    granted       BOOLEAN NOT NULL DEFAULT TRUE,
    created_at    TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp(),
    UNIQUE (role_id, resource_type, operation)
);

CREATE TABLE user_roles (
    user_id     UUID NOT NULL REFERENCES users(id),
    role_id     UUID NOT NULL REFERENCES roles(id),
    assigned_by UUID REFERENCES users(id),
    assigned_at TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp(),
    PRIMARY KEY (user_id, role_id)
);

CREATE TABLE audit_log (
    id            UUID PRIMARY KEY,
    timestamp     TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp(),
    user_id       UUID REFERENCES users(id),
    role          VARCHAR(50),
    action        VARCHAR(100) NOT NULL,
    resource_type VARCHAR(50),
    resource_id   TEXT,
    outcome       VARCHAR(20) NOT NULL,
    reason        TEXT,
    ip_address    VARCHAR(45),
    session_id    VARCHAR(64),
    created_at    TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp()
);
```

---

## Impact Assessment: Adding Visit Module

### 1. Database Schema Changes

**New Tables Required:**
1. **visits** - Main visit/encounter table
2. **soap_notes** - Clinical documentation (S, O, A, P sections)
3. **vital_signs** - Vital signs measurements
4. **visit_revisions** (optional) - Visit history snapshots

**New Indexes Required:**
- visits(patient_id) - Foreign key to patients
- visits(created_by) - Foreign key to users
- visits(visit_date) - Chronological queries
- visits(status) - Filter by status
- soap_notes(visit_id) - FK to visits
- vital_signs(visit_id) - FK to visits

**Migration File:** `internal/database/migrations/00006_add_visits.sql`

### 2. RBAC Changes

**New Resource Type:**
```go
const ResourceVisit = "Visit"  // Add to internal/rbac/models.go
```

**New Permissions (35 total):**
- 7 roles × 5 operations (Create, Read, Update, Delete, Execute)
- Seeded in migration 00006_add_visits.sql
- Example: (Doctor, Visit, Create) = TRUE

**Permission Matrix:**
| Role | Create | Read | Update | Delete | Execute |
|------|--------|------|--------|--------|---------|
| Admin | ✅ | ✅ | ✅ | ✅ | ✅ |
| Doctor | ✅ | ✅ | ✅ | ✅ | ✅ |
| Nurse | ✅ | ✅ | ✅ | ❌ | ❌ |
| Pharmacist | ❌ | ✅ | ❌ | ❌ | ❌ |
| Receptionist | ✅ | ✅ | ❌ | ❌ | ❌ |
| Manager | ❌ | ✅ | ❌ | ❌ | ❌ |
| Peer Counselor | ✅* | ✅* | ✅* | ❌ | ❌ |

*Peer Counselor: Assigned patients only (application-level filter)

### 3. Code Structure Changes

**New Packages:**
```
internal/
├── visit/                    # NEW: Domain package
│   ├── visit.go              # Domain models + Service
│   ├── visit_test.go         # Unit tests
│   └── postgres/
│       └── repository.go     # PostgreSQL implementation
├── fhir/
│   └── r4/
│       ├── patient.go        # Existing
│       └── encounter.go      # NEW: Visit → FHIR Encounter
└── web/
    ├── web.go                # Existing (patient handlers)
    ├── visits.go             # NEW: Visit handlers
    ├── admin.go              # Existing
    └── metrics.go            # Existing
```

**New Files (Estimated):**
- `internal/visit/visit.go` (~500-700 lines)
- `internal/visit/postgres/repository.go` (~400-500 lines)
- `internal/fhir/r4/encounter.go` (~300-400 lines)
- `internal/web/visits.go` (~600-800 lines)
- `internal/database/migrations/00006_add_visits.sql` (~200-300 lines)
- **Total:** ~2,000-2,700 new lines of code

### 4. Integration Points

**With Patient Module:**
- visits.patient_id → patients.id (FK constraint)
- Visit list shown on patient detail page
- Patient name/MRN shown on visit pages
- Navigation: Patient → Visits, Visit → Patient

**With RBAC Module:**
- Permission checks before all visit operations
- Audit logging for all visit access/modifications
- Role-specific UI (nurses can't delete, receptionists can't document SOAP)
- Context enrichment (UserRole shown in templates)

**With Auth Module:**
- visits.created_by → users.id (FK constraint)
- Session-based authentication required
- CSRF protection on all forms
- User ID tracked for audit trail

**With FHIR Module:**
- New endpoint: GET /visits/{id}/export/fhir
- Visit → FHIR R4 Encounter resource
- Integrates with patient FHIR export

### 5. Template Changes

**New Templates:**
- `templates/visits_list.html` - Visit history for patient
- `templates/visit_detail.html` - Single visit with SOAP/vitals
- `templates/visit_form.html` - Create/edit visit metadata
- `templates/soap_form.html` - Document SOAP notes
- `templates/vitals_form.html` - Record vital signs

**Modified Templates:**
- `templates/detail.html` - Add "View Visits" link on patient page
- `templates/layout.html` - Add "Visits" to navigation menu

**Template Pattern:**
- Use same layout.html base
- Follow existing form/validation patterns
- Multi-step forms (visit → SOAP → vitals) OR single-page tabs

### 6. API Endpoints (20 new routes)

**Visit Management:**
- GET /patients/{patient_id}/visits - List visits for patient
- GET /visits/new?patient={id} - New visit form
- POST /visits - Create visit
- GET /visits/{id} - View visit detail
- GET /visits/{id}/edit - Edit visit form
- POST /visits/{id} - Update visit
- POST /visits/{id}/complete - Mark visit complete (Execute operation)

**SOAP Notes:**
- GET /visits/{id}/soap/edit - Edit SOAP notes form
- POST /visits/{id}/soap - Save SOAP notes

**Vital Signs:**
- GET /visits/{id}/vitals/edit - Edit vitals form
- POST /visits/{id}/vitals - Save vital signs

**FHIR Export:**
- GET /visits/{id}/export/fhir - Export as FHIR Encounter

**Search/Filter:**
- GET /visits - Search visits across all patients
- GET /visits?status=in-progress - Filter by status
- GET /visits?date=2024-01-15 - Filter by date

**All routes require:**
- Authentication (authMiddleware)
- CSRF protection (csrfMiddleware)
- RBAC check (rbacWrap with ResourceVisit)

---

## Open Questions from Phase 1 - Resolutions

### Data Model Questions

**Q1: Single visit table or separate tables?**
- ✅ **Decision:** Separate tables (visits, soap_notes, vital_signs)
- **Rationale:** 
  - Cleaner schema (visits can exist without SOAP notes)
  - Easier to query just vitals for trends
  - Follows normalization principles
  - Allows different update permissions per table

**Q2: Do visits need revision history like patients?**
- ✅ **Decision:** YES, create visit_revisions table
- **Rationale:**
  - Medical-legal requirements (audit trail)
  - Track changes to clinical documentation
  - Similar pattern to patient_revisions
  - Use JSONB snapshot for full visit state
- **Implementation:** Same pattern as patient_revisions

**Q3: Store vitals in JSONB or normalized columns?**
- ✅ **Decision:** Normalized columns (separate column per vital sign)
- **Rationale:**
  - Easier to query trends (SELECT temp FROM vital_signs ORDER BY recorded_at)
  - Better for validations (numeric types with constraints)
  - Clearer schema for future developers
  - Indexable for performance
  - JSONB would be appropriate for extensibility, but we have fixed set of vitals
- **Schema:**
  ```sql
  CREATE TABLE vital_signs (
      id UUID PRIMARY KEY,
      visit_id UUID NOT NULL REFERENCES visits(id),
      bp_systolic INTEGER,      -- mmHg
      bp_diastolic INTEGER,     -- mmHg
      heart_rate INTEGER,       -- bpm
      respiratory_rate INTEGER, -- breaths/min
      temperature NUMERIC(4,1), -- Celsius (e.g., 37.5)
      spo2 INTEGER,             -- percentage
      weight NUMERIC(5,1),      -- kg
      height NUMERIC(5,1),      -- cm
      recorded_at TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp(),
      recorded_by UUID NOT NULL REFERENCES users(id)
  );
  ```

**Q4: Visit status state machine - what transitions are allowed?**
- ✅ **Decision:** State machine with allowed transitions
- **States:** Scheduled → In-Progress → Completed
              Scheduled → Cancelled
              (No transitions from Completed or Cancelled)
- **Validation:** Service layer checks current status before allowing update
- **Rationale:** Prevents invalid state changes (e.g., Completed → Scheduled)

### FHIR Questions

**Q5: Map all FHIR Encounter fields or just required ones?**
- ✅ **Decision:** Core fields only for MS5 (answered in Issue #043)
- **Core fields:** identifier, status, class, subject, period, reasonCode, participant, location
- **Deferred:** diagnosis, serviceType, priority, episodeOfCare, account

**Q6: Support Encounter.diagnosis.condition mapping?**
- ✅ **Decision:** DEFER to future milestone
- **Rationale:**
  - Requires Condition resource (not in scope)
  - Requires coded diagnoses (ICD-10)
  - MS5 uses free-text Assessment section only
  - Can add later without breaking changes

### Workflow Questions

**Q7: Can multiple staff members document different sections of same visit?**
- ✅ **Decision:** YES, track who documented each section
- **Implementation:**
  - soap_notes table has: documented_by_subjective, documented_by_objective, documented_by_assessment, documented_by_plan
  - Each section can be NULL initially
  - Audit log tracks all updates
  - Service layer allows partial SOAP updates
- **Use case:** Nurse documents S+O, Doctor documents A+P

**Q8: Can a visit be reopened after completion?**
- ✅ **Decision:** YES, but with constraints
- **Rules:**
  - Only Admin or Doctor can reopen
  - Requires separate permission check (Execute operation)
  - Audit logged (who reopened, when, why)
  - Visit status changes: Completed → In-Progress
  - Original completion timestamp preserved in visit_revisions
- **UI:** "Reopen Visit" button on completed visit detail page

**Q9: How long can a visit stay "In-Progress"?**
- ✅ **Decision:** No automatic expiry, but flag stale visits
- **Implementation:**
  - No automatic status change
  - Manager dashboard shows visits in-progress >24 hours
  - Reminder notification to completing staff member (future)
  - Staff manually marks as Completed or Cancelled
- **Rationale:** Clinical workflows vary (some visits span multiple days)

---

## Technical Feasibility Assessment

### Database Performance

**Expected Volume:**
- 50-100 patients per day
- 1-3 visits per patient per year
- ~18,000-55,000 visits per year per clinic
- After 5 years: ~90,000-275,000 visits

**Query Performance:**
- Visits by patient (most common): Fast with index on patient_id
- Visits by date range: Fast with index on visit_date
- Visits by status: Fast with index on status
- Full-text search on chief_complaint: Use PostgreSQL GIN index (future)

**Pagination:** Same pattern as patients (25 per page, OFFSET/LIMIT)

### Validation Complexity

**Visit Validation:** Simple (visit_type enum, status enum, FK checks)

**SOAP Notes Validation:**
- Chief complaint: Required, max 500 chars
- Other sections: Optional, unlimited length (TEXT)
- UTF-8 validation
- Control character checks

**Vital Signs Validation:**
- Numeric range checks (e.g., BP 50-250 mmHg)
- At least one vital required to save
- Optional fields (can record partial vitals)
- Unit conversion (future: Celsius/Fahrenheit, kg/lbs)

**Complexity:** Medium (more validation rules than Patient, but manageable)

### UI Complexity

**Forms:**
1. **Visit Creation:** Simple (patient, type, location)
2. **SOAP Documentation:** Medium (4 textareas, chief complaint)
3. **Vitals Recording:** Medium (8 numeric inputs with validation feedback)

**Display:**
1. **Visit List:** Medium (table with patient name, date, type, status, chief complaint)
2. **Visit Detail:** High (visit metadata + SOAP sections + vitals + history)

**Navigation:** Patient ↔ Visit (bidirectional links)

**Complexity:** Medium-High (more complex than Patient forms, but follows patterns)

---

## Risk Assessment

### Low Risk

✅ **Database Schema:** Straightforward (similar to patients)
✅ **Service Layer:** Follows patient module patterns exactly
✅ **Repository Layer:** Same transaction/locking patterns
✅ **RBAC Integration:** Established patterns, just add ResourceVisit

### Medium Risk

⚠️ **Multi-Table Transactions:** Visit + SOAP + Vitals in single transaction
- **Mitigation:** Use same pattern as patient + revision (proven to work)

⚠️ **UI Complexity:** More forms and display logic than Patient module
- **Mitigation:** Iterative development, start with core features

⚠️ **FHIR Mapping:** More complex than Patient resource
- **Mitigation:** Use Issue #043 analysis as reference, test thoroughly

### High Risk

❌ **None identified** - All patterns proven in MS1-MS4

---

## Dependencies & Prerequisites

### Must Be Complete Before Implementation

✅ **MS1 (Patient Module):** Complete - Provides patient.id FK target
✅ **MS2 (Authentication):** Complete - Provides users.id FK target, session management
✅ **MS3 (RBAC):** Complete - Permission checking infrastructure ready
✅ **MS4 (Production Infrastructure):** Complete - Deployment, monitoring ready

### No External Dependencies

- All features implementable with existing stack
- No new libraries required
- No external API integrations needed

---

## Success Criteria for Phase 2

- [x] Current architecture analyzed and documented
- [x] Integration points identified (Patient, RBAC, Auth, FHIR)
- [x] Database schema patterns documented
- [x] Service layer patterns documented
- [x] Web layer patterns documented
- [x] RBAC integration patterns documented
- [x] 9 open questions from Phase 1 resolved
- [x] Data model decisions made (separate tables, normalized vitals, revision history)
- [x] Workflow decisions made (multi-role documentation, reopening visits, stale visit handling)
- [x] Impact assessment complete (20 routes, ~2,500 LOC, 35 permissions, 4 tables)
- [x] Technical feasibility confirmed (low-medium complexity, proven patterns)

---

## Next Steps

**Phase 3: Design**
- Issue #047: Database Schema Design (visits, soap_notes, vital_signs, visit_revisions tables with full DDL)
- Issue #048: Service Layer Architecture Design (Visit/SOAP/Vitals services, validation logic)
- Issue #049: API Endpoints Design (20 routes with request/response specs)
- Issue #050: UI/UX Design (wireframes, workflows, template structure)

---

## References

**Analyzed Files:**
- `internal/patient/patient.go` - Domain patterns
- `internal/patient/postgres/repository.go` - Repository patterns
- `internal/web/web.go` - Handler patterns
- `internal/rbac/models.go` - RBAC constants and structures
- `internal/rbac/service.go` - Permission checking
- `internal/database/migrations/00001_patients.sql` - Schema patterns

**Requirements Documents:**
- `.pm/issues/#042_MS5_SDLC1_requirements_01_visit-module-overview.md`
- `.pm/issues/#043_MS5_SDLC1_requirements_02_fhir-encounter-analysis.md`
- `.pm/issues/#044_MS5_SDLC1_requirements_03_clinical-workflow.md`

---

**Status:** ✅ Current state analysis complete, all 9 open questions resolved  
**Next:** Issue #046 - Technical Feasibility Study  
**Created By:** Claude Code (Developer)  
**Reviewed By:** ANSVK (Project Manager)  
**Date:** 2026-12-06
