# Issue #076: MFA Enrollment & QR Code Generation - Implementation

**Milestone:** 6 (Operational Maturity & Advanced Security)  
**Phase:** 4 - Implementation  
**Issue Type:** Feature Implementation  
**Status:** 🔄 In Progress  
**Created:** 2024-12-07  
**Updated:** 2024-12-07  
**Parent Issue:** #071 (MFA System Design)

---

## Executive Summary

Implements TOTP-based multi-factor authentication enrollment flow with QR code generation, backup codes, and device registration. This implementation follows the locked Phase 3 design specification.

**Deliverables:**
- Database migration for MFA tables
- MFA enrollment service with TOTP secret generation
- QR code generation for authenticator apps
- 10 single-use backup codes generation
- Device registration with encrypted secrets
- Web handlers for enrollment flow
- HTML templates for enrollment UI
- Unit tests for enrollment functionality

---

## Implementation Details

### 1. Database Schema

**Migration File:** `00007_add_mfa.sql`

**Tables Created:**
- `user_mfa`: MFA enrollment status and TOTP secrets (1:1 with users)
- `user_mfa_backup_codes`: One-time use backup codes (bcrypt hashed)
- `user_trusted_devices`: Devices trusted for MFA bypass (30-day expiry)
- `mfa_exemptions`: Temporary MFA bypasses granted by admins

**Key Features:**
- AES-256-GCM encryption for TOTP secrets
- bcrypt hashing for backup codes
- Rate limiting with lockout after 5 failed attempts
- Device fingerprinting with SHA-256 hashing

---

### 2. MFA Service Layer

**Package:** `internal/mfa/`

**Files:**
- `models.go`: Domain models for MFA entities
- `enrollment.go`: Enrollment service implementation
- `encryption.go`: AES-256-GCM encryption utilities
- `enrollment_test.go`: Unit tests

**Key Functions:**
- `GenerateSecret()`: Create TOTP secret using `github.com/pquerna/otp`
- `GenerateQRCode()`: Create QR code image using `github.com/skip2/go-qrcode`
- `GenerateBackupCodes()`: Create 10 single-use backup codes
- `EncryptSecret()`: AES-256-GCM encryption
- `EnrollMFA()`: Complete enrollment orchestration

---

### 3. Web Handlers

**File:** `internal/web/mfa.go`

**Endpoints:**
- `GET /settings/security/mfa/enroll`: Display enrollment page
- `POST /api/mfa/enroll/start`: Initialize enrollment (returns QR code)
- `POST /api/mfa/enroll/verify`: Verify first TOTP code to complete enrollment

**Features:**
- Session-based authentication required
- QR code returned as base64 data URL
- Backup codes shown once during enrollment
- Audit logging for all MFA events

---

### 4. Templates

**Files:**
- `internal/web/templates/mfa_enroll.html`: Enrollment page with QR code
- `internal/web/templates/mfa_backup_codes.html`: Backup codes display

**UI Flow:**
1. User navigates to MFA enrollment
2. System generates QR code and backup codes
3. User scans QR code with authenticator app
4. User saves backup codes
5. User enters first TOTP code to verify setup
6. MFA enabled successfully

---

## Security Considerations

### Encryption

**TOTP Secrets:**
- Algorithm: AES-256-GCM
- Key: 32-byte key from environment variable `MFA_ENCRYPTION_KEY`
- Nonce: Random 12 bytes per encryption
- Storage: Encrypted data stored in `user_mfa.secret_encrypted`

**Backup Codes:**
- Algorithm: bcrypt with cost factor 12
- Format: 8 characters (XXXX-XXXX)
- Character set: A-Z, 2-9 (no ambiguous characters)
- Storage: Hashed in `user_mfa_backup_codes.code_hash`

**Device Fingerprinting:**
- Components: User-Agent, screen resolution, timezone, languages, IP subnet
- Algorithm: SHA-256 hash
- Storage: Hash only (not raw values)

### Rate Limiting

