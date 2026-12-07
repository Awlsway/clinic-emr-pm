# Issue #094: MS7 SDLC1 Requirements 02 - Tenant Data Model Requirements

**Status:** 🔴 To Do  
**Branch:** main  
**Milestone:** Milestone 7: Multi-Tenant Architecture - Phase 1  
**Created:** 2024-12-08  
**Updated:** 2024-12-08  
**Assignee:** ANSVK  
**Priority:** High  
**Estimated Time:** 6 hours

---

## Description

Define the tenant entity data model and its relationships to all other entities in the system. This includes specifying what attributes a tenant must have, how tenant metadata is stored, and how the tenant entity connects to users, patients, visits, audit logs, and all other domain entities.

The tenant entity is the **foundational data structure** for multi-tenant architecture. Every row in every tenant-aware table will reference a tenant via `tenant_id`. This requirements document defines what information we need to track about each tenant and how tenant relationships are structured.

**Key Questions to Answer:**
- What fields does the tenant entity need? (name, subdomain, status, metadata, etc.)
- How do tenants relate to users? (users belong to exactly one tenant)
- How do tenants relate to patients? (patients belong to exactly one tenant)
- What metadata do we need to track? (created date, subscription tier, settings)
- How do we handle tenant lifecycle? (creation, activation, deactivation, deletion)

---

## Success Criteria

- [ ] Tenant entity requirements document written (`docs/requirements/tenant-data-model.md`)
- [ ] Tenant entity fields and types defined (name, subdomain, status, metadata)
- [ ] Tenant-to-user relationship specified (one-to-many, cascade rules)
- [ ] Tenant-to-patient relationship specified (one-to-many, cascade rules)
- [ ] Tenant-to-all-entities relationship documented (complete entity relationship diagram)
- [ ] Tenant lifecycle states defined (pending, active, suspended, deleted)
- [ ] Tenant metadata requirements specified (settings, configuration, subscription info)
- [ ] Referential integrity rules documented (ON DELETE, ON UPDATE behavior)

---

## Tasks

- [ ] Define tenant entity core fields (id, name, subdomain, status, created_at, updated_at)
- [ ] Define tenant metadata fields (settings JSON, subscription tier, billing info)
- [ ] Document tenant-to-user relationship (users.tenant_id FK)
- [ ] Document tenant-to-patient relationship (patients.tenant_id FK)
- [ ] Document tenant-to-visit relationship (visits.tenant_id FK)
- [ ] Document tenant-to-audit relationship (audit_logs.tenant_id FK)
- [ ] Document tenant-to-all-entities relationships (complete list of affected tables)
- [ ] Define tenant lifecycle states (pending, active, suspended, deleted)
- [ ] Define referential integrity rules (what happens on tenant deletion)
- [ ] Create entity relationship diagram (ERD) for multi-tenant model
- [ ] Write requirements document in `docs/requirements/tenant-data-model.md`

---

## Dependencies

**Requires:**
- Issue #093: Multi-Tenant Architecture Overview (must complete first)

**Blocks:**
- Issue #095: Data Isolation & Security Requirements
- Issue #096: Tenant Authentication & Context Requirements
- Issue #100: Tenant Database Schema Design (Phase 3)

---

## Notes

**2024-12-08:** Issue created. This defines the tenant entity structure that will be implemented in Phase 4. Must consider all existing tables (from MS1-MS6) and how they will reference tenant_id.

**Existing Tables to Consider:**
- `users` (MS2) - authentication
- `user_roles` (MS3) - RBAC
- `patients` (MS1) - patient records
- `patient_revisions` (MS1) - patient history
- `visits` (MS5) - encounters
- `vital_signs` (MS5) - clinical data
- `soap_notes` (MS5) - clinical documentation
- `audit_logs` (MS2) - audit trail
- `user_mfa` (MS6) - MFA records
- `emergency_access_sessions` (MS6) - break-glass access
- And all other domain tables...

**Key Design Decisions Needed:**
- Should tenant subdomain be unique? (probably yes for white-label)
- Should tenant name be unique? (probably no, different tenants can have same clinic name)
- What happens to data when tenant is deleted? (soft delete vs hard delete)
- Do we need tenant hierarchy? (parent clinic with multiple branches?) - OUT OF SCOPE for Phase 1

---

## Decision Log

**2024-12-08:** Decided to include comprehensive entity relationship mapping in this requirements phase. This prevents missing tables during implementation.

---

## Related Documents

**To Be Created:**
- `docs/requirements/tenant-data-model.md` (deliverable for this issue)

**Existing References:**
- MS1-MS6 database schemas (all existing tables)
- Database migrations in `internal/database/migrations/` (00001-00007)

---

## Status History

- 2024-12-08: Created (🔴 To Do)
