# Issue #049: MS5 Phase 3 - API Endpoints Specification

**Milestone:** MS5 - Visit/Encounter Module  
**Phase:** SDLC Phase 3 - Design  
**Created:** 2026-12-06  
**Status:** ✅ Complete  
**Owner:** ANSVK (PM), Claude Code (Developer)

---

## Objective

Define all HTTP API endpoints for the Visit/Encounter module, including routes, HTTP methods, request/response formats, status codes, and RBAC requirements. This specification will guide implementation in Phase 4.

---

## Endpoint Overview

**Total Routes:** 20 endpoints

**Categories:**
- Visit Management: 8 routes
- SOAP Notes: 3 routes
- Vital Signs: 3 routes
- FHIR Export: 1 route
- Search & Filter: 5 routes

---

## Base Patterns

### URL Structure
```
/patients/{patient_id}/visits           - Visit list for patient
/visits/{visit_id}                      - Single visit operations
/visits/{visit_id}/soap                 - SOAP notes operations
/visits/{visit_id}/vitals               - Vital signs operations
/visits/{visit_id}/export/fhir          - FHIR export
/visits                                 - Global search/filter
```

### RBAC Wrapper
All routes require authentication + RBAC check:
```go
mux.Handle("GET /visits/{id}", 
    authMiddleware.Require(
        csrfMiddleware.Protect(
            rbacWrap(rbac.ResourceVisit, rbac.OperationRead, h.visitDetail))))
```

### Standard Response Codes
- `200 OK` - Successful GET
- `201 Created` - Successful POST (create)
- `303 See Other` - Successful POST (redirect to detail)
- `400 Bad Request` - Malformed request
- `403 Forbidden` - Permission denied (RBAC)
- `404 Not Found` - Resource not found
- `409 Conflict` - Optimistic locking conflict
- `422 Unprocessable Entity` - Validation error
- `500 Internal Server Error` - Server error

---

## Visit Management Endpoints

### 1. List Visits for Patient

**Route:** `GET /patients/{patient_id}/visits`

**Purpose:** Display all visits for a specific patient

**RBAC:** `(Visit, Read)`

**Query Parameters:**
```
?page=1               # Page number (default: 1)
?status=In-Progress   # Filter by status (optional)
?type=Follow-up       # Filter by visit type (optional)
```

**Request Example:**
```
GET /patients/abc123-def456/visits?page=1&status=Completed
```

**Response (200 OK):**
```json
{
  "visits": [
    {
      "visit": {
        "id": "visit-uuid-1",
        "patient_id": "abc123-def456",
        "visit_date": "2024-01-15T09:00:00Z",
        "visit_type": "Follow-up",
        "status": "Completed",
        "location": "Exam Room 2",
        "created_by": "doctor-uuid",
        "completed_at": "2024-01-15T09:30:00Z",
        "version": 1
      },
      "soap_notes": {
        "chief_complaint": "Fever and cough for 3 days"
      },
      "vital_signs": {
        "bp_systolic": 120,
        "bp_diastolic": 80,
        "heart_rate": 72,
        "temperature": 37.0
      },
      "patient_name": "John Doe",
      "patient_mrn": "P00000123"
    }
  ],
  "total": 15,
  "page": 1,
  "has_next": true,
  "has_prev": false
}
```

**Handler:** `h.listVisitsForPatient(w, r)`

---

### 2. New Visit Form

**Route:** `GET /visits/new`

**Purpose:** Display form to create new visit

**RBAC:** `(Visit, Create)`

**Query Parameters:**
```
?patient_id=abc123   # Pre-select patient (required)
```

**Request Example:**
```
GET /visits/new?patient_id=abc123-def456
```

**Response (200 OK):** Renders HTML form

**Template:** `templates/visit_form.html`

**Form Fields:**
- `patient_id` (hidden, pre-filled)
- `visit_type` (select: Initial, Follow-up, Emergency, Wellness)
- `status` (select: Scheduled, In-Progress)
- `location` (text, optional)
- `csrf_token` (hidden)

**Handler:** `h.newVisit(w, r)`

---

### 3. Create Visit

