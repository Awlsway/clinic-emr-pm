# Issue #100: MS7 SDLC3 Design 01 - Tenant Database Schema Design

**Status:** ✅ Done  
**Branch:** main  
**Milestone:** Milestone 7: Multi-Tenant Architecture - Phase 1  
**Created:** 2024-12-08  
**Updated:** 2024-12-08  
**Assignee:** ANSVK  
**Priority:** Critical  
**Estimated Time:** 12 hours

---

## Description

Design the complete database schema for multi-tenant architecture, including the tenants table, tenant_id columns on all 19 tables, indexes, constraints, and RLS policies. This design will be implemented in Phase 4 as SQL migration scripts.

**Deliverable:** Complete SQL DDL (Data Definition Language) ready for implementation.

---

## Success Criteria

- [ ] Database schema design document written (`docs/design/database-schema.md`)
- [ ] Complete SQL DDL for tenants table
- [ ] SQL DDL for adding tenant_id to all 19 tables
- [ ] Index strategy documented and designed
- [ ] Foreign key constraints designed
- [ ] RLS policy DDL for all 19 tables
- [ ] Migration scripts outlined (00008_add_tenants.sql structure)
- [ ] Rollback procedures documented
- [ ] Design reviewed and approved

---

## Tasks

### Tenants Table Design
- [ ] Define table structure (columns, types, constraints)
- [ ] Design indexes (status, subdomain)
- [ ] Document lifecycle states
- [ ] Design metadata/settings JSONB structure

### Tenant ID Columns
- [ ] Design tenant_id column spec (UUID NOT NULL)
- [ ] List all 19 tables requiring tenant_id
- [ ] Design foreign key constraints (ON DELETE behavior)
- [ ] Design cross-entity consistency checks

### Index Strategy
- [ ] Design single-column indexes (tenant_id)
- [ ] Design composite indexes (tenant_id + commonly queried columns)
- [ ] Estimate index sizes
- [ ] Document index naming conventions

### RLS Policy Design
- [ ] Design policy template (SELECT, INSERT, UPDATE, DELETE)
- [ ] Customize policies per table where needed
- [ ] Design session variable approach (app.current_tenant_id)
- [ ] Document FORCE RLS strategy

### Migration Script Structure
- [ ] Design migration 00008 structure
- [ ] Break into logical sections
- [ ] Design validation queries
- [ ] Design rollback script

---

## Related Documents

**Analysis (Phase 2):**
- Current State & Impact Assessment (`docs/analysis/multi-tenant-impact.md`)
- Migration Strategy (`docs/analysis/migration-strategy.md`)

**To Be Created:**
- `docs/design/database-schema.md` (deliverable)

---

## Status History

- 2024-12-08: Created (🔴 To Do)
- 2024-12-08: Completed - Database schema design document written (✅ Done)
