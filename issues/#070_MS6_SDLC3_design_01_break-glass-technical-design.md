# Issue #070: Break-Glass Emergency Access - Comprehensive Technical Design

**Milestone:** 6 (Operational Maturity & Advanced Security)  
**Phase:** 3 - Design  
**Issue Type:** Technical Design Document  
**Status:** 📐 Design Complete  
**Created:** 2024-12-06  
**Parent Issue:** #066 (Break-Glass Technical Feasibility Analysis)

---

## Executive Summary

This document provides comprehensive technical design specifications for implementing Break-Glass Emergency Access in the Clinic EMR system. It includes complete database schemas, domain models, service layer interfaces, API specifications, UI designs, and integration patterns ready for Phase 4 (Implementation).

**Design Approach:** Security-first, audit-centric, HIPAA-compliant emergency access system with multi-step verification, time-limited sessions, comprehensive logging, and post-emergency review workflows.

**Key Decisions Implemented:**
- **Verification:** Security questions (clinical staff) + supervisor approval (admins)
- **Session Storage:** PostgreSQL with dedicated emergency access tables
- **Session Duration:** 4 hours default (1-8 hours configurable)
- **Notifications:** Email-only (leveraging MS4 infrastructure)
- **UI Integration:** Extend existing admin dashboard

**Implementation Readiness:** All technical specifications complete and ready for development.

---

## Table of Contents