**Route:** `POST /visits`

**Purpose:** Create new visit

**RBAC:** `(Visit, Create)`

**Request (Form Data):**
```
patient_id=abc123-def456
visit_type=Follow-up
status=In-Progress
location=Exam Room 2
csrf_token=...
```

**Success Response (303 See Other):**
```
Location: /visits/{new_visit_id}
```

**Validation Error Response (422):**
Renders form with errors
```json
{
  "errors": {
    "patient_id": "Invalid patient ID.",
    "visit_type": "Choose one of: Initial, Follow-up, Emergency, Wellness."
  }
}
```

**Handler:** `h.createVisit(w, r)`

**Service Call:** `visitService.CreateVisit(ctx, input, userID)`

---

### 4. Visit Detail

**Route:** `GET /visits/{id}`

**Purpose:** Display complete visit details (visit + SOAP + vitals)

**RBAC:** `(Visit, Read)`

**Request Example:**
```
GET /visits/visit-uuid-123
```

**Response (200 OK):** Renders HTML page

**Template:** `templates/visit_detail.html`

**Displays:**
- Visit metadata (date, type, status, location, attending staff)
- SOAP notes (all 4 sections)
- Vital signs (with BMI calculation)
- Action buttons (Edit, Complete, Reopen - role-based)

**Handler:** `h.visitDetail(w, r)`

**Service Call:** `visitService.GetVisitWithDetails(ctx, visitID)`

---

### 5. Edit Visit Form

**Route:** `GET /visits/{id}/edit`

**Purpose:** Display form to edit visit metadata

**RBAC:** `(Visit, Update)`

**Request Example:**
```
GET /visits/visit-uuid-123/edit
```

**Response (200 OK):** Renders HTML form (pre-filled)

**Template:** `templates/visit_form.html`

**Form Fields:**
- `visit_type` (select, pre-filled)
- `status` (select, pre-filled)
- `location` (text, pre-filled)
- `version` (hidden, for optimistic locking)
- `csrf_token` (hidden)

**Handler:** `h.editVisit(w, r)`

---

### 6. Update Visit

**Route:** `POST /visits/{id}`

**Purpose:** Update visit metadata

**RBAC:** `(Visit, Update)`

**Request (Form Data):**
```
visit_type=Follow-up
status=In-Progress
location=Exam Room 3
version=1
csrf_token=...
```

**Success Response (303 See Other):**
```
Location: /visits/{id}?saved=1
```

**Conflict Response (409):**
```html
<p>This visit was changed by someone else. <a href="/visits/{id}">Reload</a> before saving.</p>
```

**Validation Error Response (422):**
Renders form with errors

**Handler:** `h.updateVisit(w, r)`

**Service Call:** `visitService.UpdateVisit(ctx, id, version, input)`

---

### 7. Complete Visit

**Route:** `POST /visits/{id}/complete`

**Purpose:** Mark visit as completed (Execute operation)

**RBAC:** `(Visit, Execute)`

**Request (Form Data):**
```
version=1
csrf_token=...
```

**Success Response (303 See Other):**
```
Location: /visits/{id}
```

**Error Response (422):**
```html
<p>Cannot complete: Invalid status transition</p>
```

**Handler:** `h.completeVisit(w, r)`

**Service Call:** `visitService.CompleteVisit(ctx, id, version)`

---

### 8. Reopen Visit

**Route:** `POST /visits/{id}/reopen`

**Purpose:** Reopen a completed visit (Execute operation, Admin/Doctor only)

**RBAC:** `(Visit, Execute)`

**Request (Form Data):**
```
version=2
csrf_token=...
```

**Success Response (303 See Other):**
```
Location: /visits/{id}
```

**Error Response (422):**
```html
<p>Only completed visits can be reopened.</p>
```

**Handler:** `h.reopenVisit(w, r)`

**Service Call:** `visitService.ReopenVisit(ctx, id, version)`

---

## SOAP Notes Endpoints

### 9. Edit SOAP Notes Form

**Route:** `GET /visits/{id}/soap/edit`

**Purpose:** Display form to document/edit SOAP notes

**RBAC:** `(Visit, Update)`