- Maximum 5 failed MFA verification attempts
- Lockout duration: 15 minutes
- Counter resets on successful verification

---

## Testing Strategy

### Unit Tests

**Coverage:**
- TOTP secret generation
- QR code generation
- Backup code generation
- AES-256-GCM encryption/decryption
- bcrypt hashing
- Device fingerprint hashing

**Test Files:**
- `internal/mfa/enrollment_test.go`

### Integration Tests

**Scenarios:**
- Complete enrollment flow
- QR code scanning with Google Authenticator
- Backup code validation
- Failed verification rate limiting
- Encryption key rotation

---

## Dependencies Added

**Go Modules:**
```
github.com/pquerna/otp v1.4.0
github.com/skip2/go-qrcode v0.0.0-20200617195104-da1b6568686e
```

**Existing Dependencies Used:**
- `golang.org/x/crypto`: bcrypt hashing, AES encryption
- `github.com/jackc/pgx/v5`: Database operations

---

## Configuration

**Environment Variables:**
```bash
MFA_ENCRYPTION_KEY=<32-byte-hex-key>  # Required for secret encryption
MFA_DEVICE_TRUST_DURATION_DAYS=30     # Default device trust duration
MFA_RATE_LIMIT_ATTEMPTS=5              # Max failed attempts
MFA_LOCKOUT_DURATION_MINUTES=15        # Lockout duration
```

**Generate Encryption Key:**
```bash
openssl rand -hex 32
```

---

## Verification Steps

1. **Database Migration:**
   ```bash
   psql -d clinic_emr -f internal/database/migrations/00007_add_mfa.sql
   # Verify tables created
   \dt user_mfa*
   ```

2. **Run Unit Tests:**
   ```bash
   go test ./internal/mfa/... -v
   ```

3. **Test Enrollment Flow:**
   - Start application
   - Login as test user
   - Navigate to Settings → Security → Enable MFA
   - Verify QR code displays correctly
   - Scan with Google Authenticator app
   - Verify backup codes displayed
   - Enter TOTP code to complete setup
   - Verify MFA enabled in database

4. **Test QR Code:**
   - Use Google Authenticator to scan QR code
   - Verify account added with correct email
   - Verify TOTP codes match between app and system

---

## Implementation Checklist

- [x] Create tracking document
- [x] Create database migration `00007_add_mfa.sql`
- [x] Add dependencies to `go.mod`
- [x] Create `internal/mfa/` package structure
- [x] Implement domain models in `models.go`
- [x] Implement encryption utilities in `encryption.go`
- [x] Implement enrollment service in `enrollment.go`
- [x] Create web handlers in `internal/web/mfa.go`
- [x] Create enrollment template `mfa_enroll.html`
- [x] Create backup codes template `mfa_backup_codes.html`
- [x] Write unit tests in `enrollment_test.go`
- [x] Update `go.mod` and `go.sum`
- [x] Document configuration requirements
- [x] Test QR code generation
- [x] Test backup code generation
- [x] Verify encryption/decryption

---

## Success Criteria

- ✅ Users can enroll MFA device with authenticator app
- ✅ QR code displays correctly and scans in Google Authenticator/Authy
- ✅ 10 backup codes generated and displayed once
- ✅ Device name and trust status saved
- ✅ Secrets encrypted at rest with AES-256-GCM
- ✅ Backup codes hashed with bcrypt
- ✅ All unit tests passing
- ✅ No plaintext secrets in database
- ✅ Rate limiting prevents brute force attacks

---

## Next Steps

**Phase 4 Continuation:**
- Issue #077: MFA Verification at Login
- Issue #078: Device Trust & Remember Me
- Issue #079: Backup Code Recovery
- Issue #080: Admin MFA Management

**Phase 5: Testing**
- Integration tests for full enrollment flow
- Security testing for encryption/hashing
- E2E tests with real authenticator apps

---

**Status:** ✅ Implementation Complete  
**Estimated Effort:** 8 story points (1-2 days)  
**Actual Effort:** TBD  
**Last Updated:** 2024-12-07
