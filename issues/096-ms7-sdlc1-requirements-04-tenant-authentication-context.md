# Issue #096: MS7 SDLC1 Requirements 04 - Tenant Authentication & Context Requirements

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

Define how users authenticate within a tenant context and how tenant context propagates through the application. This requirements document specifies the user experience for tenant-scoped login, how the system maintains tenant context throughout a user session, and how the application ensures that all database queries and business logic operations are automatically scoped to the correct tenant.

**Key Questions to Answer:**
- How do users log in to their specific tenant? (tenant selection, subdomain routing)
- How is tenant context stored in the session?
- How does tenant context propagate through HTTP requests?
- How does tenant context reach the database layer? (middleware, context.Context)
- How do we prevent tenant context manipulation?
- What happens if tenant context is missing or invalid?

---

## Success Criteria

- [ ] Tenant authentication requirements document written (`docs/requirements/tenant-authentication-context.md`)
- [ ] Tenant-scoped login flow defined (user experience)
- [ ] Tenant context storage mechanism specified (session, JWT, database)
- [ ] Tenant context propagation architecture defined (middleware, context.Context)
- [ ] Tenant context validation requirements specified
- [ ] Cross-tenant access prevention in authentication layer documented
- [ ] Error handling for missing/invalid tenant context defined
- [ ] Super-admin role requirements specified (access all tenants vs tenant-scoped admin)
- [ ] Development mode requirements (default tenant for testing)

---

## Tasks

- [ ] Define tenant-scoped login user experience (login form with tenant selection)
- [ ] Research tenant identification methods (subdomain, tenant selector, URL param)
- [ ] Define tenant context storage in session (session.TenantID field)
- [ ] Define tenant context propagation mechanism (middleware → context.Context → repository)
- [ ] Document Go context.Context pattern for tenant ID
- [ ] Define tenant context validation (every request must have valid tenant)
- [ ] Define error responses for missing tenant context (HTTP 400 vs 500)
- [ ] Define super-admin role requirements (can access all tenants for support)
- [ ] Define development mode behavior (default tenant for local testing)
- [ ] Document integration with existing MS2 authentication
- [ ] Document integration with existing MS3 RBAC (tenant-scoped roles)
- [ ] Write requirements document in `docs/requirements/tenant-authentication-context.md`

---

## Dependencies

**Requires:**
- Issue #093: Multi-Tenant Architecture Overview
- Issue #094: Tenant Data Model Requirements
- Issue #095: Data Isolation & Security Requirements
- MS2 Authentication system ✅ Complete
- MS3 RBAC system ✅ Complete

**Blocks:**
- Issue #097: Current State & Impact Assessment (Phase 2)
- Issue #102: Tenant Context Middleware Design (Phase 3)
- Issue #107: Tenant Context Middleware Implementation (Phase 4)
- Issue #108: Tenant-Scoped Authentication Implementation (Phase 4)

---

## Notes

**2024-12-08:** Issue created. This defines how tenant context flows through the application from login to database query. Must integrate smoothly with existing MS2 authentication and MS3 RBAC systems.

**Integration Points:**
- **MS2 Authentication:** Login flow must add tenant context to session
- **MS3 RBAC:** Roles are already tenant-scoped (users.tenant_id), must ensure permissions respect tenant boundaries
- **MS6 Audit Logs:** All audit entries must include tenant_id

**Tenant Identification Options:**
1. **Subdomain routing:** `tenant1.emr.example.com`, `tenant2.emr.example.com` (FUTURE - MS8)
2. **Tenant selector:** User selects tenant from dropdown at login (Phase 1 approach)
3. **URL parameter:** `/login?tenant=abc123` (less secure, not recommended)
4. **Email domain mapping:** `user@clinic-a.com` → Tenant A (requires tenant-email mapping)

**Recommended Approach for Phase 1:**
- Tenant selector at login (user picks their clinic)
- Store tenant_id in session after successful authentication
- Middleware extracts tenant_id from session and injects into context.Context
- Repository layer reads tenant_id from context and applies to queries
- RLS policies provide database-level enforcement

**Super-Admin Role:**
- Need to decide: Should super-admins access all tenants or be tenant-scoped?
- **Option A:** Super-admin is global, can switch tenant context (for support/debugging)
- **Option B:** Super-admin is per-tenant, cannot access other tenants (more secure)
- **Recommendation:** Option B for Phase 1 (simpler, more secure), Option A for future support tools

---

## Decision Log

**2024-12-08:** Decided to use tenant selector at login for Phase 1. Subdomain routing deferred to MS8 (branding phase). This keeps Phase 1 focused on data isolation without additional infrastructure complexity.

---

## Related Documents

**To Be Created:**
- `docs/requirements/tenant-authentication-context.md` (deliverable for this issue)

**Existing References:**
- MS2 Authentication implementation (`internal/auth/`)
- MS3 RBAC implementation (`internal/rbac/`)
- MS2 Session management (`internal/web/session.go`)
- Go context.Context patterns (standard library)

**External References:**
- Go context.Context best practices: https://go.dev/blog/context
- Multi-tenant session management patterns

---

## Status History

- 2024-12-08: Created (🔴 To Do)