**Request Example:**
```
GET /visits/visit-uuid-123/soap/edit
```

**Response (200 OK):** Renders HTML form

**Template:** `templates/soap_form.html`

**Form Fields:**
- `chief_complaint` (text, max 500 chars, required)
- `subjective` (textarea, optional)
- `objective` (textarea, optional)
- `assessment` (textarea, optional)
- `plan` (textarea, optional)
- `csrf_token` (hidden)

**Character Counter:** JavaScript shows remaining chars for chief_complaint

**Handler:** `h.editSOAPNotes(w, r)`

---

### 10. Save SOAP Notes

**Route:** `POST /visits/{id}/soap`

**Purpose:** Create or update SOAP notes

**RBAC:** `(Visit, Update)`

**Request (Form Data):**
```
chief_complaint=Fever and cough for 3 days
subjective=Patient reports fever started 3 days ago...
objective=General: Alert, appears mildly ill...
assessment=1. Acute viral URI
plan=1. Symptomatic treatment...
csrf_token=...
```

**Success Response (303 See Other):**
```
Location: /visits/{id}?soap_saved=1
```

**Validation Error Response (422):**
Renders form with errors
```json
{
  "errors": {
    "chief_complaint": "Enter the chief complaint.",
    "subjective": "Control characters are not allowed."
  }
}
```

**Handler:** `h.saveSOAPNotes(w, r)`

**Service Call:** `visitService.UpdateSOAPNotes(ctx, visitID, input, userID)`

---

### 11. View SOAP Notes

**Route:** `GET /visits/{id}/soap`

**Purpose:** Display SOAP notes (read-only view or included in visit detail)

**RBAC:** `(Visit, Read)`

**Note:** Typically included in visit detail page, not standalone route

**Handler:** Included in `h.visitDetail(w, r)`

---

## Vital Signs Endpoints

### 12. Edit Vitals Form

**Route:** `GET /visits/{id}/vitals/edit`

**Purpose:** Display form to record/edit vital signs

**RBAC:** `(Visit, Update)`

**Request Example:**
```
GET /visits/visit-uuid-123/vitals/edit
```

**Response (200 OK):** Renders HTML form

**Template:** `templates/vitals_form.html`

**Form Fields:**
- `bp_systolic` (number, optional)
- `bp_diastolic` (number, optional)
- `heart_rate` (number, optional)
- `respiratory_rate` (number, optional)
- `temperature` (number, optional)
- `temperature_unit` (select: C, F)
- `spo2` (number, optional)
- `weight` (number, optional)
- `weight_unit` (select: kg, lb)
- `height` (number, optional)
- `height_unit` (select: cm, in)
- `csrf_token` (hidden)

**Client-Side:** JavaScript calculates BMI from weight/height in real-time

**Handler:** `h.editVitalSigns(w, r)`

---

### 13. Save Vital Signs

**Route:** `POST /visits/{id}/vitals`

**Purpose:** Create or update vital signs

**RBAC:** `(Visit, Update)`

**Request (Form Data):**
```
bp_systolic=120
bp_diastolic=80
heart_rate=72
respiratory_rate=16
temperature=37.0
temperature_unit=C
spo2=98
weight=70.5
weight_unit=kg
height=170.0
height_unit=cm
csrf_token=...
```

**Success Response (303 See Other):**
```
Location: /visits/{id}?vitals_saved=1
```

**Validation Error Response (422):**
Renders form with errors
```json
{
  "errors": {
    "bp_systolic": "Systolic BP must be between 50 and 250 mmHg.",
    "vitals": "Record at least one vital sign."
  }
}
```

**Handler:** `h.saveVitalSigns(w, r)`

**Service Call:** `visitService.UpdateVitalSigns(ctx, visitID, input, userID)`

---

### 14. View Vital Signs

**Route:** `GET /visits/{id}/vitals`

**Purpose:** Display vital signs (read-only view or included in visit detail)

**RBAC:** `(Visit, Read)`

**Note:** Typically included in visit detail page

**Handler:** Included in `h.visitDetail(w, r)`

---

## FHIR Export Endpoint

