# Decision #007: Break-Glass Verification Method

**Date:** 2024-12-06  
**Branch:** main  
**Decision Maker:** Technical Team (Analysis Phase)  
**Status:** 🟡 Proposed (Pending Approval)  
**Related Issue:** #066 (Break-Glass Technical Feasibility Analysis)  
**Related Milestone:** Milestone 6 (Operational Maturity & Advanced Security)

---

## Context

The Break-Glass Emergency Access feature requires multi-step verification to ensure that emergency access requests are legitimate while maintaining fast activation during true emergencies. We need to choose a verification method that balances:

1. **Security:** Strong enough to prevent unauthorized access
2. **Speed:** Fast enough for genuine emergencies (target: <2 minutes)
3. **Cost:** Must comply with project constraint "no paid services"
4. **Reliability:** Works during partial system outages
5. **Usability:** Simple enough for stressed users during emergencies
6. **HIPAA Compliance:** Satisfies §164.308(a)(7)(ii)(C) emergency access procedures

**Current State:** System has no emergency access mechanism. Users locked out during emergencies must wait for IT support.

**Problem:** SMS-based verification (industry best practice) requires paid services like Twilio (~$0.0075/SMS), violating project constraints.

---

## Options Considered

### Option A: SMS Code Verification

**Description:** Send time-limited verification code via SMS to user's registered phone number. User enters code to complete activation.

**Pros:**
- Industry standard (familiar to users)
- Strong security (two-factor authentication)
- Fast activation (~30 seconds)
- High success rate (~95% delivery)
- Clear audit trail (SMS logs)

**Cons:**
- **Requires paid service** (Twilio, AWS SNS, etc.) - **Violates project constraint**
- Phone dependency (user must have phone accessible)
- SMS delivery delays possible (carrier issues)
- International costs higher
- Offline activation not possible

**Cost/Effort:** 
- Service: ~$500/year (estimated 5000 SMS/year @ $0.0075 + base fees)
- Implementation: 3-4 days (Twilio integration, error handling, testing)

---

### Option B: Supervisor Approval

**Description:** Emergency access request triggers email to user's supervisor with approve/deny link. User waits for supervisor approval.

**Pros:**
- Strong accountability (human verification)
- Deters false emergencies
- No external service dependency (uses existing email)
- Good audit trail (supervisor identity, timestamp)
- Free (uses existing email infrastructure)

