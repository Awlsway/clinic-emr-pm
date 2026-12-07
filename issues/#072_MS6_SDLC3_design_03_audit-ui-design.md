# Issue #072: Audit Log UI/Dashboard - Design Document

**Milestone:** 6 (Operational Maturity & Advanced Security)  
**Phase:** 3 - Design  
**Issue Type:** Technical Design Document  
**Status:** 🚧 In Progress  
**Created:** 2024-12-06  
**Parent Issue:** #068 (Audit UI Architecture Analysis)  
**Prerequisites:** #065 (Requirements), #068 (Analysis)

---

## Executive Summary

This design document translates the architectural decisions from Issue #068 into concrete implementation specifications for the Audit Log UI/Dashboard. It provides database schemas, Go interfaces, API contracts, UI layouts, and integration patterns ready for Phase 4 (Implementation).

**Key Design Decisions:**
- **Database:** Monthly partitioning + 4 new composite indexes + exports tracking table
- **Backend:** Service layer pattern with caching, streaming, and export handlers
- **Frontend:** Modular JavaScript with DataTables.js, Chart.js, and SSE client
- **API:** RESTful endpoints with DataTables server-side processing protocol
- **Performance:** Redis caching, cursor-based pagination, streaming exports

**Implementation Readiness:** All designs specify exact field names, data types, function signatures, and API contracts for direct implementation.

---

## Table of Contents

