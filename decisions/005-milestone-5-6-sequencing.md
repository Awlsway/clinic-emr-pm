# Decision: Milestone 5 & 6 Sequencing - Clinical Features Before Operational Maturity

**Date:** 2026-12-05  
**Branch:** main  
**Decision Maker:** ANSVK  
**Status:** ✅ Approved  
**Related Issue:** N/A (planning decision)  
**Related Milestone:** Milestone 5, Milestone 6

---

## Context

After completing Milestone 4 (Production Readiness & Security Hardening) on 2026-12-05, the project reached a decision point about the next development phase. Two competing directions were documented:

1. **README.md (line 163):** Listed "Add a visit/encounter module referencing the existing stable patient IDs" as step 5
2. **MS4 Completion Report (line 823):** Recommended "Focus M5 on operational maturity and advanced security features rather than new clinical functionality"

**Items Explicitly Deferred from MS4:**
- Break-glass emergency access
- Audit log UI/dashboard
- Multi-factor authentication (MFA)
- Advanced monitoring (APM, distributed tracing)
- Operational enhancements (health checks, self-healing)

**Current System Status:**
- Production readiness: 90-95%
- All critical/high-priority security fixes complete
- UAT passed on Ubuntu 26.04
- 10 medium-priority fixes remain (optional for staging, recommended for production)
- System has not been deployed to staging or production yet

This decision determines the scope and sequence of the next two milestones.

---

## Options Considered

### Option A: Clinical Features First (Visit/Encounter Module)

**Description:** Implement the Visit/Encounter module as Milestone 5, following the original README.md roadmap. Defer operational maturity features (break-glass, MFA, audit UI) to Milestone 6.

**Pros:**
- Follows original project roadmap documented in README.md
- Natural progression of clinical functionality (Patient → Authentication → RBAC → Production → Visits)
- Builds on stable patient UUID system from MS1
- Demonstrates complete clinical workflow (register patient → document visit)
- Learning value: understanding clinical documentation patterns
- Clear feature boundary (clinical module vs. operational features)

**Cons:**
- Adds more features before system is fully hardened
- MS4 engineering team explicitly recommended operational maturity first
- Contradicts MS4 completion report recommendation
- System hasn't been deployed to production yet
- MFA and break-glass are security best practices for healthcare

**Cost/Effort:** 6-8 weeks (estimated 15-20 issues)

---

### Option B: Operational Maturity First (Break-Glass, MFA, Audit UI)

**Description:** Implement operational maturity and advanced security features as Milestone 5, following MS4 completion report recommendations. Defer Visit/Encounter module to Milestone 6.

**Pros:**
- Aligns with MS4 completion report recommendation
- Closes gaps explicitly deferred from MS4
- Makes system truly production-ready before adding more clinical features
- MFA and break-glass are security best practices for healthcare
- Audit log UI helps with HIPAA compliance demonstration
- Finishes security hardening before expanding functionality
- Recommended by engineering team based on MS4 experience

**Cons:**
- Deviates from original README.md roadmap order
- Less "exciting" than new clinical features
- Doesn't expand clinical functionality
- README.md clearly lists visits/encounters as step 5

**Cost/Effort:** 9-10 weeks (estimated 20-25 issues)

---

### Option C: Hybrid Approach (Both in One Milestone)

**Description:** Combine both clinical features and operational maturity into a single large milestone.

**Pros:**
- Addresses both concerns simultaneously
- No sequencing conflict

**Cons:**
- Extremely large milestone (25-30 weeks)
- Mixed scope (clinical + operational) is harder to manage
- Violates project methodology of focused milestones
- Too much complexity in one phase
- Higher risk of scope creep and delays

**Cost/Effort:** 15-18 weeks (estimated 35-45 issues) - **Not Recommended**

---

## Decision

**Selected Option:** **Option A - Clinical Features First**

**Milestone 5:** Visit/Encounter Module (6-8 weeks)  
**Milestone 6:** Operational Maturity & Advanced Security (9-10 weeks)

**Rationale:**

1. **Follow Original Roadmap:** The README.md represents the project's original vision and learning path. Step 5 clearly states "Add a visit/encounter module" - this was the documented plan from the beginning.

2. **Logical Progression:** The project follows a clear learning arc:
   - MS1: Patient data management (foundation)
   - MS2: Authentication (security layer 1)
   - MS3: RBAC (security layer 2)
   - MS4: Production infrastructure (deployment readiness)
   - MS5: Clinical workflows (complete clinical functionality)
   - MS6: Operational maturity (enterprise-grade operations)

