# Issue #064: Multi-Factor Authentication (MFA) - Implementation Options Analysis

**Milestone:** 6 (Operational Maturity & Advanced Security)  
**Phase:** 1 - Requirements  
**Issue Type:** Requirements Document (Feature-Specific)  
**Status:** ✅ Complete  
**Created:** 2024-12-06  
**Updated:** 2024-12-06  
**Parent Issue:** #062 (Operational Maturity Requirements Overview)

---

## Overview

This document analyzes Multi-Factor Authentication (MFA) implementation options for the Clinic EMR. MFA adds a second authentication factor beyond passwords, significantly reducing the risk of unauthorized access from compromised credentials.

**Feature Summary:** TOTP-based MFA with QR code enrollment, backup codes, device trust, role-based enforcement, and self-service recovery.

**Security Impact:** MFA reduces account takeover risk by 99.9% (Microsoft Security Intelligence Report).

---

## Problem Statement

### Current Authentication Weaknesses

**Weakness 1: Password-Only Authentication**
- **Risk:** Stolen, guessed, or phished passwords provide full access
- **Attack Vectors:** Phishing emails, credential stuffing, brute force, shoulder surfing
- **Impact:** Unauthorized access to PHI, potential HIPAA breach
- **Real-World Frequency:** 81% of breaches involve weak or stolen passwords (Verizon DBIR 2023)

**Weakness 2: Shared Workstations**
- **Risk:** Clinical staff often share workstations in fast-paced environments
- **Scenario:** Doctor forgets to log out, next user gains access to their session
- **Current Mitigation:** Session timeouts (incomplete protection)
- **Gap:** No verification that the person using the session is the authenticated user

**Weakness 3: Credential Reuse**
- **Risk:** Staff may reuse passwords across work and personal accounts
- **Scenario:** Personal email account compromised, same password used for EMR
- **Impact:** Attacker gains EMR access without directly targeting healthcare system
- **Frequency:** 65% of users reuse passwords (Google/Harris Poll 2019)

**Weakness 4: Privileged Account Protection**
- **Risk:** Admin accounts have elevated permissions, attractive target for attackers
- **Current State:** Same authentication as regular users (password only)
- **Industry Standard:** Admins require stronger authentication (NIST SP 800-63B)
- **Gap:** No additional protection for high-privilege accounts

### Why MFA is Needed

1. **Security Enhancement:** Dramatically reduces unauthorized access risk
2. **Regulatory Trend:** Increasingly expected for healthcare (not yet mandated by HIPAA)
3. **Industry Standard:** MFA is baseline security for sensitive systems
4. **Cyber Insurance:** May become requirement for coverage
5. **User Confidence:** Staff feel more secure knowing accounts are protected
6. **Defense in Depth:** Additional layer when passwords are compromised

---

## MFA Standards & Technologies

### TOTP (Time-Based One-Time Password) - RFC 6238

**Overview:**
- Generates 6-digit codes that expire every 30 seconds
- Based on shared secret and current time
- No network connection required (works offline)
- Industry standard, widely supported

**Algorithm:**
```
TOTP = HOTP(K, T)
K = Shared secret key
T = Current time / 30 seconds (time step)
HOTP = HMAC-based One-Time Password (RFC 4226)
```

**Advantages:**
- ✅ Open standard (RFC 6238), no vendor lock-in
- ✅ Works offline (no cellular/internet required)
- ✅ Widely supported authenticator apps (Google, Microsoft, Authy)
- ✅ No per-user fees (unlike SMS)
- ✅ Not vulnerable to SIM swapping (unlike SMS)
- ✅ Fast verification (<1 second)

**Disadvantages:**
- ❌ Requires smartphone or hardware token
- ❌ Time synchronization issues (clock drift)
- ❌ No phishing protection (user could be tricked into entering code on fake site)
- ❌ Backup/recovery more complex than SMS

**Recommendation:** ✅ **TOTP is the right choice for MS6**
- Industry standard for healthcare
- Balance of security, usability, and cost
- Aligns with existing tech stack (no SMS provider needed)

### Alternative MFA Methods (Not Recommended for MS6)

**SMS-Based Codes:**
- ❌ Vulnerable to SIM swapping attacks
- ❌ Requires cellular service (may not work in all clinic areas)
- ❌ SMS provider costs (per-message fees)
- ❌ NIST SP 800-63B discourages SMS for high-security applications
- ⚠️ **Decision:** Defer SMS to future, start with TOTP

