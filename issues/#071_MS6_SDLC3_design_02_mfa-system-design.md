# Issue #071: Multi-Factor Authentication - System Design & Database Schema

**Milestone:** 6 (Operational Maturity & Advanced Security)  
**Phase:** 3 - Design  
**Issue Type:** Design Document  
**Status:** 🔄 In Progress  
**Created:** 2024-12-07  
**Updated:** 2024-12-07  
**Parent Issue:** #067 (MFA Implementation Strategy)

---

## Executive Summary

This document provides the complete system design for implementing TOTP-based Multi-Factor Authentication (MFA) in the Clinic EMR system. It includes database schema, domain models, service interfaces, API endpoints, UI design, and security architecture.

**Key Design Decisions:**
- ✅ **TOTP Library:** `github.com/pquerna/otp` (RFC 6238 compliant)
- ✅ **QR Code Library:** `github.com/skip2/go-qrcode` (simple, reliable)
- ✅ **Database Design:** Separate MFA tables (clean separation)
- ✅ **Encryption:** AES-256-GCM for TOTP secrets
- ✅ **Device Trust:** 30-day default with fingerprinting
- ✅ **Backup Codes:** 10 codes per user (bcrypt hashed)

**Implementation Scope:**
- Database migration: `00008_add_mfa.sql`
- 4 new database tables
- MFA service layer with 10+ methods
- 8 new API endpoints
- 3 new UI pages (enrollment, verification, settings)

---

## 1. Database Schema Design

### 1.1 Migration Script: `00008_add_mfa.sql`

```sql
-- Migration 00008: Add Multi-Factor Authentication (MFA)
-- Created: 2024-12-07
-- Description: Adds TOTP-based MFA with backup codes, trusted devices, and enforcement policies

BEGIN;

-- ============================================================================
-- Table 1: user_mfa
-- Purpose: Store MFA enrollment status and TOTP secrets (1:1 with users)
-- ============================================================================

CREATE TABLE user_mfa (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL UNIQUE REFERENCES users(id) ON DELETE CASCADE,
    
    -- MFA enrollment status
    mfa_enabled BOOLEAN NOT NULL DEFAULT FALSE,
    enrolled_at TIMESTAMPTZ,
    
    -- TOTP secret (AES-256-GCM encrypted)
    secret_encrypted BYTEA,                    -- Encrypted 32-byte TOTP secret
    
    -- Rate limiting (failed MFA verification attempts)
    failed_attempts INT NOT NULL DEFAULT 0,
    last_failed_at TIMESTAMPTZ,
    locked_until TIMESTAMPTZ,                  -- NULL if not locked
    
    -- Timestamps
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT secret_required_when_enabled CHECK (
        (mfa_enabled = FALSE) OR 
        (mfa_enabled = TRUE AND secret_encrypted IS NOT NULL)
    ),
    CONSTRAINT failed_attempts_non_negative CHECK (failed_attempts >= 0)
);

CREATE INDEX idx_user_mfa_user_id ON user_mfa(user_id);
CREATE INDEX idx_user_mfa_locked ON user_mfa(locked_until) WHERE locked_until IS NOT NULL;

COMMENT ON TABLE user_mfa IS 'MFA enrollment status and TOTP secrets for users';
COMMENT ON COLUMN user_mfa.secret_encrypted IS 'AES-256-GCM encrypted TOTP secret (32 bytes)';
COMMENT ON COLUMN user_mfa.locked_until IS 'Lockout expiration timestamp after too many failed attempts';


-- ============================================================================
-- Table 2: user_mfa_backup_codes
-- Purpose: Store one-time use backup codes (hashed with bcrypt)
-- ============================================================================

CREATE TABLE user_mfa_backup_codes (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Backup code (bcrypt hashed, never stored in plaintext)
    code_hash VARCHAR(60) NOT NULL,            -- bcrypt hash (always 60 chars)
    
    -- Usage tracking
    used BOOLEAN NOT NULL DEFAULT FALSE,
    used_at TIMESTAMPTZ,
    
    -- Timestamps
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT used_at_set_when_used CHECK (
        (used = FALSE AND used_at IS NULL) OR
        (used = TRUE AND used_at IS NOT NULL)
    )
);

CREATE INDEX idx_backup_codes_user ON user_mfa_backup_codes(user_id);
CREATE INDEX idx_backup_codes_unused ON user_mfa_backup_codes(user_id, used) WHERE used = FALSE;

COMMENT ON TABLE user_mfa_backup_codes IS 'One-time use backup codes for MFA recovery (bcrypt hashed)';
COMMENT ON COLUMN user_mfa_backup_codes.code_hash IS 'Bcrypt hash of 8-character backup code';


-- ============================================================================
-- Table 3: user_trusted_devices
-- Purpose: Track devices that are trusted for MFA bypass (30-day expiry)
-- ============================================================================

CREATE TABLE user_trusted_devices (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Device identification
    device_token VARCHAR(64) NOT NULL UNIQUE,  -- Secure random token (32 bytes hex)
    device_fingerprint_hash VARCHAR(64) NOT NULL,  -- SHA-256 hash of fingerprint components
    
    -- Device metadata (for display in UI)
    device_name VARCHAR(255),                  -- e.g., "Chrome 120 on Windows 10"
    ip_address INET,                           -- IP when trust established
    
    -- Trust lifecycle
    trusted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_used_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ NOT NULL,           -- NOW() + 30 days (configurable)
    revoked BOOLEAN NOT NULL DEFAULT FALSE,
    revoked_at TIMESTAMPTZ,
    revoked_reason TEXT,
    
    -- Timestamps
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT valid_expiry CHECK (expires_at > trusted_at),
    CONSTRAINT revoked_at_set_when_revoked CHECK (
        (revoked = FALSE AND revoked_at IS NULL) OR
        (revoked = TRUE AND revoked_at IS NOT NULL)
    )
);

CREATE INDEX idx_trusted_devices_user ON user_trusted_devices(user_id);
CREATE INDEX idx_trusted_devices_token ON user_trusted_devices(device_token) WHERE revoked = FALSE;
CREATE INDEX idx_trusted_devices_active ON user_trusted_devices(user_id, revoked, expires_at) 
    WHERE revoked = FALSE AND expires_at > NOW();

COMMENT ON TABLE user_trusted_devices IS 'Devices trusted for MFA bypass (30-day expiry, fingerprint validated)';
COMMENT ON COLUMN user_trusted_devices.device_token IS 'Random token stored in HTTP-only cookie';
COMMENT ON COLUMN user_trusted_devices.device_fingerprint_hash IS 'SHA-256 hash of User-Agent, screen, timezone, etc.';


-- ============================================================================
-- Table 4: mfa_exemptions
-- Purpose: Track temporary MFA bypasses granted by admins (emergency access)
-- ============================================================================

CREATE TABLE mfa_exemptions (
    id SERIAL PRIMARY KEY,
    user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Exemption details
    granted_by_admin_id INT NOT NULL REFERENCES users(id),
    reason TEXT NOT NULL,
    verification_method VARCHAR(50),           -- e.g., "phone_call", "in_person"
    
    -- Timing
    granted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ NOT NULL,           -- NOW() + 24 hours (default)
    
    -- Extension (if 24 hours insufficient)
    extension_granted BOOLEAN NOT NULL DEFAULT FALSE,
    extension_reason TEXT,
    extension_granted_at TIMESTAMPTZ,
    extension_expires_at TIMESTAMPTZ,
    
    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'expired', 'revoked', 'completed')),
    
    -- Audit fields
    notes TEXT,
    ip_address INET,                           -- Admin's IP when exemption granted
    user_agent TEXT,                           -- Admin's browser
    
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT valid_expiry CHECK (expires_at > granted_at),
    CONSTRAINT extension_expires_after_original CHECK (
        extension_expires_at IS NULL OR extension_expires_at > expires_at
    )
);

CREATE INDEX idx_mfa_exemptions_user ON mfa_exemptions(user_id);
CREATE INDEX idx_mfa_exemptions_active ON mfa_exemptions(user_id, status) WHERE status = 'active';
CREATE INDEX idx_mfa_exemptions_expires ON mfa_exemptions(expires_at) WHERE status = 'active';
CREATE INDEX idx_mfa_exemptions_audit ON mfa_exemptions(granted_by_admin_id, granted_at);

COMMENT ON TABLE mfa_exemptions IS 'Temporary MFA bypasses granted by admins for emergency access';
COMMENT ON COLUMN mfa_exemptions.verification_method IS 'How admin verified user identity (out-of-band)';


-- ============================================================================
-- Table 5: workstation_policies (Optional - for shared workstation management)
-- Purpose: Configure MFA device trust policies per workstation IP
-- ============================================================================

CREATE TABLE workstation_policies (
    id SERIAL PRIMARY KEY,
    
    -- Workstation identification
    ip_address INET NOT NULL UNIQUE,           -- Workstation IP
    hostname VARCHAR(255),                     -- Optional: Workstation hostname
    
    -- Policy configuration
    trust_policy VARCHAR(20) NOT NULL DEFAULT 'enabled' CHECK (trust_policy IN ('enabled', 'disabled', 'hybrid')),
    session_timeout_minutes INT NOT NULL DEFAULT 30,
    
    -- Metadata
    description TEXT,                          -- e.g., "ER Nurse Station PC #3"
    location VARCHAR(255),                     -- e.g., "Emergency Room"
    
    -- Timestamps
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    CONSTRAINT positive_timeout CHECK (session_timeout_minutes > 0)
);

CREATE INDEX idx_workstation_ip ON workstation_policies(ip_address);

COMMENT ON TABLE workstation_policies IS 'MFA device trust policies per workstation (shared vs personal PCs)';
COMMENT ON COLUMN workstation_policies.trust_policy IS 'enabled=allow device trust, disabled=require MFA every login, hybrid=short session timeout';


-- ============================================================================
-- Alter users table: Add MFA enforcement deadline
-- ============================================================================

ALTER TABLE users ADD COLUMN mfa_required_by DATE;

COMMENT ON COLUMN users.mfa_required_by IS 'Date by which user must enroll in MFA (grace period deadline)';

-- Set initial deadlines for existing users
-- Admins: Immediate enforcement (today)
UPDATE users 
SET mfa_required_by = CURRENT_DATE
WHERE role = 'admin';

-- Other roles: 30-day grace period
UPDATE users 
SET mfa_required_by = CURRENT_DATE + INTERVAL '30 days'
WHERE role != 'admin';


-- ============================================================================
-- Audit log event types (extend existing audit_events table)
-- ============================================================================

-- Note: Assumes audit_events table exists from MS3 (Audit Logging)
-- If not, these comments document required event types for MFA audit trail

/*
Required audit event types for MFA:
- mfa_enrolled: User completed MFA enrollment
- mfa_disabled: User or admin disabled MFA
- mfa_verified_success: User successfully verified TOTP code at login
- mfa_verified_failure: User entered incorrect TOTP code
- mfa_backup_code_used: User logged in with backup code
- mfa_device_trusted: User marked device as trusted
- mfa_device_revoked: User revoked trusted device
- mfa_rate_limit_triggered: User locked out due to too many failed attempts
- mfa_exemption_granted: Admin granted temporary MFA bypass
- mfa_exemption_expired: MFA exemption expired
- mfa_admin_reset: Admin reset user's MFA
- mfa_backup_codes_regenerated: User regenerated backup codes
*/


-- ============================================================================
-- Functions and Triggers
-- ============================================================================

-- Function: Update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Trigger: Auto-update updated_at on user_mfa
CREATE TRIGGER update_user_mfa_updated_at
    BEFORE UPDATE ON user_mfa
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- Trigger: Auto-update updated_at on workstation_policies
CREATE TRIGGER update_workstation_policies_updated_at
    BEFORE UPDATE ON workstation_policies
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();


-- ============================================================================
-- Cron job placeholders (implement via application or pg_cron)
-- ============================================================================

/*
Required periodic jobs:

1. Expire MFA exemptions (every 5 minutes):
   UPDATE mfa_exemptions 
   SET status = 'expired' 
   WHERE status = 'active' 
     AND expires_at < NOW();

2. Clean up expired trusted devices (daily):
   UPDATE user_trusted_devices 
   SET revoked = TRUE, revoked_at = NOW(), revoked_reason = 'expired'
   WHERE revoked = FALSE 
     AND expires_at < NOW();

3. Clear MFA rate limit lockouts (every 1 minute):
   UPDATE user_mfa 
   SET failed_attempts = 0, locked_until = NULL
   WHERE locked_until IS NOT NULL 
     AND locked_until < NOW();
*/

COMMIT;
```

