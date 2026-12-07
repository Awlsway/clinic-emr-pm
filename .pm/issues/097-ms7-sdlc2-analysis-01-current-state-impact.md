# Issue #097: MS7 SDLC2 Analysis 01 - Current State & Impact Assessment

**Status:** 🔴 To Do  
**Branch:** main  
**Milestone:** Milestone 7: Multi-Tenant Architecture - Phase 1  
**Created:** 2024-12-08  
**Updated:** 2024-12-08  
**Assignee:** ANSVK  
**Priority:** High  
**Estimated Time:** 8 hours

---

## Description

Analyze the current single-tenant architecture and assess the impact of transforming it into a multi-tenant system. This analysis identifies all code, database, and configuration components that require modification, estimates the effort and risk involved, and documents breaking changes.

This is a critical analysis phase that bridges requirements (Phase 1) and design (Phase 3). It answers the question: **What exactly needs to change to implement multi-tenancy, and what are the implications?**

**Key Questions to Answer:**
- Which files and modules need modification?
- What breaking changes will occur?
- What is the blast radius of this change?
- How many lines of code affected?
- What are the integration points with existing MS1-MS6 features?
- What testing is required to verify the changes?

---

## Success Criteria

- [ ] Current state analysis document written (`docs/analysis/multi-tenant-impact.md`)
- [ ] All affected files and modules identified and cataloged
- [ ] Breaking changes documented (API changes, database schema changes, etc.)
- [ ] Effort estimation complete (hours per component)
- [ ] Risk assessment complete (what could go wrong)
- [ ] Integration impact with MS1-MS6 analyzed
- [ ] Testing requirements identified
- [ ] Migration path from single-tenant to multi-tenant defined

---

## Tasks

### Current State Analysis
- [ ] Inventory all database tables (count: 19 requiring tenant_id)
- [ ] Inventory all repository layer files
- [ ] Inventory all service layer files
- [ ] Inventory all HTTP handlers
- [ ] Inventory all middleware components
- [ ] Inventory all test files requiring updates

### Impact Assessment
- [ ] Identify breaking changes to database schema
- [ ] Identify breaking changes to APIs (if any)
- [ ] Identify breaking changes to authentication flow
- [ ] Identify integration points with MS2 (Authentication)
- [ ] Identify integration points with MS3 (RBAC)
- [ ] Identify integration points with MS6 (Audit, MFA, Break-glass)
- [ ] Assess backward compatibility requirements

### Effort Estimation
- [ ] Estimate hours for database migrations
- [ ] Estimate hours for repository layer changes
- [ ] Estimate hours for middleware implementation
- [ ] Estimate hours for authentication changes
- [ ] Estimate hours for testing
- [ ] Total effort estimate with confidence level

### Risk Analysis
- [ ] Identify high-risk changes (data integrity, security)
- [ ] Identify medium-risk changes (performance, complexity)
- [ ] Identify low-risk changes (additive changes)
- [ ] Document mitigation strategies for high-risk items
- [ ] Identify rollback scenarios

### Documentation
- [ ] Write comprehensive impact analysis in `docs/analysis/multi-tenant-impact.md`
- [ ] Create affected files matrix (file → changes needed)
- [ ] Create effort estimation spreadsheet
- [ ] Create risk register

---

## Dependencies

**Requires:**
- Phase 1 Requirements complete (#093-#096) ✅ Done

**Blocks:**
- Issue #098: RLS vs Application-Level Isolation Analysis
- Issue #099: Migration Strategy Analysis
- Issue #100: Tenant Database Schema Design (Phase 3)

---

## Notes

**2024-12-08:** Issue created. This analysis is critical for accurate project planning and risk management. Must be thorough to prevent surprises during implementation.

**Files Known to Require Changes (from Phase 1 requirements):**

**Database Layer:**
- `internal/database/migrations/` - New migration 00008_add_tenants.sql
- All existing migrations may need review for tenant_id addition

**Repository Layer (19 tables):**
- `internal/patient/postgres/repository.go` - Add tenant context
- `internal/auth/postgres/user_repository.go` - Add tenant context
- `internal/visit/postgres/repository.go` - Add tenant context
- `internal/mfa/postgres/repository.go` - Add tenant context
- `internal/breakglass/postgres/repository.go` - Add tenant context
- All other repository files for MS1-MS6 entities

**Service Layer:**
- `internal/auth/service.go` - Add tenant validation to login
- `internal/patient/service.go` - Pass context through
- `internal/visit/service.go` - Pass context through
- All service files need context.Context propagation

**Web Layer:**
- `internal/web/middleware.go` - New tenant context middleware
- `internal/web/session.go` - Add tenant_id to session
- `internal/web/handlers/*.go` - All handlers need context extraction
- `internal/web/web.go` - Register tenant middleware

**Domain Layer:**
- `internal/domain/*.go` - Verify all domain entities have tenant_id

**Testing:**
- All repository tests need multi-tenant test cases
- All integration tests need tenant isolation verification
- New cross-tenant access prevention tests

**Configuration:**
- Environment variables for default tenant (development)
- Configuration for RLS policy enforcement

---

## Decision Log

**2024-12-08:** Decided to perform comprehensive impact analysis before proceeding to design phase. This follows MS6 retrospective lesson: "thorough planning prevents implementation rework."

---

## Related Documents

**Requirements (Phase 1):**
- Multi-Tenant Architecture Overview (`docs/requirements/multi-tenant-overview.md`)
- Tenant Data Model Requirements (`docs/requirements/tenant-data-model.md`)
- Data Isolation & Security Requirements (`docs/requirements/data-isolation-security.md`)
- Tenant Authentication & Context Requirements (`docs/requirements/tenant-authentication-context.md`)

**To Be Created:**
- `docs/analysis/multi-tenant-impact.md` (deliverable for this issue)

**Existing Codebase:**
- MS1 Patient Module (`internal/patient/`)
- MS2 Authentication (`internal/auth/`)
- MS3 RBAC (`internal/rbac/`)
- MS5 Visit Module (`internal/visit/`)
- MS6 Operational Maturity (`internal/mfa/`, `internal/breakglass/`, `internal/audit/`)

---

## Status History

- 2024-12-08: Created (🔴 To Do)