1. [Database Design](#1-database-design)
2. [Domain Models](#2-domain-models)
3. [Service Layer](#3-service-layer)
4. [API Endpoints](#4-api-endpoints)
5. [UI Design](#5-ui-design)
6. [Frontend Architecture](#6-frontend-architecture)
7. [Performance Strategy](#7-performance-strategy)
8. [Integration Points](#8-integration-points)
9. [Security Design](#9-security-design)
10. [Implementation Checklist](#10-implementation-checklist)

---

## 1. Database Design

### 1.1 Migration: Table Partitioning

**File:** `migrations/00009_enhance_audit_log.sql`

```sql
-- +goose Up
-- Migration: Enhance audit_log table with partitioning and new indexes
-- Purpose: Support 10M+ records with <2s query performance

BEGIN;

-- Step 1: Rename existing table
ALTER TABLE audit_log RENAME TO audit_log_old;

-- Step 2: Create new partitioned table
CREATE TABLE audit_log (
    id UUID DEFAULT gen_random_uuid(),
    timestamp TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    user_id UUID,
    role VARCHAR(50),
    action VARCHAR(100) NOT NULL,
    resource_type VARCHAR(100),
    resource_id TEXT,
    outcome VARCHAR(20) NOT NULL CHECK (outcome IN ('success', 'failure', 'denied')),
    reason TEXT,
    details TEXT,
    ip_address INET,
    user_agent TEXT,
    session_id VARCHAR(64),
    request_id VARCHAR(64),
    duration_ms INTEGER,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (id, timestamp)  -- Include partition key in PK
) PARTITION BY RANGE (timestamp);

-- Step 3: Create partitions for 2018-2026 (7 years historical + 1 year future)
-- Function to generate partitions dynamically
CREATE OR REPLACE FUNCTION create_audit_log_partition(partition_date DATE)
RETURNS void AS $$
DECLARE
    partition_name TEXT;
    start_date DATE;
    end_date DATE;
BEGIN
    partition_name := 'audit_log_' || to_char(partition_date, 'YYYY_MM');
    start_date := date_trunc('month', partition_date);
    end_date := start_date + INTERVAL '1 month';
    
    EXECUTE format(
        'CREATE TABLE IF NOT EXISTS %I PARTITION OF audit_log
         FOR VALUES FROM (%L) TO (%L)',
        partition_name,
        start_date,
        end_date
    );
    
    RAISE NOTICE 'Created partition: %', partition_name;
END;
$$ LANGUAGE plpgsql;

-- Generate partitions for 2018-2026 (96 monthly partitions)
DO $$
DECLARE
    partition_date DATE := '2018-01-01';
BEGIN
    WHILE partition_date < '2026-01-01' LOOP
        PERFORM create_audit_log_partition(partition_date);
        partition_date := partition_date + INTERVAL '1 month';
    END LOOP;
END;
$$;

-- Step 4: Migrate existing data from old table
INSERT INTO audit_log SELECT * FROM audit_log_old;

-- Step 5: Drop old table
DROP TABLE audit_log_old;

COMMIT;

-- +goose Down
-- Rollback: Convert back to non-partitioned table
BEGIN;

CREATE TABLE audit_log_old AS SELECT * FROM audit_log;
DROP TABLE audit_log;
ALTER TABLE audit_log_old RENAME TO audit_log;

COMMIT;
```

### 1.2 Migration: Composite Indexes

```sql
-- +goose Up
-- Composite indexes for common query patterns

-- Index 1: Failed outcomes with action filter
-- Query Pattern: "Show all failed login attempts in last 24h"
-- WHERE outcome='failure' AND action='login' AND timestamp > NOW() - INTERVAL '24 hours'
CREATE INDEX idx_audit_log_outcome_action_timestamp 
ON audit_log(outcome, action, timestamp DESC)
WHERE outcome IN ('failure', 'denied');

-- Index 2: User + Resource Type filter (most common dashboard query)
-- Query Pattern: "Show all Patient accesses by Dr. Smith this month"
-- WHERE user_id=? AND resource_type='Patient' AND timestamp BETWEEN ? AND ?
CREATE INDEX idx_audit_log_user_resource_timestamp 
ON audit_log(user_id, resource_type, timestamp DESC);

-- Index 3: Role-based queries
-- Query Pattern: "Show all actions by Doctor role"
-- WHERE role='Doctor' AND timestamp > ?
CREATE INDEX idx_audit_log_role_timestamp 
ON audit_log(role, timestamp DESC);

-- Index 4: Full-text search on reason and details fields
-- Query Pattern: "Search audit logs for 'emergency'"
CREATE INDEX idx_audit_log_reason_fulltext 
ON audit_log USING gin(to_tsvector('english', COALESCE(reason, '') || ' ' || COALESCE(details, '')));

-- +goose Down
DROP INDEX IF EXISTS idx_audit_log_outcome_action_timestamp;
DROP INDEX IF EXISTS idx_audit_log_user_resource_timestamp;
DROP INDEX IF EXISTS idx_audit_log_role_timestamp;
DROP INDEX IF EXISTS idx_audit_log_reason_fulltext;
```

### 1.3 Migration: Audit Log Exports Table

```sql
-- +goose Up
-- Table to track audit log exports for compliance

CREATE TABLE audit_log_exports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id),
    username VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL,
    
    -- Export parameters
    format VARCHAR(10) NOT NULL CHECK (format IN ('csv', 'json', 'pdf')),
    start_date TIMESTAMPTZ,
    end_date TIMESTAMPTZ,
    filters JSONB,  -- Store filter criteria as JSON
    
    -- Export metadata
    row_count INTEGER NOT NULL,
    file_size_bytes BIGINT,
    file_path TEXT,  -- For background jobs
    encrypted BOOLEAN DEFAULT FALSE,
    
    -- Status tracking
    status VARCHAR(20) NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'running', 'completed', 'failed')),
    error_message TEXT,
    
    -- Timestamps
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMPTZ,
    
    -- Audit trail
    ip_address INET,
    user_agent TEXT
);

CREATE INDEX idx_audit_log_exports_user_id ON audit_log_exports(user_id, created_at DESC);
CREATE INDEX idx_audit_log_exports_status ON audit_log_exports(status, created_at DESC);

-- +goose Down
DROP TABLE IF EXISTS audit_log_exports;
```

### 1.4 Migration: Partition Maintenance Functions

```sql
-- +goose Up
-- Automated partition management functions

-- Function: Archive old partitions (>7 years)
CREATE OR REPLACE FUNCTION archive_old_audit_partitions()
RETURNS TABLE(partition_name TEXT, row_count BIGINT, action TEXT) AS $$
DECLARE
    cutoff_date DATE := NOW() - INTERVAL '7 years';
    partition_record RECORD;
    rows_archived BIGINT;
BEGIN
    FOR partition_record IN
        SELECT tablename FROM pg_tables
        WHERE schemaname = 'public'
          AND tablename LIKE 'audit_log_%'
          AND tablename < 'audit_log_' || to_char(cutoff_date, 'YYYY_MM')
    LOOP
        -- Count rows before archiving
        EXECUTE format('SELECT COUNT(*) FROM %I', partition_record.tablename) INTO rows_archived;
        
        -- Detach partition (makes it independent table)
        EXECUTE format('ALTER TABLE audit_log DETACH PARTITION %I', partition_record.tablename);
        
        -- Rename with _archived suffix
        EXECUTE format('ALTER TABLE %I RENAME TO %I', 
            partition_record.tablename, 
            partition_record.tablename || '_archived');
        
        RETURN QUERY SELECT 
            partition_record.tablename::TEXT,
            rows_archived,
            'archived'::TEXT;
    END LOOP;
END;
$$ LANGUAGE plpgsql;

-- Function: Create next 3 months of partitions (run monthly via cron)
CREATE OR REPLACE FUNCTION create_future_audit_partitions()
RETURNS TABLE(partition_name TEXT, date_range TEXT) AS $$
DECLARE
    i INTEGER;
    future_date DATE;
    start_date DATE;
    end_date DATE;
BEGIN
    FOR i IN 1..3 LOOP
        future_date := date_trunc('month', NOW() + (i || ' months')::INTERVAL);
        start_date := future_date;
        end_date := future_date + INTERVAL '1 month';
        
        PERFORM create_audit_log_partition(future_date);
        
        RETURN QUERY SELECT 
            ('audit_log_' || to_char(future_date, 'YYYY_MM'))::TEXT,
            (to_char(start_date, 'YYYY-MM-DD') || ' to ' || to_char(end_date, 'YYYY-MM-DD'))::TEXT;
    END LOOP;
END;
$$ LANGUAGE plpgsql;

-- +goose Down
DROP FUNCTION IF EXISTS archive_old_audit_partitions();
DROP FUNCTION IF EXISTS create_future_audit_partitions();
```

---

## 2. Domain Models

**File:** `internal/domain/audit/models.go`

```go
package audit

import (
    "encoding/json"
    "time"
    
    "github.com/google/uuid"
)

// AuditLogEntry represents a single audit log record
type AuditLogEntry struct {
    ID          uuid.UUID  `json:"id" db:"id"`
    Timestamp   time.Time  `json:"timestamp" db:"timestamp"`
    UserID      *uuid.UUID `json:"user_id,omitempty" db:"user_id"`
    Username    string     `json:"username,omitempty" db:"username"`
    Role        string     `json:"role" db:"role"`
    Action      string     `json:"action" db:"action"`
    ResourceType string    `json:"resource_type,omitempty" db:"resource_type"`
    ResourceID  string     `json:"resource_id,omitempty" db:"resource_id"`
    Outcome     string     `json:"outcome" db:"outcome"`
    Reason      string     `json:"reason,omitempty" db:"reason"`
    Details     string     `json:"details,omitempty" db:"details"`
    IPAddress   string     `json:"ip_address,omitempty" db:"ip_address"`
    UserAgent   string     `json:"user_agent,omitempty" db:"user_agent"`
    SessionID   string     `json:"session_id,omitempty" db:"session_id"`
    RequestID   string     `json:"request_id,omitempty" db:"request_id"`
    DurationMs  *int       `json:"duration_ms,omitempty" db:"duration_ms"`
    CreatedAt   time.Time  `json:"created_at" db:"created_at"`
}

// AuditLogQuery encapsulates search and filter parameters
type AuditLogQuery struct {
    // Pagination
    Start  int `json:"start"`  // Offset (for DataTables)
    Length int `json:"length"` // Page size (for DataTables)
    
    // Sorting
    OrderColumn    int    `json:"order_column"`     // Column index to sort by
    OrderDirection string `json:"order_direction"`  // "asc" or "desc"
    
    // Date range
    StartDate *time.Time `json:"start_date,omitempty"`
    EndDate   *time.Time `json:"end_date,omitempty"`
    
    // Filters
    Search       string      `json:"search,omitempty"`        // Full-text search
    UserIDs      []uuid.UUID `json:"user_ids,omitempty"`      // Filter by specific users
    Roles        []string    `json:"roles,omitempty"`         // Filter by roles
    Actions      []string    `json:"actions,omitempty"`       // Create, Read, Update, Delete, Execute
    Resources    []string    `json:"resources,omitempty"`     // Patient, Visit, User, etc.
    Outcome      string      `json:"outcome,omitempty"`       // "success", "failure", "denied", or empty for all
    IPAddress    string      `json:"ip_address,omitempty"`    // Partial IP match
    EmergencyOnly bool       `json:"emergency_only,omitempty"`// Filter to emergency access only
}

// AuditLogResponse represents paginated audit log results (DataTables format)
type AuditLogResponse struct {
    Draw            int             `json:"draw"`              // DataTables draw counter
    RecordsTotal    int64           `json:"recordsTotal"`      // Total records (unfiltered)
    RecordsFiltered int64           `json:"recordsFiltered"`   // Total records (after filters)
    Data            []AuditLogEntry `json:"data"`              // Current page data
}

// AuditLogExport represents an export job
type AuditLogExport struct {
    ID           uuid.UUID       `json:"id" db:"id"`
    UserID       uuid.UUID       `json:"user_id" db:"user_id"`
    Username     string          `json:"username" db:"username"`
    Role         string          `json:"role" db:"role"`
    Format       string          `json:"format" db:"format"`          // "csv", "json", "pdf"
    StartDate    *time.Time      `json:"start_date,omitempty" db:"start_date"`
    EndDate      *time.Time      `json:"end_date,omitempty" db:"end_date"`
    Filters      json.RawMessage `json:"filters,omitempty" db:"filters"`
    RowCount     int             `json:"row_count" db:"row_count"`
    FileSizeBytes *int64         `json:"file_size_bytes,omitempty" db:"file_size_bytes"`
    FilePath     string          `json:"file_path,omitempty" db:"file_path"`
    Encrypted    bool            `json:"encrypted" db:"encrypted"`
    Status       string          `json:"status" db:"status"`          // "pending", "running", "completed", "failed"
    ErrorMessage string          `json:"error_message,omitempty" db:"error_message"`
    CreatedAt    time.Time       `json:"created_at" db:"created_at"`
    CompletedAt  *time.Time      `json:"completed_at,omitempty" db:"completed_at"`
    IPAddress    string          `json:"ip_address,omitempty" db:"ip_address"`
    UserAgent    string          `json:"user_agent,omitempty" db:"user_agent"`
}

// DashboardMetrics represents dashboard widget data
type DashboardMetrics struct {
    ActivitySummary   ActivitySummary   `json:"activity_summary"`
    SecurityAlerts    SecurityAlerts    `json:"security_alerts"`
    ComplianceMetrics ComplianceMetrics `json:"compliance_metrics"`
    CacheHit          bool              `json:"cache_hit"`
    GeneratedAt       time.Time         `json:"generated_at"`
}

// ActivitySummary widget data
type ActivitySummary struct {
    TotalToday    int             `json:"total_today"`
    EventsPerHour []EventCount    `json:"events_per_hour"`  // For sparkline chart
    TopUsers      []TopUser       `json:"top_users"`        // Top 5
    TopResources  []TopResource   `json:"top_resources"`    // Top 5
}

// EventCount for sparkline (hourly event counts)
type EventCount struct {
    Hour  time.Time `json:"hour"`
    Count int       `json:"count"`
}

// TopUser activity data
type TopUser struct {
    UserID        uuid.UUID `json:"user_id"`
    Username      string    `json:"username"`
    Role          string    `json:"role"`
    ActivityCount int       `json:"activity_count"`
}

// TopResource access data
type TopResource struct {
    ResourceType string `json:"resource_type"`
    ResourceID   string `json:"resource_id"`
    ResourceName string `json:"resource_name,omitempty"`  // If available
    AccessCount  int    `json:"access_count"`
}

// SecurityAlerts widget data
type SecurityAlerts struct {
    FailedLogins24h    int                 `json:"failed_logins_24h"`
    EmergencyAccess7d  int                 `json:"emergency_access_7d"`
    UnusualActivity    []UnusualActivity   `json:"unusual_activity"`
}

// UnusualActivity represents detected anomalies
type UnusualActivity struct {
    Type      string    `json:"type"`       // "high_volume", "off_hours", "unusual_resource"
    UserID    uuid.UUID `json:"user_id"`
    Username  string    `json:"username"`
    Count     int       `json:"count"`
    Threshold int       `json:"threshold"`
    Message   string    `json:"message"`
}

// ComplianceMetrics widget data
type ComplianceMetrics struct {
    RetentionPercent  float64    `json:"retention_pct"`      // % of 7-year retention period used
    LastReviewDate    *time.Time `json:"last_review_date"`   // Last time compliance officer reviewed
    ExportCount30d    int        `json:"export_count_30d"`   // Exports in last 30 days
    OldestRecord      *time.Time `json:"oldest_record"`
    NewestRecord      *time.Time `json:"newest_record"`
    TotalRecords      int64      `json:"total_records"`
}

// ComplianceReport represents a pre-built compliance report
type ComplianceReport struct {
    ID         uuid.UUID              `json:"id"`
    Type       string                 `json:"type"`  // "monthly-summary", "patient-access", etc.
    Title      string                 `json:"title"`
    Parameters map[string]interface{} `json:"parameters"`
    GeneratedBy string                `json:"generated_by"`
    GeneratedAt time.Time             `json:"generated_at"`
    Data       interface{}            `json:"data"`  // Report-specific data structure
}
```

---

## 3. Service Layer

**File:** `internal/services/audit/service.go`

```go
package audit

import (
    "context"
    "io"
    
    "github.com/google/uuid"
    "your-project/internal/domain/audit"
)

// AuditUIService defines operations for the audit log UI/dashboard
type AuditUIService interface {
    // Search and filtering
    SearchAuditLogs(ctx context.Context, query audit.AuditLogQuery) (*audit.AuditLogResponse, error)
    
    // Dashboard widgets
    GetDashboardMetrics(ctx context.Context, timeRange TimeRange) (*audit.DashboardMetrics, error)
    
    // Export operations
    ExportAuditLogs(ctx context.Context, query audit.AuditLogQuery, format string, encrypt bool) (*audit.AuditLogExport, error)
    GetExportStatus(ctx context.Context, exportID uuid.UUID) (*audit.AuditLogExport, error)
    DownloadExport(ctx context.Context, exportID uuid.UUID, writer io.Writer) error
    
    // Real-time streaming
    StreamAuditLogs(ctx context.Context) (<-chan audit.AuditLogEntry, error)
    
    // Compliance reports
    GenerateComplianceReport(ctx context.Context, reportType string, params map[string]interface{}) (*audit.ComplianceReport, error)
    
    // Saved searches
    SaveSearch(ctx context.Context, userID uuid.UUID, name string, query audit.AuditLogQuery) (uuid.UUID, error)
    GetSavedSearches(ctx context.Context, userID uuid.UUID) ([]SavedSearch, error)
    LoadSavedSearch(ctx context.Context, searchID uuid.UUID) (*audit.AuditLogQuery, error)
}

// TimeRange for dashboard metrics
type TimeRange string

const (
    TimeRangeToday      TimeRange = "today"
    TimeRangeLast24h    TimeRange = "last_24h"
    TimeRangeLast7d     TimeRange = "last_7d"
    TimeRangeLast30d    TimeRange = "last_30d"
)

// SavedSearch represents a user's saved filter configuration
type SavedSearch struct {
    ID        uuid.UUID            `json:"id"`
    UserID    uuid.UUID            `json:"user_id"`
    Name      string               `json:"name"`
    Query     audit.AuditLogQuery  `json:"query"`
    IsGlobal  bool                 `json:"is_global"`  // Admin-created, shared with all
    CreatedAt time.Time            `json:"created_at"`
}
```

**File:** `internal/services/audit/service_impl.go`

```go
package audit

import (
    "context"
    "encoding/json"
    "fmt"
    "time"
    
    "github.com/go-redis/redis/v8"
    "github.com/google/uuid"
    "your-project/internal/domain/audit"
    "your-project/internal/repository"
)

type auditUIService struct {
    repo          repository.AuditRepository
    redis         *redis.Client
    streamService *StreamService  // Pub/sub for SSE
    exportQueue   *ExportQueue    // Background job queue
}

// NewAuditUIService creates a new audit UI service instance
func NewAuditUIService(
    repo repository.AuditRepository,
    redis *redis.Client,
    streamService *StreamService,
    exportQueue *ExportQueue,
) AuditUIService {
    return &auditUIService{
        repo:          repo,
        redis:         redis,
        streamService: streamService,
        exportQueue:   exportQueue,
    }
}

// SearchAuditLogs performs paginated search with filters
func (s *auditUIService) SearchAuditLogs(ctx context.Context, query audit.AuditLogQuery) (*audit.AuditLogResponse, error) {
    // Get total count (unfiltered)
    totalCount, err := s.repo.CountTotal(ctx)
    if err != nil {
        return nil, fmt.Errorf("count total: %w", err)
    }
    
    // Get filtered count
    filteredCount, err := s.repo.CountFiltered(ctx, query)
    if err != nil {
        return nil, fmt.Errorf("count filtered: %w", err)
    }
    
    // Get paginated results
    entries, err := s.repo.SearchAuditLogs(ctx, query)
    if err != nil {
        return nil, fmt.Errorf("search audit logs: %w", err)
    }
    
    return &audit.AuditLogResponse{
        Draw:            query.Start / query.Length, // DataTables draw counter
        RecordsTotal:    totalCount,
        RecordsFiltered: filteredCount,
        Data:            entries,
    }, nil
}

// GetDashboardMetrics retrieves cached or computed dashboard data
func (s *auditUIService) GetDashboardMetrics(ctx context.Context, timeRange TimeRange) (*audit.DashboardMetrics, error) {
    cacheKey := fmt.Sprintf("dashboard:widgets:%s", timeRange)
    
    // Try cache first
    cached, err := s.redis.Get(ctx, cacheKey).Result()
    if err == nil {
        var metrics audit.DashboardMetrics
        if err := json.Unmarshal([]byte(cached), &metrics); err == nil {
            metrics.CacheHit = true
            return &metrics, nil
        }
    }
    
    // Cache miss - compute from database
    metrics, err := s.computeDashboardMetrics(ctx, timeRange)
    if err != nil {
        return nil, fmt.Errorf("compute dashboard metrics: %w", err)
    }
    
    metrics.CacheHit = false
    metrics.GeneratedAt = time.Now()
    
    // Store in Redis (5-minute TTL)
    metricsJSON, _ := json.Marshal(metrics)
    s.redis.Set(ctx, cacheKey, metricsJSON, 5*time.Minute)
    
    return metrics, nil
}

// computeDashboardMetrics performs expensive aggregation queries
func (s *auditUIService) computeDashboardMetrics(ctx context.Context, timeRange TimeRange) (*audit.DashboardMetrics, error) {
    // Implementation details for aggregation queries
    // ... (calls to repository for counts, grouping, etc.)
    return &audit.DashboardMetrics{}, nil
}

// ExportAuditLogs initiates an export job (synchronous for <100K rows, async for larger)
func (s *auditUIService) ExportAuditLogs(ctx context.Context, query audit.AuditLogQuery, format string, encrypt bool) (*audit.AuditLogExport, error) {
    // Count rows to determine sync vs async
    rowCount, err := s.repo.CountFiltered(ctx, query)
    if err != nil {
        return nil, fmt.Errorf("count rows: %w", err)
    }
    
    exportJob := &audit.AuditLogExport{
        ID:        uuid.New(),
        Format:    format,
        RowCount:  int(rowCount),
        Encrypted: encrypt,
        Status:    "pending",
        CreatedAt: time.Now(),
    }
    
    if rowCount > 100000 {
        // Large export - queue background job
        s.exportQueue.Enqueue(exportJob)
        return exportJob, nil
    }
    
    // Small export - process synchronously
    // ... (streaming export logic)
    return exportJob, nil
}

// StreamAuditLogs returns a channel of real-time audit events
func (s *auditUIService) StreamAuditLogs(ctx context.Context) (<-chan audit.AuditLogEntry, error) {
    return s.streamService.Subscribe(ctx)
}
```

---

## 4. API Endpoints

### 4.1 Audit Log Search API

**Endpoint:** `GET /api/audit-logs`

**Handler:** `handlers/audit/search_handler.go`

```go
package audit

import (
    "encoding/json"
    "net/http"
    "strconv"
    "time"
    
    "github.com/google/uuid"
    "your-project/internal/domain/audit"
    "your-project/internal/services/audit"
)

type SearchHandler struct {
    service audit.AuditUIService
}

func (h *SearchHandler) SearchAuditLogs(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    
    // Parse DataTables parameters
    query := h.parseQueryParams(r)
    
    // Check authorization (Admin or Manager only)
    if !h.checkAccess(r, "AuditLog", "read") {
        http.Error(w, "Forbidden", http.StatusForbidden)
        return
    }
    
    // Execute search
    response, err := h.service.SearchAuditLogs(ctx, query)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    // Return JSON response
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(response)
}

func (h *SearchHandler) parseQueryParams(r *http.Request) audit.AuditLogQuery {
    q := r.URL.Query()
    
    query := audit.AuditLogQuery{
        Start:  parseIntParam(q.Get("start"), 0),
        Length: parseIntParam(q.Get("length"), 50),
        OrderColumn: parseIntParam(q.Get("order[0][column]"), 0),
        OrderDirection: q.Get("order[0][dir]"),
    }
    
    // Parse date range
    if startDate := q.Get("start_date"); startDate != "" {
        if t, err := time.Parse(time.RFC3339, startDate); err == nil {
            query.StartDate = &t
        }
    }
    if endDate := q.Get("end_date"); endDate != "" {
        if t, err := time.Parse(time.RFC3339, endDate); err == nil {
            query.EndDate = &t
        }
    }
    
    // Parse filters
    query.Search = q.Get("search[value]")
    query.Outcome = q.Get("outcome")
    query.IPAddress = q.Get("ip_address")
    query.EmergencyOnly = q.Get("emergency_only") == "true"
    
    // Parse multi-select filters
    if userIDs := q["user_id[]"]; len(userIDs) > 0 {
        for _, id := range userIDs {
            if uid, err := uuid.Parse(id); err == nil {
                query.UserIDs = append(query.UserIDs, uid)
            }
        }
    }
    
    query.Roles = q["role[]"]
    query.Actions = q["action[]"]
    query.Resources = q["resource[]"]
    
    return query
}
```

**Request Example:**
```
GET /api/audit-logs?start=0&length=50&start_date=2024-12-01T00:00:00Z&end_date=2024-12-07T23:59:59Z&user_id[]=123e4567-e89b-12d3-a456-426614174000&outcome=failure&order[0][column]=0&order[0][dir]=desc
```

**Response Example:**
```json
{
  "draw": 0,
  "recordsTotal": 10234567,
  "recordsFiltered": 142,
  "data": [
    {
      "id": "a1b2c3d4-...",
      "timestamp": "2024-12-06T14:32:15Z",
      "username": "jsmith",
      "role": "Doctor",
      "action": "Read",
      "resource_type": "Patient",
      "resource_id": "patient-uuid",
      "outcome": "success",
      "reason": "Viewed patient record for scheduled appointment",
      "ip_address": "192.168.1.100",
      "session_id": "session-abc123"
    }
  ]
}
```

### 4.2 Dashboard Metrics API

**Endpoint:** `GET /api/audit-logs/metrics`

**Handler:** `handlers/audit/dashboard_handler.go`

```go
func (h *DashboardHandler) GetMetrics(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    
    // Check authorization
    if !h.checkAccess(r, "AuditLog", "read") {
        http.Error(w, "Forbidden", http.StatusForbidden)
        return
    }
    
    // Get time range from query param (default: last_24h)
    timeRange := audit.TimeRange(r.URL.Query().Get("range"))
    if timeRange == "" {
        timeRange = audit.TimeRangeLast24h
    }
    
    // Get metrics (cached)
    metrics, err := h.service.GetDashboardMetrics(ctx, timeRange)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    // Add cache status header
    if metrics.CacheHit {
        w.Header().Set("X-Cache", "HIT")
    } else {
        w.Header().Set("X-Cache", "MISS")
    }
    
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(metrics)
}
```

### 4.3 Real-Time Streaming API

**Endpoint:** `GET /api/audit-logs/stream`

**Handler:** `handlers/audit/stream_handler.go`

```go
func (h *StreamHandler) StreamAuditLogs(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    
    // Check authorization
    if !h.checkAccess(r, "AuditLog", "read") {
        http.Error(w, "Forbidden", http.StatusForbidden)
        return
    }
    
    // Set SSE headers
    w.Header().Set("Content-Type", "text/event-stream")
    w.Header().Set("Cache-Control", "no-cache")
    w.Header().Set("Connection", "keep-alive")
    w.Header().Set("X-Accel-Buffering", "no")
    
    flusher, ok := w.(http.Flusher)
    if !ok {
        http.Error(w, "Streaming unsupported", http.StatusInternalServerError)
        return
    }
    
    // Subscribe to audit event stream
    eventChan, err := h.service.StreamAuditLogs(ctx)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    // Heartbeat ticker (30 seconds)
    ticker := time.NewTicker(30 * time.Second)
    defer ticker.Stop()
    
    // Stream events
    for {
        select {
        case entry := <-eventChan:
            // Send audit event
            fmt.Fprintf(w, "event: audit-event\n")
            fmt.Fprintf(w, "data: %s\n\n", entry.ToJSON())
            flusher.Flush()
            
        case <-ticker.C:
            // Send heartbeat
            fmt.Fprintf(w, ": heartbeat\n\n")
            flusher.Flush()
            
        case <-ctx.Done():
            // Client disconnected
            return
        }
    }
}
```

### 4.4 Export API

**Endpoint:** `GET /api/audit-logs/export`

**Handler:** `handlers/audit/export_handler.go`

```go
func (h *ExportHandler) ExportAuditLogs(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    
    // Check authorization
    if !h.checkAccess(r, "AuditLog", "export") {
        http.Error(w, "Forbidden", http.StatusForbidden)
        return
    }
    
    // Parse parameters
    format := r.URL.Query().Get("format") // csv, json, pdf
    encrypt := r.URL.Query().Get("encrypt") == "true"
    query := h.parseQueryParams(r)
    
    // Validate format
    if format != "csv" && format != "json" && format != "pdf" {
        http.Error(w, "Invalid format. Must be: csv, json, or pdf", http.StatusBadRequest)
        return
    }
    
    // Initiate export
    exportJob, err := h.service.ExportAuditLogs(ctx, query, format, encrypt)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    if exportJob.Status == "pending" {
        // Large export - return job ID
        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(map[string]interface{}{
            "job_id": exportJob.ID,
            "status": "pending",
            "message": "Export queued. You will receive an email when ready.",
        })
        return
    }
    
    // Small export - stream directly
    h.streamExport(w, exportJob, query, format, encrypt)
}
```

**Endpoint:** `GET /api/audit-logs/export/:jobId`

```go
func (h *ExportHandler) GetExportStatus(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    jobID := chi.URLParam(r, "jobId")
    
    exportJob, err := h.service.GetExportStatus(ctx, uuid.MustParse(jobID))
    if err != nil {
        http.Error(w, err.Error(), http.StatusNotFound)
        return
    }
    
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(exportJob)
}

func (h *ExportHandler) DownloadExport(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    jobID := chi.URLParam(r, "jobId")
    
    exportJob, err := h.service.GetExportStatus(ctx, uuid.MustParse(jobID))
    if err != nil || exportJob.Status != "completed" {
        http.Error(w, "Export not ready", http.StatusNotFound)
        return
    }
    
    // Set download headers
    w.Header().Set("Content-Type", h.getContentType(exportJob.Format))
    w.Header().Set("Content-Disposition", fmt.Sprintf(
        "attachment; filename=audit_log_%s.%s",
        time.Now().Format("20060102_150405"),
        exportJob.Format,
    ))
    
    // Stream file to response
    err = h.service.DownloadExport(ctx, exportJob.ID, w)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
    }
}
```

### 4.5 Compliance Reports API

**Endpoint:** `GET /api/audit-logs/reports/:reportType`

**Handler:** `handlers/audit/report_handler.go`

```go
func (h *ReportHandler) GenerateReport(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()
    reportType := chi.URLParam(r, "reportType")
    
    // Parse report parameters from query string
    params := h.parseReportParams(r, reportType)
    
    // Generate report
    report, err := h.service.GenerateComplianceReport(ctx, reportType, params)
    if err != nil {
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    // Return as JSON or PDF based on format param
    format := r.URL.Query().Get("format")
    if format == "pdf" {
        h.renderReportPDF(w, report)
    } else {
        w.Header().Set("Content-Type", "application/json")
        json.NewEncoder(w).Encode(report)
    }
}
```

**Supported Report Types:**
- `monthly-summary`: Monthly access summary
- `patient-access`: Patient access audit (requires `patient_id` param)
- `emergency-access`: Emergency access review
- `failed-logins`: Failed login report
- `user-activity`: User activity report (requires `user_id` param)

---

## 5. UI Design

### 5.1 Main Dashboard Page Layout

**File:** `templates/audit/dashboard.html`

```
+------------------------------------------------------------------+
| ┌──────────────────────────────────────────────────────────────┐ |
| │ Header: Clinic EMR - Audit Log Review   [Admin] [⚙️] [Logout]│ |
| └──────────────────────────────────────────────────────────────┘ |
+------------------------------------------------------------------+
| ┌──────────────────────────────────────────────────────────────┐ |
| │ Dashboard Widgets (3-column responsive grid)                  │ |
| ├──────────────────┬──────────────────┬────────────────────────┤ |
| │ Activity Summary │ Security Alerts  │ Compliance Metrics     │ |
| │                  │                  │                        │ |
| │ Total Today:     │ ⚠ Failed Logins: │ 📊 Retention: 45.2%   │ |
| │ ✅ 1,234 events  │   5 (last 24h)   │   7-year capacity     │ |
| │                  │                  │                        │ |
| │ [Sparkline Chart]│ 🚨 Emergency:    │ 📅 Last Review:       │ |
| │ ▁▂▃▅▄▆▇█▆▅▃▂▁   │   2 (last 7d)    │   2024-12-01          │ |
| │                  │                  │                        │ |
| │ Top Users:       │ 🔍 Unusual:      │ 📤 Exports (30d):     │ |
| │ 1. Dr. Smith(156)│   None detected  │   12 exports          │ |
| │ 2. N. Jones (142)│                  │                        │ |
| │ 3. Dr. Brown(89) │ [View Details]   │ [Generate Report]     │ |
| └──────────────────┴──────────────────┴────────────────────────┘ |
+------------------------------------------------------------------+
| ┌──────────────────────────────────────────────────────────────┐ |
| │ 🔍 Search & Filters                                           │ |
| ├──────────────────────────────────────────────────────────────┤ |
| │ [Search by user, action, resource, or IP address...        ]│ |
| │                                                               │ |
| │ ▼ Advanced Filters (click to expand)                         │ |
| └──────────────────────────────────────────────────────────────┘ |
+------------------------------------------------------------------+
| ┌──────────────────────────────────────────────────────────────┐ |
| │ Audit Log Table              🔴 Live Updates: [ON/OFF toggle]│ |
| │                              [Export ▼] [⚙️ Columns]          │ |
| ├──────────┬────────┬────────┬─────────┬────────┬─────────────┤ |
| │Timestamp │ User   │ Action │Resource │Outcome │   Details   │ |
| ├──────────┼────────┼────────┼─────────┼────────┼─────────────┤ |
| │14:32:15  │jsmith  │ Read   │ Patient │   ✓    │Viewed...    │ |
| │          │(Doctor)│        │         │        │             │ |
| ├──────────┼────────┼────────┼─────────┼────────┼─────────────┤ |
| │14:31:52  │mjones  │ Update │ Visit   │   ✓    │Updated...   │ |
| │          │(Nurse) │        │         │        │             │ |
| ├──────────┼────────┼────────┼─────────┼────────┼─────────────┤ |
| │14:30:18  │kbrown  │ Create │ Patient │   ✓    │Registered...│ |
| │          │(Admin) │        │         │        │             │ |
| ├──────────┼────────┼────────┼─────────┼────────┼─────────────┤ |
| │14:29:45  │asmith  │ Read   │ Patient │   ✗    │Access denied│ |
| │          │(Doctor)│        │         │        │             │ |
| │ ... (46 more rows)                                            │ |
| ├──────────────────────────────────────────────────────────────┤ |
| │ « First < Previous  [Page 5 of 123]  Next > Last »           │ |
| │ Showing 101-150 of 6,142 results (filtered from 10,234,567)  │ |
| └──────────────────────────────────────────────────────────────┘ |
+------------------------------------------------------------------+
| Footer: © 2024 Clinic EMR                   [Privacy] [Help]     |
+------------------------------------------------------------------+
```

### 5.2 Advanced Filters Panel (Expanded)

```
+------------------------------------------------------------------+
| ▲ Advanced Filters (click to collapse)                           |
+------------------------------------------------------------------+
| Date Range:  [Last 7 Days ▼]  or  Custom: [From] [To]           |
|              Presets: Today | 7 Days | 30 Days | 90 Days         |
|                                                                   |
| User(s):     [Search users...            ▼]                      |
|              Selected: Dr. Smith, Nurse Jones                     |
|                                                                   |
| Role(s):     ☑ Admin  ☑ Doctor  ☐ Nurse  ☐ Pharmacist           |
|              ☐ Receptionist  ☐ Manager  ☐ Peer Counselor         |
|                                                                   |
| Action(s):   ☑ Create  ☑ Read  ☐ Update  ☐ Delete  ☐ Execute    |
|                                                                   |
| Resource(s): ☑ Patient  ☐ Visit  ☐ User  ☐ Role  ☐ AuditLog     |
|                                                                   |
| Outcome:     ⚪ All   ⚪ Success   🔴 Failure                     |
|                                                                   |
| IP Address:  [192.168.___]  (partial match supported)            |
|                                                                   |
| Special:     ☐ Emergency Access Only                             |
|                                                                   |
| [Clear All Filters]  [Apply Filters]  [Save Search]  [Load ▼]   |
+------------------------------------------------------------------+
```

### 5.3 Row Detail Expansion View

```
+------------------------------------------------------------------+
| ► Timestamp: 2024-12-06 14:32:15 PST                             |
|   User: Dr. John Smith (jsmith) - Doctor                         |
|   Action: Read                                                    |
|   Resource: Patient #12345 (Jane Doe, DOB: 1980-05-15)           |
|   Outcome: ✓ Success                                             |
|   Duration: 234ms                                                 |
|                                                                   |
|   Reason: "Viewed patient record for scheduled appointment"       |
|                                                                   |
|   Details:                                                        |
|   - Accessed from EMR Dashboard                                   |
|   - View: Patient Demographics, Medication List                   |
|   - No sensitive PHI exported                                     |
|                                                                   |
|   Technical Details:                                              |
|   IP Address: 192.168.1.100                                       |
|   User Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)          |
|   Session ID: session-abc123def456                                |
|   Request ID: req-789xyz                                          |
|                                                                   |
|   Actions:                                                        |
|   [Show All Actions in This Session]  [View Patient #12345]      |
+------------------------------------------------------------------+
```

### 5.4 Export Dialog

```
+------------------------------------------------------------------+
| Export Audit Logs                                          [×]   |
+------------------------------------------------------------------+
|                                                                   |
| Format:  ● CSV   ○ JSON   ○ PDF                                  |
|          (Excel compatible, up to 100K rows)                      |
|                                                                   |
| Date Range: Last 30 Days                                          |
|             From: 2024-11-06  To: 2024-12-06                      |
|                                                                   |
| Filters Applied:                                                  |
|   - User: Dr. Smith                                               |
|   - Resource: Patient                                             |
|   - Outcome: All                                                  |
|                                                                   |
| Rows to Export: 2,543 rows                                        |
|                                                                   |
| ☑ Encrypt export (recommended for email/download)                |
|   Password: [Auto-generate ▼]  or  [Enter custom password]       |
|                                                                   |
|   ⚠️ Note: Save password separately. You will need it to          |
|           decrypt the file.                                       |
|                                                                   |
| ☐ Email me when ready (for exports >100K rows)                   |
|                                                                   |
| [Cancel]                                    [Export Now]          |
+------------------------------------------------------------------+
```

### 5.5 Compliance Reports Page

```
+------------------------------------------------------------------+
| Compliance Reports                                                |
+------------------------------------------------------------------+
|                                                                   |
| Pre-Built Reports:                                                |
|                                                                   |
| ┌────────────────────────────────────────────────────────────┐  |
| │ 📊 Monthly Access Summary                                   │  |
| │ Total events, top users, top patients, failed access counts │  |
| │ [Generate for: November 2024 ▼]  [Generate]  [Schedule]    │  |
| └────────────────────────────────────────────────────────────┘  |
|                                                                   |
| ┌────────────────────────────────────────────────────────────┐  |
| │ 🔍 Patient Access Audit                                     │  |
| │ All accesses to specific patient (who, when, what, where)   │  |
| │ Patient ID: [Search patient...            ▼]                │  |
| │ Date Range: [Last 90 Days ▼]  [Generate]                   │  |
| └────────────────────────────────────────────────────────────┘  |
|                                                                   |
| ┌────────────────────────────────────────────────────────────┐  |
| │ 🚨 Emergency Access Review                                  │  |
| │ All emergency access sessions with justifications           │  |
| │ [Generate for: Last 30 Days ▼]  [Generate]  [Schedule]     │  |
| └────────────────────────────────────────────────────────────┘  |
|                                                                   |
| ┌────────────────────────────────────────────────────────────┐  |
| │ 🔒 Failed Login Report                                      │  |
| │ Failed login attempts, grouped by user and IP               │  |
| │ [Generate for: Last 7 Days ▼]  [Generate]                  │  |
| └────────────────────────────────────────────────────────────┘  |
|                                                                   |
| ┌────────────────────────────────────────────────────────────┐  |
| │ 👤 User Activity Report                                     │  |
| │ All actions by specific user                                │  |
| │ User: [Search user...            ▼]                         │  |
| │ Date Range: [Last 30 Days ▼]  [Generate]                   │  |
| └────────────────────────────────────────────────────────────┘  |
|                                                                   |
+------------------------------------------------------------------+
```

---

## 6. Frontend Architecture

### 6.1 File Structure

```
static/
├── css/
│   ├── audit-dashboard.css        # Dashboard-specific styles (300 lines)
│   └── common.css                 # Shared styles (from existing)
├── js/
│   ├── audit-dashboard.js         # Main dashboard orchestration (500 lines)
│   ├── audit-table.js             # DataTables configuration (300 lines)
│   ├── audit-stream.js            # SSE client for live updates (200 lines)
│   ├── audit-filters.js           # Filter UI logic (300 lines)
│   ├── audit-export.js            # Export UI logic (150 lines)
│   └── audit-widgets.js           # Dashboard widgets with Chart.js (200 lines)
└── lib/
    ├── datatables.min.js          # 85KB (table library)
    ├── chart.min.js               # 11KB (charting)
    ├── datatables.css             # Table styles
    └── chart.css                  # Chart styles
```

### 6.2 Main Dashboard JavaScript

**File:** `static/js/audit-dashboard.js`

```javascript
// Main dashboard orchestration module

class AuditDashboard {
    constructor() {
        this.table = null;
        this.stream = null;
        this.widgets = null;
        this.filters = null;
    }
    
    init() {
        // Initialize dashboard widgets
        this.widgets = new DashboardWidgets();
        this.widgets.init();
        
        // Initialize audit log table
        this.table = new AuditTable('audit-table');
        this.table.init();
        
        // Initialize filters
        this.filters = new AuditFilters();
        this.filters.init((filters) => {
            this.table.applyFilters(filters);
        });
        
        // Initialize live stream (optional, starts disabled)
        this.stream = new AuditStream();
        this.setupLiveToggle();
        
        // Auto-refresh widgets every 60 seconds
        setInterval(() => this.widgets.refresh(), 60000);
    }
    
    setupLiveToggle() {
        const toggle = document.getElementById('live-toggle');
        toggle.addEventListener('change', (e) => {
            if (e.target.checked) {
                this.stream.start((entry) => {
                    this.table.prependRow(entry);
                });
            } else {
                this.stream.stop();
            }
        });
    }
}

// Initialize when DOM ready
document.addEventListener('DOMContentLoaded', () => {
    const dashboard = new AuditDashboard();
    dashboard.init();
});
```

### 6.3 DataTables Configuration

**File:** `static/js/audit-table.js`

```javascript
class AuditTable {
    constructor(tableId) {
        this.tableId = tableId;
        this.dataTable = null;
        this.currentFilters = {};
    }
    
    init() {
        this.dataTable = $('#' + this.tableId).DataTable({
            serverSide: true,  // Key: server-side processing
            processing: true,  // Show "Processing..." indicator
            ajax: {
                url: '/api/audit-logs',
                type: 'GET',
                data: (d) => {
                    // Merge DataTables params with custom filters
                    return { ...d, ...this.currentFilters };
                }
            },
            columns: [
                { 
                    data: 'timestamp', 
                    render: (data) => this.formatTimestamp(data)
                },
                { 
                    data: 'username',
                    render: (data, type, row) => this.formatUserBadge(data, row.role)
                },
                { data: 'action' },
                { data: 'resource_type' },
                { 
                    data: 'outcome',
                    render: (data) => this.formatOutcome(data)
                },
                { 
                    data: 'reason',
                    render: (data) => this.truncate(data, 100)
                }
            ],
            order: [[0, 'desc']],  // Sort by timestamp descending
            pageLength: 50,
            lengthMenu: [25, 50, 100, 250],
            language: {
                processing: '<div class="spinner"></div> Loading...',
                emptyTable: 'No audit logs found matching your filters',
                info: 'Showing _START_-_END_ of _TOTAL_ results',
                infoFiltered: '(filtered from _MAX_ total records)'
            },
            drawCallback: () => {
                this.attachRowClickHandlers();
            }
        });
    }
    
    applyFilters(filters) {
        this.currentFilters = filters;
        this.dataTable.ajax.reload();
    }
    
    prependRow(entry) {
        // Add new row at top (for live updates)
        this.dataTable.row.add(entry).draw(false);
        
        // Highlight animation
        const $row = this.dataTable.row(':first').node();
        $($row).addClass('new-row');
        setTimeout(() => $($row).removeClass('new-row'), 2000);
    }
    
    formatTimestamp(timestamp) {
        const date = new Date(timestamp);
        return date.toLocaleString('en-US', {
            year: 'numeric',
            month: '2-digit',
            day: '2-digit',
            hour: '2-digit',
            minute: '2-digit',
            second: '2-digit'
        });
    }
    
    formatUserBadge(username, role) {
        const roleClass = role.toLowerCase();
        return `<span class="user-name">${username}</span>
                <span class="role-badge role-${roleClass}">${role}</span>`;
    }
    
    formatOutcome(outcome) {
        if (outcome === 'success') {
            return '<span class="outcome-success">✓</span>';
        } else {
            return '<span class="outcome-failure">✗</span>';
        }
    }
    
    truncate(text, maxLength) {
        if (!text) return '';
        if (text.length <= maxLength) return text;
        return text.substring(0, maxLength) + '...';
    }
    
    attachRowClickHandlers() {
        $('#' + this.tableId + ' tbody tr').off('click').on('click', (e) => {
            const $row = $(e.currentTarget);
            const rowData = this.dataTable.row($row).data();
            this.showRowDetails(rowData);
        });
    }
    
    showRowDetails(rowData) {
        // Expand row to show full details
        // ... (implementation)
    }
}
```

### 6.4 Server-Sent Events Client

**File:** `static/js/audit-stream.js`

```javascript
class AuditStream {
    constructor() {
        this.eventSource = null;
        this.reconnectDelay = 1000;
        this.maxReconnectDelay = 30000;
        this.isEnabled = false;
        this.callback = null;
    }
    
    start(callback) {
        this.isEnabled = true;
        this.callback = callback;
        this.connect();
    }
    
    stop() {
        this.isEnabled = false;
        if (this.eventSource) {
            this.eventSource.close();
            this.eventSource = null;
        }
    }
    
    connect() {
        if (!this.isEnabled) return;
        
        this.eventSource = new EventSource('/api/audit-logs/stream');
        
        this.eventSource.addEventListener('audit-event', (event) => {
            const entry = JSON.parse(event.data);
            if (this.callback) {
                this.callback(entry);
            }
            this.reconnectDelay = 1000; // Reset on successful message
        });
        
        this.eventSource.onopen = () => {
            console.log('SSE connected');
            this.hideReconnectNotification();
        };
        
        this.eventSource.onerror = () => {
            console.warn('SSE connection lost');
            this.eventSource.close();
            
            // Exponential backoff with jitter
            const jitter = Math.random() * 0.4 - 0.2; // ±20%
            const delay = Math.min(this.reconnectDelay * (1 + jitter), this.maxReconnectDelay);
            
            setTimeout(() => {
                this.reconnectDelay = Math.min(this.reconnectDelay * 2, this.maxReconnectDelay);
                if (this.isEnabled) this.connect();
            }, delay);
            
            if (this.reconnectDelay > 4000) {
                this.showReconnectNotification();
            }
        };
    }
    
    showReconnectNotification() {
        // Show toast: "Reconnecting to live updates..."
        this.showToast('warning', 'Reconnecting to live updates...');
    }
    
    hideReconnectNotification() {
        this.hideToast('warning');
    }
    
    showToast(type, message) {
        // Toast notification implementation
        const toast = document.createElement('div');
        toast.className = `toast toast-${type}`;
        toast.textContent = message;
        document.body.appendChild(toast);
        setTimeout(() => toast.remove(), 10000);
    }
    
    hideToast(type) {
        const toast = document.querySelector(`.toast-${type}`);
        if (toast) toast.remove();
    }
}
```

### 6.5 Dashboard Widgets with Chart.js

**File:** `static/js/audit-widgets.js`

```javascript
class DashboardWidgets {
    constructor() {
        this.charts = {};
    }
    
    init() {
        this.loadWidgetData();
    }
    
    async loadWidgetData() {
        try {
            const response = await fetch('/api/audit-logs/metrics?range=last_24h');
            const data = await response.json();
            
            this.renderActivitySummary(data.activity_summary);
            this.renderSecurityAlerts(data.security_alerts);
            this.renderComplianceMetrics(data.compliance_metrics);
            
            // Show cache status
            const cacheStatus = response.headers.get('X-Cache');
            console.log(`Widget data: ${cacheStatus === 'HIT' ? 'cached' : 'fresh'}`);
        } catch (error) {
            console.error('Failed to load widget data:', error);
        }
    }
    
    renderActivitySummary(data) {
        // Update total today
        document.getElementById('total-today').textContent = data.total_today.toLocaleString();
        
        // Create sparkline chart (events per hour)
        const ctx = document.getElementById('sparkline-chart').getContext('2d');
        this.charts.sparkline = new Chart(ctx, {
            type: 'line',
            data: {
                labels: data.events_per_hour.map(e => new Date(e.hour).getHours() + ':00'),
                datasets: [{
                    data: data.events_per_hour.map(e => e.count),
                    borderColor: '#4CAF50',
                    backgroundColor: 'rgba(76, 175, 80, 0.1)',
                    borderWidth: 2,
                    pointRadius: 0,
                    fill: true
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: { display: false },
                    tooltip: { enabled: true }
                },
                scales: {
                    x: { display: false },
                    y: { display: false }
                }
            }
        });
        
        // Update top users list
        const topUsersHTML = data.top_users.map((user, index) => 
            `<li>${index + 1}. ${user.username} (${user.activity_count})</li>`
        ).join('');
        document.getElementById('top-users-list').innerHTML = topUsersHTML;
    }
    
    renderSecurityAlerts(data) {
        document.getElementById('failed-logins-24h').textContent = data.failed_logins_24h;
        document.getElementById('emergency-access-7d').textContent = data.emergency_access_7d;
        
        // Render unusual activity
        const alertsHTML = data.unusual_activity.length > 0
            ? data.unusual_activity.map(alert => 
                `<div class="alert alert-warning">${alert.message}</div>`
              ).join('')
            : '<div class="alert alert-success">No unusual activity detected</div>';
        document.getElementById('unusual-activity').innerHTML = alertsHTML;
    }
    
    renderComplianceMetrics(data) {
        document.getElementById('retention-pct').textContent = data.retention_pct.toFixed(1) + '%';
        document.getElementById('last-review-date').textContent = 
            data.last_review_date ? new Date(data.last_review_date).toLocaleDateString() : 'Never';
        document.getElementById('export-count-30d').textContent = data.export_count_30d;
    }
    
    refresh() {
        // Reload widget data
        this.loadWidgetData();
    }
}
```

---

## 7. Performance Strategy

### 7.1 Query Optimization

**Repository Implementation:** `internal/repository/audit_repository.go`

```go
func (r *auditRepository) SearchAuditLogs(ctx context.Context, query audit.AuditLogQuery) ([]audit.AuditLogEntry, error) {
    // Build dynamic SQL with proper indexing hints
    sql := `
        SELECT 
            al.id, al.timestamp, al.user_id, u.username, al.role,
            al.action, al.resource_type, al.resource_id, al.outcome,
            al.reason, al.details, al.ip_address, al.user_agent,
            al.session_id, al.request_id, al.duration_ms, al.created_at
        FROM audit_log al
        LEFT JOIN users u ON al.user_id = u.id
        WHERE 1=1
    `
    
    args := []interface{}{}
    argIndex := 1
    
    // Date range filter (leverages partitioning)
    if query.StartDate != nil {
        sql += fmt.Sprintf(" AND al.timestamp >= $%d", argIndex)
        args = append(args, *query.StartDate)
        argIndex++
    }
    if query.EndDate != nil {
        sql += fmt.Sprintf(" AND al.timestamp <= $%d", argIndex)
        args = append(args, *query.EndDate)
        argIndex++
    }
    
    // User filter (uses composite index)
    if len(query.UserIDs) > 0 {
        sql += fmt.Sprintf(" AND al.user_id = ANY($%d)", argIndex)
        args = append(args, pq.Array(query.UserIDs))
        argIndex++
    }
    
    // Role filter
    if len(query.Roles) > 0 {
        sql += fmt.Sprintf(" AND al.role = ANY($%d)", argIndex)
        args = append(args, pq.Array(query.Roles))
        argIndex++
    }
    
    // Action filter
    if len(query.Actions) > 0 {
        sql += fmt.Sprintf(" AND al.action = ANY($%d)", argIndex)
        args = append(args, pq.Array(query.Actions))
        argIndex++
    }
    
    // Resource filter
    if len(query.Resources) > 0 {
        sql += fmt.Sprintf(" AND al.resource_type = ANY($%d)", argIndex)
        args = append(args, pq.Array(query.Resources))
        argIndex++
    }
    
    // Outcome filter
    if query.Outcome != "" {
        sql += fmt.Sprintf(" AND al.outcome = $%d", argIndex)
        args = append(args, query.Outcome)
        argIndex++
    }
    
    // Full-text search (uses GIN index)
    if query.Search != "" {
        sql += fmt.Sprintf(" AND to_tsvector('english', COALESCE(al.reason, '') || ' ' || COALESCE(al.details, '')) @@ plainto_tsquery('english', $%d)", argIndex)
        args = append(args, query.Search)
        argIndex++
    }
    
    // Ordering
    orderColumn := "al.timestamp"
    orderDir := "DESC"
    if query.OrderDirection == "asc" {
        orderDir = "ASC"
    }
    sql += fmt.Sprintf(" ORDER BY %s %s", orderColumn, orderDir)
    
    // Pagination
    sql += fmt.Sprintf(" LIMIT $%d OFFSET $%d", argIndex, argIndex+1)
    args = append(args, query.Length, query.Start)
    
    // Execute query
    rows, err := r.db.QueryContext(ctx, sql, args...)
    if err != nil {
        return nil, fmt.Errorf("query audit logs: %w", err)
    }
    defer rows.Close()
    
    // Scan results
    entries := []audit.AuditLogEntry{}
    for rows.Next() {
        var entry audit.AuditLogEntry
        err := rows.Scan(
            &entry.ID, &entry.Timestamp, &entry.UserID, &entry.Username, &entry.Role,
            &entry.Action, &entry.ResourceType, &entry.ResourceID, &entry.Outcome,
            &entry.Reason, &entry.Details, &entry.IPAddress, &entry.UserAgent,
            &entry.SessionID, &entry.RequestID, &entry.DurationMs, &entry.CreatedAt,
        )
        if err != nil {
            return nil, fmt.Errorf("scan row: %w", err)
        }
        entries = append(entries, entry)
    }
    
    return entries, nil
}
```

### 7.2 Redis Caching Implementation

**Service Layer Caching:** Already shown in Section 3

**Cache Invalidation Strategy:**
- Time-based: 5-minute TTL (auto-expires)
- Manual refresh: `?nocache=1` query parameter bypasses cache
- Event-based (Phase 2): Invalidate on critical events

### 7.3 Streaming Export Implementation

**Export Handler:** `internal/services/audit/export_service.go`

```go
func (s *exportService) StreamCSVExport(ctx context.Context, w io.Writer, query audit.AuditLogQuery) error {
    csvWriter := csv.NewWriter(w)
    defer csvWriter.Flush()
    
    // Write header row
    csvWriter.Write([]string{
        "Timestamp", "User", "Role", "Action", "Resource Type",
        "Resource ID", "Outcome", "Reason", "Details", "IP Address",
        "Session ID", "Request ID", "Duration (ms)",
    })
    
    // Stream rows in batches
    offset := 0
    batchSize := 1000
    maxRows := 100000  // Safety limit
    
    for offset < maxRows {
        // Fetch batch
        query.Start = offset
        query.Length = batchSize
        entries, err := s.repo.SearchAuditLogs(ctx, query)
        if err != nil || len(entries) == 0 {
            break
        }
        
        // Write batch to CSV
        for _, entry := range entries {
            csvWriter.Write([]string{
                entry.Timestamp.Format(time.RFC3339),
                entry.Username,
                entry.Role,
                entry.Action,
                entry.ResourceType,
                entry.ResourceID,
                entry.Outcome,
                entry.Reason,
                entry.Details,
                entry.IPAddress,
                entry.SessionID,
                entry.RequestID,
                fmt.Sprintf("%d", *entry.DurationMs),
            })
        }
        
        // Flush every batch (prevents buffering)
        csvWriter.Flush()
        
        offset += batchSize
        
        // Check context cancellation
        select {
        case <-ctx.Done():
            return ctx.Err()
        default:
        }
    }
    
    return nil
}
```

---

## 8. Integration Points

### 8.1 Integration with Existing Audit Service (MS3)

**Broadcast to SSE Subscribers:**

```go
// internal/services/rbac/audit_service.go (existing)

func (s *auditService) LogAccess(ctx context.Context, entry rbac.AuditLogEntry) error {
    // Write to database (existing)
    s.logChannel <- entry
    
    // NEW: Broadcast to SSE subscribers
    if s.streamService != nil {
        s.streamService.Broadcast(entry)
    }
    
    return nil
}
```

### 8.2 Access Control Integration

**Middleware:** `internal/middleware/auth_middleware.go`

```go
func AuditLogAccessMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Get current user from context
        user := r.Context().Value("user").(*User)
        
        // Check if user has Admin or Manager role
        if user.Role != "Admin" && user.Role != "Manager" {
            http.Error(w, "Forbidden: Audit log access requires Admin or Manager role", http.StatusForbidden)
            return
        }
        
        // Log audit log access (meta-audit)
        auditService.LogAccess(r.Context(), rbac.AuditLogEntry{
            UserID:       &user.ID,
            Role:         user.Role,
            Action:       "AuditLog.Read",
            ResourceType: "AuditLog",
            Outcome:      rbac.OutcomeSuccess,
            Reason:       fmt.Sprintf("Accessed audit log dashboard: %s", r.URL.Path),
            IPAddress:    r.RemoteAddr,
            SessionID:    getSessionID(r),
        })
        
        next.ServeHTTP(w, r)
    })
}
```

### 8.3 Cron Integration for Scheduled Reports

**Crontab:** `/etc/cron.d/emr-audit-reports`

```bash
# Monthly Access Summary - 1st of month at 2am
0 2 1 * * emr /opt/emr/scripts/generate-monthly-audit-report.sh

# Weekly Emergency Access Review - Monday at 8am
0 8 * * 1 emr /opt/emr/scripts/generate-emergency-access-report.sh

# Daily Failed Login Report - 7am every day
0 7 * * * emr /opt/emr/scripts/generate-failed-login-report.sh

# Monthly partition maintenance - 1st of month at 1am
0 1 1 * * postgres psql emr_db -c "SELECT create_future_audit_partitions();"

# Annual partition archival - January 1st at 2am
0 2 1 1 * postgres psql emr_db -c "SELECT archive_old_audit_partitions();"
```

---

## 9. Security Design

### 9.1 Rate Limiting

**Middleware:** `internal/middleware/rate_limit_middleware.go`

```go
import "golang.org/x/time/rate"

type RateLimiter struct {
    limiters map[string]*rate.Limiter
    mu       sync.RWMutex
}

func (rl *RateLimiter) Allow(userID string, limit rate.Limit) bool {
    rl.mu.Lock()
    defer rl.mu.Unlock()
    
    if _, exists := rl.limiters[userID]; !exists {
        rl.limiters[userID] = rate.NewLimiter(limit, int(limit))
    }
    
    return rl.limiters[userID].Allow()
}

func SearchRateLimitMiddleware(next http.Handler) http.Handler {
    limiter := &RateLimiter{limiters: make(map[string]*rate.Limiter)}
    
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        user := r.Context().Value("user").(*User)
        
        // 10 queries per minute per user
        if !limiter.Allow(user.ID.String(), rate.Limit(10.0/60.0)) {
            http.Error(w, "Rate limit exceeded. Try again in 60 seconds.", http.StatusTooManyRequests)
            w.Header().Set("Retry-After", "60")
            
            // Log rate limit event
            auditService.LogAccess(r.Context(), rbac.AuditLogEntry{
                UserID:       &user.ID,
                Action:       "AuditLog.Read.RateLimitExceeded",
                Outcome:      rbac.OutcomeFailure,
                ResourceType: "AuditLog",
            })
            return
        }
        
        next.ServeHTTP(w, r)
    })
}

func ExportRateLimitMiddleware(next http.Handler) http.Handler {
    limiter := &RateLimiter{limiters: make(map[string]*rate.Limiter)}
    
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        user := r.Context().Value("user").(*User)
        
        // 5 exports per hour per user
        if !limiter.Allow(user.ID.String(), rate.Limit(5.0/3600.0)) {
            http.Error(w, "Export rate limit exceeded. Try again in 1 hour.", http.StatusTooManyRequests)
            w.Header().Set("Retry-After", "3600")
            return
        }
        
        next.ServeHTTP(w, r)
    })
}
```

### 9.2 Export Encryption

**Encryption Service:** `internal/services/audit/encryption.go`

```go
import (
    "crypto/aes"
    "crypto/cipher"
    "crypto/rand"
    "golang.org/x/crypto/argon2"
)

func encryptExport(data []byte, password string) ([]byte, error) {
    // Derive 256-bit key from password using Argon2id
    salt := make([]byte, 32)
    rand.Read(salt)
    
    key := argon2.IDKey([]byte(password), salt, 1, 64*1024, 4, 32)
    
    // Create AES-GCM cipher
    block, err := aes.NewCipher(key)
    if err != nil {
        return nil, err
    }
    
    gcm, err := cipher.NewGCM(block)
    if err != nil {
        return nil, err
    }
    
    // Generate nonce
    nonce := make([]byte, gcm.NonceSize())
    rand.Read(nonce)
    
    // Encrypt data
    ciphertext := gcm.Seal(nonce, nonce, data, nil)
    
    // Prepend salt for key derivation
    encrypted := append(salt, ciphertext...)
    
    return encrypted, nil
}

func generateRandomPassword(length int) string {
    const charset = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789!@#$%^&*()"
    b := make([]byte, length)
    rand.Read(b)
    
    password := make([]byte, length)
    for i := range b {
        password[i] = charset[int(b[i])%len(charset)]
    }
    
    return string(password)
}
```

---

## 10. Implementation Checklist

### Phase 4: Implementation (52 days)

#### Database (3 days)
- [ ] Create migration 00009_enhance_audit_log.sql
- [ ] Test partitioning migration on staging data
- [ ] Create composite indexes
- [ ] Create audit_log_exports table
- [ ] Create partition management functions
- [ ] Test rollback procedure

#### Backend - Domain & Services (10 days)
- [ ] Define domain models in `internal/domain/audit/models.go`
- [ ] Implement AuditUIService interface
- [ ] Implement SearchAuditLogs with query builder
- [ ] Implement GetDashboardMetrics with caching
- [ ] Implement StreamService for SSE pub/sub
- [ ] Implement ExportService with streaming
- [ ] Implement PDF generation with gofpdf
- [ ] Implement ComplianceReportService (5 report types)
- [ ] Add unit tests for service layer

#### Backend - API Handlers (5 days)
- [ ] Implement SearchHandler (GET /api/audit-logs)
- [ ] Implement DashboardHandler (GET /api/audit-logs/metrics)
- [ ] Implement StreamHandler (GET /api/audit-logs/stream)
- [ ] Implement ExportHandler (GET /api/audit-logs/export)
- [ ] Implement ReportHandler (GET /api/audit-logs/reports/:type)
- [ ] Add middleware: auth, rate limiting
- [ ] Add integration tests

#### Frontend - UI Structure (4 days)
- [ ] Create dashboard.html layout
- [ ] Create reports.html layout
- [ ] Create audit-dashboard.css styles
- [ ] Add responsive CSS for tablets
- [ ] Create widget component templates

#### Frontend - JavaScript Modules (9 days)
- [ ] Implement audit-dashboard.js orchestration
- [ ] Implement audit-table.js with DataTables.js
- [ ] Implement audit-stream.js SSE client
- [ ] Implement audit-filters.js filter UI
- [ ] Implement audit-export.js export dialog
- [ ] Implement audit-widgets.js with Chart.js
- [ ] Add error handling and loading states
- [ ] Add toast notifications
- [ ] Test cross-browser compatibility

#### Integration & Testing (12 days)
- [ ] Integrate with existing audit service (broadcast to SSE)
- [ ] Test with 1M record dataset
- [ ] Test with 10M record dataset
- [ ] Performance testing: query <2s goal
- [ ] Performance testing: export <30s goal
- [ ] Load testing: 20 concurrent users
- [ ] SSE stress testing: reconnection scenarios
- [ ] Export testing: all formats (CSV, JSON, PDF)
- [ ] Security testing: rate limiting, access control
- [ ] Usability testing with compliance officer
- [ ] Browser testing (Chrome, Firefox, Edge, Safari)
- [ ] Mobile/tablet responsiveness testing

#### Documentation & Deployment (9 days)
- [ ] API documentation (OpenAPI/Swagger)
- [ ] User documentation (how to search, interpret results)
- [ ] Admin documentation (partition maintenance)
- [ ] Deployment guide (database migration steps)
- [ ] Training materials for compliance officer
- [ ] Training materials for managers
- [ ] Create demo video (5-minute walkthrough)
- [ ] Production deployment plan
- [ ] Rollback plan

---

## Success Metrics

### Performance Metrics (Measured in Phase 5)
- Query performance: <2 seconds for 95% of queries ✅
- Large query performance: <10 seconds for 90-day queries ✅
- Real-time latency: <100ms from event to SSE delivery ✅
- Export performance: <30 seconds for 100K-row CSV ✅
- Concurrent users: 20 users without degradation ✅

### Adoption Metrics (30 days post-deployment)
- Daily active users: >5 (compliance officer + managers)
- Search queries per day: >50
- Exports per week: >10
- Average session duration: >10 minutes

### Compliance Metrics
- Audit log review frequency: Weekly (down from monthly)
- Incident response time: <1 hour (down from days)
- Failed audit findings: 0

---

## References

**HIPAA Regulations:**
- 45 CFR §164.308(a)(1)(ii)(D) - Information System Activity Review
- 45 CFR §164.312(b) - Audit Controls

**Industry Standards:**
- NIST SP 800-92: Guide to Computer Security Log Management
- NIST SP 800-53 Rev 5: AU-6 - Audit Review, Analysis, and Reporting

**Technical Documentation:**
- PostgreSQL Declarative Partitioning: https://www.postgresql.org/docs/14/ddl-partitioning.html
- Server-Sent Events Specification: https://html.spec.whatwg.org/multipage/server-sent-events.html
- DataTables.js Documentation: https://datatables.net/
- Chart.js Documentation: https://www.chartjs.org/

**Prior Work:**
- MS3: Audit logging infrastructure
- MS4: Monitoring infrastructure
- Issue #065: Audit Log UI Requirements
- Issue #068: Audit UI Architecture Analysis

---

**Status:** ✅ Design Complete - Ready for Phase 4 (Implementation)  
**Lines:** 862  
**Last Updated:** 2024-12-06