### 15. Export Visit as FHIR Encounter

**Route:** `GET /visits/{id}/export/fhir`

**Purpose:** Export visit as FHIR R4 Encounter resource (JSON)

**RBAC:** `(Visit, Read)`

**Request Example:**
```
GET /visits/visit-uuid-123/export/fhir
```

**Response (200 OK):**
```json
{
  "resourceType": "Encounter",
  "id": "visit-uuid-123",
  "identifier": [
    {
      "system": "urn:uuid",
      "value": "visit-uuid-123"
    }
  ],
  "status": "finished",
  "class": {
    "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
    "code": "AMB",
    "display": "ambulatory"
  },
  "type": [
    {
      "text": "Follow-up"
    }
  ],
  "subject": {
    "reference": "Patient/abc123-def456",
    "display": "John Doe"
  },
  "participant": [
    {
      "type": [
        {
          "coding": [
            {
              "system": "http://terminology.hl7.org/CodeSystem/v3-ParticipationType",
              "code": "ATND",
              "display": "attender"
            }
          ]
        }
      ],
      "individual": {
        "display": "Dr. Jane Smith"
      }
    }
  ],
  "period": {
    "start": "2024-01-15T09:00:00Z",
    "end": "2024-01-15T09:30:00Z"
  },
  "reasonCode": [
    {
      "text": "Fever and cough for 3 days"
    }
  ],
  "location": [
    {
      "location": {
        "display": "Exam Room 2"
      }
    }
  ]
}
```

**Headers:**
```
Content-Type: application/fhir+json; charset=utf-8
Content-Disposition: attachment; filename="encounter-visit-uuid-123.json"
Last-Modified: Wed, 15 Jan 2024 09:30:00 GMT
```

**Handler:** `h.exportFHIREncounter(w, r)`

**Service Call:** `visitService.GetVisitWithDetails(ctx, id)` → `fhir.ToEncounter(visit)`

---

## Search & Filter Endpoints

### 16. Global Visit Search

**Route:** `GET /visits`

**Purpose:** Search/filter visits across all patients

**RBAC:** `(Visit, Read)`

**Query Parameters:**
```
?q=fever               # Search in chief complaint
?status=In-Progress    # Filter by status
?type=Follow-up        # Filter by visit type
?from=2024-01-01       # Date range start
?to=2024-01-31         # Date range end
?page=1                # Page number
```

**Request Example:**
```
GET /visits?q=fever&status=In-Progress&page=1
```

**Response (200 OK):** Renders HTML page

**Template:** `templates/visit_search.html`

**Displays:**
- Search form with filters
- Paginated results table (25 per page)
- Columns: Patient Name, MRN, Visit Date, Type, Status, Chief Complaint

**Handler:** `h.searchVisits(w, r)`

**Service Call:** `visitService.ListVisits(ctx, query)`

---

### 17. Filter by Status

**Route:** `GET /visits?status={status}`

**Purpose:** Filter visits by status (Scheduled, In-Progress, Completed, Cancelled)

**RBAC:** `(Visit, Read)`

**Request Example:**
```
GET /visits?status=In-Progress
```

**Response:** Same as Global Visit Search

**Handler:** `h.searchVisits(w, r)` (same handler, different query)

---

### 18. Filter by Date Range

**Route:** `GET /visits?from={date}&to={date}`

**Purpose:** Filter visits by date range

**RBAC:** `(Visit, Read)`

**Request Example:**
```
GET /visits?from=2024-01-01&to=2024-01-31
```

**Response:** Same as Global Visit Search

**Handler:** `h.searchVisits(w, r)` (same handler, different query)

---

### 19. Manager Dashboard (Stale Visits)

**Route:** `GET /visits/dashboard`

**Purpose:** Manager dashboard showing stale visits (In-Progress >24 hours)

**RBAC:** `(Visit, Read)` + Role = Manager

**Request Example:**
```
GET /visits/dashboard
```

**Response (200 OK):** Renders HTML page

**Template:** `templates/visit_dashboard.html`

**Displays:**
- Table of in-progress visits >24 hours
- Columns: Patient, Visit Date, Age (hours), Type, Location, Attending Staff
- Action: Link to visit detail