**Email-Based Codes:**
- ❌ Email account compromise defeats MFA
- ❌ Relies on email infrastructure (another dependency)
- ❌ Not considered strong MFA by security standards
- ⚠️ **Decision:** Not suitable for primary MFA method

**Biometric (Fingerprint, Face Recognition):**
- ✅ Excellent UX, very fast
- ❌ Requires hardware support (fingerprint readers, cameras)
- ❌ Complex to implement server-side verification
- ❌ Privacy concerns (biometric data storage)
- ⚠️ **Decision:** Defer to future, beyond MS6 scope

**Hardware Tokens (YubiKey, etc.):**
- ✅ Very secure, phishing-resistant
- ❌ Requires purchasing tokens (~$50/user)
- ❌ Token loss/damage requires replacement
- ❌ Additional logistics (distribution, replacement)
- ⚠️ **Decision:** Defer to future, too expensive for MS6

**WebAuthn/FIDO2:**
- ✅ Modern standard, phishing-resistant
- ✅ Platform authenticators (Windows Hello, TouchID)
- ❌ Complex to implement (cryptographic challenges)
- ❌ Limited browser support on older systems
- ⚠️ **Decision:** Excellent future enhancement, beyond MS6 scope

---

## Detailed Requirements

### MFA Enrollment

**Requirement ME-1: Enrollment Flow**
- **Trigger Options:**
  - **Option A:** Mandatory at first login (required for Admins)
  - **Option B:** Optional at first login, mandatory after grace period (other roles)
  - **Option C:** Self-service anytime from settings
- **Process:**
  1. User navigates to Settings → Security → Enable MFA
  2. System generates shared secret (32-byte random value)
  3. System displays QR code encoding secret + account info
  4. User scans QR code with authenticator app
  5. User enters first TOTP code to verify setup
  6. System generates 10 backup codes (one-time use)
  7. User downloads/saves backup codes
  8. MFA enabled, redirects to dashboard
- **Validation:**
  - User must successfully verify TOTP code before MFA enabled
  - Backup codes must be acknowledged (checkbox: "I have saved my backup codes")
- **Errors:**
  - Invalid TOTP code → "Code incorrect or expired. Try again."
  - Clock drift detected → "Time synchronization issue. Check device clock."

**Requirement ME-2: QR Code Generation**
- **Format:** `otpauth://totp/{Issuer}:{Username}?secret={Secret}&issuer={Issuer}`
  - Issuer: "Clinic EMR"
  - Username: User's email or username
  - Secret: Base32-encoded shared secret
- **Display:**
  - 300x300 pixel QR code (readable from 12 inches)
  - Alternative: "Can't scan? Enter code manually: `SECRET123ABC...`"
  - Instructions: "Open Google Authenticator → + → Scan QR code"
- **Security:**
  - Secret never shown again after enrollment (stored encrypted in database)
  - QR code rendered server-side (no secret exposed in client JS)

**Requirement ME-3: Backup Codes**
- **Generation:** 10 codes, 8 characters each (e.g., `A3F7-9K2D`)
- **Format:** Alphanumeric, grouped for readability (4-4 format)
- **Usage:** Each code valid for one login only, then invalidated
- **Storage:** Hashed in database (bcrypt, same as passwords)
- **Display:**
  - Shown once during enrollment
  - Downloadable as text file (`emr_backup_codes.txt`)
  - Warning: "Save these codes in a safe place. You cannot view them again."
- **Regeneration:** User can regenerate all codes (invalidates old ones)

**Requirement ME-4: Authenticator App Compatibility**
- **Supported Apps:**
  - Google Authenticator (iOS, Android)
  - Microsoft Authenticator (iOS, Android)
  - Authy (iOS, Android, Desktop)
  - 1Password (password manager with TOTP)
  - Any RFC 6238-compliant authenticator
- **Testing:** Verify enrollment works with top 3 authenticators
- **Documentation:** Step-by-step guides for each app

---

### MFA Login Flow

**Requirement MLF-1: Login Process**
- **Step 1:** User enters username + password (unchanged)
- **Step 2:** If MFA enabled for user → Redirect to MFA verification page
- **Step 3:** User enters 6-digit TOTP code from authenticator app
- **Step 4:** System validates code (time-based, 30-second window)
- **Step 5:** If valid → Grant session, redirect to dashboard
- **Step 6:** If invalid → Show error, allow retry (up to 5 attempts)
- **Timeout:** MFA page expires after 5 minutes (must restart login)

