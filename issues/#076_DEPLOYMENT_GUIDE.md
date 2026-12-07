# MFA Enrollment Implementation - Deployment Guide

## Overview
This document provides deployment and integration instructions for the MFA enrollment feature implemented in Issue #076.

## Files Created

### Database Migration
- **File:** `internal/database/migrations/00007_add_mfa.sql`
- **Tables:** `user_mfa`, `user_mfa_backup_codes`, `user_trusted_devices`, `mfa_exemptions`
- **Status:** Ready to run

### MFA Service Package (`internal/mfa/`)
1. **models.go** - Domain models for MFA entities
2. **encryption.go** - AES-256-GCM encryption utilities
3. **enrollment.go** - Core enrollment service with methods:
   - `EnrollMFA()` - Initiates enrollment, generates QR code and backup codes
   - `VerifyAndEnableMFA()` - Verifies first TOTP code to complete enrollment
   - `GetMFAStatus()` - Returns enrollment status
   - `DisableMFA()` - Disables MFA
   - `GetRemainingBackupCodeCount()` - Returns unused backup code count
4. **enrollment_test.go** - Comprehensive unit tests

### Web Layer
1. **internal/web/mfa.go** - HTTP handlers for MFA endpoints
2. **internal/web/templates/mfa_enroll.html** - Enrollment UI
3. **internal/web/web.go** - Updated with MFA integration

## Integration Steps

### 1. Generate Encryption Key

```bash
# Generate a 32-byte (256-bit) encryption key
openssl rand -hex 32
```

Save this key securely - **NEVER** commit it to version control.

### 2. Configure Environment Variables

Add to `.env` file:
```bash
MFA_ENCRYPTION_KEY=<32-byte-hex-key-from-step-1>
MFA_DEVICE_TRUST_DURATION_DAYS=30
MFA_RATE_LIMIT_ATTEMPTS=5
MFA_LOCKOUT_DURATION_MINUTES=15
```

### 3. Run Database Migration

```bash
# Using goose or your migration tool
goose -dir internal/database/migrations postgres "your-connection-string" up

# Or directly with psql
psql -d clinic_emr -f internal/database/migrations/00007_add_mfa.sql
```

Verify tables created:
```sql
\dt user_mfa*
\dt mfa_*
```

### 4. Update Application Initialization

In `cmd/emr/main.go` (or wherever the web handler is initialized), add MFA service initialization:

```go
import (
    "clinic.local/emr/internal/mfa"
    "encoding/hex"
    "os"
)

// Get encryption key from environment
encryptionKeyHex := os.Getenv("MFA_ENCRYPTION_KEY")
if encryptionKeyHex == "" {
    log.Fatal("MFA_ENCRYPTION_KEY not set")
}
encryptionKey, err := hex.DecodeString(encryptionKeyHex)
if err != nil || len(encryptionKey) != 32 {
    log.Fatal("Invalid MFA_ENCRYPTION_KEY (must be 32-byte hex)")
}

// Create MFA enrollment service
mfaService, err := mfa.NewEnrollmentService(db, encryptionKey, "Clinic EMR")
if err != nil {
    log.Fatal("Failed to create MFA service:", err)
}

// Update web.New() call to include mfaService
handler, err := web.New(
    patientService,
    visitService,
    authService,
    mfaService,        // ADD THIS LINE
    authMiddleware,
    csrfMiddleware,
    throttleMiddleware,
    permissionService,
    auditService,
    db,
    identifierSystem,
    secureCookies,
    logger,
)
```

### 5. Update Dependencies

Dependencies are already in go.mod, but ensure they're downloaded:

```bash
go mod download
go mod tidy
```

### 6. Run Tests

```bash
# Run MFA package tests
go test ./internal/mfa/... -v

# Run all tests
go test ./... -v
```

## API Endpoints

### Enrollment Flow

1. **GET** `/settings/security/mfa/enroll`
   - Displays enrollment page
   - Requires authentication

2. **POST** `/api/mfa/enroll/start`
   - Initiates enrollment
   - Returns QR code and backup codes
   - Request: `{}`
   - Response: `{qrCodeDataURL, manualSecret, backupCodes[]}`