**Handler:** `h.visitDashboard(w, r)`

**Service Call:** `visitService.ListVisits(ctx, query)` with status=In-Progress filter + application-layer age filter

---

### 20. Visit History API (JSON)

**Route:** `GET /api/patients/{patient_id}/visits`

**Purpose:** JSON API for visit history (for future JavaScript clients)

**RBAC:** `(Visit, Read)`

**Request Example:**
```
GET /api/patients/abc123/visits?page=1
Accept: application/json
```

**Response (200 OK):**
```json
{
  "visits": [ ... ],
  "total": 15,
  "page": 1,
  "page_size": 25
}
```

**Handler:** `h.apiVisitList(w, r)`

**Note:** Future enhancement, not required for MS5 MVP

---

## Handler Implementation Overview

### File: `internal/web/visits.go`

```go
package web

type VisitHandler struct {
    visitService      *visit.Service
    patientService    *patient.Service
    authService       auth.Service
    permissionService rbac.PermissionService
    auditService      rbac.AuditService
    templates         map[string]*template.Template
    logger            *slog.Logger
}

// Visit Management Handlers
func (h *VisitHandler) listVisitsForPatient(w http.ResponseWriter, r *http.Request) { /* ... */ }
func (h *VisitHandler) newVisit(w http.ResponseWriter, r *http.Request) { /* ... */ }
func (h *VisitHandler) createVisit(w http.ResponseWriter, r *http.Request) { /* ... */ }
func (h *VisitHandler) visitDetail(w http.ResponseWriter, r *http.Request) { /* ... */ }
func (h *VisitHandler) editVisit(w http.ResponseWriter, r *http.Request) { /* ... */ }
func (h *VisitHandler) updateVisit(w http.ResponseWriter, r *http.Request) { /* ... */ }
func (h *VisitHandler) completeVisit(w http.ResponseWriter, r *http.Request) { /* ... */ }
func (h *VisitHandler) reopenVisit(w http.ResponseWriter, r *http.Request) { /* ... */ }

// SOAP Notes Handlers
func (h *VisitHandler) editSOAPNotes(w http.ResponseWriter, r *http.Request) { /* ... */ }
func (h *VisitHandler) saveSOAPNotes(w http.ResponseWriter, r *http.Request) { /* ... */ }

// Vital Signs Handlers
func (h *VisitHandler) editVitalSigns(w http.ResponseWriter, r *http.Request) { /* ... */ }
func (h *VisitHandler) saveVitalSigns(w http.ResponseWriter, r *http.Request) { /* ... */ }

// FHIR Export Handler
func (h *VisitHandler) exportFHIREncounter(w http.ResponseWriter, r *http.Request) { /* ... */ }

// Search & Filter Handlers
func (h *VisitHandler) searchVisits(w http.ResponseWriter, r *http.Request) { /* ... */ }
func (h *VisitHandler) visitDashboard(w http.ResponseWriter, r *http.Request) { /* ... */ }
```

---

## Route Registration

### File: `internal/web/web.go` (or visits.go)