**Requirement MLF-2: TOTP Validation**
- **Time Window:**
  - Accept code for current 30-second window
  - Accept code for previous window (clock drift tolerance: -30 seconds)
  - Accept code for next window (clock drift tolerance: +30 seconds)
  - **Total window: 90 seconds** (3 time steps)
- **Algorithm:**
  ```
  For each time step T in [current-1, current, current+1]:
      expected_code = TOTP(user.secret, T)
      if entered_code == expected_code:
          return valid
  return invalid
  ```
- **Rate Limiting:**
  - Max 5 incorrect codes per 15 minutes
  - After 5 failures → Account temporarily locked for 15 minutes
  - Admin notification sent on rate limit trigger (potential attack)

**Requirement MLF-3: Backup Code Login**
- **Trigger:** User clicks "Use backup code instead"
- **UI:** Text input (8-character format) instead of 6-digit input
- **Validation:**
  - Check if entered code matches any unused backup code (hashed comparison)
  - If match → Mark code as used (invalidate), grant session
  - If no match → Count as failed attempt (same rate limiting as TOTP)
- **Warning:** After successful backup code login → Show warning "You have X backup codes remaining"
- **Recommendation:** After successful backup code login → Prompt to regenerate codes

---

### Device Trust ("Remember This Device")

**Requirement DT-1: Trust Device Option**
- **UI:** Checkbox on MFA verification page: "Remember this device for 30 days"
- **Behavior:**
  - If checked → Set device trust cookie (30-day expiry)
  - Next login from same device → Skip MFA verification
  - Different device → Require MFA (even if other device trusted)
- **Security:**
  - Device identified by secure random token (32 bytes)
  - Token stored in HTTP-only, Secure, SameSite cookie
  - Database record links token to user + device fingerprint
- **Expiration:**
  - Automatic: 30 days from trust establishment
  - Manual: User can revoke from Settings → Trusted Devices
  - Forced: Admin can revoke all trusted devices (global reset)

**Requirement DT-2: Device Fingerprinting**
- **Purpose:** Detect if "trusted device" cookie stolen and used elsewhere
- **Fingerprint Components:**
  - User-Agent string (browser + OS)
  - Screen resolution
  - Timezone
  - Language preferences
  - IP address (first 3 octets, e.g., 192.168.1.xxx)
- **Validation:**
  - On each request, check if fingerprint matches trusted device record
  - If mismatch → Invalidate trust, require MFA
  - Log suspicious activity (fingerprint mismatch)
- **Privacy:** Fingerprint stored as hash, not raw values

**Requirement DT-3: Trusted Device Management**
- **UI:** Settings → Security → Trusted Devices
- **Display List:**
  - Device name (derived from User-Agent, e.g., "Chrome on Windows 10")
  - Last used (timestamp)
  - Trusted on (enrollment date)
  - Expires on (30 days from enrollment)
  - IP address (first seen)
  - Action: "Revoke" button
- **Actions:**
  - Revoke individual device → Invalidate token for that device only
  - Revoke all devices → User must MFA on all devices next login

---

### MFA Enforcement Policies

**Requirement MFAP-1: Role-Based Enforcement**
- **Admin Role:**
  - MFA **required** immediately (no grace period)
  - Cannot login without MFA enrollment
  - Prompted to enroll at first login after MFA deployment
- **Other Roles (Doctor, Nurse, Receptionist, etc.):**
  - MFA **optional initially**, becomes required after grace period
  - **Phase 1 (Weeks 1-2):** Encourage enrollment (banner in UI)
  - **Phase 2 (Weeks 3-4):** Remind daily (login page notice)
  - **Phase 3 (Week 5+):** Require enrollment (block login until enrolled)
- **Gradual Rollout:** Gives users time to get smartphones, install apps, learn process
- **Opt-Out:** No permanent opt-out (MFA becomes required for everyone eventually)

**Requirement MFAP-2: Enforcement Configuration**
- **Admin Settings:**
  - Enforce MFA for specific roles (checkboxes: Admin, Doctor, Nurse, etc.)
  - Grace period duration (0-60 days, default: 30 days)
  - Device trust duration (1-90 days, default: 30 days)
  - Backup code count (5-20, default: 10)
- **Enforcement Start Date:**
  - Admin sets "MFA Required By" date for each role
  - System shows countdown to users ("MFA required in 15 days")
  - After date, users cannot login without MFA enrollment

