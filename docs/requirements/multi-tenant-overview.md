# Multi-Tenant Architecture Overview - Requirements

**Document Type:** Requirements Specification  
**Milestone:** MS7 Phase 1 (Data Isolation)  
**Issue:** #093  
**Author:** ANSVK  
**Created:** 2024-12-08  
**Status:** Draft

---

## Executive Summary

This document defines the requirements for transforming the Clinic EMR from a single-tenant application into a **multi-tenant SaaS platform** with complete data isolation. This transformation enables the EMR to serve multiple independent clinics from a single application instance while maintaining cryptographic separation of each clinic's data.

**Key Requirements:**
- Each tenant (clinic) has completely isolated data - Tenant A cannot access Tenant B's data
- Database-level isolation using PostgreSQL Row-Level Security (RLS)
- Tenant-scoped authentication and session management
- Zero cross-tenant data leakage (security audit verified)
- Minimal performance overhead (< 5% query slowdown)

**Strategic Goal:** Enable white-label SaaS deployment where multiple clinics share infrastructure while maintaining complete independence of their patient records, user accounts, and clinical data.

---

## Business Context and Goals

### Why Multi-Tenant Now?

**Current State (MS1-MS6):**
- Single-tenant architecture: One clinic per deployment
- Each clinic requires separate:
  - Application instance
  - Database server
  - Infrastructure and maintenance
  - Updates and patches
- High operational overhead for SaaS deployment
- Cannot scale to serve multiple clinics economically

**Future Vision (MS7-MS9):**
- Multi-tenant SaaS platform: Multiple clinics per deployment
- Shared infrastructure with isolated data
- Centralized updates and maintenance
- White-label branding per clinic
- Subscription tiers and billing

### Business Goals

1. **Enable SaaS Business Model**
   - Serve 10-100+ clinics from single deployment
   - Reduce infrastructure costs by 80%
   - Centralized maintenance and updates
   - Faster onboarding for new clinics

2. **White-Label EMR Platform**
   - Each clinic has branded experience (MS8)
   - Customizable features per clinic (MS9)
   - Clinic independence and data sovereignty

3. **Scalability and Efficiency**
   - Add new clinics without new infrastructure
   - Shared compute resources
   - Economies of scale

4. **Maintainability**
   - Single codebase for all clinics
   - Centralized bug fixes and security patches
   - Reduced operational complexity

---

## What is Multi-Tenancy?

### Definition

**Multi-tenancy** is an architecture where a single instance of an application serves multiple independent organizations (tenants), with each tenant's data logically isolated from all other tenants.

**In this EMR context:**
- **Tenant** = A clinic (independent healthcare facility)
- **Data Isolation** = Clinic A's patient records are completely separate from Clinic B's
- **Shared Infrastructure** = Both clinics use the same application instance and database server

### Multi-Tenancy vs Single-Tenancy

| Aspect | Single-Tenant (Current) | Multi-Tenant (Target) |
|--------|------------------------|----------------------|
| **Deployment** | One application instance per clinic | One application instance for all clinics |
| **Database** | Separate database per clinic | Shared database with tenant_id isolation |
| **Infrastructure** | Dedicated per clinic | Shared across all clinics |
| **Updates** | Each clinic updated independently | All clinics updated together |
| **Cost** | High per-clinic cost | Economies of scale |
| **Isolation** | Physical (separate servers) | Logical (Row-Level Security) |
| **Onboarding** | Hours to days (provision infrastructure) | Minutes (create tenant record) |

### Multi-Tenancy Models

Three common approaches to multi-tenant data isolation:

1. **Separate Database per Tenant**
   - Each tenant gets its own database
   - Strongest isolation, highest resource usage
   - Complex to maintain (100 tenants = 100 databases)

2. **Shared Database, Separate Schema per Tenant**
   - Each tenant gets its own schema within shared database
   - Moderate isolation, moderate resource usage
   - Complex schema management

3. **Shared Database, Shared Schema with Tenant ID** ⭐ **OUR APPROACH**
   - All tenants share tables, filtered by tenant_id column
   - Database enforces isolation via Row-Level Security (RLS)
   - Most efficient, requires careful security design
   - PostgreSQL RLS provides database-level enforcement

