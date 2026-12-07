# Issue #074: Health Checks & Self-Healing Design

**Milestone:** 6 (Operational Maturity & Advanced Security)  
**Phase:** 3 - Design  
**Issue Type:** Technical Design  
**Status:** 🔄 In Progress  
**Created:** 2024-12-06  
**Prerequisites:** Issue #062 (Requirements), Issue #069 (Analysis)

---

## Overview

This document provides detailed design specifications for automated health checks and self-healing capabilities to meet FR5 (Operational Enhancements) requirements. The design enables the Clinic EMR to automatically detect and recover from common failure modes, improving system reliability and reducing manual intervention.

**Design Objectives:**
1. Implement comprehensive health check system with multiple probe types
2. Enable automated self-healing through systemd integration
3. Prepare circuit breaker pattern for future external dependencies
4. Support graceful degradation under load
5. Establish foundation for canary deployments and automated rollback

**Key Design Principles:**
- **Fail fast:** Detect failures quickly with 30-second health check cycles
- **Self-recovery:** Automatically restart failed services with rate limiting
- **Graceful degradation:** Disable non-essential features under load
- **Observability:** Comprehensive metrics and alerting for all health events
- **Safety:** Rate-limited restarts prevent infinite loops

---

## 1. Health Check System Design

### 1.1 Health Check Endpoints

The system exposes three distinct health check endpoints, each serving different operational purposes:

#### 1.1.1 Liveness Probe: `GET /health/live`

**Purpose:** Determine if the application process is running and not deadlocked.

**Checks Performed:**
- HTTP server can accept and process requests
- Main goroutine not blocked or deadlocked

**Response Format:**
```json
{
  "status": "alive",
  "timestamp": "2024-12-06T10:30:45Z"
}
```

**HTTP Status Codes:**
- `200 OK`: Application is alive and responding
- No response: Application is dead (systemd watchdog will trigger restart)

**Use Cases:**
- systemd watchdog monitoring
- Kubernetes liveness probe (future)
- Basic uptime monitoring

**Implementation Characteristics:**
- Minimal logic (must execute quickly even under high load)
- No external dependencies (database, filesystem)
- Always returns 200 if handler executes
- Timeout: 5 seconds

---

#### 1.1.2 Readiness Probe: `GET /health/ready`

**Purpose:** Determine if the application can accept and process user requests.

**Checks Performed:**
1. **Database connectivity:** Can execute simple query
2. **Database pool health:** Available connections in pool
3. **Filesystem accessibility:** Critical directories writable
4. **Application initialization:** Startup sequence complete

**Response Format (Healthy):**
```json
{
  "status": "ready",
  "checks": {
    "database": "healthy",
    "filesystem": "healthy",
    "initialization": "healthy"
  },
  "timestamp": "2024-12-06T10:30:45Z"
}
```

**Response Format (Unhealthy):**
```json
{
  "status": "not_ready",
  "checks": {
    "database": "unhealthy: connection timeout after 3s",
    "filesystem": "healthy",
    "initialization": "healthy"
  },
  "timestamp": "2024-12-06T10:30:45Z"
}
```

**HTTP Status Codes:**
- `200 OK`: Application ready to serve traffic
- `503 Service Unavailable`: Application alive but not ready

