# Decision: Multi-Tenant Architecture Strategy

**Date:** 2026-12-05  
**Branch:** main  
**Decision Maker:** ANSVK  
**Status:** ✅ Approved  
**Related Issue:** N/A (strategic planning decision)  
**Related Milestone:** MS7 (Data Isolation), MS8 (Branding), MS9 (Feature Toggles)  
**Implementation Timeline:** Post-MS6 (Q2-Q3 2027 estimated)

---

## Context

After completing Milestone 4 (Production Readiness), the project has a solid single-clinic EMR system with authentication, RBAC, and production infrastructure. During early planning, a "white-label" or multi-tenant deployment concept was identified for future growth.

**Current State:**
- Single-clinic deployment model (on-premises or single-tenant cloud)
- Production-ready for individual clinic deployment
- No multi-tenant capabilities
- Each clinic requires separate installation/instance

**Business Drivers:**
- **Scalability:** As the project grows, managing individual installations becomes unsustainable
- **Cost Efficiency:** Multi-tenant SaaS reduces per-clinic infrastructure and maintenance costs
- **Market Opportunity:** Healthcare SaaS is a proven business model (see: Practice Fusion, athenahealth, DrChrono)
- **Learning Goals:** Technical interest in data isolation, theming systems, and feature flag architecture

**Strategic Question:**
Should the system support multiple clinics on a single installation, and if so, what capabilities should be prioritized?

**Existing Documentation:**
- `.pm/deployment/customer-clinic-hosting-guide.md` - Comprehensive deployment models analysis
- `.pm/deployment/solo-developer-deployment-guide.md` - Single-clinic deployment procedures
- Original MS4 planning mentioned "white-label configuration system" (deferred)

