# MS5 Phase 4 - Parallel Implementation Strategy

**Created:** 2026-12-06  
**Purpose:** Analyze Phase 4 implementation for optimal parallelization using subagents

---

## Implementation Tasks Overview

Based on Phase 3 design documents, Phase 4 requires:

| Task | File(s) | Lines | References | Estimated Time |
|------|---------|-------|------------|----------------|
| Database Migration | `00006_add_visits.sql` + `models.go` | ~350 | Issue #047 | 1-2 hours |
| Domain & Service | `internal/visit/visit.go` | ~600 | Issue #048 | 3-4 hours |
| Repository | `internal/visit/postgres/repository.go` | ~500 | #047, #048 | 3-4 hours |
| FHIR Converter | `internal/fhir/r4/encounter.go` | ~300 | #043, #048 | 2-3 hours |
| HTML Templates | 8 files in `templates/` | ~1200 | Issue #050 | 4-5 hours |
| Web Handlers | `internal/web/visits.go` | ~700 | #048, #049, #050 | 4-5 hours |

**Total Sequential Time:** ~20 hours  
**Total Code:** ~3,650 lines across 12 files

---

## Dependency Analysis

### Design Document Dependencies

**Key Insight:** We have COMPLETE design specifications with exact type signatures, interface definitions, and contracts. The design docs ARE the contracts, so code-level dependencies are minimal.

**What depends on what:**

```
Migration (Issue #047)
  └─> No dependencies (pure SQL from schema design)

Domain/Service (Issue #048)
  └─> No dependencies (defines interfaces others will use)

Repository (Issue #047 + #048)
  └─> Needs: Repository interface from #048 (fully specified in design doc)
  └─> Needs: Domain models from #048 (fully specified in design doc)

FHIR (Issue #043 + #048)
  └─> Needs: Visit domain model from #048 (fully specified in design doc)

Templates (Issue #050)
  └─> No code dependencies (pure HTML from wireframes)

Web Handlers (Issue #048 + #049 + #050)
  └─> Needs: Service interface from #048 (fully specified in design doc)
  └─> Needs: Template names from #050 (fully specified in design doc)
```

**Critical Finding:** All "dependencies" are **design-doc dependencies**, not runtime code dependencies. Since Issue #048 fully specifies:
- Exact Go struct definitions with field types
- Complete service interface method signatures  
- Input/Output types for all methods

...each component can be implemented in parallel by following the documented contract.

---

## Parallelization Strategy

### Option A: Maximum Parallelization (6 Streams)

**Approach:** Run all 6 implementation tasks in parallel as separate subagents.

**Streams:**

**Stream 1: Database Infrastructure (Subagent)**
- **Task:** Create migration file + add RBAC constant
- **Files:** 
  - `internal/database/migrations/00006_add_visits.sql`
  - `internal/rbac/models.go` (add `ResourceVisit = "Visit"`)
- **Input:** Issue #047 (Database Schema Design)
- **Output:** Complete migration file (up + down), RBAC constant added
- **Time:** 1-2 hours
- **Dependencies:** None

**Stream 2: Domain & Service Layer (Subagent)**
- **Task:** Implement visit domain and service layer
- **Files:** `internal/visit/visit.go`
- **Input:** Issue #048 (Service Layer Architecture) - complete Go code provided
- **Output:** 
  - Domain models (Visit, SOAPNotes, VitalSigns, VisitWithDetails)
  - Input structs (VisitInput, SOAPNotesInput, VitalSignsInput)
  - Service struct with all methods
  - All validation functions
  - Utility functions (newID, ValidID, CalculateBMI)
- **Time:** 3-4 hours
- **Dependencies:** None (defines interfaces)

**Stream 3: Repository Layer (Subagent)**
- **Task:** Implement PostgreSQL repository
- **Files:** `internal/visit/postgres/repository.go`
- **Input:** Issue #047 (schema), Issue #048 (Repository interface + domain models)
- **Output:**
  - Repository struct
  - 11 repository methods (CreateVisit, UpdateVisit, GetVisit, etc.)
  - Transaction handling (same pattern as patient module)
  - Revision tracking with JSONB snapshots