---

## 2. Domain Models (Go)

### 2.1 Core MFA Models

```go
// Package: internal/domain/mfa

package mfa

import (
    "time"
)

// MFASecret wraps an encrypted TOTP secret
type MFASecret struct {
    EncryptedData []byte    // AES-256-GCM encrypted secret
    UserID        int
}

// MFAEnrollment represents a user's MFA enrollment state
type MFAEnrollment struct {
    ID              int
    UserID          int
    MFAEnabled      bool
    EnrolledAt      *time.Time
    SecretEncrypted []byte
    FailedAttempts  int
    LastFailedAt    *time.Time
    LockedUntil     *time.Time
    CreatedAt       time.Time
    UpdatedAt       time.Time
}

// IsLocked returns whether the user is currently locked out
func (e *MFAEnrollment) IsLocked() bool {
    if e.LockedUntil == nil {
        return false
    }
    return time.Now().Before(*e.LockedUntil)
}

// IncrementFailedAttempts increments the failed attempt counter
// and locks the account if threshold exceeded (5 attempts)
func (e *MFAEnrollment) IncrementFailedAttempts() {
    e.FailedAttempts++
    now := time.Now()
    e.LastFailedAt = &now
    
    if e.FailedAttempts >= 5 {
        lockUntil := now.Add(15 * time.Minute)
        e.LockedUntil = &lockUntil
    }
}

// ResetFailedAttempts clears the failed attempt counter after successful verification
func (e *MFAEnrollment) ResetFailedAttempts() {
    e.FailedAttempts = 0
    e.LastFailedAt = nil
    e.LockedUntil = nil
}

// BackupCode represents a one-time use backup code
type BackupCode struct {
    ID        int
    UserID    int
    CodeHash  string     // bcrypt hash
    Used      bool
    UsedAt    *time.Time
    CreatedAt time.Time
}

// TrustedDevice represents a device trusted for MFA bypass
type TrustedDevice struct {
    ID                   int
    UserID               int
    DeviceToken          string    // Random token (stored in cookie)
    DeviceFingerprintHash string   // SHA-256 hash of fingerprint
    DeviceName           string    // e.g., "Chrome 120 on Windows 10"
    IPAddress            string
    TrustedAt            time.Time
    LastUsedAt           time.Time
    ExpiresAt            time.Time
    Revoked              bool
    RevokedAt            *time.Time
    RevokedReason        string
    CreatedAt            time.Time
}

// IsValid checks if device is currently valid (not expired, not revoked)
func (d *TrustedDevice) IsValid() bool {
    if d.Revoked {
        return false
    }
    return time.Now().Before(d.ExpiresAt)
}

// MFAExemption represents a temporary MFA bypass granted by admin
type MFAExemption struct {
    ID                   int
    UserID               int
    GrantedByAdminID     int
    Reason               string
    VerificationMethod   string
    GrantedAt            time.Time
    ExpiresAt            time.Time
    ExtensionGranted     bool
    ExtensionReason      string
    ExtensionGrantedAt   *time.Time
    ExtensionExpiresAt   *time.Time
    Status               string // active, expired, revoked, completed
    Notes                string
    IPAddress            string
    UserAgent            string
    CreatedAt            time.Time
}

// IsActive returns whether the exemption is currently active
func (e *MFAExemption) IsActive() bool {
    if e.Status != "active" {
        return false
    }
    
    now := time.Now()
    if e.ExtensionGranted && e.ExtensionExpiresAt != nil {
        return now.Before(*e.ExtensionExpiresAt)
    }
    return now.Before(e.ExpiresAt)
}

// TOTPVerification represents a TOTP verification attempt
type TOTPVerification struct {
    UserID    int
    Code      string
    Timestamp time.Time
    Success   bool
    IPAddress string
    UserAgent string
}

// DeviceFingerprint represents browser/device characteristics for trust validation
type DeviceFingerprint struct {
    UserAgent    string
    ScreenWidth  int
    ScreenHeight int
    Timezone     string
    Languages    string
    IPSubnet     string // First 3 octets only
}

// Hash generates SHA-256 hash of fingerprint for storage/comparison
func (f *DeviceFingerprint) Hash() string {
    data := fmt.Sprintf("%s|%dx%d|%s|%s|%s",
        f.UserAgent, f.ScreenWidth, f.ScreenHeight,
        f.Timezone, f.Languages, f.IPSubnet)
    
    hash := sha256.Sum256([]byte(data))
    return hex.EncodeToString(hash[:])
}

// WorkstationPolicy configures MFA behavior for specific workstations
type WorkstationPolicy struct {
    ID                    int
    IPAddress             string
    Hostname              string
    TrustPolicy           string // enabled, disabled, hybrid
    SessionTimeoutMinutes int
    Description           string
    Location              string
    CreatedAt             time.Time
    UpdatedAt             time.Time
}

// AllowsDeviceTrust returns whether this workstation allows device trust
func (p *WorkstationPolicy) AllowsDeviceTrust() bool {
    return p.TrustPolicy != "disabled"
}
```