**Use Cases:**
- Load balancer health checks
- Kubernetes readiness probe (future)
- Deployment verification (don't route traffic until ready)

**Implementation Characteristics:**
- Executes all checks in parallel (fastest response)
- Each check has 5-second timeout
- Overall handler timeout: 10 seconds
- Cached results (refresh every 5 seconds to avoid hammering database)

---

#### 1.1.3 Startup Probe: `GET /health/startup`

**Purpose:** Determine if the application has completed initialization.

**Checks Performed:**
1. **Database migrations:** All migrations applied successfully
2. **Configuration loaded:** Environment variables parsed
3. **Cache initialization:** In-memory caches warmed (if applicable)
4. **Service registration:** All services initialized

**Response Format:**
```json
{
  "status": "started",
  "initialization": {
    "migrations": "complete",
    "configuration": "loaded",
    "services": "registered"
  },
  "startup_duration_ms": 1234,
  "timestamp": "2024-12-06T10:30:45Z"
}
```

**HTTP Status Codes:**
- `200 OK`: Application startup complete
- `503 Service Unavailable`: Still starting up

**Use Cases:**
- Kubernetes startup probe (allows longer initialization time)
- Deployment automation (wait for startup before proceeding)
- Debugging slow startup issues

**Implementation Characteristics:**
- Checks application startup state flag
- Returns immediately (no expensive checks)
- Transitions from 503 → 200 exactly once per application lifecycle

---

### 1.2 Health Check Response Consistency

**Standard Response Schema:**
```go
type HealthCheckResponse struct {
    Status    string                 `json:"status"`     // "alive", "ready", "not_ready", "started", "starting"
    Checks    map[string]string      `json:"checks,omitempty"`
    Timestamp string                 `json:"timestamp"`  // RFC3339 format
    Metadata  map[string]interface{} `json:"metadata,omitempty"` // Optional additional context
}
```

**Common Fields:**
- `status`: High-level status indicator
- `checks`: Detailed per-check results (readiness only)
- `timestamp`: When health check was performed
- `metadata`: Optional contextual information (startup duration, version, etc.)

**Design Rationale:**
- Consistent JSON structure across all endpoints
- Parseable by automated tools (monitoring, orchestration)
- Human-readable for manual inspection
- Extensible with metadata field

---

## 2. Health Check Service Implementation

### 2.1 HealthChecker Interface

**Interface Definition:**
```go
// HealthChecker defines the interface for health check implementations
type HealthChecker interface {
    // Check performs the health check and returns error if unhealthy
    Check(ctx context.Context) error
    
    // Name returns the unique name of this health check
    Name() string
    
    // IsCritical indicates if failure should mark service as not ready
    IsCritical() bool
}
```

**Design Benefits:**
- Polymorphic: Easy to add new health checks
- Testable: Can mock individual checkers
- Composable: Aggregate multiple checkers
- Flexible: Critical vs. non-critical checks

---

### 2.2 Individual Health Check Implementations

#### 2.2.1 DatabaseHealthCheck

**Purpose:** Verify database connectivity and pool health.

**Implementation:**
```go
type DatabaseHealthCheck struct {
    pool *pgxpool.Pool
}

func (d *DatabaseHealthCheck) Check(ctx context.Context) error {
    // Timeout for this check only
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
    defer cancel()
    
    // Execute simple query
    var result int
    err := d.pool.QueryRow(ctx, "SELECT 1").Scan(&result)
    if err != nil {
        return fmt.Errorf("database query failed: %w", err)
    }
    
    // Check pool statistics
    stats := d.pool.Stat()
    totalConns := stats.TotalConns()
    idleConns := stats.IdleConns()
    
    // Pool exhaustion check (no idle connections but have made connections)
    if totalConns > 0 && idleConns == 0 {
        return fmt.Errorf("database pool exhausted: %d total, 0 idle", totalConns)
    }
    
    return nil
}

func (d *DatabaseHealthCheck) Name() string {
    return "database"
}

func (d *DatabaseHealthCheck) IsCritical() bool {
    return true // Database failure = not ready
}
```

**Check Logic:**
1. Execute `SELECT 1` query with 3-second timeout
2. Verify query succeeds (database reachable and responding)
3. Check connection pool statistics
4. Fail if pool exhausted (indicates connection leak or high load)

**Failure Scenarios Detected:**
- Database unreachable (network issue, PostgreSQL down)
- Database query timeout (slow queries blocking)
- Connection pool exhausted (application bug or load spike)

---

#### 2.2.2 DiskSpaceHealthCheck

**Purpose:** Verify sufficient disk space for exports, logs, temporary files.

**Implementation:**
```go
type DiskSpaceHealthCheck struct {
    paths            []string // Directories to check
    minFreePercent   float64  // Minimum free space percentage (e.g., 10%)
    minFreeBytes     uint64   // Minimum free bytes (e.g., 1GB)
}

func (d *DiskSpaceHealthCheck) Check(ctx context.Context) error {
    for _, path := range d.paths {
        // Get filesystem statistics
        var stat syscall.Statfs_t
        if err := syscall.Statfs(path, &stat); err != nil {
            return fmt.Errorf("failed to stat filesystem for %s: %w", path, err)
        }
        
        // Calculate free space
        availableBytes := stat.Bavail * uint64(stat.Bsize)
        totalBytes := stat.Blocks * uint64(stat.Bsize)
        freePercent := float64(availableBytes) / float64(totalBytes) * 100
        
        // Check thresholds
        if availableBytes < d.minFreeBytes {
            return fmt.Errorf("insufficient disk space on %s: %d bytes free (minimum %d)", 
                path, availableBytes, d.minFreeBytes)
        }
        
        if freePercent < d.minFreePercent {
            return fmt.Errorf("insufficient disk space on %s: %.1f%% free (minimum %.1f%%)", 
                path, freePercent, d.minFreePercent)
        }
    }
    
    return nil
}

func (d *DiskSpaceHealthCheck) Name() string {
    return "disk_space"
}

func (d *DiskSpaceHealthCheck) IsCritical() bool {
    return true // Disk full = cannot export, cannot log
}
```

**Check Logic:**
1. Iterate over critical directories (export dir, log dir, temp dir)
2. Get filesystem statistics via `syscall.Statfs`
3. Calculate available space (bytes and percentage)
4. Fail if below either threshold (absolute or percentage)

**Monitored Paths:**
- Export directory: `/var/lib/clinic-emr/exports`
- Log directory: `/var/log/clinic-emr`
- Temporary directory: `/tmp` (for session data)

**Thresholds (Configurable):**
- Minimum free: 10% OR 1GB (whichever is more restrictive)

---

#### 2.2.3 MemoryHealthCheck

**Purpose:** Detect memory exhaustion or leaks before OOM kill.

**Implementation:**
```go
type MemoryHealthCheck struct {
    maxMemoryPercent float64 // Maximum memory usage percentage
    maxMemoryBytes   uint64  // Maximum memory usage bytes
}

func (m *MemoryHealthCheck) Check(ctx context.Context) error {
    var memStats runtime.MemStats
    runtime.ReadMemStats(&memStats)
    
    // Current heap allocation
    allocatedBytes := memStats.Alloc
    
    // System memory info (Linux-specific)
    sysinfo := &syscall.Sysinfo_t{}
    if err := syscall.Sysinfo(sysinfo); err != nil {
        // Cannot determine system memory, skip check
        return nil
    }
    
    totalMemory := sysinfo.Totalram
    memoryPercent := float64(allocatedBytes) / float64(totalMemory) * 100
    
    // Check absolute threshold
    if m.maxMemoryBytes > 0 && allocatedBytes > m.maxMemoryBytes {
        return fmt.Errorf("memory usage exceeds limit: %d bytes allocated (max %d)", 
            allocatedBytes, m.maxMemoryBytes)
    }
    
    // Check percentage threshold
    if memoryPercent > m.maxMemoryPercent {
        return fmt.Errorf("memory usage exceeds limit: %.1f%% allocated (max %.1f%%)", 
            memoryPercent, m.maxMemoryPercent)
    }
    
    return nil
}

func (m *MemoryHealthCheck) Name() string {
    return "memory"
}

func (m *MemoryHealthCheck) IsCritical() bool {
    return false // Warning only, not critical
}
```

**Check Logic:**
1. Read Go runtime memory statistics
2. Get system memory information
3. Calculate memory usage percentage
4. Warn if approaching limits (but not critical failure)

**Thresholds (Configurable):**
- Warning threshold: 80% of system memory
- Not a critical check (allows graceful degradation)

---

### 2.3 Health Check Aggregation

**Aggregator Implementation:**
```go
type HealthCheckAggregator struct {
    checkers    []HealthChecker
    cacheExpiry time.Duration
    mu          sync.RWMutex
    lastResult  *AggregatedHealthResult
    lastCheck   time.Time
}

type AggregatedHealthResult struct {
    Healthy bool
    Checks  map[string]CheckResult
}

type CheckResult struct {
    Healthy bool
    Error   string
    Duration time.Duration
}

func (a *HealthCheckAggregator) CheckHealth(ctx context.Context) *AggregatedHealthResult {
    // Check if cached result is still valid
    a.mu.RLock()
    if time.Since(a.lastCheck) < a.cacheExpiry && a.lastResult != nil {
        result := a.lastResult
        a.mu.RUnlock()
        return result
    }
    a.mu.RUnlock()
    
    // Perform fresh health checks
    result := &AggregatedHealthResult{
        Healthy: true,
        Checks:  make(map[string]CheckResult),
    }
    
    // Execute all checks in parallel
    var wg sync.WaitGroup
    checkResults := make(chan CheckResult, len(a.checkers))
    
    for _, checker := range a.checkers {
        wg.Add(1)
        go func(c HealthChecker) {
            defer wg.Done()
            
            start := time.Now()
            err := c.Check(ctx)
            duration := time.Since(start)
            
            checkResults <- CheckResult{
                Healthy:  err == nil,
                Error:    errToString(err),
                Duration: duration,
            }
            
            // Record Prometheus metric
            healthCheckDuration.WithLabelValues(c.Name()).Observe(duration.Seconds())
            healthCheckStatus.WithLabelValues(c.Name()).Set(boolToFloat(err == nil))
        }(checker)
    }
    
    wg.Wait()
    close(checkResults)
    
    // Aggregate results
    for checkResult := range checkResults {
        result.Checks[checkResult.Name] = checkResult
        
        // If any critical check fails, overall health is unhealthy
        if !checkResult.Healthy && checker.IsCritical() {
            result.Healthy = false
        }
    }
    
    // Cache result
    a.mu.Lock()
    a.lastResult = result
    a.lastCheck = time.Now()
    a.mu.Unlock()
    
    return result
}
```

**Design Decisions:**
- **Parallel execution:** All checks run concurrently for speed
- **Caching:** Results cached for 5 seconds to avoid hammering database
- **Critical vs. non-critical:** Only critical check failures affect readiness
- **Timeout handling:** Each check has individual timeout via context
- **Metrics:** Each check duration and status recorded in Prometheus

---

### 2.4 Caching Strategy

**Rationale:** Health check endpoints may be polled frequently (every 10 seconds by load balancers, every 30 seconds by systemd). Executing database queries on every check is wasteful and can degrade performance.

**Cache Configuration:**
- **Cache TTL:** 5 seconds
- **Cache per:** Entire aggregated result (not per-check)
- **Cache invalidation:** Time-based only (no manual invalidation)
- **Thread safety:** Read-write mutex protects cache

**Cache Behavior:**
1. First request: Execute all checks, cache result for 5 seconds
2. Subsequent requests (within 5 seconds): Return cached result instantly
3. After 5 seconds: Next request triggers fresh checks, updates cache

**Trade-offs:**
- **Pro:** Reduces database load significantly
- **Pro:** Fast response time for most requests (<1ms)
- **Con:** Health status can be stale by up to 5 seconds
- **Mitigation:** 5-second staleness acceptable for health checks (failure detection delay minimal)

---

## 3. Self-Healing Integration

### 3.1 systemd Service Configuration

**Enhanced systemd Service File: `/etc/systemd/system/clinic-emr.service`**
```ini
[Unit]
Description=Clinic EMR Application
Documentation=https://github.com/example/clinic-emr
After=network.target postgresql.service
Wants=postgresql.service

[Service]
Type=notify
ExecStart=/usr/local/bin/clinic-emr
WorkingDirectory=/var/lib/clinic-emr
User=clinic-emr
Group=clinic-emr

# Restart configuration (self-healing)
Restart=always
RestartSec=5s

# Restart rate limiting (prevent infinite loops)
StartLimitBurst=5
StartLimitIntervalSec=600

# Watchdog configuration
WatchdogSec=60s
NotifyAccess=main

# Resource limits
MemoryMax=2G
CPUQuota=200%

# Security hardening
PrivateTmp=true
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/lib/clinic-emr /var/log/clinic-emr

# Environment
Environment="PORT=8080"
EnvironmentFile=/etc/clinic-emr/config.env

[Install]
WantedBy=multi-user.target
```

**Key Configuration Explained:**

**`Restart=always`:**
- Restart on ANY exit (non-zero exit, signal, clean exit)
- Ensures maximum availability
- Pairs with rate limiting to prevent loops

**`RestartSec=5s`:**
- Wait 5 seconds between restart attempts
- Gives time for transient issues to resolve
- Prevents rapid restart loops that waste resources

**`StartLimitBurst=5`:**
- Allow maximum 5 restart attempts
- After 5 failures, systemd stops trying and sets unit to "failed"
- Prevents infinite restart loops

**`StartLimitIntervalSec=600`:**
- 5 restarts within 10-minute window (600 seconds)
- Counter resets after 10 minutes of stability
- Balance: Tolerate occasional failures, detect persistent problems

**`WatchdogSec=60s`:**
- Application must report health every 60 seconds
- If no report received, systemd considers application hung
- Triggers restart even if process still running (detects deadlocks)

---

### 3.2 Application Watchdog Reporting

**Go Implementation:**
```go
import "github.com/coreos/go-systemd/v22/daemon"

func startSystemdWatchdog(ctx context.Context, healthChecker *HealthCheckAggregator) {
    interval, err := daemon.SdWatchdogEnabled(false)
    if err != nil || interval == 0 {
        // Not running under systemd or watchdog not enabled
        log.Info("systemd watchdog not enabled")
        return
    }
    
    log.Info("systemd watchdog enabled", "interval", interval)
    
    // Report health at half the watchdog interval (safety margin)
    ticker := time.NewTicker(interval / 2)
    defer ticker.Stop()
    
    // Notify systemd that startup is complete
    daemon.SdNotify(false, daemon.SdNotifyReady)
    
    for {
        select {
        case <-ticker.C:
            // Check if application is healthy
            result := healthChecker.CheckHealth(ctx)
            
            if result.Healthy {
                // Report healthy status to systemd
                daemon.SdNotify(false, daemon.SdNotifyWatchdog)
                log.Debug("systemd watchdog notification sent")
            } else {
                // Don't send watchdog notification - let systemd restart us
                log.Warn("health check failed, skipping watchdog notification",
                    "checks", result.Checks)
            }
            
        case <-ctx.Done():
            // Application shutting down
            daemon.SdNotify(false, daemon.SdNotifyStopping)
            return
        }
    }
}
```

**Watchdog Reporting Logic:**
1. Check if running under systemd with watchdog enabled
2. Set ticker to report at interval/2 (30 seconds for 60s watchdog)
3. On each tick, execute health checks
4. If healthy: Send `WATCHDOG=1` notification to systemd
5. If unhealthy: Don't send notification, let watchdog timeout trigger restart

**Design Benefits:**
- **Liveness detection:** Detects application hangs/deadlocks
- **Health-aware:** Only reports healthy when checks pass
- **Self-correcting:** Unhealthy app triggers automatic restart
- **Standard protocol:** Uses systemd SD_NOTIFY protocol

---

### 3.3 Restart Notification System

**Email Notification on Restart:**
```go
func sendRestartNotification(reason string, attemptCount int) error {
    subject := fmt.Sprintf("[ALERT] Clinic EMR Restarted - Attempt %d", attemptCount)
    
    body := fmt.Sprintf(`
Clinic EMR application has been restarted automatically.

Restart Details:
- Reason: %s
- Attempt: %d of 5
- Timestamp: %s
- Server: %s

Recent Logs:
%s

Health Status:
%s

Grafana Dashboard: https://monitoring.clinic.local/d/clinic-emr
Jaeger Traces: https://jaeger.clinic.local

This is an automated alert. Please investigate if restarts are frequent.
`, 
        reason,
        attemptCount,
        time.Now().Format(time.RFC3339),
        getHostname(),
        getRecentLogs(50),
        getHealthStatus(),
    )
    
    return emailService.Send(EmailMessage{
        To:      []string{"ops-team@clinic.local", "admin@clinic.local"},
        Subject: subject,
        Body:    body,
        Priority: "high",
    })
}
```

**Notification Triggers:**
- Application restart detected (compare `process_start_time_seconds` metric)
- Restart counter > 1 (don't notify on first restart, may be intentional)
- Not during deployment window (suppress false alarms)

**Notification Content:**
- Restart reason (exit code, signal, watchdog timeout)
- Restart attempt count (1 of 5, 2 of 5, etc.)
- Recent application logs (last 50 lines)
- Current health status
- Links to monitoring dashboards

---

## 4. Circuit Breaker Pattern

### 4.1 Application Scope

**Current System:** No external dependencies (self-contained)

**Future Use Cases:**
- HL7 integration endpoints (send/receive HL7 messages)
- External EHR API calls (interoperability)
- Email/SMS notification services
- Payment gateway integration

**Current Implementation Strategy:**
- Implement circuit breaker pattern and interface now
- Apply to example scenarios (database as proof-of-concept)
- Ready for future external dependencies

---

### 4.2 Circuit Breaker States

**State Diagram:**
```
┌─────────────┐
│   CLOSED    │  Normal operation, requests flow through
│             │  Track failure count and error rate
└──────┬──────┘
       │ Failure threshold reached:
       │ - 3 consecutive failures, OR
       │ - 50% error rate over 10 requests
       ▼
┌─────────────┐
│    OPEN     │  Failing fast, block all requests
│             │  Return error immediately without calling dependency
└──────┬──────┘
       │ After 30-second timeout
       ▼
┌─────────────┐
│  HALF_OPEN  │  Allow limited test requests (2 requests)
│             │  Determine if dependency has recovered
└──────┬──────┘
       │
  Success │            │ Failure
       ▼              ▼
   CLOSED           OPEN
```

**State Behaviors:**

**CLOSED (Normal):**
- All requests pass through to dependency
- Track consecutive failures (count)
- Track error rate (sliding window, last 10 requests)
- Transition to OPEN when threshold reached

**OPEN (Failing Fast):**
- Immediately return `ErrOpenState` without calling dependency
- Protects dependency from additional load
- Prevents cascading failures
- After timeout (30 seconds), transition to HALF_OPEN

**HALF_OPEN (Testing Recovery):**
- Allow limited test requests (MaxRequests = 2)
- If both succeed: Dependency recovered, transition to CLOSED
- If any fail: Dependency still unhealthy, transition back to OPEN

---

### 4.3 Failure Thresholds

**Threshold Configuration:**
```go
type CircuitBreakerConfig struct {
    // Name identifies this circuit breaker in logs/metrics
    Name string
    
    // MaxRequests in HALF_OPEN state before transitioning
    MaxRequests uint32
    
    // Timeout before transitioning OPEN → HALF_OPEN
    Timeout time.Duration
    
    // ReadyToTrip function determines CLOSED → OPEN transition
    ReadyToTrip func(counts Counts) bool
}

// Example configuration
func NewCircuitBreakerConfig(name string) CircuitBreakerConfig {
    return CircuitBreakerConfig{
        Name:        name,
        MaxRequests: 2,
        Timeout:     30 * time.Second,
        ReadyToTrip: func(counts Counts) bool {
            // Open circuit if:
            // 1. 3 consecutive failures, OR
            // 2. 50% error rate with minimum 10 requests
            failureRatio := float64(counts.TotalFailures) / float64(counts.Requests)
            return counts.ConsecutiveFailures >= 3 ||
                   (counts.Requests >= 10 && failureRatio >= 0.5)
        },
    }
}
```

**Threshold Rationale:**

**3 Consecutive Failures:**
- Indicates persistent problem (not transient)
- Fast detection (3 requests typically < 10 seconds)
- Low false positive rate

**50% Error Rate (Minimum 10 Requests):**
- Detects degraded but not completely failed dependency
- Minimum 10 requests prevents premature opening on low traffic
- 50% threshold balances sensitivity and false positives

**30-Second Timeout:**
- Allows time for dependency to recover
- Not too short (avoid rapid open/close cycles)
- Not too long (restore service quickly when recovered)

**2 Test Requests in HALF_OPEN:**
- Confirms recovery (not just lucky single success)
- Minimal load on recovering dependency
- Fast transition back to normal

---

### 4.4 Implementation with gobreaker

**Library:** `github.com/sony/gobreaker`

**Wrapper Interface:**
```go
type CircuitBreaker interface {
    Execute(func() (interface{}, error)) (interface{}, error)
    State() CircuitBreakerState
}

type CircuitBreakerState int

const (
    StateClosed CircuitBreakerState = iota
    StateHalfOpen
    StateOpen
)
```

**Example Usage:**
```go
// Initialize circuit breaker for external service
cb := gobreaker.NewCircuitBreaker(gobreaker.Settings{
    Name:        "HL7_Integration",
    MaxRequests: 2,
    Interval:    0,
    Timeout:     30 * time.Second,
    ReadyToTrip: func(counts gobreaker.Counts) bool {
        failureRatio := float64(counts.TotalFailures) / float64(counts.Requests)
        return counts.ConsecutiveFailures >= 3 ||
               (counts.Requests >= 10 && failureRatio >= 0.5)
    },
    OnStateChange: func(name string, from gobreaker.State, to gobreaker.State) {
        log.Info("circuit breaker state change",
            "name", name,
            "from", from.String(),
            "to", to.String())
        
        // Update Prometheus metric
        circuitBreakerState.WithLabelValues(name).Set(float64(to))
        
        // Send alert if opened
        if to == gobreaker.StateOpen {
            sendCircuitBreakerAlert(name, "opened")
        }
    },
})

// Use circuit breaker to protect external call
func (s *HL7Service) SendMessage(msg HL7Message) error {
    result, err := s.circuitBreaker.Execute(func() (interface{}, error) {
        ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
        defer cancel()
        return nil, s.client.Send(ctx, msg)
    })
    
    if err == gobreaker.ErrOpenState {
        // Circuit open: Queue message for later retry
        s.messageQueue.Enqueue(msg)
        return fmt.Errorf("HL7 service unavailable, message queued for retry")
    }
    
    return err
}
```

---

### 4.5 Fallback Strategies

**Strategy 1: Return Cached Data (Read Operations)**
```go
func (s *ExternalEHRService) GetPatientRecords(patientID string) ([]Record, error) {
    result, err := s.circuitBreaker.Execute(func() (interface{}, error) {
        return s.client.FetchRecords(patientID)
    })
    
    if err == gobreaker.ErrOpenState {
        // Circuit open: Return cached data if available
        if cached, found := s.cache.Get(patientID); found {
            log.Warn("circuit open, returning cached data",
                "patient_id", patientID,
                "cache_age", cached.Age())
            return cached.Records, ErrDataFromCache
        }
        return nil, fmt.Errorf("external EHR unavailable and no cached data")
    }
    
    return result.([]Record), err
}
```

**Strategy 2: Queue for Later (Write Operations)**
```go
func (s *NotificationService) SendEmail(email Email) error {
    _, err := s.circuitBreaker.Execute(func() (interface{}, error) {
        return nil, s.emailClient.Send(email)
    })
    
    if err == gobreaker.ErrOpenState {
        // Circuit open: Queue email for later delivery
        s.emailQueue.Enqueue(email)
        log.Info("email service unavailable, queued for later",
            "to", email.To,
            "subject", email.Subject)
        return nil // Don't fail request due to notification failure
    }
    
    return err
}
```

**Strategy 3: Degrade Gracefully (Optional Features)**
```go
func (s *AuditService) LogToExternalSIEM(event AuditEvent) error {
    _, err := s.circuitBreaker.Execute(func() (interface{}, error) {
        return nil, s.siemClient.Send(event)
    })
    
    if err == gobreaker.ErrOpenState {
        // Circuit open: Skip external logging, local audit log sufficient
        log.Debug("SIEM unavailable, skipping external audit log",
            "event_id", event.ID)
        return nil // Don't fail request
    }
    
    return err
}
```

**Strategy 4: Return Clear Error (Critical Operations)**
```go
func (s *PaymentService) ProcessPayment(payment Payment) error {
    result, err := s.circuitBreaker.Execute(func() (interface{}, error) {
        return s.paymentGateway.Charge(payment)
    })
    
    if err == gobreaker.ErrOpenState {
        // Circuit open: Cannot process payment, return error to user
        return fmt.Errorf("payment gateway unavailable, please try again later")
    }
    
    return err
}
```

---

## 5. Graceful Degradation

### 5.1 Feature Flags Approach

**Configuration:**
```go
type FeatureFlags struct {
    RealTimeAuditStreaming bool
    FHIRExport             bool
    EmailNotifications     bool
    AdvancedSearch         bool
}

// Global feature flags with thread-safe access
var (
    features      FeatureFlags
    featuresMutex sync.RWMutex
)

func GetFeatureFlags() FeatureFlags {
    featuresMutex.RLock()
    defer featuresMutex.RUnlock()
    return features
}

func DisableFeature(feature string) {
    featuresMutex.Lock()
    defer featuresMutex.Unlock()
    
    switch feature {
    case "audit_streaming":
        features.RealTimeAuditStreaming = false
    case "fhir_export":
        features.FHIRExport = false
    case "email_notifications":
        features.EmailNotifications = false
    case "advanced_search":
        features.AdvancedSearch = false
    }
    
    log.Warn("feature disabled", "feature", feature)
}
```

---

### 5.2 Load Detection Metrics

**Load Indicators:**
```go
type LoadMetrics struct {
    CPUPercent          float64
    MemoryPercent       float64
    DBConnectionPercent float64
    RequestRate         float64
}

func getCurrentLoadMetrics() LoadMetrics {
    return LoadMetrics{
        CPUPercent:          getCPUUsage(),          // From runtime or /proc/stat
        MemoryPercent:       getMemoryUsage(),       // From runtime.MemStats
        DBConnectionPercent: getDBConnectionUsage(), // From pgxpool.Stat()
        RequestRate:         getRequestRate(),       // From Prometheus counter
    }
}

// Check if system is under heavy load
func isUnderHeavyLoad() bool {
    metrics := getCurrentLoadMetrics()
    
    return metrics.CPUPercent > 80 ||
           metrics.MemoryPercent > 80 ||
           metrics.DBConnectionPercent > 90
}
```

**Automatic Degradation Trigger:**
```go
func startLoadMonitor(ctx context.Context) {
    ticker := time.NewTicker(10 * time.Second)
    defer ticker.Stop()
    
    for {
        select {
        case <-ticker.C:
            if isUnderHeavyLoad() {
                // Disable non-essential features under load
                DisableFeature("audit_streaming")
                DisableFeature("advanced_search")
                
                log.Warn("heavy load detected, features degraded",
                    "metrics", getCurrentLoadMetrics())
                
                // Alert operations team
                sendLoadAlert()
            } else {
                // Re-enable features when load normalizes
                EnableFeature("audit_streaming")
                EnableFeature("advanced_search")
            }
            
        case <-ctx.Done():
            return
        }
    }
}
```

---

### 5.3 Degradation Examples

**Example 1: Disable Real-Time Audit Streaming**
```go
func (h *AuditLogHandler) StreamEvents(w http.ResponseWriter, r *http.Request) {
    flags := GetFeatureFlags()
    
    if !flags.RealTimeAuditStreaming {
        http.Error(w, "Real-time streaming temporarily unavailable due to high load", 
            http.StatusServiceUnavailable)
        return
    }
    
    // Normal streaming implementation
    // ...
}
```

**Example 2: Reduce FHIR Export Complexity**
```go
func (s *FHIRExportService) ExportPatient(patientID string) (*FHIRBundle, error) {
    flags := GetFeatureFlags()
    
    if !flags.FHIRExport {
        // Under load: Export basic data only (no related resources)
        return s.exportBasicPatientData(patientID)
    }
    
    // Normal: Export full FHIR bundle with all related resources
    return s.exportFullFHIRBundle(patientID)
}
```

**Example 3: Increase Cache Aggressiveness**
```go
func getCacheTTL() time.Duration {
    if isUnderHeavyLoad() {
        // Under load: Cache for 5 minutes (reduce database queries)
        return 5 * time.Minute
    }
    
    // Normal: Cache for 30 seconds
    return 30 * time.Second
}
```

---

## 6. Monitoring Integration

### 6.1 Prometheus Metrics

**Health Check Metrics:**
```go
var (
    healthCheckStatus = promauto.NewGaugeVec(
        prometheus.GaugeOpts{
            Name: "health_check_status",
            Help: "Health check status (1 = healthy, 0 = unhealthy)",
        },
        []string{"check_name"},
    )
    
    healthCheckDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "health_check_duration_seconds",
            Help:    "Health check execution duration",
            Buckets: []float64{0.001, 0.005, 0.01, 0.05, 0.1, 0.5, 1, 5},
        },
        []string{"check_name"},
    )
    
    circuitBreakerState = promauto.NewGaugeVec(
        prometheus.GaugeOpts{
            Name: "circuit_breaker_state",
            Help: "Circuit breaker state (0=closed, 1=half_open, 2=open)",
        },
        []string{"name"},
    )
    
    restartCount = promauto.NewCounter(
        prometheus.CounterOpts{
            Name: "application_restart_total",
            Help: "Total number of application restarts",
        },
    )
)
```

---

### 6.2 Alerting Rules

**Prometheus Alert Configuration:**
```yaml
groups:
  - name: health_and_self_healing
    interval: 30s
    rules:
      # Alert on health check failures
      - alert: HealthCheckFailed
        expr: health_check_status{check_name="database"} == 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Database health check failing"
          description: "Database health check has been failing for 2 minutes"
      
      # Alert on circuit breaker open
      - alert: CircuitBreakerOpen
        expr: circuit_breaker_state > 0
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "Circuit breaker {{ $labels.name }} is open"
          description: "Circuit breaker has been open for 1 minute"
      
      # Alert on excessive restarts
      - alert: ExcessiveRestarts
        expr: increase(application_restart_total[10m]) > 3
        for: 0m
        labels:
          severity: critical
        annotations:
          summary: "Application restarting frequently"
          description: "{{ $value }} restarts in last 10 minutes"
      
      # Alert on restart limit reached
      - alert: RestartLimitReached
        expr: systemd_unit_state{name="clinic-emr",state="failed"} == 1
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Application restart limit reached"
          description: "Application failed after multiple restart attempts, manual intervention required"
```

---

## 7. Deployment Automation Assessment

### 7.1 Blue-Green Deployment

**Feasibility:** Possible but resource-constrained on single server

**Implementation Approach:**
1. Run old version on port 8080 (blue)
2. Deploy new version on port 8081 (green)
3. Update Caddy/Nginx upstream configuration
4. Reload reverse proxy (zero-downtime)
5. Verify green version health
6. Stop blue version

**Resource Requirements:**
- 2x memory during deployment (both versions running)
- 2x systemd services (clinic-emr-blue, clinic-emr-green)
- Database migrations must be backward-compatible

**Recommendation:** Should-have (not must-have), consider for future when multi-server available

---

### 7.2 Canary Deployment

**Feasibility:** Practical for single-server deployment

**Implementation:** Caddy weighted routing
```caddyfile
clinic.example.com {
    reverse_proxy {
        to localhost:8080 localhost:8081
        lb_policy weighted
        
        # 90% traffic to stable version (port 8080)
        health_uri /health/ready
        health_status 200
        
        # 10% traffic to canary version (port 8081)
        # Adjust weights dynamically via API or config reload
    }
}
```

**Deployment Process:**
1. **Phase 1 (10% canary):** Deploy to port 8081, route 10% traffic
2. **Monitor for 15 minutes:** Check error rates, latency, health checks
3. **Phase 2 (50% canary):** Increase to 50% traffic if healthy
4. **Monitor for 15 minutes:** Verify stability at higher load
5. **Phase 3 (100% canary):** Route 100% traffic to canary
6. **Complete:** Stop old version on port 8080

**Recommendation:** Should-have (high priority), include in MS6 if time allows

---

### 7.3 Automated Rollback Triggers

**Trigger Conditions:**
```go
type RollbackTriggers struct {
    HealthCheckFailures int           // Health check fails for N consecutive checks
    ErrorRatePercent    float64       // Error rate exceeds threshold
    P95Latency          time.Duration // P95 latency exceeds baseline * multiplier
    RestartCount        int           // Restart count exceeds limit
}

var defaultRollbackTriggers = RollbackTriggers{
    HealthCheckFailures: 4,              // 4 failures * 30s = 2 minutes
    ErrorRatePercent:    5.0,            // 5% error rate
    P95Latency:          2 * time.Second, // 2x baseline (baseline = 1s)
    RestartCount:        3,              // 3 restarts in 10 minutes
}
```

**Rollback Script:**
```bash
#!/bin/bash
# rollback-deployment.sh

set -e

echo "Initiating rollback to stable version..."

# 1. Update Caddy to route 100% traffic to stable (port 8080)
cat > /etc/caddy/conf.d/upstream.conf <<EOF
clinic.example.com {
    reverse_proxy localhost:8080
}
EOF

# 2. Reload Caddy (zero-downtime)
caddy reload

# 3. Stop canary service (port 8081)
systemctl stop clinic-emr-canary

echo "Rollback complete. All traffic routed to stable version."

# 4. Send notification
curl -X POST http://localhost:9093/api/v1/alerts \
    -d '[{"labels":{"alertname":"DeploymentRollback","severity":"warning"}}]'
```

---

## 8. Configuration Design

### 8.1 Environment Variables

```bash
# Health Check Configuration
HEALTH_CHECK_ENABLED=true
HEALTH_CHECK_INTERVAL=30s
HEALTH_CHECK_CACHE_TTL=5s
HEALTH_CHECK_TIMEOUT=10s

# Self-Healing Configuration
SYSTEMD_WATCHDOG_ENABLED=true
RESTART_NOTIFICATION_EMAIL=ops-team@clinic.local,admin@clinic.local

# Circuit Breaker Configuration
CIRCUIT_BREAKER_ENABLED=true
CIRCUIT_BREAKER_THRESHOLD=3
CIRCUIT_BREAKER_ERROR_RATE=0.5
CIRCUIT_BREAKER_TIMEOUT=30s

# Graceful Degradation
DEGRADATION_CPU_THRESHOLD=80
DEGRADATION_MEMORY_THRESHOLD=80
DEGRADATION_DB_CONNECTION_THRESHOLD=90

# Deployment
CANARY_DEPLOYMENT_ENABLED=false
CANARY_PHASE_DURATION=15m
```

---

## 9. Implementation Priorities

**Phase 1 (MVP):**
- Health check endpoints (/live, /ready, /startup)
- Database, disk space, memory health checks
- systemd integration with watchdog
- Basic restart on failure

**Phase 2:**
- Circuit breaker library integration
- Prometheus metrics for health checks
- Alerting rules configuration
- Restart notification system

**Phase 3:**
- Graceful degradation under load
- Feature flags system
- Load monitoring and auto-degradation

**Phase 4 (Future):**
- Canary deployment automation
- Automated rollback on failure
- Blue-green deployment (multi-server)

---

## 10. Integration Points

### 10.1 Existing Systems

**MS4 systemd Service:**
- Enhance existing service file with restart policies
- Add watchdog configuration
- No breaking changes

**MS4 Prometheus Monitoring:**
- Add health check metrics to existing `/metrics` endpoint
- Create new Grafana dashboard for health status
- Extend existing alert rules

**Issue #073 APM:**
- Trace health check execution
- Correlate health failures with traces
- Link alerts to Jaeger traces

**MS4 Caddy Reverse Proxy:**
- Configure upstream health checks
- Support weighted routing (canary)
- Zero-downtime configuration reloads

---

## Success Criteria

- [ ] Health check endpoints return correct status in <100ms
- [ ] Database health check detects connection failures within 3 seconds
- [ ] systemd watchdog triggers restart on application hang
- [ ] Restart limited to 5 attempts in 10 minutes
- [ ] Email notification sent on application restart
- [ ] Circuit breaker opens after 3 consecutive failures
- [ ] Circuit breaker closes after 2 successful half-open requests
- [ ] Graceful degradation disables non-essential features under 80% CPU load
- [ ] Prometheus metrics exported for all health checks and circuit breakers
- [ ] Alerting rules trigger on health check failures and excessive restarts

---

**Status:** 🔄 Ready for Review  
**Next:** Issue #075 (Implementation)  
**Last Updated:** 2024-12-06