- **Time:** 3-4 hours
- **Dependencies:** Domain model interface from #048 (design doc only)

**Stream 4: FHIR Converter (Subagent)**
- **Task:** Implement FHIR R4 Encounter converter
- **Files:** `internal/fhir/r4/encounter.go`
- **Input:** Issue #043 (FHIR mapping), Issue #048 (Visit domain model)
- **Output:**
  - ToEncounter() function
  - Status code mapping helper
  - Class code mapping helper
  - JSON serialization
- **Time:** 2-3 hours
- **Dependencies:** Visit struct interface from #048 (design doc only)

**Stream 5: HTML Templates (Subagent)**
- **Task:** Create all HTML templates
- **Files:** 
  - `templates/visit_list.html`
  - `templates/visit_detail.html`
  - `templates/visit_form.html`
  - `templates/soap_form.html`
  - `templates/vitals_form.html`
  - `templates/visit_search.html`
  - `templates/visit_dashboard.html`
  - `templates/conflict.html`
- **Input:** Issue #050 (UI/UX Design) - complete wireframes and data structures
- **Output:** 8 HTML files using Go template syntax
- **Time:** 4-5 hours
- **Dependencies:** None (pure HTML)

**Stream 6: Web Handlers (Subagent)**
- **Task:** Implement HTTP handlers
- **Files:** `internal/web/visits.go`
- **Input:** Issue #048 (service interface), Issue #049 (API endpoints), Issue #050 (templates)
- **Output:**
  - VisitHandler struct
  - 20 handler methods
  - Form parsing functions
  - Route registration function
  - Error handling
- **Time:** 4-5 hours
- **Dependencies:** Service interface from #048, template names from #050 (design docs only)

**Integration Phase (Main Session):**
After all 6 subagents complete:
1. Verify all files created
2. Run `go build` to check compilation
3. Fix any interface mismatches
4. Wire up in main.go (register routes, inject dependencies)
5. Run migration on dev database
6. Basic smoke test
7. Commit as one coherent change

**Total Wall-Clock Time:** ~5-6 hours (longest stream + integration)  
**Speedup:** ~4x over sequential

---

### Option B: Conservative Parallelization (3 Streams)

**Approach:** Group related tasks sequentially within each stream.

**Stream A: Database + Core (Sequential)**
1. Migration (1 hour)
2. Domain/Service (3 hours)
3. Repository (3 hours)
**Total:** ~7 hours sequential

**Stream B: Web Layer (Sequential)**
1. Templates (4 hours)
2. Web Handlers (4 hours)
**Total:** ~8 hours sequential

**Stream C: FHIR (Standalone)**
1. FHIR Converter (2-3 hours)
**Total:** ~3 hours

**Total Wall-Clock Time:** ~8-9 hours (longest stream + integration)  
**Speedup:** ~2.5x over sequential

---

## Recommended Approach: Option A (6 Parallel Streams)

**Rationale:**

✅ **Complete Design Specifications:** Issue #048 provides exact Go code for all interfaces  
✅ **Clear Contracts:** Every struct, method signature, and type is documented  
✅ **Low Integration Risk:** All interfaces written by same designer (me), so they're consistent  
✅ **Maximum Speed:** 4x speedup vs sequential  
✅ **Independent Verification:** Each subagent can verify its work compiles  
✅ **User Can Monitor:** Separate subagents = separate progress indicators

**Risk Mitigation:**

1. **Interface Mismatch Risk:** LOW
   - All type signatures copy-pasted from Issue #048
   - Each subagent brief includes exact interface contract
   - Integration testing catches any mismatches

2. **Compilation Risk:** LOW
   - Each subagent brief requires: "verify it compiles"
   - Use exact imports from patient module patterns

3. **Integration Complexity:** MEDIUM
   - Main session handles final wiring
   - Fix any import paths
   - Register routes
   - Inject dependencies

---