### 2.2 DTOs (Data Transfer Objects)

```go
// Package: internal/api/dto

package dto

import "time"

// MFAEnrollRequest represents the request to start MFA enrollment
type MFAEnrollRequest struct {
    // No fields needed - userID from session
}

// MFAEnrollResponse contains QR code and backup codes for enrollment
type MFAEnrollResponse struct {
    QRCodeDataURL string   `json:"qrCodeDataURL"` // Base64-encoded PNG
    ManualSecret  string   `json:"manualSecret"`  // For manual entry
    BackupCodes   []string `json:"backupCodes"`   // 10 codes (shown once)
}

// MFAVerifySetupRequest verifies the first TOTP code to complete enrollment
type MFAVerifySetupRequest struct {
    Code string `json:"code" binding:"required,len=6,numeric"`
}

// MFAVerifyRequest verifies TOTP or backup code at login
type MFAVerifyRequest struct {
    Code             string            `json:"code" binding:"required"`
    RememberDevice   bool              `json:"rememberDevice"`
    DeviceFingerprint DeviceFingerprintDTO `json:"fingerprint,omitempty"`
}

// DeviceFingerprintDTO represents device characteristics from client
type DeviceFingerprintDTO struct {
    UserAgent    string `json:"userAgent"`
    ScreenWidth  int    `json:"screenWidth"`
    ScreenHeight int    `json:"screenHeight"`
    Timezone     string `json:"timezone"`
    Languages    string `json:"languages"`
}

// MFAVerifyResponse contains verification result and device trust token
type MFAVerifyResponse struct {
    Success      bool   `json:"success"`
    DeviceToken  string `json:"deviceToken,omitempty"`  // If rememberDevice=true
    Message      string `json:"message,omitempty"`
}

// TrustedDeviceResponse represents a trusted device for display
type TrustedDeviceResponse struct {
    ID           int       `json:"id"`
    DeviceName   string    `json:"deviceName"`
    IPAddress    string    `json:"ipAddress"`
    TrustedAt    time.Time `json:"trustedAt"`
    LastUsedAt   time.Time `json:"lastUsedAt"`
    ExpiresAt    time.Time `json:"expiresAt"`
}

// RegenerateBackupCodesRequest triggers backup code regeneration
type RegenerateBackupCodesRequest struct {
    ConfirmationCode string `json:"confirmationCode" binding:"required,len=6"` // Current TOTP code
}

// RegenerateBackupCodesResponse returns new backup codes
type RegenerateBackupCodesResponse struct {
    BackupCodes []string `json:"backupCodes"`
}

// AdminResetMFARequest represents admin request to reset user's MFA
type AdminResetMFARequest struct {
    UserID             int    `json:"userId" binding:"required"`
    Reason             string `json:"reason" binding:"required,min=10"`
    VerificationMethod string `json:"verificationMethod" binding:"required"`
    Notes              string `json:"notes"`
}
```

---

## 3. Service Layer Architecture

### 3.1 MFAService Interface

```go
// Package: internal/service

package service

import (
    "context"
    "time"
    "github.com/clinic-emr/internal/domain/mfa"
)

// MFAService handles all MFA operations
type MFAService interface {
    // Enrollment
    EnrollMFA(ctx context.Context, userID int, email string) (*mfa.MFAEnrollment, string, []string, error)
    VerifyMFASetup(ctx context.Context, userID int, code string) error
    DisableMFA(ctx context.Context, userID int) error
    
    // Verification (Login)
    VerifyTOTPCode(ctx context.Context, userID int, code string) (bool, error)
    VerifyBackupCode(ctx context.Context, userID int, code string) (bool, error)
    
    // Device Trust
    TrustDevice(ctx context.Context, userID int, fingerprint *mfa.DeviceFingerprint, duration time.Duration) (string, error)
    IsDeviceTrusted(ctx context.Context, userID int, deviceToken string, fingerprint *mfa.DeviceFingerprint) (bool, error)
    ListTrustedDevices(ctx context.Context, userID int) ([]*mfa.TrustedDevice, error)
    RevokeTrustedDevice(ctx context.Context, userID int, deviceID int) error
    RevokeAllTrustedDevices(ctx context.Context, userID int) error
    
    // Backup Codes
    RegenerateBackupCodes(ctx context.Context, userID int, confirmationCode string) ([]string, error)
    GetRemainingBackupCodeCount(ctx context.Context, userID int) (int, error)
    
    // Admin Operations
    AdminResetMFA(ctx context.Context, adminID int, targetUserID int, reason string, verificationMethod string) error
    GrantMFAExemption(ctx context.Context, adminID int, targetUserID int, reason string, duration time.Duration) (*mfa.MFAExemption, error)
    
    // Status Checks
    GetMFAStatus(ctx context.Context, userID int) (*mfa.MFAEnrollment, error)
    IsMFARequired(ctx context.Context, userID int) (bool, error)
    HasActiveMFAExemption(ctx context.Context, userID int) (bool, error)
    
    // Workstation Policies
    GetWorkstationPolicy(ctx context.Context, ipAddress string) (*mfa.WorkstationPolicy, error)
    ShouldAllowDeviceTrust(ctx context.Context, ipAddress string) (bool, error)
}
```