3. **Learning Project Focus:** This is explicitly a "learning project for a clinic EMR" - the clinical functionality (visits/encounters) is core to understanding EMR systems. Operational features, while important, are infrastructure concerns.

4. **System Already Production-Ready:** MS4 achieved 90-95% production readiness. The system is staging-ready NOW. The 10 medium-priority fixes are optional for staging deployment. The system doesn't need MS6 features to be deployed and used.

5. **Clear Separation of Concerns:**
   - MS5: Clinical domain (what clinicians do)
   - MS6: Operational domain (how the system is managed)
   
   This separation is cleaner than mixing operational features before clinical ones.

6. **MS4 Recommendation is Advisory:** The MS4 report recommendation was based on typical production deployment priorities. However, the project owner's decision to follow the original roadmap is valid, especially for a learning project where understanding clinical workflows has educational value.

7. **MFA and Break-Glass Can Wait:** While these are best practices for production, they are not blockers for staging deployment or continued development. The system already has strong authentication (bcrypt, sessions) and comprehensive RBAC. MFA and break-glass are enhancements, not foundation.

**Acknowledgment:** The MS4 engineering recommendation was valuable and is NOT being dismissed. It is being deferred to MS6, where it will receive full attention. The Visit/Encounter module (MS5) will be completed before operational maturity work begins.

---

## Impact

**Affected Areas:**
- **Project roadmap:** MS5 and MS6 clearly defined
- **Documentation:** README.md, project board, milestone plans updated
- **Timeline:** MS5 starts next (6-8 weeks), MS6 follows (9-10 weeks)
- **Scope management:** Clinical features remain separate from operational features

**Changes Required:**
- ✅ Update `.pm/overview/project-board.md` with MS5 and MS6
- ✅ Update `.pm/milestones/milestone-4.md` to reflect MS6 deferral (not MS5)
- ✅ Update `README.md` to show MS4 complete, MS5 next, MS6 planned
- ✅ Create `.pm/milestones/milestone-5.md` planning document
- ✅ Create `.pm/milestones/milestone-6.md` planning document
- ✅ Create this decision record

**Risks:**
- **Risk 1 - Perception of Ignoring Engineering Advice:** Mitigated by clear documentation that MS6 WILL address operational maturity, just after MS5
- **Risk 2 - Security Features Delayed:** Mitigated by MS4 already providing 90-95% production readiness; existing security is strong
- **Risk 3 - Clinical Module Complexity:** Mitigated by thorough planning phase before implementation

---

## Implementation Plan

- [x] Document decision (this file)
- [x] Update project board with MS5 and MS6 overview
- [x] Update milestone 4 out-of-scope section (MS6, not MS5)
- [x] Update README.md next steps
- [x] Create MS5 planning document (Visit/Encounter Module)
- [x] Create MS6 planning document (Operational Maturity)
- [ ] Begin MS5 requirements phase (SDLC Phase 1)
- [ ] Complete MS5 implementation and testing
- [ ] Begin MS6 requirements phase after MS5 completion

**Target MS5 Start Date:** TBD (after MS5 requirements planning)  
**Target MS6 Start Date:** TBD (after MS5 completion)

---

## Follow-Up

**Review Date:** End of MS5 (before starting MS6)  
**Success Criteria:** 
- MS5 delivers functional Visit/Encounter module
- MS6 planning remains valid after MS5 experience
- No critical security issues emerge during MS5 that require immediate MS6 features
- Clinical workflow value is realized as expected

**Post-MS5 Review Questions:**
1. Did the Visit/Encounter module provide expected learning value?
2. Did any security concerns emerge that should prioritize MS6 features?
3. Is the system ready for production deployment after MS5, or does it need MS6 first?
4. Were any operational maturity features needed during MS5 development?

---

## Notes

**Key Principles:**
- Original project vision takes precedence (README.md roadmap)
- Learning value is prioritized in this learning project
- Engineering recommendations are valued but advisory
- Both MS5 and MS6 will be completed - this is sequencing, not cancellation

**Acknowledgments:**
- MS4 completion report recommendations are sound and will be implemented in MS6
- The debate between clinical vs. operational was healthy and well-documented
- Both directions have merit; the choice reflects project priorities

**Future Considerations:**
- After MS6, the system will have both complete clinical workflows AND operational maturity
- The final system benefits from both milestone paths
- This decision does not eliminate any planned features, only sequences them

---

## Status History

- 2026-12-05: Proposed (after MS4 completion)
- 2026-12-05: Approved by ANSVK (project owner)
- 2026-12-05: Implemented (documentation updated)