## Subagent Brief Templates

### Brief 1: Database Infrastructure

```
Task: Create MS5 database migration and RBAC constant

Files to create:
1. internal/database/migrations/00006_add_visits.sql
2. Add ResourceVisit constant to internal/rbac/models.go

References:
- Read .pm/issues/#047_MS5_SDLC3_design_01_database-schema.md
- Complete SQL DDL is provided in the design document
- Follow exact schema: 4 tables, 8 indexes, 35 permission seeds

Key Requirements:
- Create visits, soap_notes, vital_signs, visit_revisions tables
- Add all indexes as specified
- Seed 35 permissions (7 roles × 5 operations for Visit resource)
- Write both up and down migrations
- Add: const ResourceVisit = "Visit" to internal/rbac/models.go

Verification:
- SQL syntax valid (can be parsed by goose)
- Both up and down migrations complete
- RBAC constant added in correct location

Expected output: ~350 lines SQL + 1 line Go
```

### Brief 2: Domain & Service Layer

```
Task: Implement visit domain models and service layer

Files to create:
1. internal/visit/visit.go

References:
- Read .pm/issues/#048_MS5_SDLC3_design_02_service-architecture.md
- Complete Go code is provided in the design document
- Follow patient module pattern (internal/patient/patient.go)

Key Requirements:
- Domain models: Visit, SOAPNotes, VitalSigns, VisitWithDetails
- Input structs: VisitInput, SOAPNotesInput, VitalSignsInput, VisitQuery
- Repository interface (11 methods)
- Service struct with all methods (CreateVisit, UpdateVisit, CompleteVisit, ReopenVisit, etc.)
- Validation functions (validateVisitInput, validateSOAPNotesInput, validateVitalSignsInput)
- State machine validation (validateStatusTransition)
- Utility functions (newID, ValidID, CalculateBMI)

Verification:
- File compiles successfully
- All types match Issue #048 exactly
- Repository interface has 11 methods as specified
- Service implements all business rules from design

Expected output: ~600 lines Go
```

### Brief 3: Repository Layer

```
Task: Implement PostgreSQL repository for visits

Files to create:
1. internal/visit/postgres/repository.go

References:
- Read .pm/issues/#047_MS5_SDLC3_design_01_database-schema.md (schema)
- Read .pm/issues/#048_MS5_SDLC3_design_02_service-architecture.md (Repository interface)
- Reference internal/patient/postgres/repository.go for pattern

Key Requirements:
- Repository struct
- Implement all 11 methods from Repository interface
- Transaction pattern (BeginTx, defer Rollback, Commit)
- Optimistic locking (version check in UPDATE)
- Revision tracking (JSONB snapshots in visit_revisions)
- Error mapping (sql.ErrNoRows → visit.ErrNotFound)

Verification:
- File compiles successfully
- Implements visit.Repository interface completely
- Follows same patterns as patient repository
- All SQL queries use prepared statements

Expected output: ~500 lines Go
```

### Brief 4: FHIR Converter

```
Task: Implement FHIR R4 Encounter converter

Files to create:
1. internal/fhir/r4/encounter.go

References:
- Read .pm/issues/#043_MS5_SDLC1_requirements_02_fhir-encounter-analysis.md (FHIR mapping)
- Read .pm/issues/#048_MS5_SDLC3_design_02_service-architecture.md (Visit domain model)
- Reference internal/fhir/r4/patient.go for pattern

Key Requirements:
- ToEncounter(visit.VisitWithDetails) function
- Status code mapping (In-Progress → in-progress, Completed → finished)
- Class code mapping (Emergency → EMER, others → AMB)
- Build FHIR Encounter resource with: identifier, status, class, subject, period, reasonCode, participant, location
- JSON serialization

Verification:
- File compiles successfully
- Produces valid FHIR R4 Encounter JSON
- Follows same pattern as patient FHIR converter

Expected output: ~300 lines Go
```

### Brief 5: HTML Templates