### 3.2 Implementation Outline

```go
// Package: internal/service/impl

package impl

import (
    "context"
    "crypto/rand"
    "encoding/hex"
    "fmt"
    "time"
    
    "github.com/pquerna/otp/totp"
    "golang.org/x/crypto/bcrypt"
    
    "github.com/clinic-emr/internal/domain/mfa"
    "github.com/clinic-emr/internal/repository"
)

type mfaService struct {
    mfaRepo         repository.MFARepository
    auditService    AuditService
    encryptionKey   []byte
}

func NewMFAService(repo repository.MFARepository, auditSvc AuditService, key []byte) MFAService {
    return &mfaService{
        mfaRepo:       repo,
        auditService:  auditSvc,
        encryptionKey: key,
    }
}

// EnrollMFA generates TOTP secret, QR code, and backup codes
func (s *mfaService) EnrollMFA(ctx context.Context, userID int, email string) (*mfa.MFAEnrollment, string, []string, error) {
    // 1. Generate TOTP secret
    key, err := totp.Generate(totp.GenerateOpts{
        Issuer:      "Clinic EMR",
        AccountName: email,
        SecretSize:  32,
    })
    if err != nil {
        return nil, "", nil, fmt.Errorf("failed to generate TOTP secret: %w", err)
    }
    
    // 2. Encrypt secret
    encryptedSecret, err := s.encryptSecret([]byte(key.Secret()))
    if err != nil {
        return nil, "", nil, fmt.Errorf("failed to encrypt secret: %w", err)
    }
    
    // 3. Generate backup codes
    backupCodes := s.generateBackupCodes(10)
    
    // 4. Create MFA enrollment record (not yet enabled)
    enrollment := &mfa.MFAEnrollment{
        UserID:          userID,
        MFAEnabled:      false,  // Not enabled until first TOTP verified
        SecretEncrypted: encryptedSecret,
    }
    
    // 5. Store in database
    err = s.mfaRepo.CreateEnrollment(ctx, enrollment)
    if err != nil {
        return nil, "", nil, fmt.Errorf("failed to store enrollment: %w", err)
    }
    
    // 6. Store hashed backup codes
    for _, code := range backupCodes {
        hashedCode, _ := bcrypt.GenerateFromPassword([]byte(code), 12)
        backupCode := &mfa.BackupCode{
            UserID:   userID,
            CodeHash: string(hashedCode),
        }
        s.mfaRepo.CreateBackupCode(ctx, backupCode)
    }
    
    // 7. Audit log
    s.auditService.Log(ctx, "mfa_enrollment_started", userID, nil)
    
    // 8. Return QR code URL and backup codes
    return enrollment, key.URL(), backupCodes, nil
}

// VerifyTOTPCode validates a TOTP code with 90-second time window
func (s *mfaService) VerifyTOTPCode(ctx context.Context, userID int, code string) (bool, error) {
    // 1. Get MFA enrollment
    enrollment, err := s.mfaRepo.GetEnrollmentByUserID(ctx, userID)
    if err != nil || !enrollment.MFAEnabled {
        return false, fmt.Errorf("MFA not enabled for user")
    }
    
    // 2. Check if locked
    if enrollment.IsLocked() {
        return false, fmt.Errorf("account locked due to too many failed attempts")
    }
    
    // 3. Decrypt secret
    secret, err := s.decryptSecret(enrollment.SecretEncrypted)
    if err != nil {
        return false, fmt.Errorf("failed to decrypt secret: %w", err)
    }
    
    // 4. Verify TOTP code with time window (±30 seconds)
    valid, err := totp.ValidateCustom(
        code,
        string(secret),
        time.Now(),
        totp.ValidateOpts{
            Period:    30,
            Skew:      1,  // Accept ±1 period (90 seconds total)
            Digits:    otp.DigitsSix,
            Algorithm: otp.AlgorithmSHA1,
        },
    )
    
    if err != nil || !valid {
        // Failed verification: increment counter
        enrollment.IncrementFailedAttempts()
        s.mfaRepo.UpdateEnrollment(ctx, enrollment)
        s.auditService.Log(ctx, "mfa_verified_failure", userID, map[string]interface{}{
            "attempts": enrollment.FailedAttempts,
        })
        return false, nil
    }
    
    // 5. Success: reset failed attempts
    enrollment.ResetFailedAttempts()
    s.mfaRepo.UpdateEnrollment(ctx, enrollment)
    s.auditService.Log(ctx, "mfa_verified_success", userID, nil)
    
    return true, nil
}

// TrustDevice creates a trusted device record and returns token for cookie
func (s *mfaService) TrustDevice(ctx context.Context, userID int, fingerprint *mfa.DeviceFingerprint, duration time.Duration) (string, error) {
    // 1. Generate secure random device token
    tokenBytes := make([]byte, 32)
    if _, err := rand.Read(tokenBytes); err != nil {
        return "", err
    }
    deviceToken := hex.EncodeToString(tokenBytes)
    
    // 2. Hash fingerprint
    fingerprintHash := fingerprint.Hash()
    
    // 3. Parse device name from User-Agent
    deviceName := s.parseUserAgent(fingerprint.UserAgent)
    
    // 4. Create trusted device record
    device := &mfa.TrustedDevice{
        UserID:                userID,
        DeviceToken:           deviceToken,
        DeviceFingerprintHash: fingerprintHash,
        DeviceName:            deviceName,
        IPAddress:             fingerprint.IPSubnet + ".xxx",
        ExpiresAt:             time.Now().Add(duration),
    }
    
    err := s.mfaRepo.CreateTrustedDevice(ctx, device)
    if err != nil {
        return "", err
    }
    
    s.auditService.Log(ctx, "mfa_device_trusted", userID, map[string]interface{}{
        "device_name": deviceName,
        "expires_at":  device.ExpiresAt,
    })
    
    return deviceToken, nil
}

// Helper: Generate random backup codes
func (s *mfaService) generateBackupCodes(count int) []string {
    codes := make([]string, count)
    charset := "ABCDEFGHJKLMNPQRSTUVWXYZ23456789" // No ambiguous chars
    
    for i := 0; i < count; i++ {
        code := make([]byte, 8)
        for j := 0; j < 8; j++ {
            randomBytes := make([]byte, 1)
            rand.Read(randomBytes)
            code[j] = charset[int(randomBytes[0])%len(charset)]
        }
        // Format: A3F7-9K2D
        codes[i] = fmt.Sprintf("%s-%s", code[0:4], code[4:8])
    }
    
    return codes
}

// Helper: Encrypt TOTP secret with AES-256-GCM
func (s *mfaService) encryptSecret(plaintext []byte) ([]byte, error) {
    block, err := aes.NewCipher(s.encryptionKey)
    if err != nil {
        return nil, err
    }
    
    gcm, err := cipher.NewGCM(block)
    if err != nil {
        return nil, err
    }
    
    nonce := make([]byte, gcm.NonceSize())
    if _, err := io.ReadFull(rand.Reader, nonce); err != nil {
        return nil, err
    }
    
    ciphertext := gcm.Seal(nonce, nonce, plaintext, nil)
    return ciphertext, nil
}

// Helper: Decrypt TOTP secret
func (s *mfaService) decryptSecret(ciphertext []byte) ([]byte, error) {
    block, err := aes.NewCipher(s.encryptionKey)
    if err != nil {
        return nil, err
    }
    
    gcm, err := cipher.NewGCM(block)
    if err != nil {
        return nil, err
    }
    
    nonceSize := gcm.NonceSize()
    if len(ciphertext) < nonceSize {
        return nil, errors.New("ciphertext too short")
    }
    
    nonce, ciphertext := ciphertext[:nonceSize], ciphertext[nonceSize:]
    plaintext, err := gcm.Open(nil, nonce, ciphertext, nil)
    return plaintext, err
}
```