3. **POST** `/api/mfa/verify-setup`
   - Verifies first TOTP code
   - Request: `{code: "123456"}`
   - Response: `{success: true, message: "..."}`

4. **GET** `/api/mfa/status`
   - Returns current MFA status
   - Response: `{enabled, enrolledAt, remainingBackupCodes}`

5. **POST** `/api/mfa/disable`
   - Disables MFA for user
   - Response: `{success: true, message: "..."}`

## User Flow

1. User navigates to `/settings/security/mfa/enroll`
2. Page loads, automatically calls `/api/mfa/enroll/start`
3. QR code displayed with manual secret fallback
4. 10 backup codes displayed with download option
5. User scans QR code with authenticator app
6. User enters 6-digit verification code
7. System calls `/api/mfa/verify-setup`
8. On success, MFA is enabled

## Security Features

✅ **Encryption at Rest**
- TOTP secrets encrypted with AES-256-GCM
- Backup codes hashed with bcrypt (cost 12)
- Device fingerprints hashed with SHA-256

✅ **Rate Limiting**
- Maximum 5 failed verification attempts
- 15-minute lockout after threshold
- Counter resets on successful verification

✅ **Audit Logging**
- All MFA events logged via `auditService`
- Events: enrollment_started, enrollment_completed, verification_success/failure

✅ **Code Security**
- TOTP: 6 digits, 30-second period, ±30 second time window
- Backup codes: 8 characters, no ambiguous characters (0, O, 1, I)
- Single-use backup codes

## Testing Checklist

- [ ] Database migration runs successfully
- [ ] Encryption key loads from environment
- [ ] MFA service initializes without errors
- [ ] Enrollment page displays at `/settings/security/mfa/enroll`
- [ ] QR code generates and displays
- [ ] Backup codes generate (10 codes, format XXXX-XXXX)
- [ ] QR code scans in Google Authenticator/Authy
- [ ] Valid TOTP code completes enrollment
- [ ] Invalid TOTP code rejected
- [ ] MFA status endpoint returns correct data
- [ ] Unit tests pass: `go test ./internal/mfa/... -v`

## Troubleshooting

### "MFA_ENCRYPTION_KEY not set"
- Ensure `.env` file contains the encryption key
- Verify environment variables are loaded

### "Invalid MFA_ENCRYPTION_KEY"
- Key must be exactly 32 bytes (64 hex characters)
- Regenerate with: `openssl rand -hex 32`

### "Template not found: mfa_enroll"
- Ensure `mfa_enroll.html` exists in `internal/web/templates/`
- Check embedded FS path: `//go:embed templates/*.html`

### QR code doesn't scan
- Verify QR code data URL format
- Check TOTP library version: `github.com/pquerna/otp v1.4.0`
- Test with manual secret entry

### Database errors on enrollment
- Verify migration ran successfully
- Check foreign key constraint (user_id references users.id)
- Ensure user exists in users table

## Next Steps

After deployment:

1. **Issue #077:** MFA Verification at Login
   - Implement TOTP verification middleware
   - Redirect to MFA page after password check
   - Handle backup code verification

2. **Issue #078:** Device Trust & Remember Me
   - Implement device fingerprinting
   - Create trusted device cookies
   - Device management UI

3. **Issue #079:** Backup Code Recovery
   - Regenerate backup codes
   - Admin MFA reset functionality

4. **Issue #080:** Admin MFA Management
   - Force MFA enrollment for roles
   - MFA exemption management
   - Adoption metrics dashboard

## Support

For issues or questions about this implementation:
- Review tracking document: `.pm/issues/#076_MS6_SDLC4_implementation_02_mfa-enrollment.md`
- Check design document: `.pm/issues/#071_MS6_SDLC3_design_02_mfa-system-design.md`
- Run tests: `go test ./internal/mfa/... -v`

---

**Implementation Date:** 2024-12-07  
**Status:** ✅ Complete - Ready for Integration  
**Issue:** #076 MS6 SDLC4 Implementation - MFA Enrollment