```
Task: Create HTML templates for visit UI

Files to create (8 templates):
1. templates/visit_list.html
2. templates/visit_detail.html
3. templates/visit_form.html
4. templates/soap_form.html
5. templates/vitals_form.html
6. templates/visit_search.html
7. templates/visit_dashboard.html
8. templates/conflict.html

References:
- Read .pm/issues/#050_MS5_SDLC3_design_04_ui-ux-design.md (complete wireframes)
- Reference templates/list.html, templates/detail.html, templates/form.html for patterns

Key Requirements:
- Follow existing template patterns (use layout.html base)
- Match wireframes from Issue #050
- Use Go template syntax ({{.FieldName}})
- Forms include CSRF token
- Validation errors display inline
- Accessibility (semantic HTML, ARIA labels)

Verification:
- All 8 templates created
- Valid HTML5
- Use Go template syntax correctly
- Match wireframe structure from Issue #050

Expected output: ~1200 lines HTML total
```

### Brief 6: Web Handlers

```
Task: Implement HTTP handlers for visit endpoints

Files to create:
1. internal/web/visits.go

References:
- Read .pm/issues/#048_MS5_SDLC3_design_02_service-architecture.md (service interface)
- Read .pm/issues/#049_MS5_SDLC3_design_03_api-endpoints.md (complete endpoint specs)
- Read .pm/issues/#050_MS5_SDLC3_design_04_ui-ux-design.md (template names)
- Reference internal/web/web.go for pattern

Key Requirements:
- VisitHandler struct (with services, templates, logger, RBAC services)
- 20 handler methods matching endpoints in Issue #049
- Form parsing (readInput pattern from patient module)
- Error handling (ValidationError → 422, ErrChanged → 409, ErrNotFound → 404)
- Route registration function (RegisterVisitRoutes)
- RBAC wrapper (rbacWrap function)

Verification:
- File compiles successfully
- All 20 handlers implemented
- Follows same patterns as internal/web/web.go
- Routes match Issue #049 specification

Expected output: ~700 lines Go
```

---

## Integration Checklist

After all 6 subagents complete:

**Phase 1: Verification**
- [ ] All 12 files created
- [ ] Run `go build ./...` - check compilation
- [ ] Run `go fmt ./...` - format code
- [ ] Run `go vet ./...` - static analysis

**Phase 2: Integration**
- [ ] Check import paths are correct
- [ ] Verify interface implementations match
- [ ] Wire up in main.go (inject dependencies, register routes)
- [ ] Run migration: `goose -dir internal/database/migrations postgres "..." up`

**Phase 3: Smoke Testing**
- [ ] Server starts successfully
- [ ] Visit list page loads
- [ ] Can create a visit
- [ ] Can document SOAP notes
- [ ] Can record vitals
- [ ] FHIR export works

**Phase 4: Commit**
- [ ] `git add` all new files
- [ ] Commit with message: "feat(visit): implement visit/encounter module (MS5 Phase 4)"
- [ ] Consider creating PR for review

---

## Estimated Timeline

**Sequential Implementation:** ~20 hours

**Parallel Implementation (Option A):**
- Subagent execution: 4-5 hours (longest stream)
- Integration & testing: 1-2 hours
- **Total: 5-7 hours** (~4x speedup)

**Parallel Implementation (Option B):**
- Subagent execution: 7-8 hours (longest stream)
- Integration & testing: 1-2 hours
- **Total: 8-10 hours** (~2.5x speedup)

---

## Decision: Ready to Execute

**Recommendation:** Proceed with **Option A: 6 Parallel Streams**

**Why:**
1. Design specifications are complete and unambiguous
2. All interfaces fully documented with exact types
3. Maximum speedup (4x)
4. Each piece independently verifiable
5. Integration risk is low (all interfaces from same design)

**Next Step:**
Start 6 subagents with the briefs above, sharing this checkout (`use_worktree: false`), then integrate results when all complete.

---

**Created By:** Claude Code (Developer)  
**Date:** 2026-12-06  
**Status:** ✅ Analysis complete - Ready for user approval to execute