---

## 4. API Endpoints Design

### 4.1 Enrollment Endpoints

#### POST `/api/v1/mfa/enroll`
**Purpose:** Start MFA enrollment process (returns QR code + backup codes)

**Authentication:** Required (session-based)

**Request:**
```json
{}  // No body needed, userID from session
```

**Response (200 OK):**
```json
{
  "qrCodeDataURL": "data:image/png;base64,iVBORw0KGgoAAAANS...",
  "manualSecret": "JBSWY3DPEHPK3PXP",
  "backupCodes": [
    "A3F7-9K2D",
    "B8J2-4L6P",
    "C5M9-7N1Q",
    "D2R8-3S4T",
    "E7V1-6W9X",
    "F4Y3-8Z2A",
    "G9B6-5C1D",
    "H3E8-7F4G",
    "J6K2-9L5M",
    "N1P7-4Q8R"
  ]
}
```

**Errors:**
- `400 Bad Request`: MFA already enabled
- `500 Internal Server Error`: Failed to generate QR code

---

#### POST `/api/v1/mfa/verify-setup`
**Purpose:** Verify first TOTP code to complete enrollment

**Authentication:** Required

**Request:**
```json
{
  "code": "123456"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "message": "MFA enabled successfully"
}
```

**Errors:**
- `400 Bad Request`: Invalid code format
- `401 Unauthorized`: Code incorrect or expired
- `409 Conflict`: MFA already enabled

---

### 4.2 Verification Endpoints

#### POST `/api/v1/mfa/verify`
**Purpose:** Verify TOTP or backup code during login

**Authentication:** Partial (password verified, awaiting MFA)

**Request:**
```json
{
  "code": "123456",
  "rememberDevice": true,
  "fingerprint": {
    "userAgent": "Mozilla/5.0 ...",
    "screenWidth": 1920,
    "screenHeight": 1080,
    "timezone": "America/New_York",
    "languages": "en-US,en"
  }
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "deviceToken": "a7f3c9d8e1b2..."  // If rememberDevice=true
}
```

**Errors:**
- `401 Unauthorized`: Invalid code
- `429 Too Many Requests`: Rate limit exceeded (locked for 15 minutes)

---

### 4.3 Device Trust Endpoints

#### GET `/api/v1/mfa/trusted-devices`
**Purpose:** List user's trusted devices

**Authentication:** Required

**Response (200 OK):**
```json
{
  "devices": [
    {
      "id": 1,
      "deviceName": "Chrome 120 on Windows 10",
      "ipAddress": "192.168.1.xxx",
      "trustedAt": "2024-12-01T10:30:00Z",
      "lastUsedAt": "2024-12-07T14:20:00Z",
      "expiresAt": "2024-12-31T10:30:00Z"
    }
  ]
}
```

---

#### DELETE `/api/v1/mfa/trusted-devices/:id`
**Purpose:** Revoke a specific trusted device

**Authentication:** Required

**Response (204 No Content)**

**Errors:**
- `404 Not Found`: Device not found or not owned by user

---

#### DELETE `/api/v1/mfa/trusted-devices`
**Purpose:** Revoke all trusted devices

**Authentication:** Required

**Response (200 OK):**
```json
{
  "revoked": 3
}
```

---

### 4.4 Backup Code Endpoints

#### POST `/api/v1/mfa/regenerate-backup-codes`
**Purpose:** Generate new backup codes (invalidates old ones)

**Authentication:** Required

**Request:**
```json
{
  "confirmationCode": "123456"  // Current TOTP code
}
```

**Response (200 OK):**
```json
{
  "backupCodes": [
    "K3L9-2M5N",
    "P7Q1-6R8S",
    ...
  ]
}
```

**Errors:**
- `401 Unauthorized`: Confirmation code invalid

---

### 4.5 Admin Endpoints

#### POST `/api/v1/admin/users/:id/reset-mfa`
**Purpose:** Admin resets user's MFA (emergency access)

**Authentication:** Required (Admin role)

**Request:**
```json
{
  "reason": "User lost phone and backup codes, needs immediate access for patient care",
  "verificationMethod": "phone_call",
  "notes": "Verified identity via staff phone directory"
}
```

**Response (200 OK):**
```json
{
  "success": true,
  "exemptionExpiresAt": "2024-12-08T10:30:00Z"
}
```

**Errors:**
- `403 Forbidden`: Not an admin
- `404 Not Found`: User not found

---

## 5. UI/UX Design

### 5.1 MFA Enrollment Page

**Route:** `/settings/security/mfa/enroll`

**Layout:**
```
┌────────────────────────────────────────────────────────────┐
│  Enable Multi-Factor Authentication                       │
│                                                             │
│  Step 1: Scan QR Code                                     │
│  ┌─────────────────────────────────────────────┐          │
│  │  Open Google Authenticator (or compatible   │          │
│  │  app) and scan this QR code:                │          │
│  │                                              │          │
│  │      [QR CODE IMAGE 300x300]                │          │
│  │                                              │          │
│  │  Can't scan? Enter code manually:           │          │
│  │  JBSWY3DPEHPK3PXP                           │          │
│  │  [Copy]                                      │          │
│  └─────────────────────────────────────────────┘          │
│                                                             │
│  Step 2: Save Backup Codes                                │
│  ┌─────────────────────────────────────────────┐          │
│  │  Save these codes in a safe place. Each     │          │
│  │  code can only be used once.                │          │
│  │                                              │          │
│  │  A3F7-9K2D    B8J2-4L6P                     │          │
│  │  C5M9-7N1Q    D2R8-3S4T                     │          │
│  │  E7V1-6W9X    F4Y3-8Z2A                     │          │
│  │  G9B6-5C1D    H3E8-7F4G                     │          │
│  │  J6K2-9L5M    N1P7-4Q8R                     │          │
│  │                                              │          │
│  │  [Download as Text File]                    │          │
│  └─────────────────────────────────────────────┘          │
│                                                             │
│  Step 3: Verify Setup                                     │
│  ┌─────────────────────────────────────────────┐          │
│  │  Enter the 6-digit code from your           │          │
│  │  authenticator app:                          │          │
│  │                                              │          │
│  │  ┌───┬───┬───┬───┬───┬───┐                 │          │
│  │  │   │   │   │   │   │   │  [Verify]       │          │
│  │  └───┴───┴───┴───┴───┴───┘                 │          │
│  │                                              │          │
│  │  ☑ I have saved my backup codes             │          │
│  └─────────────────────────────────────────────┘          │
│                                                             │
│  [Cancel]                                                  │
└────────────────────────────────────────────────────────────┘
```