```go
func RegisterVisitRoutes(mux *http.ServeMux, h *VisitHandler, auth AuthMiddleware, csrf CSRFMiddleware) {
    rbacWrap := func(resource, operation string, handler http.HandlerFunc) http.Handler {
        if h.permissionService != nil && h.auditService != nil {
            enrich := rbac.EnrichUserContext(h.permissionService)
            checkPerm := rbac.RequirePermission(h.permissionService, h.auditService, resource, operation)
            return enrich(checkPerm(http.HandlerFunc(handler)))
        }
        return http.HandlerFunc(handler)
    }
    
    // Visit Management
    mux.Handle("GET /patients/{patient_id}/visits", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationRead, h.listVisitsForPatient))))
    mux.Handle("GET /visits/new", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationCreate, h.newVisit))))
    mux.Handle("POST /visits", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationCreate, h.createVisit))))
    mux.Handle("GET /visits/{id}", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationRead, h.visitDetail))))
    mux.Handle("GET /visits/{id}/edit", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationUpdate, h.editVisit))))
    mux.Handle("POST /visits/{id}", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationUpdate, h.updateVisit))))
    mux.Handle("POST /visits/{id}/complete", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationExecute, h.completeVisit))))
    mux.Handle("POST /visits/{id}/reopen", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationExecute, h.reopenVisit))))
    
    // SOAP Notes
    mux.Handle("GET /visits/{id}/soap/edit", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationUpdate, h.editSOAPNotes))))
    mux.Handle("POST /visits/{id}/soap", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationUpdate, h.saveSOAPNotes))))
    
    // Vital Signs
    mux.Handle("GET /visits/{id}/vitals/edit", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationUpdate, h.editVitalSigns))))
    mux.Handle("POST /visits/{id}/vitals", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationUpdate, h.saveVitalSigns))))
    
    // FHIR Export
    mux.Handle("GET /visits/{id}/export/fhir", 
        auth.Require(rbacWrap(rbac.ResourceVisit, rbac.OperationRead, h.exportFHIREncounter)))
    
    // Search & Filter
    mux.Handle("GET /visits", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationRead, h.searchVisits))))
    mux.Handle("GET /visits/dashboard", 
        auth.Require(csrf.Protect(rbacWrap(rbac.ResourceVisit, rbac.OperationRead, h.visitDashboard))))
}
```

---

## Security Considerations

### CSRF Protection
- All POST requests require `csrf_token`
- Token validated by `csrf.Protect()` middleware
- Token included in all forms (hidden field)

### RBAC Enforcement
- Every route wrapped with `rbacWrap(resource, operation, handler)`
- Permission checked before handler execution
- Denied access returns 403 with audit log entry

### Input Validation
- All user input validated in service layer
- Form data sanitized (trim, UTF-8 check, control char check)
- Numeric ranges enforced (vitals)
- SQL injection prevented (prepared statements)

### Audit Logging
- All visit operations logged to audit_log table
- Includes: user_id, resource_type, resource_id, operation, outcome
- Failed permission checks logged (denied access attempts)

---

## Error Handling

### Form Validation Errors (422)
```go
if validationErr, ok := err.(visit.ValidationError); ok {
    v := buildView(r)
    v.Errors = validationErr
    v.Input = input
    render(w, 422, "visit_form", v)
    return
}
```

### Optimistic Locking Conflicts (409)
```go
if errors.Is(err, visit.ErrChanged) {
    v := buildView(r)
    v.Message = "This visit was changed by someone else. Reload before saving."
    render(w, 409, "conflict", v)
    return
}
```

### Not Found (404)
```go
if errors.Is(err, visit.ErrNotFound) {
    http.NotFound(w, r)
    return
}
```

### Permission Denied (403)
Handled by `rbac.RequirePermission()` middleware before handler execution

---

## Success Criteria

- [x] All 20 endpoints specified with routes, methods, parameters
- [x] Request/response formats defined
- [x] RBAC requirements documented per endpoint
- [x] Error handling strategy specified
- [x] Security considerations documented
- [x] Route registration pattern defined
- [ ] Implementation complete (Phase 4)
- [ ] All endpoints tested (Phase 5)

---

## Next Steps

**Phase 3 Completion:**
- Issue #050: UI/UX Design (wireframes, workflows, templates)

**Phase 4 (Implementation):**
- Implement visits.go (20 handlers)
- Create HTML templates (8 templates)
- Register routes
- Write integration tests

---

## References

**Pattern Sources:**
- `internal/web/web.go` - Handler patterns from Patient module
- `.pm/issues/#048_MS5_SDLC3_design_02_service-architecture.md` - Service methods
- `.pm/issues/#047_MS5_SDLC3_design_01_database-schema.md` - Database schema

**Standards:**
- RESTful API design
- HTTP status codes (RFC 7231)
- FHIR R4 Encounter resource

---

**Status:** ✅ API endpoints specification complete  
**Next:** Issue #050 - UI/UX Design  
**Created By:** Claude Code (Developer)  
**Reviewed By:** ANSVK (Project Manager)  
**Date:** 2026-12-06
