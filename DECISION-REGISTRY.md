# Decision Registry - Clinic EMR Project

**Purpose:** Master index of all architectural and planning decisions  
**Last Updated:** 2024-12-08  
**Maintained By:** ANSVK (Project Manager)  
**Update Policy:** Batch update after each milestone or major decision

---

## Quick Navigation

- [Active Decisions](#active-decisions-implemented) - Approved and implemented
- [Approved Decisions](#approved-decisions-not-yet-implemented) - Approved but pending implementation
- [Deferred Decisions](#deferred-decisions-future) - Identified topics for future milestones
- [Implicit Decisions](#implicit-decisions-never-formally-documented) - Made but never documented
- [Decision by Category](#decisions-by-category) - Grouped by type
- [Decision Timeline](#decision-timeline) - Chronological order

---

## Active Decisions (Implemented)

Decisions that have been approved and fully implemented in the codebase.

| ID | Date | Title | Status | Impact | Milestone | File |
|----|------|-------|--------|--------|-----------|------|
| **#002** | 2026-11-22 | Authentication System Architecture | ✅ Implemented | High | MS2 | [002-authentication-approach.md](decisions/002-authentication-approach.md) |
| **#003** | 2026-11-25 | RBAC Lean Implementation with HL7/HIPAA | ✅ Implemented | High | MS3 | [#003_MS3_rbac-lean-implementation-approach.md](decisions/#003_MS3_rbac-lean-implementation-approach.md) |
| **#004** | 2026-11-26 | MS3 Streamlined Approach (15 Issues) | ✅ Implemented | Medium | MS3 | [#004_MS3_revised-streamlined-approach.md](decisions/#004_MS3_revised-streamlined-approach.md) |
| **#005** | 2024-12-05 | MS5/MS6 Sequencing (Clinical First) | ✅ Implemented | High | MS5/MS6 | [005-milestone-5-6-sequencing.md](decisions/005-milestone-5-6-sequencing.md) |
| **#007** | 2024-12-06 | Break-Glass Verification Method | ✅ Implemented | High | MS6 | [007-break-glass-verification-method.md](decisions/007-break-glass-verification-method.md) |
| **#008** | 2024-12-06 | Break-Glass Database Schema Strategy | ✅ Implemented | High | MS6 | [008-break-glass-database-schema.md](decisions/008-break-glass-database-schema.md) |
| **#009** | 2024-12-06 | Break-Glass Session Storage & Notifications | ✅ Implemented | Medium | MS6 | [009-break-glass-session-storage.md](decisions/009-break-glass-session-storage.md) |
| **#010** | 2024-12-09 | MS7 Multi-Tenant RLS Implementation Patterns | ✅ Implemented | Critical | MS7 | [010-ms7-rls-implementation-patterns.md](decisions/010-ms7-rls-implementation-patterns.md) |

**Total Active Decisions:** 8

---

## Approved Decisions (Not Yet Implemented)

Decisions that have been formally approved but are pending implementation.

| ID | Date | Title | Status | Impact | Milestone | File |
|----|------|-------|--------|--------|-----------|------|
| **#006** | 2024-12-05 | Multi-Tenant Architecture Strategy | ✅ Approved | High | MS7-MS9 | [006-multi-tenant-strategy.md](decisions/006-multi-tenant-strategy.md) |

**Total Approved Decisions:** 1

---

## Deferred Decisions (Future)

Topics identified for future decision-making, not yet formally decided.

| ID | Topic | Proposed For | Priority | Complexity | Notes |
|----|-------|--------------|----------|------------|-------|
| **TBD** | Visit Module FHIR Encounter Mapping | MS5 (Analysis) | 🔴 Critical | High | FHIR R4 Encounter resource structure and field mapping |
| **TBD** | SOAP Notes Data Model | MS5 (Design) | 🔴 Critical | Medium | Storage strategy for clinical documentation |
| **TBD** | Vital Signs Schema Design | MS5 (Design) | 🔴 Critical | Medium | Table structure and normal ranges |
| **TBD** | MFA Provider/Library Selection | MS6 (Analysis) | 🟡 High | Low | TOTP library choice (e.g., github.com/pquerna/otp) |
| **TBD** | Break-Glass Implementation Mechanism | MS6 (Design) | 🟡 High | High | Emergency access workflow and audit requirements |
| **TBD** | Audit Log UI Framework | MS6 (Design) | 🟡 High | Medium | Frontend framework for dashboard (vanilla JS vs. library) |
| **TBD** | MS4 Medium-Priority Fixes Schedule | Before Production | 🟢 Medium | Low | When to implement 10 remaining medium-priority items |

**Total Deferred Decisions:** 7

---

## Implicit Decisions (Never Formally Documented)

Decisions that were made during development but never received formal decision records. These should be documented if they become contentious or need to be revisited.

| Topic | Decision Made | When | Impact | Should Document? |
|-------|---------------|------|--------|------------------|
| **Tech Stack Selection** | Go 1.27+, PostgreSQL 17+ | Project Start | High | ✅ Yes - foundational |
| **Frontend Approach** | Server-rendered HTML templates (no SPA) | Project Start | High | ✅ Yes - affects all UI work |
| **FHIR Version** | FHIR R4 (4.0.1) | MS1 | Medium | ✅ Yes - affects interoperability |
| **Testing Strategy** | UAT-first with parallel subagent testing | MS1-MS3 | High | ✅ Yes - proven effective |
| **Documentation Structure** | Two-repo approach (PM + Technical) | MS1 | Medium | ⚠️ Maybe - working well |
| **Deployment Model (Initial)** | Single-clinic, on-premises or cloud | MS4 | Medium | ✅ Yes - now documented in #006 |
| **Reverse Proxy Choice** | Caddy (not Nginx/Traefik) | MS4 | Low | ⚠️ Maybe - technical preference |
| **Monitoring Stack** | Prometheus + Grafana + Alertmanager | MS4 | Medium | ⚠️ Maybe - standard choice |
| **Database Migration Tool** | Goose | MS1 | Low | ❌ No - implementation detail |

**Recommendation:** Create formal decision records for items marked "✅ Yes" if they ever need to be changed or explained to others.

---

## Decisions by Category

### 🏗️ Architecture Decisions

**Authentication & Authorization:**
- **#002** - Authentication system with bcrypt, sessions, CSRF protection, audit logging
- **#003** - RBAC with 7 staff roles, 175 permissions, HL7 FHIR CRUDE operations model
- **#006** - Multi-tenant architecture with 3-phase rollout (isolation → branding → toggles)
- **#010** - Multi-tenant RLS implementation patterns (SECURITY DEFINER, BeginTxWithTenant, superadmin middleware)

**Data Model:**
- **Implicit** - PostgreSQL as primary database
- **Implicit** - FHIR R4 (4.0.1) for patient data exports
- **Deferred (MS5)** - Visit/Encounter data model and FHIR mapping

**Security:**
- **#002** - Session-based authentication (not JWT)
- **#003** - HIPAA-compliant RBAC and audit logging
- **Deferred (MS6)** - MFA implementation approach
- **Deferred (MS6)** - Break-glass emergency access mechanism

**Deployment:**
- **Implicit** - Single-clinic deployment initially
- **#006** - Multi-tenant SaaS in MS7+ (data isolation → branding → feature toggles)

---

### 📋 Process Decisions

**Development Methodology:**
- **Implicit** - Strict 7-phase SDLC (Requirements → Analysis → Design → Implementation → Testing → Deployment → Review)
- **#004** - Streamlined approach: consolidated phases, focus on iterative testing
- **Implicit** - Parallel subagent testing for independent work streams

**Milestone Planning:**
- **#005** - Clinical features (MS5: Visits) before operational maturity (MS6: MFA/Break-glass)
- **#006** - Multi-tenant in MS7+ after clinical and operational features complete

**Testing Strategy:**
- **Implicit** - UAT-first approach with fictional data
- **Implicit** - Cross-platform validation (Windows development, Ubuntu deployment)
- **#004** - Parallel testing with specialized subagents

---

### 🔧 Technology Decisions

**Backend:**
- **Implicit** - Go 1.27+ as primary language
- **Implicit** - PostgreSQL 17+ as database
- **Implicit** - Goose for database migrations
- **Implicit** - Server-rendered HTML templates (no JavaScript framework)

**Security & Infrastructure (MS4):**
- **Implicit** - Caddy reverse proxy for HTTPS/TLS
- **Implicit** - Prometheus + Grafana + Alertmanager for monitoring
- **Implicit** - GPG for backup encryption

**Future Technology Choices:**
- **Deferred (MS5)** - Vital signs validation libraries
- **Deferred (MS6)** - TOTP library for MFA
- **Deferred (MS6)** - Frontend framework for audit log UI (if any)

---

### 📊 Product Decisions

**Feature Scope:**
- **#005** - Visit/Encounter module in MS5 (following original roadmap)
- **#006** - Multi-tenant capabilities in MS7-MS9 (not MS5-MS6)
- **Deferred** - Prescription management (future, after MS5)
- **Deferred** - Lab orders integration (future, after MS5)
- **Deferred** - Appointment scheduling (future)

**User Experience:**
- **Implicit** - 7 staff roles based on typical healthcare job functions
- **Implicit** - Unicode support without required family name
- **Implicit** - Flexible birth dates (year, year-month, or full date)

---

## Decision Timeline

Chronological view of all formal decisions:

```
2026-11-22 ─┬─ #002: Authentication System Architecture
            │
2026-11-25 ─┼─ #003: RBAC Lean Implementation
            │
2026-11-26 ─┼─ #004: MS3 Streamlined Approach
            │
            │  [MS1-MS4 Development Period]
            │
2026-12-05 ─┼─ #005: MS5/MS6 Sequencing (Clinical First)
            ├─ #006: Multi-Tenant Architecture Strategy
            │
2026-12-06 ─┼─ #007: Break-Glass Verification Method
            ├─ #008: Break-Glass Database Schema Strategy
            ├─ #009: Break-Glass Session Storage & Notifications
            │
            │  [MS6 Development Period]
            │
2024-12-09 ─┼─ #010: MS7 Multi-Tenant RLS Implementation Patterns
            │
            └─ [MS7+ Future Decisions]
```

---

## Decision Impact Matrix

Understanding which decisions affect which parts of the system:

| Decision | Database | Backend | Frontend | Security | Deployment | Testing |
|----------|----------|---------|----------|----------|------------|---------|
| **#002 Authentication** | ✅ High | ✅ High | ✅ Medium | ✅ Critical | ⚠️ Low | ✅ High |
| **#003 RBAC** | ✅ High | ✅ High | ✅ High | ✅ Critical | ⚠️ Low | ✅ High |
| **#004 Streamlined** | ❌ None | ❌ None | ❌ None | ❌ None | ❌ None | ✅ High |
| **#005 MS5/MS6 Seq** | ❌ None | ❌ None | ❌ None | ❌ None | ❌ None | ❌ None |
| **#006 Multi-Tenant** | ✅ Critical | ✅ High | ✅ Medium | ✅ High | ✅ High | ✅ High |
| **#010 RLS Patterns** | ✅ Critical | ✅ Critical | ⚠️ Low | ✅ Critical | ✅ Medium | ✅ High |

**Legend:** ✅ Impact exists, ❌ No impact, ⚠️ Minor impact

---

## How to Use This Registry

### For Project Planning
1. Check **Deferred Decisions** when planning a new milestone
2. Create decision records for topics marked as upcoming
3. Update **Approved Decisions** status as implementation progresses

### For Development
1. Reference **Active Decisions** to understand architectural constraints
2. Check **Implicit Decisions** when questioning "why did we choose this?"
3. Flag new decisions that should be documented

### For Onboarding
1. Read **Active Decisions** to understand current system architecture
2. Review **Decision Timeline** to understand project evolution
3. Check **Decisions by Category** for domain-specific choices

### Maintenance Schedule
- **After Each Decision:** Add to Deferred or Approved sections
- **After Implementation:** Move from Approved to Active
- **End of Each Milestone:** Batch update with new decisions and status changes
- **Quarterly:** Review Implicit Decisions for items that should be formalized

---

## Decision Statistics

**Total Decisions Tracked:** 17
- Formal Decision Records: 9 (002-010, excluding #001 and #006 from active)
- Implicit Decisions: 9
- Deferred Topics: 7

**By Status:**
- ✅ Implemented: 8 (002, 003, 004, 005, 007, 008, 009, 010)
- ✅ Approved (Pending): 1 (006)
- 🟡 Deferred: 7
- 📝 Implicit: 9

**By Impact:**
- 🔴 Critical: 4 (Authentication, RBAC, Multi-Tenant Strategy, RLS Patterns)
- 🟡 High: 7
- 🟢 Medium: 7
- ⚪ Low: 4

**By Milestone:**
- MS2: 1 decision
- MS3: 2 decisions
- MS4: 0 formal decisions (3 implicit)
- MS5-MS6: 1 decision (sequencing)
- MS6: 3 decisions (break-glass features)
- MS7: 2 decisions (strategy #006, implementation patterns #010)
- MS8-MS9: 0 (multi-tenant phases 2-3)
- Future: 7 deferred topics

---

## Related Documents

**Decision Records Folder:** [.pm/decisions/](decisions/)
- Individual decision documents with full context, options, and rationale

**Milestone Plans:** [.pm/milestones/](milestones/)
- Milestone-specific scope and delivery plans

**Project Board:** [.pm/overview/project-board.md](overview/project-board.md)
- Current project status and active work

**Meeting Notes:** [.pm/meetings/](meetings/)
- Discussion context leading to decisions

---

## Notes for Future Maintainers

**Decision Numbering:**
- Currently using sequential numbers (002, 003, 004, 005, 006)
- #001 is missing (possibly never created, or numbering started at 002)
- Some decisions use prefix format: `#NNN_MSX_topic.md`
- Keep numbering sequential; use lowest available number for new decisions

**What Requires a Decision Record:**
- Architectural choices with long-term impact
- Changes affecting multiple milestones or modules
- Technology selections (libraries, frameworks, tools)
- Process changes in SDLC methodology
- Major scope or sequencing decisions

**What Doesn't Require a Decision Record:**
- Implementation details (which variable name to use)
- Tactical bug fixes
- Routine maintenance choices
- Decisions easily reversible without code changes

---

**Registry Maintained By:** ANSVK (Project Manager)  
**Last Reviewed:** 2026-12-05  
**Next Review:** After MS5 completion or upon next major decision  
**Version:** 1.0