---

### 5.2 MFA Verification Page (Login)

**Route:** `/auth/mfa` (shown after password verification)

**Layout:**
```
┌────────────────────────────────────────────────────────────┐
│  🔒 Two-Factor Authentication                              │
│                                                             │
│  Open your authenticator app and enter the                │
│  6-digit code:                                             │
│                                                             │
│  ┌───┬───┬───┬───┬───┬───┐                                │
│  │   │   │   │   │   │   │  [Verify]                      │
│  └───┴───┴───┴───┴───┴───┘                                │
│                                                             │
│  ☐ Remember this device for 30 days                       │
│                                                             │
│  🔗 Use backup code instead                                │
│  🔗 Lost device? Get help                                  │
│                                                             │
│  [Cancel]                                                  │
└────────────────────────────────────────────────────────────┘
```

**Backup Code View (toggled):**
```
┌────────────────────────────────────────────────────────────┐
│  🔒 Two-Factor Authentication                              │
│                                                             │
│  Enter one of your 8-character backup codes:              │
│                                                             │
│  ┌────────────────────┐                                    │
│  │                    │  [Verify]                          │
│  └────────────────────┘                                    │
│  Example: A3F7-9K2D                                        │
│                                                             │
│  ☐ Remember this device for 30 days                       │
│                                                             │
│  🔗 Use authenticator app instead                          │
│  🔗 Lost device? Get help                                  │
│                                                             │
│  [Cancel]                                                  │
└────────────────────────────────────────────────────────────┘
```

---

### 5.3 MFA Settings Page

**Route:** `/settings/security`

**Layout:**
```
┌────────────────────────────────────────────────────────────┐
│  Security Settings                                         │
│                                                             │
│  ┌────────────────────────────────────────────────────────┐│
│  │ Multi-Factor Authentication                           ││
│  │                                                        ││
│  │ Status: ✅ Enabled (since Dec 1, 2024)               ││
│  │                                                        ││
│  │ [Regenerate Backup Codes]  [Disable MFA]             ││
│  └────────────────────────────────────────────────────────┘│
│                                                             │
│  ┌────────────────────────────────────────────────────────┐│
│  │ Trusted Devices (3)                                   ││
│  │                                                        ││
│  │ 1. Chrome 120 on Windows 10                          ││
│  │    Last used: 2 hours ago                            ││
│  │    Expires: Dec 31, 2024                             ││
│  │    [Revoke]                                          ││
│  │                                                        ││
│  │ 2. Safari on iPhone 15                               ││
│  │    Last used: 1 day ago                              ││
│  │    Expires: Jan 5, 2025                              ││
│  │    [Revoke]                                          ││
│  │                                                        ││
│  │ 3. Firefox on MacBook                                ││
│  │    Last used: 3 days ago                             ││
│  │    Expires: Jan 10, 2025                             ││
│  │    [Revoke]                                          ││
│  │                                                        ││
│  │ [Revoke All Devices]                                 ││
│  └────────────────────────────────────────────────────────┘│
│                                                             │
│  ┌────────────────────────────────────────────────────────┐│
│  │ Backup Codes                                          ││
│  │                                                        ││
│  │ You have 7 backup codes remaining.                   ││
│  │                                                        ││
│  │ ⚠️  Running low on backup codes. Consider            ││
│  │    regenerating them.                                 ││
│  │                                                        ││
│  │ [Regenerate Backup Codes]                            ││
│  └────────────────────────────────────────────────────────┘│
└────────────────────────────────────────────────────────────┘
```

---

### 5.4 Admin MFA Reset Interface

**Route:** `/admin/users/:id` (User management page)

**Modal Dialog:**
```
┌────────────────────────────────────────────────────────────┐
│  Reset MFA for John Doe                                   │
│                                                             │
│  ⚠️  This will temporarily disable MFA for this user.     │
│     They must re-enroll within 24 hours.                  │
│                                                             │
│  Reason (required):                                        │
│  ┌────────────────────────────────────────────────────────┐│
│  │ User lost phone and backup codes, needs immediate     ││
│  │ access for patient care                               ││
│  └────────────────────────────────────────────────────────┘│
│                                                             │
│  How did you verify their identity?                       │
│  ● Phone call    ○ In-person    ○ Security questions     │
│                                                             │
│  Additional notes (optional):                             │
│  ┌────────────────────────────────────────────────────────┐│
│  │ Verified identity via staff phone directory           ││
│  └────────────────────────────────────────────────────────┘│
│                                                             │
│  Exemption duration:                                       │
│  ● 24 hours    ○ 48 hours                                 │
│                                                             │
│  ☑ I verified user identity out-of-band                   │
│                                                             │
│  [Cancel]  [Reset MFA]                                    │
└────────────────────────────────────────────────────────────┘
```

---

## 6. Integration Points

### 6.1 Authentication Flow Integration

**Existing Login Flow (MS2):**
```
1. User enters username + password
2. Validate credentials
3. Create session
4. Redirect to dashboard
```

**Updated Login Flow (with MFA):**
```
1. User enters username + password
2. Validate credentials
3. Check if MFA enabled:
   a. If MFA disabled → Create session, redirect to dashboard
   b. If MFA enabled → Check for active exemption:
      - If exemption active → Create session, show warning banner
      - If no exemption → Check trusted device:
        * If device trusted (valid token + fingerprint) → Create session
        * If device not trusted → Redirect to MFA verification page
4. MFA verification page:
   a. User enters TOTP code (or backup code)
   b. Validate code
   c. If valid:
      - Create session with mfa_verified flag
      - If "remember device" checked → Create trusted device, set cookie
      - Redirect to dashboard
   d. If invalid → Show error, allow retry (rate limited)
```

**Session Structure (Updated):**
```go
type Session struct {
    SessionID      string
    UserID         int
    MFAVerified    bool      // NEW: Whether MFA was verified this session
    DeviceToken    string    // NEW: Trusted device token (if applicable)
    CreatedAt      time.Time
    ExpiresAt      time.Time
}
```

---

### 6.2 Session Management Integration

**Middleware: `RequireMFA`**
```go
func RequireMFA(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        session := getSessionFromContext(r.Context())
        
        // Check if MFA required for this user
        mfaRequired, _ := mfaService.IsMFARequired(r.Context(), session.UserID)
        
        if mfaRequired && !session.MFAVerified {
            // MFA required but not verified this session
            http.Redirect(w, r, "/auth/mfa", http.StatusFound)
            return
        }
        
        next.ServeHTTP(w, r)
    })
}
```