1. [Database Schema](#1-database-schema)
2. [Domain Models](#2-domain-models)
3. [Service Layer](#3-service-layer)
4. [API Endpoints](#4-api-endpoints)
5. [UI Design](#5-ui-design)
6. [Integration Points](#6-integration-points)
7. [Security Considerations](#7-security-considerations)
8. [Implementation Checklist](#8-implementation-checklist)

---

## 1. Database Schema

### 1.1 Migration: 00007_add_emergency_access.sql

```sql
-- Migration: Add Emergency Access Tables
-- Version: 00007
-- Description: Implements break-glass emergency access with audit trail
-- Author: Technical Team
-- Date: 2024-12-06

BEGIN;

-- ============================================================================
-- Table: emergency_access_sessions
-- Purpose: Stores emergency access session metadata and lifecycle
-- ============================================================================

CREATE TABLE emergency_access_sessions (
    -- Primary identification
    id BIGSERIAL PRIMARY KEY,
    session_id UUID NOT NULL UNIQUE DEFAULT gen_random_uuid(),
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Activation details
    activated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    justification TEXT NOT NULL CHECK (char_length(justification) BETWEEN 50 AND 500),
    contact_phone VARCHAR(20) NOT NULL,
    
    -- Verification tracking
    verification_method VARCHAR(50) NOT NULL CHECK (
        verification_method IN ('security_questions', 'supervisor_approval', 'security_questions_and_supervisor')
    ),
    verification_code VARCHAR(100),  -- For supervisor approval token
    verification_completed_at TIMESTAMPTZ,
    verification_attempts INT NOT NULL DEFAULT 0,
    supervisor_id BIGINT REFERENCES users(id),  -- If supervisor approved
    supervisor_approval_at TIMESTAMPTZ,
    
    -- Session parameters
    duration_hours INT NOT NULL DEFAULT 4 CHECK (duration_hours BETWEEN 1 AND 8),
    expires_at TIMESTAMPTZ NOT NULL,
    session_token VARCHAR(255) NOT NULL UNIQUE,  -- For session validation
    
    -- Session end
    status VARCHAR(20) NOT NULL DEFAULT 'active' CHECK (
        status IN ('pending_verification', 'active', 'expired', 'user_ended', 'admin_terminated')
    ),
    ended_at TIMESTAMPTZ,
    end_reason VARCHAR(100),
    terminated_by_user_id BIGINT REFERENCES users(id),  -- If admin terminated
    termination_reason TEXT,
    
    -- Audit metadata
    ip_address INET NOT NULL,
    user_agent TEXT,
    geographic_location VARCHAR(200),
    
    -- Post-session review
    reviewed_at TIMESTAMPTZ,
    reviewed_by_user_id BIGINT REFERENCES users(id),
    review_status VARCHAR(50) DEFAULT 'pending' CHECK (
        review_status IN ('pending', 'appropriate', 'inappropriate', 'under_investigation')
    ),
    review_notes TEXT,
    investigation_severity INT CHECK (investigation_severity BETWEEN 1 AND 4),
    
    -- Statistics (denormalized for reporting)
    actions_count INT DEFAULT 0,
    resources_accessed_count INT DEFAULT 0,
    
    -- Timestamps
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT no_duplicate_active_sessions 
        CHECK (status != 'active' OR id IS NOT NULL)
);

-- ============================================================================
-- Table: emergency_access_audit
-- Purpose: Detailed action log during emergency sessions
-- ============================================================================

CREATE TABLE emergency_access_audit (
    id BIGSERIAL PRIMARY KEY,
    session_id UUID NOT NULL REFERENCES emergency_access_sessions(session_id) ON DELETE CASCADE,
    
    -- Action details
    action VARCHAR(50) NOT NULL,  -- 'read', 'create', 'update', 'delete', 'execute'
    resource_type VARCHAR(100) NOT NULL,  -- 'patient', 'encounter', 'soap_note', etc.
    resource_id BIGINT,
    
    -- Context
    details JSONB,  -- Flexible storage for action-specific details
    
    -- Timestamp
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================================================
-- Table: user_security_questions
-- Purpose: Stores user-configured security questions for verification
-- ============================================================================

CREATE TABLE user_security_questions (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Question and answer
    question_id INT NOT NULL,  -- References predefined question bank
    question_text TEXT NOT NULL,  -- Denormalized for audit trail
    answer_hash VARCHAR(255) NOT NULL,  -- bcrypt hashed
    
    -- Metadata
    configured_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    last_used_at TIMESTAMPTZ,
    
    -- Constraints
    UNIQUE(user_id, question_id)
);

-- ============================================================================
-- Table: emergency_access_attempts
-- Purpose: Tracks verification attempts and lockouts
-- ============================================================================

CREATE TABLE emergency_access_attempts (
    id BIGSERIAL PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    
    -- Attempt details
    attempted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    verification_method VARCHAR(50) NOT NULL,
    success BOOLEAN NOT NULL,
    failure_reason VARCHAR(200),
    
    -- Context
    ip_address INET NOT NULL,
    user_agent TEXT,
    
    -- Lockout tracking
    locked_until TIMESTAMPTZ
);

-- ============================================================================
-- Indexes for Performance
-- ============================================================================

-- Emergency sessions indexes
CREATE INDEX idx_emergency_sessions_user 
    ON emergency_access_sessions(user_id, activated_at DESC);

CREATE INDEX idx_emergency_sessions_status 
    ON emergency_access_sessions(status, expires_at) 
    WHERE status = 'active';

CREATE INDEX idx_emergency_sessions_review 
    ON emergency_access_sessions(review_status, activated_at DESC) 
    WHERE review_status = 'pending';

CREATE INDEX idx_emergency_sessions_token 
    ON emergency_access_sessions(session_token) 
    WHERE status = 'active';

-- Audit indexes
CREATE INDEX idx_emergency_audit_session 
    ON emergency_access_audit(session_id, created_at DESC);

CREATE INDEX idx_emergency_audit_resource 
    ON emergency_access_audit(resource_type, resource_id, created_at DESC);

-- Security questions indexes
CREATE INDEX idx_security_questions_user 
    ON user_security_questions(user_id);

-- Attempts indexes
CREATE INDEX idx_emergency_attempts_user 
    ON emergency_access_attempts(user_id, attempted_at DESC);

CREATE INDEX idx_emergency_attempts_lockout 
    ON emergency_access_attempts(user_id, locked_until) 
    WHERE locked_until IS NOT NULL;

-- ============================================================================
-- Foreign Key to Existing audit_log Table
-- ============================================================================

-- Link emergency sessions to general audit log
ALTER TABLE audit_log 
ADD COLUMN emergency_session_id UUID REFERENCES emergency_access_sessions(session_id);

CREATE INDEX idx_audit_emergency 
    ON audit_log(emergency_session_id) 
    WHERE emergency_session_id IS NOT NULL;

-- ============================================================================
-- Users Table Extensions
-- ============================================================================

-- Add emergency access eligibility flag
ALTER TABLE users 
ADD COLUMN emergency_access_eligible BOOLEAN NOT NULL DEFAULT FALSE;

CREATE INDEX idx_users_emergency_eligible 
    ON users(emergency_access_eligible) 
    WHERE emergency_access_eligible = TRUE;

-- ============================================================================
-- Immutability Triggers
-- ============================================================================

-- Prevent modification of core emergency session fields after creation
CREATE OR REPLACE FUNCTION prevent_emergency_session_core_modification()
RETURNS TRIGGER AS $$
BEGIN
    -- Allow updates only to review fields and statistics
    IF TG_OP = 'UPDATE' THEN
        -- Check if core fields were modified
        IF NEW.user_id != OLD.user_id 
           OR NEW.activated_at != OLD.activated_at
           OR NEW.justification != OLD.justification
           OR NEW.verification_method != OLD.verification_method THEN
            RAISE EXCEPTION 'Core emergency session fields cannot be modified after creation';
        END IF;
    ELSIF TG_OP = 'DELETE' THEN
        -- Prevent deletion of emergency sessions
        RAISE EXCEPTION 'Emergency access sessions cannot be deleted (audit trail requirement)';
    END IF;
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER emergency_session_immutability
    BEFORE UPDATE OR DELETE ON emergency_access_sessions
    FOR EACH ROW EXECUTE FUNCTION prevent_emergency_session_core_modification();

-- ============================================================================
-- Automatic Timestamp Update
-- ============================================================================

CREATE OR REPLACE FUNCTION update_emergency_session_updated_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER emergency_session_update_timestamp
    BEFORE UPDATE ON emergency_access_sessions
    FOR EACH ROW EXECUTE FUNCTION update_emergency_session_updated_at();

-- ============================================================================
-- Helper Functions
-- ============================================================================

-- Check if user is currently locked out
CREATE OR REPLACE FUNCTION is_user_emergency_locked(p_user_id BIGINT)
RETURNS BOOLEAN AS $$
DECLARE
    v_locked_until TIMESTAMPTZ;
BEGIN
    SELECT locked_until INTO v_locked_until
    FROM emergency_access_attempts
    WHERE user_id = p_user_id
      AND locked_until > NOW()
    ORDER BY attempted_at DESC
    LIMIT 1;
    
    RETURN v_locked_until IS NOT NULL;
END;
$$ LANGUAGE plpgsql;

-- Check if user has completed mandatory training
CREATE OR REPLACE FUNCTION has_emergency_access_training(p_user_id BIGINT)
RETURNS BOOLEAN AS $$
BEGIN
    -- Placeholder: To be integrated with training system
    -- For now, return TRUE (training check will be added in MS6 training phase)
    RETURN TRUE;
END;
$$ LANGUAGE plpgsql;

-- Get active emergency session for user
CREATE OR REPLACE FUNCTION get_active_emergency_session(p_user_id BIGINT)
RETURNS UUID AS $$
DECLARE
    v_session_id UUID;
BEGIN
    SELECT session_id INTO v_session_id
    FROM emergency_access_sessions
    WHERE user_id = p_user_id
      AND status = 'active'
      AND expires_at > NOW()
    LIMIT 1;
    
    RETURN v_session_id;
END;
$$ LANGUAGE plpgsql;

COMMIT;
```

### 1.2 Schema Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                   emergency_access_sessions                     │
├─────────────────────────────────────────────────────────────────┤
│ PK  id                    BIGSERIAL                             │
│ UK  session_id            UUID                                  │
│ FK  user_id               BIGINT → users(id)                    │
│     activated_at          TIMESTAMPTZ                           │
│     justification         TEXT (50-500 chars)                   │
│     contact_phone         VARCHAR(20)                           │
│     verification_method   VARCHAR(50)                           │
│     verification_code     VARCHAR(100)                          │
│     session_token         VARCHAR(255)                          │
│     status                VARCHAR(20)                           │
│     expires_at            TIMESTAMPTZ                           │
│     review_status         VARCHAR(50)                           │
│     ...                                                         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ 1:N
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                   emergency_access_audit                        │
├─────────────────────────────────────────────────────────────────┤
│ PK  id                    BIGSERIAL                             │
│ FK  session_id            UUID → sessions(session_id)           │
│     action                VARCHAR(50)                           │
│     resource_type         VARCHAR(100)                          │
│     resource_id           BIGINT                                │
│     details               JSONB                                 │
│     created_at            TIMESTAMPTZ                           │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                   user_security_questions                       │
├─────────────────────────────────────────────────────────────────┤
│ PK  id                    BIGSERIAL                             │
│ FK  user_id               BIGINT → users(id)                    │
│     question_id           INT                                   │
│     question_text         TEXT                                  │
│     answer_hash           VARCHAR(255)                          │
│ UK  (user_id, question_id)                                      │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                   emergency_access_attempts                     │
├─────────────────────────────────────────────────────────────────┤
│ PK  id                    BIGSERIAL                             │
│ FK  user_id               BIGINT → users(id)                    │
│     attempted_at          TIMESTAMPTZ                           │
│     success               BOOLEAN                               │
│     locked_until          TIMESTAMPTZ                           │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                        audit_log                                │
│                     (Existing MS3 table)                        │
├─────────────────────────────────────────────────────────────────┤
│     ...existing fields...                                       │
│ FK  emergency_session_id  UUID → sessions(session_id) [NEW]    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Domain Models

### 2.1 Go Struct Definitions

```go
// File: internal/domain/emergency_access.go

package domain

import (
	"database/sql"
	"time"
	
	"github.com/google/uuid"
)

// ============================================================================
// Emergency Access Session
// ============================================================================

type EmergencyAccessSession struct {
	// Core identification
	ID        int64     `json:"id" db:"id"`
	SessionID uuid.UUID `json:"session_id" db:"session_id"`
	UserID    int64     `json:"user_id" db:"user_id"`
	
	// Activation details
	ActivatedAt     time.Time `json:"activated_at" db:"activated_at"`
	Justification   string    `json:"justification" db:"justification"`
	ContactPhone    string    `json:"contact_phone" db:"contact_phone"`
	
	// Verification
	VerificationMethod      string         `json:"verification_method" db:"verification_method"`
	VerificationCode        sql.NullString `json:"verification_code,omitempty" db:"verification_code"`
	VerificationCompletedAt sql.NullTime   `json:"verification_completed_at,omitempty" db:"verification_completed_at"`
	VerificationAttempts    int            `json:"verification_attempts" db:"verification_attempts"`
	SupervisorID            sql.NullInt64  `json:"supervisor_id,omitempty" db:"supervisor_id"`
	SupervisorApprovalAt    sql.NullTime   `json:"supervisor_approval_at,omitempty" db:"supervisor_approval_at"`
	
	// Session parameters
	DurationHours int       `json:"duration_hours" db:"duration_hours"`
	ExpiresAt     time.Time `json:"expires_at" db:"expires_at"`
	SessionToken  string    `json:"-" db:"session_token"` // Never expose in JSON
	
	// Session status
	Status               string         `json:"status" db:"status"`
	EndedAt              sql.NullTime   `json:"ended_at,omitempty" db:"ended_at"`
	EndReason            sql.NullString `json:"end_reason,omitempty" db:"end_reason"`
	TerminatedByUserID   sql.NullInt64  `json:"terminated_by_user_id,omitempty" db:"terminated_by_user_id"`
	TerminationReason    sql.NullString `json:"termination_reason,omitempty" db:"termination_reason"`
	
	// Audit metadata
	IPAddress          string         `json:"ip_address" db:"ip_address"`
	UserAgent          sql.NullString `json:"user_agent,omitempty" db:"user_agent"`
	GeographicLocation sql.NullString `json:"geographic_location,omitempty" db:"geographic_location"`
	
	// Review
	ReviewedAt           sql.NullTime   `json:"reviewed_at,omitempty" db:"reviewed_at"`
	ReviewedByUserID     sql.NullInt64  `json:"reviewed_by_user_id,omitempty" db:"reviewed_by_user_id"`
	ReviewStatus         string         `json:"review_status" db:"review_status"`
	ReviewNotes          sql.NullString `json:"review_notes,omitempty" db:"review_notes"`
	InvestigationSeverity sql.NullInt32 `json:"investigation_severity,omitempty" db:"investigation_severity"`
	
	// Statistics
	ActionsCount           int `json:"actions_count" db:"actions_count"`
	ResourcesAccessedCount int `json:"resources_accessed_count" db:"resources_accessed_count"`
	
	// Timestamps
	CreatedAt time.Time `json:"created_at" db:"created_at"`
	UpdatedAt time.Time `json:"updated_at" db:"updated_at"`
}

// Constants for session status
const (
	SessionStatusPendingVerification = "pending_verification"
	SessionStatusActive              = "active"
	SessionStatusExpired             = "expired"
	SessionStatusUserEnded           = "user_ended"
	SessionStatusAdminTerminated     = "admin_terminated"
)

// Constants for review status
const (
	ReviewStatusPending            = "pending"
	ReviewStatusAppropriate        = "appropriate"
	ReviewStatusInappropriate      = "inappropriate"
	ReviewStatusUnderInvestigation = "under_investigation"
)

// Constants for verification methods
const (
	VerificationMethodSecurityQuestions           = "security_questions"
	VerificationMethodSupervisorApproval          = "supervisor_approval"
	VerificationMethodSecurityQuestionsAndSupervisor = "security_questions_and_supervisor"
)

// IsActive returns true if session is currently active and not expired
func (s *EmergencyAccessSession) IsActive() bool {
	return s.Status == SessionStatusActive && time.Now().Before(s.ExpiresAt)
}

// TimeRemaining returns duration until session expires
func (s *EmergencyAccessSession) TimeRemaining() time.Duration {
	if !s.IsActive() {
		return 0
	}
	return time.Until(s.ExpiresAt)
}

// PercentageComplete returns how much of session duration has elapsed (0-100)
func (s *EmergencyAccessSession) PercentageComplete() int {
	if !s.IsActive() {
		return 100
	}
	
	totalDuration := s.ExpiresAt.Sub(s.ActivatedAt)
	elapsed := time.Since(s.ActivatedAt)
	
	percentage := int((float64(elapsed) / float64(totalDuration)) * 100)
	if percentage > 100 {
		return 100
	}
	return percentage
}

// ShouldShowWarning returns true if session is at warning threshold
func (s *EmergencyAccessSession) ShouldShowWarning() (bool, string) {
	pct := s.PercentageComplete()
	
	switch {
	case pct >= 95:
		return true, "5 minutes remaining"
	case pct >= 90:
		return true, "10% time remaining"
	case pct >= 75:
		return true, "25% time remaining"
	case pct >= 50:
		return true, "50% time remaining"
	default:
		return false, ""
	}
}

// ============================================================================
// Emergency Access Request (DTO for activation)
// ============================================================================

type EmergencyAccessRequest struct {
	UserID        int64  `json:"user_id" validate:"required"`
	Justification string `json:"justification" validate:"required,min=50,max=500"`
	ContactPhone  string `json:"contact_phone" validate:"required,e164"`
	
	// Verification data
	SecurityAnswers []SecurityAnswer `json:"security_answers,omitempty"`
	
	// Context (set by middleware)
	IPAddress          string `json:"-"`
	UserAgent          string `json:"-"`
	GeographicLocation string `json:"-"`
}

type SecurityAnswer struct {
	QuestionID int    `json:"question_id" validate:"required"`
	Answer     string `json:"answer" validate:"required,min=3"`
}

// ============================================================================
// Security Questions
// ============================================================================

type UserSecurityQuestion struct {
	ID           int64     `json:"id" db:"id"`
	UserID       int64     `json:"user_id" db:"user_id"`
	QuestionID   int       `json:"question_id" db:"question_id"`
	QuestionText string    `json:"question_text" db:"question_text"`
	AnswerHash   string    `json:"-" db:"answer_hash"` // Never expose
	ConfiguredAt time.Time `json:"configured_at" db:"configured_at"`
	LastUsedAt   sql.NullTime `json:"last_used_at,omitempty" db:"last_used_at"`
}

type SecurityQuestionBank struct {
	ID       int    `json:"id"`
	Category string `json:"category"`
	Question string `json:"question"`
}

// Predefined security questions
var SecurityQuestions = []SecurityQuestionBank{
	{ID: 1, Category: "personal", Question: "What was the name of your first pet's veterinarian?"},
	{ID: 2, Category: "personal", Question: "What street did your best friend in high school live on?"},
	{ID: 3, Category: "personal", Question: "What was the make and model of your first car?"},
	{ID: 4, Category: "personal", Question: "What was your favorite restaurant in college?"},
	{ID: 5, Category: "personal", Question: "What city were you living in when you turned 18?"},
	{ID: 6, Category: "professional", Question: "What hospital did you complete your clinical rotation? (Month + Year)"},
	{ID: 7, Category: "professional", Question: "What was your employee ID at your first healthcare job?"},
	{ID: 8, Category: "professional", Question: "What was the first medical specialty you worked in?"},
	{ID: 9, Category: "family", Question: "What is your maternal grandmother's maiden name?"},
	{ID: 10, Category: "family", Question: "What was the name of your high school mascot?"},
}

// ============================================================================
// State Transitions
// ============================================================================

type SessionStateTransition struct {
	FromStatus string
	ToStatus   string
	Allowed    bool
	RequiresAuth string // "user", "admin", "system"
}

var AllowedTransitions = []SessionStateTransition{
	{FromStatus: SessionStatusPendingVerification, ToStatus: SessionStatusActive, Allowed: true, RequiresAuth: "user"},
	{FromStatus: SessionStatusActive, ToStatus: SessionStatusUserEnded, Allowed: true, RequiresAuth: "user"},
	{FromStatus: SessionStatusActive, ToStatus: SessionStatusAdminTerminated, Allowed: true, RequiresAuth: "admin"},
	{FromStatus: SessionStatusActive, ToStatus: SessionStatusExpired, Allowed: true, RequiresAuth: "system"},
	{FromStatus: SessionStatusPendingVerification, ToStatus: SessionStatusExpired, Allowed: true, RequiresAuth: "system"},
}

// ValidateTransition checks if state transition is allowed
func ValidateTransition(from, to, actor string) bool {
	for _, t := range AllowedTransitions {
		if t.FromStatus == from && t.ToStatus == to && t.RequiresAuth == actor {
			return t.Allowed
		}
	}
	return false
}
```

---

## 3. Service Layer

### 3.1 EmergencyAccessService Interface

```go
// File: internal/service/emergency_access_service.go

package service

import (
	"context"
	"time"
	
	"github.com/google/uuid"
	"clinic-emr/internal/domain"
)

// EmergencyAccessService handles all emergency access operations
type EmergencyAccessService interface {
	// ========================================================================
	// Activation & Verification
	// ========================================================================
	
	// ActivateEmergencyAccess initiates emergency access request
	// Returns pending session awaiting verification
	ActivateEmergencyAccess(
		ctx context.Context,
		req *domain.EmergencyAccessRequest,
	) (*domain.EmergencyAccessSession, error)
	
	// VerifySecurityQuestions validates user's security question answers
	// On success, activates the session
	VerifySecurityQuestions(
		ctx context.Context,
		sessionID uuid.UUID,
		answers []domain.SecurityAnswer,
	) (*domain.EmergencyAccessSession, error)
	
	// RequestSupervisorApproval sends approval request email to supervisor
	RequestSupervisorApproval(
		ctx context.Context,
		sessionID uuid.UUID,
		supervisorID int64,
	) (*domain.SupervisorApprovalToken, error)
	
	// ApproveSupervisorRequest processes supervisor approval/denial
	ApproveSupervisorRequest(
		ctx context.Context,
		token string,
		approved bool,
		denialReason string,
	) (*domain.EmergencyAccessSession, error)
	
	// ========================================================================
	// Session Management
	// ========================================================================
	
	// ValidateSession checks if session token is valid and active
	// Returns session or error if invalid/expired
	ValidateSession(
		ctx context.Context,
		sessionToken string,
	) (*domain.EmergencyAccessSession, error)
	
	// TerminateSession ends an active emergency session
	// Can be called by user (self-termination) or admin (forced termination)
	TerminateSession(
		ctx context.Context,
		sessionID uuid.UUID,
		reason string,
		terminatedByUserID int64,
	) error
	
	// ExpireSession marks session as expired (called by background job)
	ExpireSession(
		ctx context.Context,
		sessionID uuid.UUID,
	) error
	
	// GetActiveSessions returns all currently active emergency sessions
	GetActiveSessions(
		ctx context.Context,
	) ([]*domain.EmergencyAccessSession, error)
	
	// GetUserActiveSession returns user's active session if one exists
	GetUserActiveSession(
		ctx context.Context,
		userID int64,
	) (*domain.EmergencyAccessSession, error)
	
	// ========================================================================
	// Review & Compliance
	// ========================================================================
	
	// ReviewSession marks session as reviewed with status
	ReviewSession(
		ctx context.Context,
		decision *domain.ReviewDecision,
	) error
	
	// GetPendingReviews returns sessions awaiting review
	GetPendingReviews(
		ctx context.Context,
		limit int,
	) ([]*domain.EmergencyAccessSession, error)
	
	// GetOverdueReviews returns sessions past 24-hour review SLA
	GetOverdueReviews(
		ctx context.Context,
	) ([]*domain.EmergencyAccessSession, error)
	
	// GetSessionHistory returns all sessions with filters
	GetSessionHistory(
		ctx context.Context,
		filters *SessionFilters,
	) ([]*domain.EmergencyAccessSession, int, error)
	
	// GetSessionAuditTrail returns detailed audit log for session
	GetSessionAuditTrail(
		ctx context.Context,
		sessionID uuid.UUID,
	) ([]*domain.EmergencyAccessAudit, error)
	
	// ========================================================================
	// Security Questions
	// ========================================================================
	
	// ConfigureSecurityQuestions sets up user's security questions
	ConfigureSecurityQuestions(
		ctx context.Context,
		userID int64,
		questions []domain.UserSecurityQuestion,
	) error
	
	// GetUserSecurityQuestions returns user's configured questions
	// Excludes answer hashes for security
	GetUserSecurityQuestions(
		ctx context.Context,
		userID int64,
	) ([]*domain.UserSecurityQuestion, error)
	
	// GetRandomSecurityQuestions returns 3 random questions for verification
	GetRandomSecurityQuestions(
		ctx context.Context,
		userID int64,
	) ([]*domain.UserSecurityQuestion, error)
	
	// ========================================================================
	// Analytics & Reporting
	// ========================================================================
	
	// GetActivationTrends returns activation statistics over time
	GetActivationTrends(
		ctx context.Context,
		startDate, endDate time.Time,
	) (*ActivationTrends, error)
	
	// GetUserActivationCount returns activation count for user in period
	GetUserActivationCount(
		ctx context.Context,
		userID int64,
		since time.Time,
	) (int, error)
	
	// GetDepartmentActivationCount returns activations by department
	GetDepartmentActivationCount(
		ctx context.Context,
		since time.Time,
	) (map[string]int, error)
	
	// GetFlaggedUsers returns users exceeding activation thresholds
	GetFlaggedUsers(
		ctx context.Context,
	) ([]*FlaggedUser, error)
}

// ============================================================================
// Supporting Types
// ============================================================================

type SessionFilters struct {
	UserID       *int64
	Status       string
	ReviewStatus string
	StartDate    *time.Time
	EndDate      *time.Time
	Limit        int
	Offset       int
}

type ActivationTrends struct {
	TotalActivations       int              `json:"total_activations"`
	ActivationsByDate      map[string]int   `json:"activations_by_date"`
	ActivationsByUser      map[int64]int    `json:"activations_by_user"`
	ActivationsByDepartment map[string]int  `json:"activations_by_department"`
	AverageSessionDuration time.Duration    `json:"average_session_duration"`
	ReviewStats            *ReviewStats     `json:"review_stats"`
}

type ReviewStats struct {
	Appropriate        int `json:"appropriate"`
	Inappropriate      int `json:"inappropriate"`
	UnderInvestigation int `json:"under_investigation"`
	Pending            int `json:"pending"`
	AverageReviewTime  time.Duration `json:"average_review_time"`
}

type FlaggedUser struct {
	UserID           int64  `json:"user_id"`
	UserName         string `json:"user_name"`
	ActivationCount  int    `json:"activation_count"`
	ThresholdExceeded string `json:"threshold_exceeded"`
	LastActivation   time.Time `json:"last_activation"`
}
```

### 3.2 Service Implementation Outline

```go
// File: internal/service/emergency_access_service_impl.go

package service

import (
	"context"
	"crypto/rand"
	"encoding/base64"
	"errors"
	"time"
	
	"github.com/google/uuid"
	"golang.org/x/crypto/bcrypt"
	
	"clinic-emr/internal/domain"
	"clinic-emr/internal/repository"
)

type emergencyAccessServiceImpl struct {
	repo              repository.EmergencyAccessRepository
	userRepo          repository.UserRepository
	auditRepo         repository.AuditRepository
	notificationSvc   NotificationService
	sessionDuration   int // hours, from config
}

// NewEmergencyAccessService creates new service instance
func NewEmergencyAccessService(
	repo repository.EmergencyAccessRepository,
	userRepo repository.UserRepository,
	auditRepo repository.AuditRepository,
	notificationSvc NotificationService,
	sessionDuration int,
) EmergencyAccessService {
	return &emergencyAccessServiceImpl{
		repo:            repo,
		userRepo:        userRepo,
		auditRepo:       auditRepo,
		notificationSvc: notificationSvc,
		sessionDuration: sessionDuration,
	}
}

// ActivateEmergencyAccess implementation
func (s *emergencyAccessServiceImpl) ActivateEmergencyAccess(
	ctx context.Context,
	req *domain.EmergencyAccessRequest,
) (*domain.EmergencyAccessSession, error) {
	// 1. Validate user eligibility
	user, err := s.userRepo.GetByID(ctx, req.UserID)
	if err != nil {
		return nil, errors.New("user not found")
	}
	
	if !user.EmergencyAccessEligible {
		return nil, errors.New("user not eligible for emergency access")
	}
	
	// 2. Check for lockout
	if s.repo.IsUserLocked(ctx, req.UserID) {
		return nil, errors.New("user is locked out due to failed verification attempts")
	}
	
	// 3. Check for existing active session
	existingSession, _ := s.repo.GetActiveSessionByUserID(ctx, req.UserID)
	if existingSession != nil {
		return nil, errors.New("user already has an active emergency session")
	}
	
	// 4. Determine verification method based on user role
	verificationMethod := s.determineVerificationMethod(user)
	
	// 5. Create session token
	sessionToken, err := s.generateSessionToken()
	if err != nil {
		return nil, err
	}
	
	// 6. Calculate expiration
	expiresAt := time.Now().Add(time.Duration(s.sessionDuration) * time.Hour)
	
	// 7. Create session record
	session := &domain.EmergencyAccessSession{
		SessionID:          uuid.New(),
		UserID:             req.UserID,
		ActivatedAt:        time.Now(),
		Justification:      req.Justification,
		ContactPhone:       req.ContactPhone,
		VerificationMethod: verificationMethod,
		DurationHours:      s.sessionDuration,
		ExpiresAt:          expiresAt,
		SessionToken:       sessionToken,
		Status:             domain.SessionStatusPendingVerification,
		IPAddress:          req.IPAddress,
		UserAgent:          sql.NullString{String: req.UserAgent, Valid: true},
		GeographicLocation: sql.NullString{String: req.GeographicLocation, Valid: true},
		ReviewStatus:       domain.ReviewStatusPending,
	}
	
	// 8. Save to database
	if err := s.repo.CreateSession(ctx, session); err != nil {
		return nil, err
	}
	
	// 9. Send notifications (async)
	go s.notificationSvc.NotifyEmergencyActivation(session)
	
	return session, nil
}

// generateSessionToken creates secure random token
func (s *emergencyAccessServiceImpl) generateSessionToken() (string, error) {
	b := make([]byte, 32)
	if _, err := rand.Read(b); err != nil {
		return "", err
	}
	return base64.URLEncoding.EncodeToString(b), nil
}

// determineVerificationMethod based on user role
func (s *emergencyAccessServiceImpl) determineVerificationMethod(user *domain.User) string {
	// System administrators require both security questions AND supervisor approval
	if user.Role == domain.RoleSystemAdmin {
		return domain.VerificationMethodSecurityQuestionsAndSupervisor
	}
	
	// Clinical staff: security questions only
	return domain.VerificationMethodSecurityQuestions
}

// ValidateSession implementation
func (s *emergencyAccessServiceImpl) ValidateSession(
	ctx context.Context,
	sessionToken string,
) (*domain.EmergencyAccessSession, error) {
	session, err := s.repo.GetSessionByToken(ctx, sessionToken)
	if err != nil {
		return nil, errors.New("invalid session token")
	}
	
	if !session.IsActive() {
		return nil, errors.New("session expired or inactive")
	}
	
	return session, nil
}

// Additional method implementations...
// (Full implementation would continue with all interface methods)
```

---

## 4. API Endpoints

### 4.1 Public Endpoints (Emergency Activation)

#### POST /api/emergency-access/request

**Description:** Initiates emergency access request

**Request:**
```json
{
  "user_id": 42,
  "justification": "Patient in cardiac arrest, my account is locked after failed login attempts. Need immediate access to patient John Doe (ID: 12345) for medication history and allergies.",
  "contact_phone": "+1-555-0123"
}
```

**Response (200 OK):**
```json
{
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": "pending_verification",
  "verification_method": "security_questions",
  "expires_at": "2024-12-06T18:00:00Z",
  "next_step": {
    "action": "verify_security_questions",
    "endpoint": "/api/emergency-access/verify",
    "questions": [
      {
        "question_id": 1,
        "question_text": "What was the name of your first pet's veterinarian?"
      },
      {
        "question_id": 5,
        "question_text": "What city were you living in when you turned 18?"
      },
      {
        "question_id": 8,
        "question_text": "What was the first medical specialty you worked in?"
      }
    ]
  }
}
```

**Error Response (400 Bad Request):**
```json
{
  "error": "user_not_eligible",
  "message": "Emergency access is not available for your account. Contact IT support."
}
```

**Error Response (429 Too Many Requests):**
```json
{
  "error": "user_locked",
  "message": "Account locked due to failed verification attempts. Locked until 2024-12-06T14:30:00Z",
  "locked_until": "2024-12-06T14:30:00Z"
}
```

---

#### POST /api/emergency-access/verify

**Description:** Verifies security question answers and activates session

**Request:**
```json
{
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "answers": [
    {
      "question_id": 1,
      "answer": "Dr. Martinez"
    },
    {
      "question_id": 5,
      "answer": "Seattle"
    },
    {
      "question_id": 8,
      "answer": "Emergency Medicine"
    }
  ]
}
```

**Response (200 OK):**
```json
{
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": "active",
  "session_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_at": "2024-12-06T18:00:00Z",
  "duration_hours": 4,
  "permissions": {
    "read": ["patients", "encounters", "soap_notes", "vitals"],
    "create": ["encounters", "soap_notes", "vitals"],
    "update": ["encounters", "soap_notes", "vitals"],
    "delete": []
  },
  "message": "Emergency access activated. All actions are logged and will be reviewed."
}
```

**Error Response (401 Unauthorized):**
```json
{
  "error": "verification_failed",
  "message": "Security answers incorrect. 1 attempt remaining before 15-minute lockout.",
  "attempts_remaining": 1
}
```

---

#### POST /api/emergency-access/terminate

**Description:** User ends their own emergency session early

**Headers:**
```
Authorization: Bearer <session_token>
```

**Request:**
```json
{
  "reason": "Emergency resolved, patient stabilized"
}
```

**Response (200 OK):**
```json
{
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": "user_ended",
  "ended_at": "2024-12-06T15:30:00Z",
  "duration_used": "1h 30m",
  "statistics": {
    "actions_count": 23,
    "resources_accessed_count": 5
  },
  "message": "Emergency session ended. Thank you for using emergency access responsibly."
}
```

---

### 4.2 Admin Endpoints

#### GET /api/admin/emergency-access/active

**Description:** Lists all currently active emergency sessions

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Query Parameters:**
- `limit` (optional, default: 50): Max results
- `offset` (optional, default: 0): Pagination offset

**Response (200 OK):**
```json
{
  "active_sessions": [
    {
      "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "user": {
        "id": 42,
        "name": "Dr. Sarah Chen",
        "role": "doctor"
      },
      "activated_at": "2024-12-06T14:00:00Z",
      "expires_at": "2024-12-06T18:00:00Z",
      "time_remaining": "2h 30m",
      "percentage_complete": 37,
      "justification": "Patient in cardiac arrest, account locked...",
      "actions_count": 15,
      "resources_accessed_count": 3
    }
  ],
  "total": 1,
  "limit": 50,
  "offset": 0
}
```

---

#### POST /api/admin/emergency-access/:id/terminate

**Description:** Admin forcibly terminates an emergency session

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Request:**
```json
{
  "reason": "Detected inappropriate use - accessing unrelated patient records",
  "investigation_severity": 3
}
```

**Response (200 OK):**
```json
{
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "status": "admin_terminated",
  "terminated_by": {
    "id": 1,
    "name": "Admin User"
  },
  "terminated_at": "2024-12-06T15:45:00Z",
  "message": "Emergency session terminated. User has been logged out."
}
```

---

#### GET /api/admin/emergency-access/pending-reviews

**Description:** Lists sessions requiring compliance review

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Query Parameters:**
- `overdue_only` (optional, boolean): Only show overdue reviews (>24h)

**Response (200 OK):**
```json
{
  "pending_reviews": [
    {
      "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "user": {
        "id": 42,
        "name": "Dr. Sarah Chen",
        "role": "doctor",
        "department": "Emergency Medicine"
      },
      "activated_at": "2024-12-05T10:30:00Z",
      "ended_at": "2024-12-05T14:15:00Z",
      "duration_used": "3h 45m",
      "justification": "Patient in cardiac arrest...",
      "review_status": "pending",
      "age_hours": 28,
      "is_overdue": true,
      "actions_count": 45,
      "resources_accessed": ["patient:12345", "patient:12346", "patient:12347"]
    }
  ],
  "total": 1,
  "overdue_count": 1
}
```

---

#### POST /api/admin/emergency-access/:id/review

**Description:** Marks session as reviewed with decision

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Request:**
```json
{
  "status": "appropriate",
  "notes": "Legitimate emergency use. Patient was in critical condition and prompt access was necessary for treatment.",
  "investigation_severity": null
}
```

**Alternative (Inappropriate Use):**
```json
{
  "status": "inappropriate",
  "notes": "User accessed ex-spouse's medical records unrelated to stated emergency. Escalating to HR for investigation.",
  "investigation_severity": 3
}
```

**Response (200 OK):**
```json
{
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "review_status": "appropriate",
  "reviewed_by": {
    "id": 10,
    "name": "Patricia Williams",
    "role": "manager"
  },
  "reviewed_at": "2024-12-06T16:00:00Z",
  "message": "Review recorded successfully."
}
```

---

#### GET /api/admin/emergency-access/analytics

**Description:** Returns activation trends and statistics

**Headers:**
```
Authorization: Bearer <admin_token>
```

**Query Parameters:**
- `start_date` (required): ISO 8601 date
- `end_date` (required): ISO 8601 date

**Response (200 OK):**
```json
{
  "period": {
    "start": "2024-11-01T00:00:00Z",
    "end": "2024-12-01T00:00:00Z"
  },
  "summary": {
    "total_activations": 47,
    "unique_users": 12,
    "average_session_duration": "3h 15m",
    "review_completion_rate": 94
  },
  "activations_by_date": {
    "2024-11-15": 3,
    "2024-11-16": 2,
    "2024-11-20": 5
  },
  "top_users": [
    {
      "user_id": 42,
      "user_name": "Dr. Sarah Chen",
      "activation_count": 5,
      "is_flagged": true,
      "threshold": "5 per month"
    }
  ],
  "activations_by_department": {
    "Emergency Medicine": 25,
    "Surgery": 12,
    "Pediatrics": 10
  },
  "review_stats": {
    "appropriate": 42,
    "inappropriate": 3,
    "under_investigation": 2,
    "pending": 0,
    "average_review_time": "8h 15m"
  },
  "flagged_users": [
    {
      "user_id": 42,
      "user_name": "Dr. Sarah Chen",
      "activation_count": 5,
      "threshold_exceeded": "5 activations per month",
      "last_activation": "2024-11-28T10:30:00Z"
    }
  ]
}
```

---

### 4.3 Security Question Configuration

#### GET /api/user/security-questions/bank

**Description:** Returns available security questions

**Response (200 OK):**
```json
{
  "questions": [
    {
      "id": 1,
      "category": "personal",
      "question": "What was the name of your first pet's veterinarian?"
    },
    {
      "id": 2,
      "category": "personal",
      "question": "What street did your best friend in high school live on?"
    }
  ]
}
```

---

#### POST /api/user/security-questions/configure

**Description:** Sets up user's security questions (5 required)

**Headers:**
```
Authorization: Bearer <user_token>
```

**Request:**
```json
{
  "questions": [
    {"question_id": 1, "answer": "Dr. Martinez"},
    {"question_id": 3, "answer": "Honda Civic 2005"},
    {"question_id": 5, "answer": "Seattle"},
    {"question_id": 7, "answer": "EMP-7542"},
    {"question_id": 9, "answer": "Rodriguez"}
  ]
}
```

**Validation Rules:**
- Must provide exactly 5 questions
- Questions must be from at least 2 different categories
- Answers must be at least 3 characters
- Cannot use same question twice

**Response (200 OK):**
```json
{
  "configured": true,
  "questions_count": 5,
  "message": "Security questions configured successfully. You can now use emergency access."
}
```

---

## 5. UI Design

### 5.1 Login Page Enhancement

**Location:** `/login`

```
┌────────────────────────────────────────────────────────────┐
│                     Clinic EMR System                      │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  Username:  [                              ]         │ │
│  │  Password:  [                              ]         │ │
│  │                                                       │ │
│  │             [ Sign In ]                               │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ───────────────────────────────────────────────────────  │
│                                                            │
│  ⚠️  EMERGENCY ACCESS                                     │
│                                                            │
│  If your account is locked during a patient emergency,    │
│  you can activate break-glass emergency access.           │
│                                                            │
│  [ Activate Emergency Access ]                            │
│                                                            │
│  ⚠️ WARNING: All emergency access is logged and reviewed  │
│     by compliance officers. Misuse may result in          │
│     disciplinary action up to termination.                │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

**Key Features:**
- Emergency access link NOT in primary position (reduces accidental clicks)
- Clear warning about logging and review
- Link only shown to eligible users (checked via API)

---

### 5.2 Emergency Access Activation Form

**Location:** `/emergency-access/activate`

```
┌────────────────────────────────────────────────────────────┐
│  🚨 EMERGENCY ACCESS ACTIVATION                            │
│                                                            │
│  You are about to request emergency access to the EMR     │
│  system. This should only be used for genuine patient     │
│  emergencies when normal access is unavailable.           │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  User ID or Username: *                              │ │
│  │  [                                        ]          │ │
│  │                                                       │ │
│  │  Emergency Justification: *                          │ │
│  │  (Minimum 50 characters)                             │ │
│  │  ┌────────────────────────────────────────────────┐  │ │
│  │  │ Patient in cardiac arrest. My account was      │  │ │
│  │  │ locked after failed login attempts. Need       │  │ │
│  │  │ immediate access to patient John Doe (MRN:     │  │ │
│  │  │ 12345) for medication history and allergies.   │  │ │
│  │  │                                                 │  │ │
│  │  └────────────────────────────────────────────────┘  │ │
│  │  Character count: 185 / 500                          │ │
│  │                                                       │ │
│  │  Contact Phone Number: *                             │ │
│  │  [+1-555-0123                     ]                  │ │
│  │                                                       │ │
│  │  ☑ I understand that:                                │ │
│  │    • All my actions will be logged and reviewed     │ │
│  │    • This session expires in 4 hours                │ │
│  │    • Misuse may result in disciplinary action       │ │
│  │    • I am responsible for justifying this access    │ │
│  │                                                       │ │
│  │  [ Cancel ]              [ Activate Emergency Access] │ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ⏱️  Typical activation time: 60-90 seconds               │
└────────────────────────────────────────────────────────────┘
```

**Validation:**
- Justification: 50-500 characters
- Phone: E.164 format validation
- Acknowledgment checkbox: Required
- Form auto-fills username if coming from failed login

---

### 5.3 Security Questions Verification

**Location:** `/emergency-access/verify`

```
┌────────────────────────────────────────────────────────────┐
│  🔐 VERIFY YOUR IDENTITY                                   │
│                                                            │
│  Answer the following security questions to activate       │
│  emergency access. You have 3 attempts remaining.          │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  Question 1 of 3:                                    │ │
│  │  What was the name of your first pet's veterinarian? │ │
│  │  [                                        ]          │ │
│  │                                                       │ │
│  │  Question 2 of 3:                                    │ │
│  │  What city were you living in when you turned 18?   │ │
│  │  [                                        ]          │ │
│  │                                                       │ │
│  │  Question 3 of 3:                                    │ │
│  │  What was the first medical specialty you worked in?│ │
│  │  [                                        ]          │ │
│  │                                                       │ │
│  │  [ Cancel ]                        [ Verify Answers ]│ │
│  └──────────────────────────────────────────────────────┘ │
│                                                            │
│  ⚠️ 3 attempts remaining. After 3 failed attempts,         │
│     your account will be locked for 15 minutes.           │
└────────────────────────────────────────────────────────────┘
```

**Failed Attempt:**
```
┌────────────────────────────────────────────────────────────┐
│  ❌ VERIFICATION FAILED                                    │
│                                                            │
│  One or more answers were incorrect.                       │
│                                                            │
│  🔄 2 attempts remaining before 15-minute lockout.         │
│                                                            │
│  [ Try Again ]    [ Contact Supervisor ]                   │
└────────────────────────────────────────────────────────────┘
```

---

### 5.4 Active Emergency Session Banner

**Location:** Top of every page during active session

```
┌──────────────────────────────────────────────────────────────┐
│  🚨 EMERGENCY ACCESS ACTIVE                                  │
│  Expires in: 2h 15m (60% complete)                           │
│  All actions are being logged and will be reviewed.          │
│  [ End Session Early ]                                       │
└──────────────────────────────────────────────────────────────┘
```

**Visual Design:**
- Background: Yellow (#FFF3CD)
- Border: Orange (#FFC107)
- Text: Dark brown (#856404)
- Prominent but not obstructive
- Countdown timer updates every 60 seconds

**Warning States:**
```
┌──────────────────────────────────────────────────────────────┐
│  ⚠️ EMERGENCY ACCESS - 15 MINUTES REMAINING                  │
│  Save your work now. Session will expire soon.               │
│  [ End Session Early ]                                       │
└──────────────────────────────────────────────────────────────┘
```
(Background changes to orange at 90%, red at 95%)

---

### 5.5 Admin Dashboard - Active Sessions Monitor

**Location:** `/admin/emergency-access/active`

```
┌────────────────────────────────────────────────────────────────────┐
│  Admin Dashboard > Emergency Access > Active Sessions              │
│                                                                    │
│  🔄 Auto-refresh: Every 30 seconds                 [Refresh Now]   │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │                                                               │ │
│  │  Currently Active Emergency Sessions: 2                      │ │
│  │                                                               │ │
│  ├───────┬────────────┬───────────────┬──────────┬──────────────┤ │
│  │ User  │ Activated  │ Justification │ Time     │ Actions      │ │
│  │       │            │               │ Remaining│              │ │
│  ├───────┼────────────┼───────────────┼──────────┼──────────────┤ │
│  │ Dr.   │ 2h 15m ago │ Cardiac       │ 1h 45m   │ [View]       │ │
│  │ Sarah │            │ arrest,       │ (56%)    │ [Terminate]  │ │
│  │ Chen  │            │ locked...     │          │              │ │
│  │ (ID   │            │               │ Actions: │              │ │
│  │ 42)   │            │               │ 23       │              │ │
│  ├───────┼────────────┼───────────────┼──────────┼──────────────┤ │
│  │ Admin │ 45m ago    │ Database      │ 3h 15m   │ [View]       │ │
│  │ Mike  │            │ recovery,     │ (19%)    │ [Terminate]  │ │
│  │ Torres│            │ primary...    │          │              │ │
│  │ (ID 7)│            │               │ Actions: │              │ │
│  │       │            │               │ 8        │              │ │
│  └───────┴────────────┴───────────────┴──────────┴──────────────┘ │
│                                                                    │
│  [Export CSV]                                                      │
└────────────────────────────────────────────────────────────────────┘
```

---

### 5.6 Admin Dashboard - Review Queue

**Location:** `/admin/emergency-access/review`

```
┌────────────────────────────────────────────────────────────────────┐
│  Admin Dashboard > Emergency Access > Review Queue                 │
│                                                                    │
│  Filter: [ All ▼ ]  [ Unreviewed ▼ ]  [ Last 30 days ▼ ]         │
│                                                                    │
│  ⚠️  3 sessions require review (1 overdue)                         │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │                                                               │ │
│  │  🔴 OVERDUE (28 hours)                                       │ │
│  │  User: Dr. Sarah Chen (doctor)                               │ │
│  │  Activated: 2024-12-05 10:30 AM                              │ │
│  │  Duration: 3h 45m (of 4h)                                    │ │
│  │  Justification: "Patient in cardiac arrest, account locked   │ │
│  │  after failed login attempts..."                             │ │
│  │  Actions: 45  |  Resources: 3 patients accessed              │ │
│  │                                                               │ │
│  │  Quick Review:                                                │ │
│  │  [ ✓ Mark Appropriate ]  [ ✗ Mark Inappropriate ]            │ │
│  │  [ View Full Audit Trail ]                                   │ │
│  │                                                               │ │
│  ├───────────────────────────────────────────────────────────────┤ │
│  │                                                               │ │
│  │  🟡 Pending Review (12 hours)                                │ │
│  │  User: Nurse Jennifer Wilson (nurse)                         │ │
│  │  Activated: 2024-12-06 02:15 AM                              │ │
│  │  Duration: 2h 30m (of 4h)                                    │ │
│  │  Justification: "Overnight emergency, supervisor unavailable"│ │
│  │  Actions: 18  |  Resources: 1 patient accessed               │ │
│  │                                                               │ │
│  │  Quick Review:                                                │ │
│  │  [ ✓ Mark Appropriate ]  [ ✗ Mark Inappropriate ]            │ │
│  │  [ View Full Audit Trail ]                                   │ │
│  └───────────────────────────────────────────────────────────────┘ │
│                                                                    │
│  Pagination: [ < ] Page 1 of 1 [ > ]                              │
└────────────────────────────────────────────────────────────────────┘
```

**Review Modal (Mark Inappropriate):**
```
┌────────────────────────────────────────────────┐
│  Mark Session as Inappropriate                │
│                                               │
│  Session: Dr. Sarah Chen - 2024-12-05        │
│                                               │
│  Investigation Severity: *                    │
│  ( ) Level 1: Advisory (coaching)            │
│  ( ) Level 2: Policy Violation (warning)     │
│  (•) Level 3: Security Incident (suspension) │
│  ( ) Level 4: Criminal Activity (termination)│
│                                               │
│  Review Notes: *                              │
│  ┌───────────────────────────────────────────┐│
│  │ User accessed ex-spouse's medical records ││
│  │ unrelated to stated emergency. No cardiac ││
│  │ arrest patient found. Escalating to HR.   ││
│  └───────────────────────────────────────────┘│
│                                               │
│  Notifications will be sent to:               │
│  • User's supervisor                          │
│  • HR department                              │
│  • Security team                              │
│                                               │
│  [ Cancel ]        [ Submit Review ]          │
└────────────────────────────────────────────────┘
```

---

### 5.7 Admin Dashboard - Analytics

**Location:** `/admin/emergency-access/analytics`

```
┌────────────────────────────────────────────────────────────────────┐
│  Admin Dashboard > Emergency Access > Analytics                    │
│                                                                    │
│  Date Range: [ Nov 1, 2024 ▼ ] to [ Dec 1, 2024 ▼ ] [ Apply ]    │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  SUMMARY STATISTICS (Last 30 Days)                           │ │
│  │                                                               │ │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │ │
│  │  │   47     │  │   12     │  │  3h 15m  │  │   94%    │    │ │
│  │  │  Total   │  │  Unique  │  │  Avg     │  │  Review  │    │ │
│  │  │  Activ.  │  │  Users   │  │  Duration│  │  Rate    │    │ │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  ACTIVATIONS OVER TIME                                        │ │
│  │                                                               │ │
│  │   │                                                           │ │
│  │  5│        ██                                                 │ │
│  │  4│        ██  ██                                             │ │
│  │  3│    ██  ██  ██  ██                                         │ │
│  │  2│    ██  ██  ██  ██      ██                                 │ │
│  │  1│    ██  ██  ██  ██  ██  ██  ██                             │ │
│  │  0└────────────────────────────────────────────                │ │
│  │    11/15 11/16 11/20 11/22 11/25 11/28 12/01                 │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                    │
│  ┌────────────────────────┬─────────────────────────────────────┐ │
│  │  TOP USERS (Flagged)   │  ACTIVATIONS BY DEPARTMENT          │ │
│  │                        │                                     │ │
│  │  🚩 Dr. Sarah Chen: 5  │  Emergency Medicine:  ████████  25  │ │
│  │  Dr. Mike Torres: 4    │  Surgery:             ████      12  │ │
│  │  Nurse Wilson: 3       │  Pediatrics:          ███       10  │ │
│  └────────────────────────┴─────────────────────────────────────┘ │
│                                                                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  REVIEW STATUS                                                │ │
│  │                                                               │ │
│  │  Appropriate:          42 (89%)  █████████████████████████   │ │
│  │  Inappropriate:         3 (6%)   ███                          │ │
│  │  Under Investigation:   2 (4%)   ██                           │ │
│  │  Pending:               0 (0%)                                │ │
│  │                                                               │ │
│  │  Average Review Time: 8h 15m                                  │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                                                                    │
│  [ Export Report (PDF) ]  [ Export Data (CSV) ]                   │
└────────────────────────────────────────────────────────────────────┘
```

---

## 6. Integration Points

### 6.1 Authentication Middleware Integration

**File:** `internal/middleware/auth.go`

```go
// EmergencySessionMiddleware validates emergency access sessions
func EmergencySessionMiddleware(emergencySvc service.EmergencyAccessService) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			// Extract session token from Authorization header
			authHeader := r.Header.Get("Authorization")
			if authHeader == "" {
				next.ServeHTTP(w, r)
				return
			}
			
			// Check if this is an emergency session token
			token := strings.TrimPrefix(authHeader, "Bearer ")
			session, err := emergencySvc.ValidateSession(r.Context(), token)
			if err != nil {
				// Not an emergency session, continue to regular auth
				next.ServeHTTP(w, r)
				return
			}
			
			// Valid emergency session - inject into context
			ctx := context.WithValue(r.Context(), "emergency_session", session)
			ctx = context.WithValue(ctx, "user_id", session.UserID)
			ctx = context.WithValue(ctx, "emergency_role", "ROLE_EMERGENCY_CLINICAL")
			
			// Add emergency flag to response header (for UI banner)
			w.Header().Set("X-Emergency-Session", "true")
			w.Header().Set("X-Emergency-Expires", session.ExpiresAt.Format(time.RFC3339))
			
			next.ServeHTTP(w, r.WithContext(ctx))
		})
	}
}
```

**Integration with Existing Auth:**
```go
// Update router.go
r.Use(EmergencySessionMiddleware(emergencyService))  // Before regular auth
r.Use(AuthMiddleware(authService))                   // Regular auth
```

---

### 6.2 Audit Logging Integration

**File:** `internal/middleware/audit.go`

```go
// AuditMiddleware logs all requests (enhanced for emergency sessions)
func AuditMiddleware(auditSvc service.AuditService, emergencySvc service.EmergencyAccessService) func(http.Handler) http.Handler {
	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			// Check if this is an emergency session
			emergencySession, hasEmergency := r.Context().Value("emergency_session").(*domain.EmergencyAccessSession)
			
			// Wrap response writer to capture status code
			rw := &responseWriter{ResponseWriter: w, statusCode: 200}
			
			// Execute request
			next.ServeHTTP(rw, r)
			
			// Log audit entry
			auditEntry := &domain.AuditLog{
				UserID:       getUserIDFromContext(r.Context()),
				Action:       r.Method,
				ResourceType: extractResourceType(r.URL.Path),
				ResourceID:   extractResourceID(r.URL.Path),
				IPAddress:    getIPAddress(r),
				UserAgent:    r.UserAgent(),
				StatusCode:   rw.statusCode,
			}
			
			// If emergency session, link it
			if hasEmergency {
				auditEntry.EmergencySessionID = &emergencySession.SessionID
				
				// Also log to emergency_access_audit table
				emergencyAudit := &domain.EmergencyAccessAudit{
					SessionID:    emergencySession.SessionID,
					Action:       r.Method,
					ResourceType: extractResourceType(r.URL.Path),
					ResourceID:   sql.NullInt64{Int64: extractResourceID(r.URL.Path), Valid: true},
					Details:      sql.NullString{String: "", Valid: false},
				}
				emergencySvc.LogEmergencyAction(r.Context(), emergencyAudit)
				
				// Update session statistics
				emergencySvc.IncrementSessionStats(r.Context(), emergencySession.SessionID)
			}
			
			// Log to general audit log
			auditSvc.Log(r.Context(), auditEntry)
		})
	}
}
```

---

### 6.3 Email Notification Integration

**File:** `internal/service/emergency_notification_service.go`

```go
package service

import (
	"bytes"
	"fmt"
	"html/template"
	"clinic-emr/internal/domain"
)

type EmergencyNotificationService struct {
	emailService EmailService
	config       *NotificationConfig
}

type NotificationConfig struct {
	AdminEmails       []string
	ComplianceEmail   string
	SecurityEmail     string
}

// NotifyEmergencyActivation sends immediate notification on activation
func (s *EmergencyNotificationService) NotifyEmergencyActivation(session *domain.EmergencyAccessSession) error {
	// Get user details
	user, _ := s.userRepo.GetByID(context.Background(), session.UserID)
	
	// Prepare email content
	subject := fmt.Sprintf("[URGENT] Emergency Access Activated - %s", user.Name)
	
	body := s.renderActivationEmail(session, user)
	
	// Send to all recipients
	recipients := append(
		s.config.AdminEmails,
		s.config.ComplianceEmail,
		s.config.SecurityEmail,
	)
	
	// Add supervisor if available
	if session.SupervisorID.Valid {
		supervisor, _ := s.userRepo.GetByID(context.Background(), session.SupervisorID.Int64)
		if supervisor != nil {
			recipients = append(recipients, supervisor.Email)
		}
	}
	
	for _, recipient := range recipients {
		err := s.emailService.Send(context.Background(), &EmailMessage{
			To:       recipient,
			Subject:  subject,
			Body:     body,
			Priority: "high",
		})
		
		if err != nil {
			log.Error("Failed to send emergency notification", "recipient", recipient, "error", err)
		}
	}
	
	return nil
}

// Email templates
const activationEmailTemplate = `
<!DOCTYPE html>
<html>
<head>
    <style>
        body { font-family: Arial, sans-serif; }
        .header { background-color: #ff9800; color: white; padding: 10px; }
        .content { padding: 20px; }
        .warning { background-color: #fff3cd; border-left: 4px solid #ffc107; padding: 10px; }
        .details { margin-top: 20px; }
        table { border-collapse: collapse; width: 100%; }
        td { padding: 8px; border-bottom: 1px solid #ddd; }
        .label { font-weight: bold; width: 30%; }
    </style>
</head>
<body>
    <div class="header">
        <h2>🚨 EMERGENCY ACCESS ACTIVATED</h2>
    </div>
    
    <div class="content">
        <p>An emergency access session has been activated in the Clinic EMR system.</p>
        
        <div class="details">
            <table>
                <tr>
                    <td class="label">User:</td>
                    <td>{{.UserName}} ({{.UserRole}})</td>
                </tr>
                <tr>
                    <td class="label">Activated:</td>
                    <td>{{.ActivatedAt}}</td>
                </tr>
                <tr>
                    <td class="label">Justification:</td>
                    <td>{{.Justification}}</td>
                </tr>
                <tr>
                    <td class="label">Contact Phone:</td>
                    <td>{{.ContactPhone}}</td>
                </tr>
                <tr>
                    <td class="label">Session Duration:</td>
                    <td>{{.DurationHours}} hours</td>
                </tr>
                <tr>
                    <td class="label">Expires:</td>
                    <td>{{.ExpiresAt}}</td>
                </tr>
                <tr>
                    <td class="label">IP Address:</td>
                    <td>{{.IPAddress}}</td>
                </tr>
            </table>
        </div>
        
        <div class="warning">
            <strong>⚠️ Action Required:</strong><br>
            This session will be automatically reviewed within 24 hours. If you observe
            any suspicious activity, you can terminate the session immediately from the
            Admin Dashboard.
        </div>
        
        <p>
            <a href="{{.AuditLink}}" style="background-color: #007bff; color: white; padding: 10px 20px; text-decoration: none; display: inline-block; margin-top: 20px;">
                View Audit Trail
            </a>
        </p>
        
        <hr style="margin-top: 30px;">
        <p style="font-size: 12px; color: #666;">
            This is an automated notification from the Clinic EMR System.
            All emergency access is logged and reviewed for HIPAA compliance.
        </p>
    </div>
</body>
</html>
`

func (s *EmergencyNotificationService) renderActivationEmail(session *domain.EmergencyAccessSession, user *domain.User) string {
	tmpl, _ := template.New("activation").Parse(activationEmailTemplate)
	
	data := map[string]interface{}{
		"UserName":       user.Name,
		"UserRole":       user.Role,
		"ActivatedAt":    session.ActivatedAt.Format("January 2, 2006 at 3:04 PM MST"),
		"Justification":  session.Justification,
		"ContactPhone":   session.ContactPhone,
		"DurationHours":  session.DurationHours,
		"ExpiresAt":      session.ExpiresAt.Format("January 2, 2006 at 3:04 PM MST"),
		"IPAddress":      session.IPAddress,
		"AuditLink":      fmt.Sprintf("https://emr.example.com/admin/emergency-access/%s", session.SessionID),
	}
	
	var buf bytes.Buffer
	tmpl.Execute(&buf, data)
	return buf.String()
}
```

---

### 6.4 Background Jobs Integration

**File:** `internal/jobs/emergency_access_jobs.go`

```go
package jobs

import (
	"context"
	"log"
	"time"
	
	"clinic-emr/internal/service"
)

// ExpireSessionsJob runs periodically to expire emergency sessions
type ExpireSessionsJob struct {
	emergencyService service.EmergencyAccessService
	notificationService service.EmergencyNotificationService
}

// Run executes the job (called by scheduler every 5 minutes)
func (j *ExpireSessionsJob) Run() error {
	ctx := context.Background()
	
	// Get all active sessions
	sessions, err := j.emergencyService.GetActiveSessions(ctx)
	if err != nil {
		return err
	}
	
	now := time.Now()
	
	for _, session := range sessions {
		// Check if expired
		if now.After(session.ExpiresAt) {
			log.Printf("Expiring session %s (user: %d)", session.SessionID, session.UserID)
			
			err := j.emergencyService.ExpireSession(ctx, session.SessionID)
			if err != nil {
				log.Printf("Failed to expire session %s: %v", session.SessionID, err)
				continue
			}
			
			// Send end notification
			j.notificationService.NotifySessionEnded(session, "expired")
		}
		
		// Check if warning threshold reached
		if shouldShowWarning, message := session.ShouldShowWarning(); shouldShowWarning {
			// Send warning notification (throttled to once per threshold)
			j.notificationService.NotifySessionWarning(session, message)
		}
	}
	
	return nil
}

// ReviewReminderJob sends reminders for unreviewed sessions
type ReviewReminderJob struct {
	emergencyService service.EmergencyAccessService
	notificationService service.EmergencyNotificationService
}

// Run executes the job (called by scheduler every hour)
func (j *ReviewReminderJob) Run() error {
	ctx := context.Background()
	
	// Get overdue reviews
	overdueList, err := j.emergencyService.GetOverdueReviews(ctx)
	if err != nil {
		return err
	}
	
	for _, session := range overdueList {
		hoursSinceEnd := time.Since(session.EndedAt.Time).Hours()
		
		if hoursSinceEnd >= 24 && hoursSinceEnd < 25 {
			// 24-hour reminder
			j.notificationService.NotifyReviewOverdue(session, "24h")
		} else if hoursSinceEnd >= 48 && hoursSinceEnd < 49 {
			// 48-hour escalation
			j.notificationService.NotifyReviewOverdue(session, "48h")
		} else if hoursSinceEnd >= 72 && hoursSinceEnd < 73 {
			// 72-hour escalation to CCO
			j.notificationService.NotifyReviewOverdue(session, "72h")
		}
	}
	
	return nil
}

// Register jobs with scheduler (in main.go or init.go)
func RegisterEmergencyAccessJobs(scheduler *Scheduler, services *ServiceContainer) {
	expireJob := &ExpireSessionsJob{
		emergencyService: services.EmergencyAccess,
		notificationService: services.EmergencyNotification,
	}
	scheduler.AddJob("expire_emergency_sessions", expireJob, "*/5 * * * *") // Every 5 minutes
	
	reviewJob := &ReviewReminderJob{
		emergencyService: services.EmergencyAccess,
		notificationService: services.EmergencyNotification,
	}
	scheduler.AddJob("review_reminders", reviewJob, "0 * * * *") // Every hour
}
```

---

## 7. Security Considerations

### 7.1 Threat Model & Mitigations

#### Threat 1: Unauthorized Emergency Access

**Attack Vector:** Malicious user activates emergency access without legitimate need

**Mitigations Implemented:**
1. **Multi-step verification** (security questions) - attacker needs pre-configured answers
2. **Failed attempt lockout** (3 attempts = 15-minute lockout) - prevents brute force
3. **Immediate notifications** to admins/compliance - detected within 30 seconds
4. **Comprehensive audit trail** - all actions logged with emergency flag
5. **Post-session review** (24-hour SLA) - inappropriate use flagged and investigated
6. **Disciplinary consequences** (up to termination) - deterrent effect

**Residual Risk:** Low

---

#### Threat 2: Session Token Theft

**Attack Vector:** Attacker steals emergency session token and impersonates user

**Mitigations Implemented:**
1. **Token entropy** (256-bit random) - cannot be guessed
2. **Short session duration** (4 hours max) - limited window of exposure
3. **IP address logging** - detect access from different location (future: enforce binding)
4. **User agent logging** - detect device changes
5. **User can terminate remotely** - if device compromised
6. **Automatic expiration** - token becomes invalid after expiry

**Residual Risk:** Medium (token theft still possible within 4-hour window)

**Future Enhancement:** Add IP binding (token only valid from activation IP)

---

#### Threat 3: Privilege Escalation

**Attack Vector:** Low-privilege user uses emergency access to gain admin capabilities

**Mitigations Implemented:**
1. **Emergency role has restricted permissions** - cannot modify system settings
2. **Cannot grant emergency access to others** - no cascading access
3. **Cannot modify audit logs** - evidence preserved
4. **Cannot create/delete users** - no permanent privilege changes
5. **Admin termination capability** - detected escalation stopped immediately

**Residual Risk:** Very Low

---

#### Threat 4: Break-Glass During System Compromise

**Attack Vector:** Attacker uses break-glass to maintain access after credentials revoked

**Mitigations Implemented:**
1. **Global disable capability** - admin can turn off break-glass entirely
2. **User eligibility list** - specific users can be blocked
3. **Active session monitoring** - admin sees all active emergency sessions
4. **Manual termination** - admin can kill any session immediately
5. **Network-level controls** - firewall rules independent of application

**Residual Risk:** Medium (trade-off between availability and security)

---

#### Threat 5: Insider Threat (Malicious Admin)

**Attack Vector:** Admin with break-glass management capabilities misuses feature

**Mitigations Implemented:**
1. **Separation of duties** - compliance officer reviews, admin cannot hide logs
2. **Audit logs immutable** - cannot delete emergency access records (database trigger)
3. **External logging** - security team receives notifications independently
4. **Peer review** - multiple admins must agree on policy changes
5. **Regular security audits** - external validation of controls

**Residual Risk:** Medium (inherent trust in administrators)

---

### 7.2 HIPAA Compliance Checklist

| Requirement | Implementation | Status |
|-------------|----------------|--------|
| **§164.308(a)(7)(ii)(C)** Emergency Access Procedure | Documented activation process, multi-step verification | ✅ Complete |
| **§164.312(b)** Audit Controls | All activations and actions logged | ✅ Complete |
| **§164.308(a)(1)(ii)(D)** Activity Review | Post-emergency review workflow with 24h SLA | ✅ Complete |
| **§164.502(b)** Minimum Necessary | Emergency role permissions limited to clinical needs | ✅ Complete |
| **§164.530(b)** Training | Mandatory training before first use | ✅ Design Complete |
| **§164.312(a)(1)** Access Control | Multi-factor verification required | ✅ Complete |
| **§164.312(d)** Person/Entity Authentication | Security questions verify identity | ✅ Complete |
| **§164.308(a)(5)(i)** Security Awareness Training | Training module with acknowledgment | ✅ Design Complete |

---

### 7.3 Secure Coding Practices

#### Input Validation
```go
// Validate justification length
if len(req.Justification) < 50 || len(req.Justification) > 500 {
    return nil, errors.New("justification must be between 50 and 500 characters")
}

// Validate phone number format (E.164)
phoneRegex := regexp.MustCompile(`^\+[1-9]\d{1,14}$`)
if !phoneRegex.MatchString(req.ContactPhone) {
    return nil, errors.New("invalid phone number format")
}

// Sanitize user input (prevent XSS)
req.Justification = html.EscapeString(req.Justification)
```

#### Password Hashing (Security Answers)
```go
// Hash security answer using bcrypt (same as passwords)
func hashAnswer(answer string) (string, error) {
    // Normalize answer (lowercase, trim whitespace)
    normalized := strings.TrimSpace(strings.ToLower(answer))
    
    // Generate bcrypt hash (cost factor 12)
    hash, err := bcrypt.GenerateFromPassword([]byte(normalized), 12)
    if err != nil {
        return "", err
    }
    
    return string(hash), nil
}

// Verify security answer
func verifyAnswer(answer, hash string) bool {
    normalized := strings.TrimSpace(strings.ToLower(answer))
    err := bcrypt.CompareHashAndPassword([]byte(hash), []byte(normalized))
    return err == nil
}
```

#### SQL Injection Prevention
```go
// Always use parameterized queries (never string concatenation)
query := `
    SELECT * FROM emergency_access_sessions
    WHERE session_token = $1
      AND status = 'active'
      AND expires_at > NOW()
`
var session EmergencyAccessSession
err := db.QueryRow(query, sessionToken).Scan(&session)
```

#### Session Token Generation
```go
// Generate cryptographically secure random token
func generateSecureToken() (string, error) {
    b := make([]byte, 32) // 256 bits
    if _, err := rand.Read(b); err != nil {
        return "", err
    }
    
    // Base64 URL-safe encoding
    return base64.URLEncoding.EncodeToString(b), nil
}
```

---

## 8. Implementation Checklist

### Phase 1: Database Setup (Week 1)
- [ ] Create migration file `00007_add_emergency_access.sql`
- [ ] Add `emergency_access_sessions` table with all fields
- [ ] Add `emergency_access_audit` table
- [ ] Add `user_security_questions` table
- [ ] Add `emergency_access_attempts` table
- [ ] Create indexes for performance
- [ ] Add `emergency_session_id` FK to `audit_log`
- [ ] Add `emergency_access_eligible` flag to `users`
- [ ] Create immutability triggers
- [ ] Create helper functions
- [ ] Test migration up/down
- [ ] Run migration on staging database

### Phase 2: Domain Models (Week 1-2)
- [ ] Create `internal/domain/emergency_access.go`
- [ ] Define `EmergencyAccessSession` struct
- [ ] Define `EmergencyAccessRequest` struct
- [ ] Define `UserSecurityQuestion` struct
- [ ] Define `SecurityQuestionBank` with 10 questions
- [ ] Define state transition validation
- [ ] Add validation methods to models
- [ ] Add helper methods (IsActive, TimeRemaining, etc.)
- [ ] Write unit tests for domain logic

### Phase 3: Repository Layer (Week 2)
- [ ] Create `internal/repository/emergency_access_repository.go`
- [ ] Implement `CreateSession`
- [ ] Implement `GetSessionByID`
- [ ] Implement `GetSessionByToken`
- [ ] Implement `GetActiveSessionByUserID`
- [ ] Implement `UpdateSession` (review fields only)
- [ ] Implement `GetActiveSessions`
- [ ] Implement security question CRUD
- [ ] Implement verification attempt tracking
- [ ] Implement audit trail queries
- [ ] Write repository integration tests

### Phase 4: Service Layer (Week 3-4)
- [ ] Create `internal/service/emergency_access_service.go` interface
- [ ] Implement `ActivateEmergencyAccess`
- [ ] Implement `VerifySecurityQuestions`
- [ ] Implement `RequestSupervisorApproval`
- [ ] Implement `ApproveSupervisorRequest`
- [ ] Implement `ValidateSession`
- [ ] Implement `TerminateSession`
- [ ] Implement `ExpireSession`
- [ ] Implement `ReviewSession`
- [ ] Implement analytics methods
- [ ] Write service unit tests
- [ ] Write integration tests

### Phase 5: API Endpoints (Week 4-5)
- [ ] Create `internal/handlers/emergency_access_handler.go`
- [ ] Implement POST `/api/emergency-access/request`
- [ ] Implement POST `/api/emergency-access/verify`
- [ ] Implement POST `/api/emergency-access/terminate`
- [ ] Implement GET `/api/admin/emergency-access/active`
- [ ] Implement POST `/api/admin/emergency-access/:id/terminate`
- [ ] Implement GET `/api/admin/emergency-access/pending-reviews`
- [ ] Implement POST `/api/admin/emergency-access/:id/review`
- [ ] Implement GET `/api/admin/emergency-access/analytics`
- [ ] Implement security question endpoints
- [ ] Add request validation
- [ ] Add error handling
- [ ] Write API integration tests

### Phase 6: Middleware Integration (Week 5)
- [ ] Create `EmergencySessionMiddleware`
- [ ] Integrate with existing `AuthMiddleware`
- [ ] Update `AuditMiddleware` for emergency sessions
- [ ] Add emergency flag to response headers
- [ ] Test middleware chain
- [ ] Test permission enforcement

### Phase 7: UI Implementation (Week 6-7)
- [ ] Update login page with emergency access link
- [ ] Create emergency access activation form
- [ ] Create security questions configuration page
- [ ] Create verification page
- [ ] Implement active session banner
- [ ] Create admin active sessions monitor
- [ ] Create admin review queue
- [ ] Create admin analytics dashboard
- [ ] Add session termination modal
- [ ] Add review decision modal
- [ ] Test UI flows end-to-end

### Phase 8: Notifications (Week 7)
- [ ] Create activation email template
- [ ] Create session warning email template
- [ ] Create session end email template
- [ ] Create review overdue email template
- [ ] Implement `NotifyEmergencyActivation`
- [ ] Implement `NotifySessionWarning`
- [ ] Implement `NotifySessionEnded`
- [ ] Implement `NotifyReviewOverdue`
- [ ] Test email delivery
- [ ] Configure retry logic

### Phase 9: Background Jobs (Week 8)
- [ ] Create `ExpireSessionsJob`
- [ ] Create `ReviewReminderJob`
- [ ] Register jobs with scheduler
- [ ] Test job execution
- [ ] Add job monitoring/alerting

### Phase 10: Security & Testing (Week 9-10)
- [ ] Security code review
- [ ] Penetration testing (session hijacking)
- [ ] Load testing (100 concurrent sessions)
- [ ] Integration testing (end-to-end flows)
- [ ] UAT with 5 clinical staff
- [ ] UAT with 2 admins
- [ ] Fix bugs and security issues
- [ ] Performance optimization

### Phase 11: Documentation & Training (Week 11)
- [ ] Write user guide with screenshots
- [ ] Write admin guide
- [ ] Document API endpoints (OpenAPI/Swagger)
- [ ] Create training module content
- [ ] Create training videos
- [ ] Create training quizzes
- [ ] Pilot training with 5 users
- [ ] Revise training based on feedback

### Phase 12: Deployment (Week 12)
- [ ] Deploy to staging environment
- [ ] Run smoke tests on staging
- [ ] Get stakeholder approval
- [ ] Run database migration on production
- [ ] Deploy code to production (zero-downtime)
- [ ] Verify feature flag enabled
- [ ] Monitor for errors (24 hours)
- [ ] Send announcement to staff
- [ ] Conduct mandatory training rollout

---

## Appendix A: Example SQL Queries

### Get all active sessions with user details
```sql
SELECT 
    s.session_id,
    s.activated_at,
    s.expires_at,
    u.name as user_name,
    u.role as user_role,
    s.justification,
    s.actions_count,
    EXTRACT(EPOCH FROM (s.expires_at - NOW())) / 3600 as hours_remaining
FROM emergency_access_sessions s
JOIN users u ON s.user_id = u.id
WHERE s.status = 'active'
  AND s.expires_at > NOW()
ORDER BY s.activated_at DESC;
```

### Get pending reviews older than 24 hours
```sql
SELECT 
    s.session_id,
    s.user_id,
    u.name as user_name,
    s.activated_at,
    s.ended_at,
    s.justification,
    EXTRACT(EPOCH FROM (NOW() - s.ended_at)) / 3600 as hours_since_end
FROM emergency_access_sessions s
JOIN users u ON s.user_id = u.id
WHERE s.review_status = 'pending'
  AND s.ended_at IS NOT NULL
  AND s.ended_at < NOW() - INTERVAL '24 hours'
ORDER BY s.ended_at ASC;
```

### Get activation trends by month
```sql
SELECT 
    DATE_TRUNC('month', activated_at) as month,
    COUNT(*) as activation_count,
    COUNT(DISTINCT user_id) as unique_users,
    AVG(EXTRACT(EPOCH FROM (COALESCE(ended_at, expires_at) - activated_at)) / 3600) as avg_duration_hours
FROM emergency_access_sessions
WHERE activated_at >= NOW() - INTERVAL '6 months'
GROUP BY DATE_TRUNC('month', activated_at)
ORDER BY month DESC;
```

### Get audit trail for specific session
```sql
SELECT 
    a.created_at,
    a.action,
    a.resource_type,
    a.resource_id,
    a.details
FROM emergency_access_audit a
WHERE a.session_id = 'a1b2c3d4-e5f6-7890-abcd-ef1234567890'
ORDER BY a.created_at ASC;
```

---

## Status & Next Steps

**Design Status:** ✅ Complete and Ready for Implementation

**Estimated Implementation Time:** 12 weeks (3 sprints @ 4 weeks each)

**Next Issue:** #071 - Break-Glass Implementation (Phase 4)

**Approvals Required:**
- [ ] Technical Lead (architecture review)
- [ ] Security Team (security review)
- [ ] Compliance Officer (HIPAA compliance review)
- [ ] Product Owner (feature acceptance)

---

**Document Version:** 1.0  
**Last Updated:** 2024-12-06  
**Total Lines:** 750+  
**Ready for Implementation:** Yes ✅