**Trigger for This Decision:**
- MS5/MS6 sequencing decision (#005) established clinical and operational features come first
- Need to document multi-tenant strategy now to avoid forgetting it
- Provides roadmap clarity for MS7+

---

## Options Considered

### Option A: Never Go Multi-Tenant (Single-Clinic Forever)

**Description:** Continue with single-clinic deployment model indefinitely. Each clinic gets their own installation (on-premises or dedicated cloud instance).

**Pros:**
- ✅ Simplest architecture (no complexity)
- ✅ Complete data isolation by default (physical separation)
- ✅ Each clinic can customize their instance fully
- ✅ No cross-clinic data leakage risk
- ✅ Easier compliance (each clinic controls their data)
- ✅ No multi-tenant code complexity

**Cons:**
- ❌ Each deployment is manual work (time-consuming)
- ❌ Updates must be applied to each instance separately
- ❌ Higher per-clinic infrastructure costs
- ❌ Difficult to scale beyond 10-20 clinics
- ❌ No economies of scale
- ❌ Support complexity (managing different versions)
- ❌ No learning opportunity for multi-tenant architecture

**Cost/Effort:** Low ongoing development, high operational overhead

**Use Case:** Boutique consulting model, enterprise-only clients with deep pockets

---

### Option B: Big Bang Multi-Tenant (All Features at Once)

**Description:** Implement data isolation, custom branding, and feature toggles simultaneously in a single large milestone.

**Pros:**
- ✅ Complete multi-tenant solution delivered at once
- ✅ No intermediate states or partial implementations
- ✅ All capabilities available immediately
- ✅ Single migration from single-tenant to multi-tenant

**Cons:**
- ❌ Extremely large milestone (15-20 weeks estimated)
- ❌ High risk (all-or-nothing approach)
- ❌ Long time before any multi-tenant value realized
- ❌ Difficult to test incrementally
- ❌ Scope creep risk (too much in one milestone)
- ❌ Hard to course-correct mid-implementation

**Cost/Effort:** 15-20 weeks (3-5 months) in one milestone

**Use Case:** When you have a launch deadline requiring full multi-tenant immediately

---

### Option C: Phased Multi-Tenant Rollout (3 Phases)

**Description:** Implement multi-tenant capabilities in three sequential phases, each building on the previous:

1. **Phase 1 (MS7): Data Isolation Foundation** - Core multi-tenant architecture
2. **Phase 2 (MS8): White-Label Branding** - Tenant-specific appearance
3. **Phase 3 (MS9): Feature Toggles & Tiers** - Flexible pricing and capabilities

**Pros:**
- ✅ Incremental value delivery (can deploy after each phase)
- ✅ Lower risk (smaller milestones, easier to test)
- ✅ Learn from each phase before next
- ✅ Can adjust priorities based on customer feedback
- ✅ Each phase is independently useful
- ✅ Technical dependencies respected (foundation → enhancements)
- ✅ Aligns with learning goals (master each layer before next)

**Cons:**
- ❌ Longer overall timeline (3 separate milestones)
- ❌ Intermediate states might not be "sellable" (Phase 1 has no branding)
- ❌ Potential rework if design changes between phases
- ❌ Requires careful phase boundary planning

**Cost/Effort:** 
- Phase 1: 4-6 weeks
- Phase 2: 2-3 weeks  
- Phase 3: 4-6 weeks
- **Total: 10-15 weeks across 3 milestones**

**Use Case:** Gradual market entry, learning project, risk-averse approach

---

### Option D: MVP Multi-Tenant Only (Data Isolation, No Customization)

**Description:** Implement only Phase 1 (data isolation) and stop there. All clinics use the same branding and features.

**Pros:**
- ✅ Fastest path to multi-tenant
- ✅ Simplest architecture (no customization complexity)
- ✅ Lowest ongoing maintenance
- ✅ Easiest testing (no variants)
- ✅ Sufficient for some markets (small clinics don't care about branding)

**Cons:**
- ❌ All clinics look identical (no white-label)
- ❌ No pricing tier differentiation
- ❌ Less competitive vs. customizable solutions
- ❌ Might miss learning opportunities (branding, feature flags)
- ❌ Hard to add branding/toggles later (design assumptions baked in)

**Cost/Effort:** 4-6 weeks (Phase 1 only)

**Use Case:** When speed-to-market is critical and customers don't need customization

---

## Decision

**Selected Option:** **Option C - Phased Multi-Tenant Rollout (3 Phases)**

**Rationale:**

1. **Technical Dependency Order:** Data isolation MUST come before branding/toggles
   - Branding requires knowing which tenant is making the request
   - Feature toggles require knowing tenant entitlements
   - Cannot implement layers 2-3 without layer 1

2. **Risk Management:** Three smaller milestones are less risky than one large one
   - Each phase can be tested independently
   - Can course-correct between phases
   - Fail early if multi-tenant proves unneeded

3. **Learning Goals:** Project owner expressed interest in all three technical aspects
   - Phase 1: Database design, security architecture
   - Phase 2: UI/UX theming, dynamic styling
   - Phase 3: Configuration management, feature flag systems

4. **Market Flexibility:** Can deploy after any phase depending on market needs
   - Phase 1 MVP good enough for price-sensitive small clinics
   - Phase 2 needed for brand-conscious corporate clients
   - Phase 3 enables tiered pricing if market supports it

5. **Aligns with Project Evolution:**
   - MS5-MS6: Complete single-clinic product (clinical + operational)
   - MS7-MS9: Transform to multi-tenant SaaS platform
   - Clean separation between "product features" and "platform capabilities"

6. **Incremental Value:** Each phase delivers usable functionality
   - After MS7: Can serve multiple clinics (even without branding)
   - After MS8: Competitive white-label solution
   - After MS9: Full SaaS platform with flexible pricing

7. **Deferred Until Right Time:** Single-clinic sufficient for MS5-MS6
   - Visit/Encounter module (MS5) doesn't need multi-tenant
   - Operational maturity (MS6) doesn't need multi-tenant
   - Multi-tenant in MS7+ after core product complete

---

## Implementation Plan

### **Phase 1: Data Isolation Foundation (Milestone 7)**

**Goal:** Multiple clinics can safely use the same application instance

**Timeline:** 4-6 weeks (estimated 15-20 issues)

**Scope:**
- [ ] Add `clinic_id` column to ALL tables (patients, users, visits, etc.)
- [ ] Create `clinics` table (tenant registry)
- [ ] Modify authentication to capture clinic context
- [ ] Update ALL queries to filter by `clinic_id`
- [ ] Add database constraints to prevent cross-clinic data leakage
- [ ] Extend RBAC to enforce clinic boundaries (users cannot access other clinic's data)
- [ ] Update audit logging to track tenant context
- [ ] Tenant-aware database migrations
- [ ] Multi-tenant test suite (validate isolation)
- [ ] Documentation: Multi-tenant architecture guide

**Key Deliverables:**
- Database schema with `clinic_id` throughout
- Tenant-aware middleware
- Clinic management API (create/read/update/deactivate clinics)
- Multi-tenant testing framework
- Security audit (zero cross-clinic leakage)

**Success Criteria:**
- 10+ test clinics can operate on single instance
- Zero cross-clinic data leakage (verified by penetration test)
- Performance within 10% of single-tenant baseline
- All existing features work correctly with clinic_id filtering

**Technical Challenges:**
- Retrofitting clinic_id to 30+ existing tables
- Ensuring every query includes clinic_id filter
- Database migration strategy (existing single-clinic data)
- Testing combinatorial explosion (N clinics × M roles × P operations)

**Output State:** System can serve multiple clinics, but all look identical (no branding yet)

---

### **Phase 2: White-Label Branding (Milestone 8)**

**Goal:** Each clinic has their own visual identity and branding

**Timeline:** 2-3 weeks (estimated 8-12 issues)

**Scope:**
- [ ] Create `clinic_config` table (logo URL, colors, clinic name, tagline)
- [ ] Logo upload and storage (filesystem or S3)
- [ ] Dynamic CSS/theme loading based on `clinic_id`
- [ ] Customizable color scheme (primary, secondary, accent colors)
- [ ] Clinic name throughout UI (header, footer, page titles)
- [ ] Branded email templates (password reset, notifications)
- [ ] Branded PDF exports (patient reports, FHIR exports)
- [ ] Login page customization (clinic logo on login screen)
- [ ] Admin UI for branding configuration
- [ ] Documentation: White-label branding guide

**Key Deliverables:**
- Clinic configuration management UI
- Dynamic theming system
- Branded templates (email, PDF)
- Logo upload and management
- Branding API for programmatic configuration

**Success Criteria:**
- Each clinic can upload logo and choose colors
- UI reflects clinic's branding throughout application
- Emails and PDFs include clinic branding
- Branding changes apply immediately (no deployment needed)
- Mobile-responsive with custom themes

**Technical Challenges:**
- CSS variable injection for dynamic theming
- Logo sizing and format handling (various image types)
- Email template customization (HTML + text versions)
- PDF branding (reports, FHIR exports)
- Performance (no additional latency for themed pages)

**Output State:** Each clinic's users see their clinic's branding, logo, and colors throughout the application

---

### **Phase 3: Feature Toggles & Pricing Tiers (Milestone 9)**

**Goal:** Different clinics can have different features enabled based on pricing tier

**Timeline:** 4-6 weeks (estimated 15-20 issues)

**Scope:**
- [ ] Feature flag infrastructure (feature definitions, tenant entitlements)
- [ ] Create `features` table (feature catalog)
- [ ] Create `clinic_features` table (tenant entitlements)
- [ ] Pricing tier definitions (Basic, Pro, Enterprise)
- [ ] UI adapts to available features (hide disabled features)
- [ ] Feature-aware RBAC (permissions + feature entitlements)
- [ ] Admin UI for feature management
- [ ] Subscription/billing integration hooks (for future billing system)
- [ ] Feature usage analytics
- [ ] Documentation: Feature flag architecture

**Key Deliverables:**
- Feature flag system
- Pricing tier definitions
- Tenant entitlement management
- Feature-aware UI rendering
- Admin feature management dashboard
- Feature usage reporting

**Success Criteria:**
- 3+ pricing tiers defined (Basic, Pro, Enterprise)
- UI correctly hides disabled features
- Users cannot access features not in their tier (enforced at API level)
- Feature changes apply immediately without code deployment
- Zero security bypasses (feature checks enforced server-side)

**Technical Challenges:**
- Feature flag architecture (avoid spaghetti code)
- Testing matrix explosion (N tiers × M features × P roles)
- UI conditional rendering (hide vs. disable vs. upgrade prompts)
- Billing system integration (how to charge for feature changes)
- Feature dependencies (Feature B requires Feature A)

**Pricing Tier Example:**

| Feature | Basic | Pro | Enterprise |
|---------|-------|-----|------------|
| Patient Management | ✅ | ✅ | ✅ |
| Visit/Encounter | ✅ | ✅ | ✅ |
| RBAC (3 roles) | ✅ | - | - |
| RBAC (7 roles) | - | ✅ | ✅ |
| Audit Log UI | - | ✅ | ✅ |
| MFA | - | ✅ | ✅ |
| FHIR Export | - | ✅ | ✅ |
| API Access | - | - | ✅ |
| White-Label Branding | - | - | ✅ |
| Priority Support | - | - | ✅ |

**Output State:** Full SaaS platform with tiered pricing and flexible feature enablement per clinic

---

## Impact

### Affected Areas

**Database:**
- 🔴 Critical Impact - Schema changes to ALL tables (add clinic_id)
- Major migration effort to retrofit existing single-clinic data
- Database constraints to enforce tenant isolation
- Potential performance impact from additional JOIN conditions

**Backend:**
- 🔴 Critical Impact - Every query must include clinic_id filter
- Authentication system must capture tenant context
- RBAC must enforce tenant boundaries
- All APIs must be tenant-aware

**Frontend:**
- 🟡 Medium Impact (Phase 2) - Dynamic theming system
- UI must render based on tenant configuration
- Logo and branding elements throughout
- Feature-based conditional rendering (Phase 3)

**Security:**
- 🔴 Critical Impact - Tenant isolation is security-critical
- Cross-tenant data leakage is catastrophic security failure
- Requires extensive penetration testing
- Audit logging must track tenant context

**Deployment:**
- 🟡 Medium Impact - Shift from single-tenant to multi-tenant infrastructure
- Need tenant provisioning procedures
- Backup/restore becomes more complex (per-tenant or whole DB?)
- Zero-downtime deployment becomes more critical (affects multiple clinics)

**Testing:**
- 🔴 Critical Impact - Testing complexity multiplies
- Must test tenant isolation (security testing)
- Must test cross-tenant scenarios (no data leakage)
- Performance testing with N tenants
- Phase 3 adds combinatorial explosion (tiers × features × roles)

**Documentation:**
- 🟡 Medium Impact - Multi-tenant architecture guide needed
- Tenant administration procedures
- White-label branding guide
- Feature management guide

---

### Changes Required

**Immediate (For Decision Record):**
- ✅ Document this decision (this file)
- ✅ Update Decision Registry
- ✅ Update project roadmap (MS7-MS9 placeholders)

**Before MS7 Starts:**
- [ ] Create MS7 planning document (milestone-7.md)
- [ ] Detailed database migration strategy
- [ ] Security threat model for multi-tenant
- [ ] Performance benchmarking plan (baseline single-tenant vs. multi-tenant)

**During MS7-MS9:**
- [ ] Database schema changes (clinic_id everywhere)
- [ ] Authentication middleware updates
- [ ] RBAC boundary enforcement
- [ ] Testing framework for multi-tenant
- [ ] Admin UI for tenant management
- [ ] Theming system (Phase 2)
- [ ] Feature flag infrastructure (Phase 3)

---

### Risks

| Risk | Severity | Probability | Mitigation |
|------|----------|-------------|------------|
| **Cross-tenant data leakage** | 🔴 Critical | 🟡 Medium | Extensive security testing, database constraints, code review, penetration testing |
| **Performance degradation** | 🟡 High | 🟡 Medium | Benchmarking, query optimization, database indexing on clinic_id |
| **Migration complexity** | 🟡 High | 🟡 Medium | Phased approach, test migrations on copy of production data |
| **Testing explosion** | 🟡 High | 🔴 High | Automated testing, focus on critical paths, risk-based testing |
| **Scope creep in Phase 3** | 🟡 High | 🟡 Medium | Strict feature flag design, MVP tier definitions, defer billing integration |
| **Branding inconsistency** | 🟢 Medium | 🟡 Medium | CSS variable system, design guidelines, theming QA checklist |
| **Feature flag spaghetti code** | 🟡 High | 🟡 Medium | Clean architecture, feature flag best practices, refactor before Phase 3 |
| **Customer demands during development** | 🟢 Medium | 🔴 High | MS5-MS6 first (complete single-clinic product), defer multi-tenant until MS7 |

**Highest Risk:** Cross-tenant data leakage
- One leaked patient record destroys customer trust
- HIPAA violation with massive fines
- Must be 100% confident in tenant isolation before production multi-tenant deployment

**Mitigation Strategy:**
- Database-level constraints (clinic_id foreign keys)
- Application-level checks (middleware enforces tenant)
- Automated testing (security test suite)
- Manual penetration testing (hire security firm before MS7 production)
- Bug bounty program (reward researchers for finding tenant leaks)

---

## Alternatives Considered and Rejected

### Why Not "Big Bang" (Option B)?
- Too risky for learning project
- 15-20 weeks is too long without intermediate value
- Harder to course-correct if multi-tenant proves unnecessary

### Why Not "Single-Clinic Forever" (Option A)?
- Limits scalability and business potential
- Misses learning opportunity (project owner interested in multi-tenant architecture)
- Deployment guide already identified multi-tenant as growth path

### Why Not "MVP Only" (Option D)?
- Defers branding/toggles but doesn't prevent them
- Phase 2-3 harder to add if Phase 1 not designed with them in mind
- Decision to do 3 phases doesn't commit to completing all 3 (can stop after Phase 1 if needed)

---

## Success Metrics

### Phase 1 (MS7) Success Criteria:
- [ ] 10+ test clinics operating on single instance
- [ ] Zero cross-clinic data leakage (verified by security audit)
- [ ] Performance within 10% of single-tenant baseline
- [ ] All MS1-MS6 features work correctly with multi-tenant
- [ ] Existing single-clinic deployments can migrate to multi-tenant

### Phase 2 (MS8) Success Criteria:
- [ ] Each clinic has custom logo, colors, and name
- [ ] Branding reflected in UI, emails, and PDF exports
- [ ] Admin can change branding without deployment
- [ ] Mobile-responsive with custom themes
- [ ] Zero branding bleed (Clinic A never sees Clinic B's branding)

### Phase 3 (MS9) Success Criteria:
- [ ] 3+ pricing tiers operational
- [ ] UI correctly hides features not in tenant's tier
- [ ] Feature changes enforceable at API level (not just UI)
- [ ] Admin can change tenant tier without deployment
- [ ] Zero feature bypasses (security tested)

### Overall Multi-Tenant Success:
- [ ] Can serve 50+ clinics on single instance
- [ ] Cost per clinic <$30/month infrastructure
- [ ] Zero security incidents (no cross-tenant breaches)
- [ ] 99.9%+ uptime (single instance affects multiple clinics)
- [ ] Customer satisfaction: 4.5+ / 5.0 (surveys)

---

## Follow-Up

**Review Date:** Before MS7 planning (estimated Q2 2027)

**Success Criteria:** 
- MS5 and MS6 complete (clinical and operational features done)
- Market validation: at least 3 clinics expressing interest in SaaS model
- Technical confidence: single-clinic system stable and performant
- Decision record provides clear implementation roadmap for MS7-MS9

**Questions to Answer Before MS7:**
1. Do we have customers who want multi-tenant? (validate demand)
2. Is single-clinic system stable enough to build on? (technical readiness)
3. Should Phase 2-3 be combined or kept separate? (based on MS7 learnings)
4. Do we need external security audit before multi-tenant production? (risk tolerance)

**Checkpoint After MS7:**
- Review cross-tenant security audit results
- Measure performance impact of multi-tenant architecture
- Decide: Proceed to Phase 2 (branding) or stop at Phase 1 (MVP)?

**Checkpoint After MS8:**
- Review customer feedback on branding capabilities
- Assess market demand for tiered pricing
- Decide: Proceed to Phase 3 (feature toggles) or sufficient as-is?

---

## Notes

### Why Document Now (MS4 Complete, MS7+ Not Started)?

**Risk of Forgetting:** 
- Multi-tenant was identified early but deferred
- By MS6 completion (Q2 2027), context might be lost
- Document now while deployment guide and original vision are fresh

**Strategic Clarity:**
- Establishes roadmap beyond MS6
- MS7-MS9 now have clear scope
- Prevents scope creep in MS5-MS6 (resist adding multi-tenant prematurely)

**Learning Goals:**
- Project owner expressed interest in all three aspects
- Documenting now captures the technical learning objectives
- Provides study topics between milestones

### Key Principles for Multi-Tenant Implementation

1. **Tenant Isolation is Non-Negotiable**
   - Database constraints enforce isolation
   - Application checks are defense-in-depth, not primary control
   - Security testing required before each phase production deployment

2. **Performance Must Not Degrade**
   - Multi-tenant should be ≤10% slower than single-tenant
   - Database indexing on clinic_id critical
   - Query optimization for tenant-filtered queries

3. **Fail Secure**
   - If tenant context missing, reject request (don't guess)
   - Explicit tenant checks everywhere (no implicit defaults)
   - Audit log all tenant boundary crossings

4. **Phase Boundaries Are Firm**
   - Don't add branding to Phase 1 (scope creep)
   - Don't add feature toggles to Phase 2 (focus)
   - Each phase delivers one capability, done well

5. **Can Stop After Any Phase**
   - Phase 1 MVP may be sufficient (don't force Phase 2-3)
   - Market feedback determines whether to continue
   - Each phase must be production-quality (not "temporary")

---

## Status History

- 2026-12-05: Proposed (documented strategic decision)
- 2026-12-05: Approved by ANSVK (project owner)
- TBD (Q2 2027): MS7 planning begins (Phase 1 requirements)
- TBD (Q2 2027): MS7 implementation starts
- TBD (Q3 2027): Phase 1 complete, review checkpoint
- TBD (Q3 2027): MS8 planning (Phase 2) if approved
- TBD (Q4 2027): MS9 planning (Phase 3) if approved

---

**Decision Owner:** ANSVK (Project Manager)  
**Technical Lead:** Claude Code  
**Approved:** 2026-12-05  
**Implementation:** Deferred to MS7+ (Post-MS6)  
**Status:** ✅ Approved, Awaiting Implementation