**Apply Middleware to Protected Routes:**
```go
// All dashboard and data routes require MFA if enrolled
router.Use(RequireAuth, RequireMFA)
router.HandleFunc("/dashboard", dashboardHandler)
router.HandleFunc("/patients", patientsHandler)
// ... etc
```

---

### 6.3 Audit Logging Integration

**MFA Events to Log (extends MS3 audit system):**

```go
// New audit event types
const (
    EventMFAEnrollmentStarted       = "mfa_enrollment_started"
    EventMFAEnrollmentCompleted     = "mfa_enrollment_completed"
    EventMFADisabled                = "mfa_disabled"
    EventMFAVerifiedSuccess         = "mfa_verified_success"
    EventMFAVerifiedFailure         = "mfa_verified_failure"
    EventMFABackupCodeUsed          = "mfa_backup_code_used"
    EventMFADeviceTrusted           = "mfa_device_trusted"
    EventMFADeviceRevoked           = "mfa_device_revoked"
    EventMFARateLimitTriggered      = "mfa_rate_limit_triggered"
    EventMFAExemptionGranted        = "mfa_exemption_granted"
    EventMFAAdminReset              = "mfa_admin_reset"
    EventMFABackupCodesRegenerated  = "mfa_backup_codes_regenerated"
)
```

**Example Audit Log Entries:**
```json
{
  "event_type": "mfa_verified_failure",
  "user_id": 42,
  "timestamp": "2024-12-07T10:30:15Z",
  "ip_address": "192.168.1.50",
  "metadata": {
    "attempts": 2,
    "code_type": "totp"
  }
}

{
  "event_type": "mfa_admin_reset",
  "user_id": 42,
  "actor_id": 1,
  "timestamp": "2024-12-07T14:20:00Z",
  "metadata": {
    "reason": "Lost device, emergency access",
    "verification_method": "phone_call"
  }
}
```

---

### 6.4 User Management Integration

**User Profile (Display MFA Status):**
- Settings → Security → MFA status badge (✅ Enabled / ❌ Disabled)
- Admin User Management → User list shows MFA status column
- Grace period countdown for users who haven't enrolled yet

**Admin Dashboard Widget:**
```
┌─────────────────────────────────────────┐
│ MFA Adoption                            │
│                                         │
│ ██████████████░░░░░░  68% (34/50 users)│
│                                         │
│ Enrolled: 34                            │
│ Pending: 16 (grace period ends Dec 31) │
└─────────────────────────────────────────┘
```

---

## 7. Security & Encryption Design

### 7.1 TOTP Secret Encryption

**Algorithm:** AES-256-GCM (Galois/Counter Mode)

**Key Management:**
```bash
# Generate encryption key (one-time setup)
openssl rand -hex 32 > /etc/emr/mfa_encryption.key

# Set environment variable (systemd service)
Environment="MFA_ENCRYPTION_KEY=<32-byte-hex-key>"

# NEVER commit to git, NEVER store in database
```

**Encryption Process:**
```
1. User enrolls in MFA
2. TOTP secret generated (32 bytes random)
3. Secret encrypted with AES-256-GCM:
   - Cipher: AES-256
   - Mode: GCM (authenticated encryption)
   - Key: From environment variable
   - Nonce: Random 12 bytes (generated per encryption)
   - Output: Nonce + Ciphertext (stored in database)
4. Plaintext secret discarded (never stored)
```

**Decryption Process:**
```
1. User attempts login with TOTP code
2. Retrieve encrypted secret from database
3. Decrypt with AES-256-GCM:
   - Extract nonce (first 12 bytes)
   - Decrypt ciphertext with key + nonce
   - Verify authentication tag (GCM built-in)
4. Use plaintext secret to validate TOTP code
5. Discard plaintext secret from memory
```

**Security Properties:**
- ✅ Confidentiality: AES-256 (unbroken, NIST-approved)
- ✅ Integrity: GCM authentication tag prevents tampering
- ✅ Defense in depth: Attacker needs both DB dump AND encryption key
- ✅ HIPAA compliant: Meets encryption requirements

---

### 7.2 Backup Code Hashing

**Algorithm:** bcrypt (cost factor 12)

**Process:**
```go
// Generation (enrollment or regeneration)
plainCode := generateRandomCode()  // e.g., "A3F7-9K2D"
hash, _ := bcrypt.GenerateFromPassword([]byte(plainCode), 12)
// Store hash in database, show plainCode to user once

// Verification (login with backup code)
enteredCode := "A3F7-9K2D"
storedHash := "<bcrypt-hash-from-db>"
err := bcrypt.CompareHashAndPassword([]byte(storedHash), []byte(enteredCode))
if err == nil {
    // Valid backup code
    markCodeAsUsed()
}
```

**Why bcrypt (not Argon2):**
- Consistent with password hashing (MS2 uses bcrypt)
- Sufficient security for 8-character alphanumeric codes
- Single-use codes + rate limiting makes brute force infeasible
- Future: Migrate to Argon2 together with passwords (MS7+)

---

### 7.3 Device Fingerprint Hashing

**Algorithm:** SHA-256

**Components:**
```javascript
// Client-side collection
fingerprint = {
  userAgent: navigator.userAgent,
  screenWidth: screen.width,
  screenHeight: screen.height,
  timezone: Intl.DateTimeFormat().resolvedOptions().timeZone,
  languages: navigator.languages.join(','),
  // ipSubnet: Added server-side from request IP
}
```

**Hashing Process:**
```go
// Server-side
func (f *DeviceFingerprint) Hash() string {
    // Concatenate components
    data := fmt.Sprintf("%s|%dx%d|%s|%s|%s",
        f.UserAgent, f.ScreenWidth, f.ScreenHeight,
        f.Timezone, f.Languages, f.IPSubnet)
    
    // SHA-256 hash
    hash := sha256.Sum256([]byte(data))
    return hex.EncodeToString(hash[:])  // 64-character hex string
}
```

**Storage:**
- Only hash stored in database (not raw fingerprint values)
- Cannot reverse hash to get original values
- Privacy-preserving (no behavioral tracking)

---

### 7.4 Device Trust Cookie

**Cookie Configuration:**
```go
http.SetCookie(w, &http.Cookie{
    Name:     "device_trust",
    Value:    deviceToken,  // 32-byte random hex string
    Path:     "/",
    MaxAge:   30 * 24 * 60 * 60,  // 30 days
    HttpOnly: true,   // Not accessible to JavaScript
    Secure:   true,   // Only transmitted over HTTPS
    SameSite: http.SameSiteStrictMode,  // Not sent on cross-site requests
})
```

**Security Properties:**
- ✅ HttpOnly: Prevents XSS attacks from stealing cookie
- ✅ Secure: Only sent over HTTPS (not HTTP)
- ✅ SameSite: Prevents CSRF attacks
- ✅ Random token: 32 bytes = 2^256 possibilities (unguessable)
- ✅ Fingerprint validation: Cookie theft detected if used from different device

---

## 8. Implementation Notes

### 8.1 Dependencies

**Go Packages (add to `go.mod`):**
```
github.com/pquerna/otp v1.4.0           // TOTP generation/validation
github.com/skip2/go-qrcode v0.0.0       // QR code generation
golang.org/x/crypto v0.17.0             // bcrypt hashing
```