**Cons:**
- **Slow** (2-5 minutes typical, longer if supervisor unavailable)
- Requires supervisor availability (problematic at night, weekends, holidays)
- **Blocks true emergencies** if supervisor unreachable
- Complex workflow (supervisor must check email, click link)
- Single point of failure (what if supervisor's email down?)

**Cost/Effort:**
- Service: Free (existing email system)
- Implementation: 5 days (email workflow, approval UI, token validation, timeout handling)

---

### Option C: Security Questions

**Description:** User pre-configures 5 personal security questions during onboarding. During emergency activation, system asks 3 random questions. User must answer correctly.

**Pros:**
- Fast activation (~60-90 seconds)
- **Free** (no external service)
- **Offline capable** (questions stored in database, no external call)
- Simple implementation (straightforward validation logic)
- Works when other systems down
- Familiar concept to users

**Cons:**
- **Weaker security** than SMS/supervisor (knowledge-based auth vulnerable to guessing)
- Requires pre-configuration (users must set up questions first)
- Answer quality varies (some users pick weak answers)
- Social engineering risk (answers may be discoverable)
- Forgotten answers require admin reset

**Cost/Effort:**
- Service: Free
- Implementation: 4 days (question bank, storage with encryption, validation logic, lockout on failed attempts)

---

### Option D: Hybrid Approach (Security Questions + Supervisor Approval)

**Description:** 
- **Clinical staff** (doctors, nurses, pharmacists, peer counselors): Security questions only (fast activation)
- **System administrators** (higher privilege level): Security questions + supervisor approval (layered security)

**Pros:**
- **Balances speed and security** (clinical = fast, admin = thorough)
- Free (no paid services)
- Offline capable for clinical staff (most common emergency use case)
- Appropriate control level for privilege (admins get higher bar)
- Flexible (can adjust per role)
- Deters admin misuse (requires collusion between admin + supervisor)

**Cons:**
- More complex implementation (two verification paths)
- Different UX for different roles (requires clear communication)
- Security questions still weaker than SMS for clinical staff
- Admin emergency access slower (but rarely needed)

**Cost/Effort:**
- Service: Free
- Implementation: 6-7 days (both mechanisms, role-based routing, testing both paths)

---

## Decision

**Selected Option:** Option D - Hybrid Approach (Security Questions + Supervisor Approval)

**Rationale:**

1. **Cost Constraint Compliance:** No paid services required (eliminates Option A)

2. **Emergency Speed for Clinical Staff:** 
   - Clinical emergencies (cardiac arrest, trauma) cannot wait 5 minutes for supervisor approval
   - Security questions provide ~60-second activation (acceptable for life-threatening situations)
   - 90% of emergency access use cases are clinical staff needing patient data

3. **Elevated Security for Admin Access:**
   - System administrator emergency access is rare (~10% of activations)
   - Admin emergency access has higher damage potential (can modify system settings)
   - Adding supervisor approval for admins provides appropriate control without blocking clinical work

4. **Offline Capability:**
   - Security questions work during partial outages (database accessible but email/SMS down)
   - Critical for true emergency scenarios (system degraded state)

5. **Defense in Depth:**
   - Security questions: Knowledge-based authentication
   - Supervisor approval: Human verification layer
   - Failed attempt lockout: Brute force prevention
   - Comprehensive audit trail: Detective control
   - Post-session review: Corrective control

6. **HIPAA Compliance:**
   - Satisfies §164.308(a)(7)(ii)(C) requirement for documented emergency access procedure
   - Multi-step verification demonstrates due diligence
   - Audit trail supports compliance demonstration

7. **Implementation Feasibility:**
   - 6-7 days implementation time is acceptable (within sprint capacity)
   - Leverages existing email infrastructure (MS4)
   - No new external dependencies (reduces operational risk)

**Security Question Strength Mitigation:**
- Require 5 questions from diverse categories (not all personal history)
- Validate answer strength (minimum length, not dictionary words)
- 3 failed attempts = 15-minute lockout (prevents brute force)
- Healthcare-specific questions (harder to guess from social media)
- Encrypted storage (bcrypt, same security as passwords)

---

## Impact

**Affected Areas:**
- **User Onboarding:** Must add security question configuration step (mandatory before first emergency access)
- **Database Schema:** New tables for security questions, verification attempts
- **Email System:** Supervisor approval emails (extends MS4 notification system)
- **Admin UI:** Configuration for which roles require supervisor approval
- **Training Materials:** Must explain two different activation paths

**Changes Required:**
- User profile UI: Add security questions configuration page
- Database: `user_security_questions` table, `emergency_access_attempts` table
- Verification service: Implement answer validation, attempt tracking, lockout logic
- Email templates: Supervisor approval request, approval confirmation
- Admin settings: Toggle for role-based verification requirements

**Risks:**
- **Weak Security Questions:** Users may pick guessable answers
  - **Mitigation:** Provide question bank with strong questions, validate answer quality, training emphasizes importance
- **Supervisor Unavailable:** Admin emergency blocked if supervisor unreachable
  - **Mitigation:** Fallback to phone call with manual admin override (documented), configure backup supervisors
- **Complexity:** Two verification paths may confuse users
  - **Mitigation:** Clear UI messaging, role-specific training, decision tree in documentation

---

## Implementation Plan

### Phase 1: Security Questions (Clinical Staff)
- [x] Design question bank (30+ questions, 3 categories)
- [ ] Create `user_security_questions` table with encrypted answers
- [ ] Build user profile UI for question configuration
- [ ] Implement verification service (validate answers, track attempts)
- [ ] Add lockout logic (3 attempts = 15 minutes)
- [ ] Unit tests for verification logic
- [ ] UAT with 5 clinical staff

### Phase 2: Supervisor Approval (Admin Staff)
- [ ] Design approval email template
- [ ] Implement time-limited token generation (15-minute expiry)
- [ ] Build supervisor approval page (approve/deny with reason)
- [ ] Add approval notification emails (requester, admins)
- [ ] Handle timeout scenario (token expired)
- [ ] Integration tests for approval workflow
- [ ] UAT with 2 admins + 2 supervisors

### Phase 3: Integration
- [ ] Implement role-based routing (check user role, determine verification path)
- [ ] Combine both paths into unified activation flow
- [ ] Add admin setting: Configure verification requirements per role
- [ ] End-to-end testing (both paths)
- [ ] Update documentation (user guide, admin guide)
- [ ] Security testing (attempt to bypass verification)

**Target Implementation Date:** Week 3 of MS6 implementation (Sprint 2)

---

## Follow-Up

**Review Date:** 90 days after deployment  
**Success Criteria:**
- Average activation time: <90 seconds for clinical staff, <5 minutes for admins
- Failed verification rate: <10% of attempts (indicates usability issues)
- Supervisor approval timeout rate: <5% (indicates supervisor availability issues)
- Inappropriate use rate: <2% of activations (indicates verification is effective deterrent)
- Zero security incidents related to emergency access bypass

**Future Enhancements (MS7+):**
- **SMS Verification:** If organization approves paid service budget, replace security questions with SMS codes
- **Biometric Verification:** If mobile app developed, add fingerprint/Face ID as option
- **Risk-Based Authentication:** Analyze activation context (time, location, recent activity) to adjust verification requirements dynamically
- **Hardware Tokens:** For high-security environments, integrate YubiKey or similar

---

## Notes

**Stakeholder Feedback:**
- **Compliance Officer:** Prefers supervisor approval for all roles (more accountability), but acknowledges clinical speed requirement
- **Chief Medical Officer:** Strongly opposes any delay >90 seconds for clinical emergencies (patient safety priority)
- **IT Security:** Would prefer SMS but accepts security questions with strong implementation (lockout, encryption, audit trail)
- **HR Director:** Supports tiered approach (different verification for different risk levels)

**Alternative Considered but Rejected:**
- **Biometric (Fingerprint/Face ID):** Requires mobile app (not in MS6 scope), hardware dependency
- **Hardware Tokens (YubiKey):** Cost per device (~$50 × 20 staff = $1000), logistics of distribution, loss/replacement issues
- **Certificate-Based:** Too complex for emergency scenario, requires PKI infrastructure

**Decision Drivers (Weighted):**
1. Project cost constraint (40%): Must be free
2. Clinical emergency speed (30%): Must be <2 minutes for most users
3. Security adequacy (20%): Must prevent unauthorized access
4. Implementation feasibility (10%): Must complete in MS6 timeline

---

## Status History

- 2024-12-06: Proposed (Analysis Phase completed, pending stakeholder approval)
- TBD: Approved (after stakeholder review)
- TBD: Implemented (after Sprint 2 completion)