**Requirement MFAP-3: Emergency Access Exemption**
- **Use Case:** User enrolled in MFA, lost phone, no backup codes, needs immediate access
- **Process:**
  1. User contacts admin (phone, in-person)
  2. Admin verifies identity (not via EMR - out-of-band verification)
  3. Admin temporarily disables MFA for user (24-hour exemption)
  4. User logs in with password only
  5. User must re-enroll MFA within 24 hours
  6. After 24 hours, MFA re-enabled (user locked out if not re-enrolled)
- **Audit Trail:** Admin MFA exemption logged (who, when, why, duration)

---

### MFA Recovery Mechanisms

**Requirement MFR-1: Lost Device Recovery**
- **Scenario:** User lost/broke phone with authenticator app
- **Options:**
  - **Option 1:** Use backup code (if saved)
  - **Option 2:** Admin recovery (admin temporarily disables MFA)
  - **Option 3:** Self-service recovery (future: email verification + security questions)
- **Recommended Flow:**
  1. User attempts login → Can't get TOTP code
  2. User clicks "Lost device?"
  3. User enters backup code → Logs in
  4. User prompted to re-enroll MFA (new QR code, new backup codes)
  5. Old MFA secret invalidated

**Requirement MFR-2: Backup Code Exhaustion**
- **Scenario:** User used all 10 backup codes
- **Detection:** After last backup code used → Warning banner
- **Action Required:** User must regenerate backup codes
- **UI:** Settings → Security → MFA → "Regenerate Backup Codes"
- **Process:**
  - User enters current TOTP code (verify they still have authenticator)
  - System generates 10 new backup codes
  - Old codes invalidated
  - New codes displayed/downloadable

**Requirement MFR-3: Admin MFA Reset**
- **Purpose:** Admin can reset user's MFA if user completely locked out
- **Use Case:** User lost device + lost backup codes + needs access urgently
- **Process:**
  1. Admin → User Management → Select User → "Reset MFA"
  2. Admin provides reason (required, logged)
  3. Confirm action (warning: user will need to re-enroll)
  4. User's MFA disabled, secret deleted, trusted devices cleared
  5. User can login with password only (once)
  6. User prompted to re-enroll MFA at next login
- **Audit:** MFA reset logged (admin, user, reason, timestamp)

---

## Security Considerations

### Threat Model

**Threat 1: TOTP Secret Compromise**
- **Description:** Attacker steals shared secret from database
- **Impact:** Attacker can generate valid TOTP codes
- **Mitigations:**
  - Secrets encrypted in database (AES-256)
  - Encryption key stored separately (environment variable, not in DB)
  - Database access requires strong authentication
  - Secrets never transmitted to client (only QR code displayed once)
- **Residual Risk:** Low (requires database breach + encryption key compromise)

**Threat 2: QR Code Interception**
- **Description:** Attacker intercepts QR code during enrollment (shoulder surfing, screen sharing)
- **Impact:** Attacker can enroll user's MFA on their own device
- **Mitigations:**
  - Enrollment page warns: "Keep this QR code private"
  - QR code expires after 10 minutes (must re-enroll if page left open)
  - User must verify first TOTP code (attacker would need to act immediately)
  - Enrollment generates new secret (old one invalidated)
- **Residual Risk:** Low (narrow window for attack)

**Threat 3: Phishing TOTP Codes**
- **Description:** User tricked into entering TOTP code on fake login page
- **Impact:** Attacker captures password + TOTP code, logs in as user
- **Mitigations:**
  - User training (verify URL before entering credentials)
  - TOTP codes expire every 30 seconds (attacker must act immediately)
  - Login IP logging (unusual location flagged)
  - Device fingerprinting (attacker from different device)