**JavaScript Libraries (optional):**
```html
<!-- None required - vanilla JS sufficient for fingerprint collection -->
```

---

### 8.2 Configuration

**Environment Variables:**
```bash
# .env (NEVER commit to git)
MFA_ENCRYPTION_KEY=<32-byte-hex-key>
MFA_DEVICE_TRUST_DURATION_DAYS=30
MFA_GRACE_PERIOD_DAYS=30
MFA_RATE_LIMIT_ATTEMPTS=5
MFA_RATE_LIMIT_WINDOW_MINUTES=15
MFA_LOCKOUT_DURATION_MINUTES=15
```

**Application Config:**
```yaml
# config/app.yml
mfa:
  enabled: true
  enforce_for_admins: true
  default_grace_period_days: 30
  device_trust:
    enabled: true
    default_duration_days: 30
  backup_codes:
    count: 10
  rate_limiting:
    max_attempts: 5
    window_minutes: 15
    lockout_minutes: 15
```

---

### 8.3 Deployment Checklist

- [ ] Generate encryption key (`openssl rand -hex 32`)
- [ ] Store key in secure location (environment variable, never git)
- [ ] Run database migration `00008_add_mfa.sql`
- [ ] Deploy backend code (service layer, API endpoints)
- [ ] Deploy frontend code (enrollment, verification pages)
- [ ] Configure audit logging for MFA events
- [ ] Test enrollment flow with Google Authenticator
- [ ] Test device trust with multiple browsers
- [ ] Test backup code recovery
- [ ] Test admin MFA reset
- [ ] Update user documentation
- [ ] Train help desk staff
- [ ] Announce MFA rollout to users (email, training sessions)
- [ ] Monitor adoption metrics (dashboard widget)

---

## 9. Testing Strategy

### 9.1 Unit Tests

**Service Layer:**
- `TestEnrollMFA`: Generate secret, QR code, backup codes
- `TestVerifyTOTPCode`: Valid codes, invalid codes, time window edge cases
- `TestVerifyBackupCode`: Valid code, invalid code, used code
- `TestTrustDevice`: Token generation, fingerprint hashing
- `TestRateLimiting`: Failed attempts increment, lockout after 5 attempts
- `TestEncryptDecryptSecret`: Round-trip encryption/decryption

**Example Test:**
```go
func TestVerifyTOTPCode(t *testing.T) {
    // Setup
    svc := setupTestMFAService()
    userID := 1
    secret := "JBSWY3DPEHPK3PXP"
    
    // Generate valid TOTP code
    code, _ := totp.GenerateCode(secret, time.Now())
    
    // Test: Valid code
    valid, err := svc.VerifyTOTPCode(context.Background(), userID, code)
    assert.NoError(t, err)
    assert.True(t, valid)
    
    // Test: Invalid code
    valid, err = svc.VerifyTOTPCode(context.Background(), userID, "000000")
    assert.NoError(t, err)
    assert.False(t, valid)
}
```

---

### 9.2 Integration Tests

**API Endpoints:**
- `TestEnrollmentFlow`: POST /enroll → POST /verify-setup → GET /status
- `TestLoginWithMFA`: Login with password → Verify TOTP → Session created
- `TestBackupCodeLogin`: Login with backup code → Code marked as used
- `TestDeviceTrust`: Login with TOTP + rememberDevice → Second login skips MFA
- `TestAdminResetMFA`: Admin resets user MFA → User can login without MFA

**Database:**
- `TestMFAEnrollmentCRUD`: Create, read, update enrollment
- `TestTrustedDeviceExpiry`: Create device → Wait 30 days → Device invalid
- `TestBackupCodeUsage`: Use code → Code marked used → Cannot reuse

---

### 9.3 End-to-End Tests

**Selenium/Playwright Tests:**
1. **Full enrollment flow:**
   - Login as user
   - Navigate to Settings → Security → Enable MFA
   - Scan QR code (simulate with manual secret entry)
   - Download backup codes
   - Enter first TOTP code
   - Verify MFA enabled
2. **Login with MFA:**
   - Logout
   - Login with username + password
   - Redirected to MFA page
   - Enter TOTP code
   - Redirected to dashboard
3. **Device trust:**
   - Login with TOTP
   - Check "Remember device"
   - Logout
   - Login again (same browser)
   - MFA skipped (device trusted)

---

### 9.4 Security Testing

**Penetration Testing Scenarios:**
- [ ] Cookie theft: Steal device trust cookie, use from different IP/browser
- [ ] Rate limiting bypass: Attempt >5 TOTP codes in 15 minutes
- [ ] Replay attack: Reuse previously valid TOTP code
- [ ] Backup code brute force: Attempt all 36^8 possible codes
- [ ] QR code interception: Capture QR during enrollment, enroll elsewhere
- [ ] Admin privilege escalation: Non-admin attempts to reset MFA

**Expected Results:**
- Cookie theft detected via fingerprint mismatch
- Rate limiting locks account after 5 attempts
- Replay attack fails (time-based codes expire)
- Brute force infeasible (bcrypt + rate limiting)
- QR code requires first-time verification (attacker must act immediately)
- Admin actions require Admin role (RBAC enforcement)

---

## 10. References

### 10.1 Standards & Specifications

- **RFC 6238:** TOTP (Time-Based One-Time Password Algorithm)
- **RFC 4226:** HOTP (HMAC-Based One-Time Password Algorithm)
- **NIST SP 800-63B:** Digital Identity Guidelines (Authentication and Lifecycle Management)
- **HIPAA Security Rule:** Technical Safeguards (§164.312)

### 10.2 Libraries

- **github.com/pquerna/otp:** Go TOTP library (RFC 6238 compliant)
- **github.com/skip2/go-qrcode:** Go QR code generation
- **golang.org/x/crypto/bcrypt:** bcrypt password hashing

### 10.3 Prior Work (Internal)

- **MS2 (#012):** Password authentication, session management
- **MS3 (#034):** Audit logging, RBAC
- **MS6 (#064):** MFA requirements document
- **MS6 (#067):** MFA implementation strategy & analysis

### 10.4 External Resources

- **Google Authenticator:** https://support.google.com/accounts/answer/1066447
- **Microsoft Authenticator:** https://www.microsoft.com/en-us/security/mobile-authenticator-app
- **OWASP MFA Cheat Sheet:** https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html

---

## 11. Next Steps

**Phase 4: Implementation (Weeks 1-4)**
1. **Week 1:** Database migration + repository layer
2. **Week 2:** Service layer + encryption
3. **Week 3:** API endpoints + middleware
4. **Week 4:** UI pages + integration

**Phase 5: Testing (Week 5)**
5. Unit tests (service layer)
6. Integration tests (API + database)
7. E2E tests (Selenium/Playwright)
8. Security testing (penetration tests)

**Phase 6: Deployment (Week 6)**
9. Staging deployment + UAT
10. Production deployment (Admins only)
11. Gradual rollout (Clinical → All roles)
12. Monitor adoption + support tickets

---

**Status:** ✅ Design Complete  
**Next Issue:** #072 (MFA Implementation - Backend)  
**Estimated Effort:** 21-26 story points (4-5 weeks, 1 developer)  
**Last Updated:** 2024-12-07