**Decision Rationale (Decision #006):**
- Chosen approach: Shared database with tenant_id + RLS policies
- Provides strong isolation with minimal operational overhead
- Scales to hundreds of tenants efficiently
- RLS enforcement cannot be bypassed by application bugs

---

## Phase 1 Scope: Data Isolation

MS7 is **Phase 1 of 3** in the multi-tenant rollout (Decision #006):

### MS7 (Phase 1): Data Isolation ⭐ **THIS MILESTONE**

**Objective:** Add tenant_id to all tables and enforce isolation at database level

**Deliverables:**
- Tenant entity and database schema
- `tenant_id` column on all tables (patients, users, visits, audit logs, etc.)
- PostgreSQL Row-Level Security (RLS) policies on all tables
- Tenant-scoped authentication (login associates session with tenant)
- Tenant context middleware (propagates tenant_id to queries)
- Tenant management API (create, list, deactivate tenants)
- Security audit (zero cross-tenant leakage findings)

**NOT in Phase 1:**
- Tenant branding (logos, colors) → MS8
- Feature toggles per tenant → MS9
- Subscription billing → MS9
- Subdomain routing (tenant1.emr.com) → MS8

### MS8 (Phase 2): Branding & Customization

**Objective:** White-label UI per tenant

**Deliverables:**
- Tenant logo and color scheme customization
- Tenant-specific clinic name and contact info
- Customizable welcome messages and help text

### MS9 (Phase 3): Feature Toggles & Billing

**Objective:** Subscription tiers and usage-based billing

**Deliverables:**
- Feature flags per tenant (enable/disable modules)
- Subscription tier management (Basic, Professional, Enterprise)
- Usage tracking and billing integration

---

## Detailed Requirements

### FR-1: Tenant Entity

**Requirement:** The system shall maintain a `tenants` table with the following attributes:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | UUID | Yes | Unique tenant identifier |
| `name` | VARCHAR(200) | Yes | Clinic name (not necessarily unique) |
| `subdomain` | VARCHAR(63) | No | Future subdomain (tenant1.emr.com) |
| `status` | VARCHAR(20) | Yes | active, suspended, deleted |
| `created_at` | TIMESTAMP | Yes | Tenant creation time |
| `updated_at` | TIMESTAMP | Yes | Last modification time |
| `metadata` | JSONB | No | Flexible storage for future fields |

**Constraints:**
- `subdomain` must be unique (if provided)
- `status` must be one of: active, suspended, deleted
- Soft delete only (status = deleted, row preserved for audit)

### FR-2: Tenant-Scoped Data

**Requirement:** All domain entities shall reference a tenant:

**Tables requiring tenant_id:**
- `users` - Staff accounts belong to a tenant
- `user_roles` - Role assignments are tenant-scoped
- `user_mfa` - MFA settings are tenant-scoped
- `patients` - Patients belong to exactly one tenant
- `patient_revisions` - Patient history is tenant-scoped
- `visits` - Encounters belong to tenant's patients
- `vital_signs` - Clinical data is tenant-scoped
- `soap_notes` - Clinical documentation is tenant-scoped
- `audit_logs` - Audit entries must track tenant context
- `emergency_access_sessions` - Break-glass sessions are tenant-scoped
- All other domain tables

**Exceptions (tenant_id NOT required):**
- System configuration tables (e.g., RBAC permission definitions)
- Migration tracking tables
- Database metadata tables

### FR-3: Row-Level Security (RLS)

**Requirement:** PostgreSQL Row-Level Security policies shall enforce tenant isolation

**RLS Policy Requirements:**
1. All SELECT queries must filter by `tenant_id = current_setting('app.current_tenant_id')`
2. All INSERT queries must set `tenant_id` to current tenant
3. UPDATE and DELETE queries must filter by tenant_id
4. Policies must be FORCE (cannot be bypassed by superuser in app context)
5. Default deny: If no matching policy, query returns no rows

**Example RLS Policy (patients table):**
```sql
CREATE POLICY tenant_isolation_policy ON patients
  USING (tenant_id = current_setting('app.current_tenant_id')::uuid);
```

### FR-4: Tenant-Scoped Authentication

**Requirement:** User authentication shall establish tenant context

**Authentication Flow:**
1. User enters username/password
2. System looks up user and their tenant_id
3. If authentication succeeds, session stores:
   - `user_id`
   - `tenant_id`
   - `roles` (tenant-scoped roles from MS3 RBAC)
4. All subsequent requests in that session operate within tenant context

**Security Requirements:**
- Users belong to exactly one tenant (users.tenant_id NOT NULL)
- Cannot change tenant_id during session
- Cannot authenticate as user from different tenant
- Session hijacking must not allow cross-tenant access

### FR-5: Tenant Context Propagation

**Requirement:** Tenant context shall propagate from HTTP request to database query

**Propagation Chain:**
1. **HTTP Middleware:** Extracts tenant_id from session
2. **Context Injection:** Injects tenant_id into Go context.Context
3. **Database Connection:** Sets PostgreSQL session variable `app.current_tenant_id`
4. **RLS Enforcement:** Database automatically filters queries by tenant_id

**Error Handling:**
- Missing tenant_id in session → HTTP 401 Unauthorized
- Invalid tenant_id (not found, suspended, deleted) → HTTP 403 Forbidden
- Database query without tenant context → Query fails (RLS policy blocks)

### FR-6: Tenant Management API

**Requirement:** System shall provide API for tenant CRUD operations

**Operations:**
- `POST /api/admin/tenants` - Create new tenant
- `GET /api/admin/tenants` - List all tenants (super-admin only)
- `GET /api/admin/tenants/:id` - Get tenant details
- `PATCH /api/admin/tenants/:id` - Update tenant metadata
- `DELETE /api/admin/tenants/:id` - Soft-delete tenant (status = deleted)

**Access Control:**
- Only super-admin role can create/list/delete tenants
- Tenant admins can view/update their own tenant only

### FR-7: Performance Requirements

**Requirement:** Multi-tenant architecture shall not degrade performance

**Performance Targets:**
- Query overhead: < 5% slowdown vs single-tenant
- Login time: < 100ms additional overhead for tenant context
- Database size: < 10% increase for tenant metadata

**Optimization Requirements:**
- Proper indexes on all tenant_id columns
- RLS policy efficiency (query planner optimization)
- Connection pooling respects tenant context

### FR-8: Security Requirements

**Requirement:** Zero cross-tenant data leakage

**Security Verification:**
- Automated tests: Attempt cross-tenant access in every API endpoint
- Manual penetration testing: Try to bypass RLS policies
- Code review: Verify all queries are tenant-scoped
- Security audit: Independent verification before MS7 completion

**Security Threats to Prevent:**
- SQL injection bypassing RLS
- Session manipulation to change tenant_id
- Privilege escalation to super-admin
- Direct database access bypassing application
- Timing attacks to infer other tenant data

### FR-9: Migration Requirements

**Requirement:** Existing single-tenant data shall migrate to multi-tenant schema

**Migration Strategy:**
1. Create default tenant record (id = UUID, name = "Default Clinic")
2. Add tenant_id columns to all tables (nullable initially)
3. Backfill tenant_id with default tenant UUID
4. Make tenant_id NOT NULL
5. Create RLS policies
6. Enable RLS on all tables
7. Verify isolation in test environment
8. Deploy to production

**Rollback Requirements:**
- Rollback script available to disable RLS
- Rollback preserves all data
- Rollback testing required before deployment

---

## Success Criteria

MS7 Phase 1 is complete when:

1. ✅ **Data Isolation Complete**
   - All tables have tenant_id column (UUID type, NOT NULL)
   - RLS policies created and enabled on all tenant-aware tables
   - Zero cross-tenant data leakage findings in security audit

2. ✅ **Authentication Working**
   - Users authenticate within their tenant context
   - Session stores and propagates tenant_id correctly
   - Cannot access data from other tenants

3. ✅ **Performance Acceptable**
   - Query overhead < 5% vs baseline
   - Proper indexes created on tenant_id columns
   - No significant performance degradation

4. ✅ **API Functional**
   - Tenant management API working (create, list, update, delete)
   - Super-admin can manage tenants
   - Regular users operate within their tenant only

5. ✅ **Testing Complete**
   - Unit tests: Tenant isolation in repository layer
   - Integration tests: Multi-tenant scenarios
   - Security audit: Penetration testing passed
   - Performance tests: Benchmarks met

6. ✅ **Documentation Complete**
   - Architecture documentation
   - Database schema documentation
   - API documentation
   - Administrator guide (how to create/manage tenants)
   - Migration guide (single-tenant to multi-tenant)

---

## Multi-Tenant Terminology Glossary

| Term | Definition |
|------|------------|
| **Tenant** | An independent organization (clinic) using the system. Data is isolated per tenant. |
| **Tenant ID** | UUID uniquely identifying a tenant. Added to all domain entity tables. |
| **Multi-Tenancy** | Architecture where one application instance serves multiple tenants with isolated data. |
| **Data Isolation** | Guarantee that Tenant A cannot access Tenant B's data under any circumstances. |
| **Row-Level Security (RLS)** | PostgreSQL feature that filters query results based on policies. Used to enforce tenant isolation. |
| **Tenant Context** | The current tenant_id associated with an HTTP request or database session. |
| **Context Propagation** | Passing tenant_id from HTTP layer → middleware → business logic → database. |
| **Tenant-Scoped** | An entity or operation that belongs to a specific tenant (e.g., tenant-scoped user = user belongs to tenant). |
| **Cross-Tenant Access** | Unauthorized attempt to access data from a different tenant. Must be prevented. |
| **Super-Admin** | User role with global access across all tenants (for system administration only). |
| **Tenant Admin** | User role with admin privileges within their tenant only (cannot access other tenants). |
| **White-Label** | Customized branding (logo, colors, name) per tenant. Phase 2 (MS8) feature. |
| **Feature Toggle** | Ability to enable/disable features per tenant. Phase 3 (MS9) feature. |
| **Soft Delete** | Marking tenant as deleted (status = 'deleted') without removing database records. |

---

## Constraints and Assumptions

### Constraints

1. **PostgreSQL 17+ Required**
   - Row-Level Security requires PostgreSQL (not available in all databases)
   - RLS performance requires PostgreSQL 17+ optimizations

2. **UUID Type Consistency**
   - MS6 established UUID consistency throughout application
   - Tenant ID must be UUID (not integer) for security and scalability

3. **Backward Compatibility**
   - Existing single-tenant deployments must migrate smoothly
   - Development mode must work with single tenant (default tenant)

4. **HIPAA Compliance**
   - Multi-tenant architecture must maintain HIPAA compliance
   - Each tenant's PHI must be cryptographically separated
   - Audit logs must track tenant context

### Assumptions

1. **Clinics are Independent**
   - No shared patients between clinics
   - No shared staff accounts between clinics
   - No cross-clinic reporting (each clinic operates independently)

2. **Trust Boundary**
   - Application code is trusted (not malicious)
   - Database administrator is trusted (super-user access in production)
   - Hosting infrastructure is secure

3. **Growth Expectations**
   - Start with 1-10 tenants in first year
   - Scale to 50-100 tenants within 2-3 years
   - Design supports 1000+ tenants technically

---

## Related Documents

**Decision Records:**
- Decision #006: Multi-Tenant Architecture Strategy (`.pm/decisions/006-multi-tenant-strategy.md`)

**Milestone Plans:**
- Milestone 7 Plan (`.pm/milestones/milestone-7.md`)

**Issue Tracking:**
- Issue #093: Multi-Tenant Architecture Overview (this document)
- Issue #094: Tenant Data Model Requirements
- Issue #095: Data Isolation & Security Requirements
- Issue #096: Tenant Authentication & Context Requirements

**Existing Documentation:**
- MS1 Patient Module (single-tenant baseline)
- MS2 Authentication (session management)
- MS3 RBAC (role-based access control)

---

## Approval

**Requirements Status:** Draft  
**Review Date:** (pending)  
**Approved By:** (pending)  
**Approval Date:** (pending)

---

**Document Version:** 1.0  
**Last Updated:** 2024-12-08