- **Residual Risk:** Medium (TOTP doesn't protect against real-time phishing)
- **Future Enhancement:** WebAuthn (phishing-resistant)

**Threat 4: Backup Code Theft**
- **Description:** Attacker finds user's saved backup codes file
- **Impact:** Attacker can use codes to login once per code
- **Mitigations:**
  - Backup codes hashed in database (attacker needs both DB + user's file)
  - Each code valid for one use only (limits damage)
  - Backup code usage logged (admin alerted to unusual pattern)
  - User can regenerate codes (invalidates stolen ones)
- **Residual Risk:** Low (requires physical access to user's storage)

**Threat 5: Device Trust Cookie Theft**
- **Description:** Attacker steals trusted device cookie, bypasses MFA
- **Impact:** Attacker can login without TOTP code for 30 days
- **Mitigations:**
  - Cookie marked HTTP-only (not accessible to JavaScript)
  - Cookie marked Secure (only transmitted over HTTPS)
  - Cookie marked SameSite (not sent on cross-site requests)
  - Device fingerprint validation (attacker from different device fails check)
  - User can revoke trusted devices (detected unauthorized access)
- **Residual Risk:** Low (cookie theft difficult, fingerprint adds second check)

### TOTP Clock Drift Handling

**Problem:** User's device clock out of sync with server
- **Impact:** Valid TOTP codes rejected (user locked out)
- **Detection:** 
  - If code invalid but within extended window (±3 minutes) → Log drift warning
  - Multiple drift warnings for same user → Email admin
- **Mitigation:**
  - Accept codes within 90-second window (±30 seconds, 3 time steps)
  - Display error message: "Code invalid. Check your device's clock is correct."
  - Admin can temporarily extend time window for affected user (debugging)
- **Future Enhancement:** NTP time sync check in authenticator app setup instructions

---

## User Experience Considerations

### Usability Goals

1. **Enrollment Time:** <5 minutes for typical user (smartphone, familiar with apps)
2. **Login Speed:** MFA adds <10 seconds to login time
3. **Error Clarity:** Error messages tell user what to do next
4. **Device Trust:** Most users only enter MFA once per device per month
5. **Training:** No training required for tech-savvy users, quick guide for others

### UX Challenges & Solutions

**Challenge 1: "I don't have a smartphone"**
- **Frequency:** ~5% of staff (older doctors, some support staff)
- **Solutions:**
  - Hardware token option (future, requires budget approval)
  - Desktop authenticator app (Authy has Windows/Mac app)
  - Backup codes only (print and keep in secure location)
  - Shared workstation exemption (if always in secure facility)
- **Recommendation:** Authy desktop app for users without smartphones

**Challenge 2: "My phone died and I need to login urgently"**
- **Frequency:** Occasional (phone battery, broken screen)
- **Solution:**
  - Backup codes (if user saved them)
  - Admin emergency MFA reset (verify identity out-of-band)
  - Borrow colleague's phone (Authy app can be on multiple devices)
- **Mitigation:** Emphasize backup code importance during enrollment

**Challenge 3: "I scan the QR code but nothing happens"**
- **Causes:** Camera permission denied, low light, QR code damaged
- **Solution:**
  - Manual secret entry option (copy-paste the base32 secret)
  - Larger QR code (increase from 300x300 to 400x400)
  - Better instructions ("Make sure camera has permission")
  - Test QR code during development with multiple apps/devices

**Challenge 4: "MFA adds too much friction"**
- **Concern:** Clinical staff need fast login (patient care priority)
- **Solution:**
  - Device trust (enter MFA once per 30 days on each workstation)
  - Shared workstations: Use biometric (future) or badge + password + MFA
  - Emergency override: Password-only for true emergencies (logged)
- **Trade-off:** Security vs. usability (device trust is reasonable balance)

---

## Implementation Complexity Analysis

### Low Complexity (MVP Features)

- **TOTP Generation/Validation:** Use `github.com/pquerna/otp` library (mature, well-tested)
- **QR Code Generation:** Use `github.com/skip2/go-qrcode` library (simple API)
- **Backup Codes:** Generate random strings, hash with bcrypt (same as passwords)
- **MFA Verification Page:** Simple HTML form (6-digit input)
- **Database Schema:** Add `mfa_enabled`, `mfa_secret`, `backup_codes` columns to `users` table

### Medium Complexity

- **Device Trust:** Cookie management + device fingerprint hashing + DB table for trusted devices
- **MFA Enforcement:** Grace period tracking, role-based rules, reminder banners
- **Admin MFA Reset:** New admin UI page, audit logging, verification checks
- **Clock Drift Handling:** Extended time window validation, drift detection logging

### High Complexity (Future Enhancements)

- **SMS Backup:** Requires SMS provider integration (Twilio), phone number management
- **WebAuthn/FIDO2:** Complex cryptographic protocol, browser compatibility testing
- **Hardware Tokens:** Procurement, distribution, replacement logistics
- **Biometric:** Platform-specific APIs (Windows Hello, TouchID), server-side verification

**Recommendation:** Start with Low + Medium complexity for MS6, defer High complexity to future milestones.

---

## Open Questions for Phase 2 (Analysis)

### Enrollment
1. **Force enrollment timing:** Mandatory at first login or grace period?
2. **Authenticator app recommendation:** Officially recommend one app? (Google Authenticator? Authy?)
3. **Enrollment help:** Live support? Video tutorial? Text guide?

### Login
4. **Time window:** 90 seconds (3 steps) sufficient or extend to 150 seconds (5 steps)?
5. **Rate limiting:** 5 attempts per 15 minutes too strict? Too lenient?
6. **Backup code UI:** Separate page or same page as TOTP input?

### Device Trust
7. **Trust duration:** 30 days appropriate or shorter (7 days?) for higher security?
8. **Fingerprint components:** Current list sufficient or add more (canvas fingerprinting)?
9. **Shared workstation policy:** Disable device trust for shared PCs?

### Enforcement
10. **Grace period:** 30 days for non-admins reasonable? Shorter (14 days)? Longer (60 days)?
11. **Gradual rollout:** Admin → Doctor → All? Or all roles simultaneously?
12. **Exemption duration:** 24-hour MFA exemption enough or 48 hours?

### Recovery
13. **Self-service recovery:** Email verification sufficient? Add security questions?
14. **Backup code count:** 10 codes enough or more (20)?
15. **Admin reset policy:** Any admin can reset or require senior admin?

### Technical
16. **Secret encryption:** AES-256 sufficient or use dedicated secrets manager (future)?
17. **Backup code storage:** Bcrypt sufficient or use stronger (Argon2)?
18. **Database schema:** New table for MFA data or extend users table?

---

## Success Criteria

**Must-Have for MS6:**
- [ ] TOTP enrollment works with Google/Microsoft/Authy authenticators
- [ ] QR code enrollment completes in <5 minutes
- [ ] Backup codes generated and downloadable
- [ ] MFA verification adds <10 seconds to login
- [ ] Device trust works (30-day expiry)
- [ ] Admin role requires MFA (enforced)
- [ ] Other roles support optional MFA (with enforcement timeline)
- [ ] Admin can reset user MFA
- [ ] Clock drift handled gracefully (90-second window)
- [ ] Backup code login works
- [ ] MFA status shown in user profile
- [ ] All MFA events logged to audit trail
- [ ] User documentation complete (enrollment guide, troubleshooting)
- [ ] Zero critical vulnerabilities in MFA implementation

**Should-Have (High Priority):**
- [ ] Device fingerprinting (security enhancement)
- [ ] Trusted device management UI (view/revoke devices)
- [ ] MFA enrollment reminder banners (before enforcement)
- [ ] Recovery flow documentation (lost device guide)

**Nice-to-Have (Future):**
- [ ] SMS backup option (requires SMS provider)
- [ ] WebAuthn/FIDO2 (phishing-resistant)
- [ ] Biometric authentication (platform-specific)
- [ ] Hardware token support (YubiKey)

---

## Next Steps

1. **Phase 2 (Analysis):** Evaluate TOTP libraries, test QR code generation, prototype enrollment flow
2. **Phase 3 (Design):** Database schema for MFA tables, UI mockups for enrollment/verification
3. **Phase 4 (Implementation):** Code MFA service, build enrollment/login flows, integrate with existing auth
4. **Phase 5 (Testing):** Test with multiple authenticator apps, test recovery flows, security testing
5. **Phase 6 (Deployment):** Create MFA policy document, train users, gradual rollout plan

---

## References

**Standards:**
- RFC 6238: TOTP (Time-Based One-Time Password Algorithm)
- RFC 4226: HOTP (HMAC-Based One-Time Password Algorithm)
- NIST SP 800-63B: Digital Identity Guidelines (Authentication)

**Libraries:**
- github.com/pquerna/otp: Go TOTP library
- github.com/skip2/go-qrcode: Go QR code generation

**Industry Data:**
- Microsoft Security Intelligence Report (MFA efficacy)
- Verizon DBIR 2023 (password breach statistics)
- Google/Harris Poll 2019 (password reuse statistics)

**Prior Work:**
- MS2: Password authentication, session management
- MS3: Audit logging, user management

---

**Status:** ✅ Requirements documented, options analyzed  
**Next:** Create Issue #065 (Audit Log UI Requirements)  
**Last Updated:** 2024-12-06
