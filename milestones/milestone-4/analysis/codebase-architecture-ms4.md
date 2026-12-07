# Codebase Architecture Analysis - Milestone 4 Production Deployment

**Purpose**: Comprehensive analysis of the Clinic EMR codebase to inform Milestone 4 production deployment design decisions (HTTPS, monitoring, secure cookies, automated backups).

**Date**: 2024-12-03  
**Scope**: Current implementation review and production integration point identification

---

## Table of Contents

1. [Application Startup & Configuration Flow](#application-startup--configuration-flow)
2. [Current Security Features](#current-security-features)
3. [HTTPS Reverse Proxy Integration Points](#https-reverse-proxy-integration-points)
4. [Monitoring Integration Points](#monitoring-integration-points)
5. [Database Backup Integration Points](#database-backup-integration-points)
6. [Configuration Approach](#configuration-approach)
7. [Production Deployment Recommendations](#production-deployment-recommendations)

---

## Application Startup & Configuration Flow

### Entry Point: `cmd/emr/main.go`

**Command Structure**:
```
emr serve [--addr 127.0.0.1:8080] [--allow-lan]
emr migrate
emr status
emr user <create|set-password|disable|enable|list> <username>
emr backup --out <path>
emr restore --file <path>
emr verify-backup --file <path>
emr version
```

**Initialization Sequence** (for `serve` command):

1. **Context Setup**
   - Signal handling: `signal.NotifyContext(SIGINT, SIGTERM)`
   - Graceful shutdown support via context cancellation

2. **Database Connection** (`internal/database/database.go`)
   ```go
   dsn := os.Getenv("DATABASE_URL")
   db, err := database.Open(ctx, dsn)
   ```
   - **Driver**: PostgreSQL via `pgx/v5`
   - **Connection Pool**:
     - Max open connections: 12
     - Max idle connections: 4
     - Connection max lifetime: 30 minutes
   - **Ping timeout**: 5 seconds
   - **Schema version check**: `RequireCurrent()` - refuses to start with wrong schema

3. **Network Listener Validation**
   - Default: `127.0.0.1:8080` (loopback only)
   - Requires explicit `--allow-lan` flag for non-loopback addresses
   - **Production consideration**: This check may need bypass for containerized deployments

4. **Service Layer Construction**
   ```go
   // Repositories
   patientRepo := postgres.New(db)
   userRepo := authPostgres.NewUserRepository(db)
   sessionRepo := authPostgres.NewSessionRepository(db)
   permissionRepo := rbacPostgres.NewPermissionRepository(db)
   auditRepo := rbacPostgres.NewAuditRepository(db)
   
   // Services
   patientService := patient.NewService(patientRepo)
   authService := auth.NewService(userRepo, sessionRepo, logger)
   permissionService := rbac.NewPermissionService(permissionRepo)
   auditService := rbac.NewAuditService(auditRepo)
   ```

5. **Middleware Construction**
   ```go
   authMiddleware := auth.NewMiddleware(authService, logger)
   csrfMiddleware := auth.NewCSRFMiddleware(logger)
   throttleMiddleware := auth.NewThrottleMiddleware(logger)
   ```

6. **Configuration Reading**
   ```go
   secureCookies := os.Getenv("SECURE_COOKIES") == "true"
   namespace, _ := database.IdentifierSystem(ctx, db) // FHIR identifier system
   ```

7. **HTTP Handler Assembly** (`internal/web/web.go`)
   - Route registration with middleware layering
   - Security headers wrapper (applied globally)
   - Cross-origin protection

8. **Background Jobs**
   ```go
   go sessionCleanupJob(ctx, sessionRepo, logger)
   ```
   - Runs every 15 minutes
   - Cleans up expired sessions (idle > 30min or absolute > 8hr)

9. **HTTP Server Start**
   ```go
   server := &http.Server{
       Addr: addr,
       Handler: handler,
       ReadHeaderTimeout: 5 * time.Second,
       ReadTimeout: 10 * time.Second,
       WriteTimeout: 20 * time.Second,
       IdleTimeout: 60 * time.Second,
   }
   ```
   - **Graceful shutdown**: 10-second timeout on context cancellation

10. **Audit Service Shutdown**
    ```go
    defer auditService.Shutdown() // Flushes buffered audit logs
    ```

---

## Current Security Features

### 1. Authentication (`internal/auth/`)

**Password Security**:
- **Hashing**: bcrypt with cost 12
- **Requirements**:
  - Minimum 8 characters, maximum 72 (bcrypt limit)
  - At least one letter
  - At least one number
- **Timing protection**: Constant-time comparison for CSRF tokens
- **Storage**: Hash stored in `users.password_hash`

**Session Management**:
- **Session ID**: 32 bytes random (64 hex chars) via `crypto/rand`
- **CSRF Token**: 16 bytes random (32 hex chars) per session
- **Storage**: Server-side in `sessions` table
- **Timeouts**:
  - Idle timeout: 30 minutes (tracked via `last_activity_at`)
  - Absolute timeout: 8 hours from creation
  - Combined: `expires_at` = min(now+30m, created+8h)
- **Activity Updates**: `last_activity_at` and `expires_at` updated on each request
- **Cleanup**: Background job runs every 15 minutes

**Cookie Configuration**:
```go
http.SetCookie(w, &http.Cookie{
    Name:     "emr_session",
    Value:    sess.ID,
    Path:     "/",
    HttpOnly: true,
    SameSite: http.SameSiteLaxMode,
    Secure:   h.secureCookies, // Controlled by SECURE_COOKIES env var
})
```

### 2. CSRF Protection (`internal/auth/middleware.go`)

**Implementation**:
- Token generated per session (not per request)
- Validated on POST/PUT/PATCH/DELETE
- **Constant-time comparison** via `subtle.ConstantTimeCompare()`
- Token passed via form field `csrf_token`
- Returns 403 Forbidden on mismatch or missing token

**Protection Scope**:
- All state-changing requests
- Both pre-login (login form) and authenticated sessions

### 3. Rate Limiting (`internal/auth/throttle.go`)

**Login Throttling**:
- **Per-username** tracking (case-insensitive)
- **Concurrent request limit**: 3 simultaneous login attempts per username
- **Failure-based throttling**:
  - Exponential backoff: 2^failures seconds (capped at 60s)
  - Window: 15 minutes (failures reset after)
  - Max tracked failures: 5
- **Thread-safe**: `sync.RWMutex` protection

**Integration**:
- Applied only to `/login` POST route
- Middleware extracts username from form before processing
- Records success/failure after authentication attempt

### 4. RBAC & Audit Logging (`internal/rbac/`)

**Permission Model**:
- Resource-based: `(resource, operation)` pairs
- Resources: `patient`, `user`
- Operations: `read`, `create`, `update`, `delete`
- Roles: Physician, Nurse, Receptionist, Lab Technician, Pharmacist, Admin
- Middleware: `EnrichUserContext()` → `RequirePermission()`

**Audit Logging**:
- **Async architecture**: Buffered channel (1000 entries)
- **Batch writes**: 100 entries or 1-second timer, whichever comes first
- **Graceful shutdown**: Flushes remaining logs on shutdown
- **Logged fields**:
  - User ID, role, action, resource type/ID
  - Outcome (granted/denied/error)
  - IP address (X-Forwarded-For aware)
  - Session ID
  - Timestamp
- **Failure handling**: Errors logged but don't crash server

**IP Address Extraction** (reverse proxy aware):
```go
// Priority order:
1. X-Forwarded-For header
2. X-Real-IP header
3. RemoteAddr (direct connection)
```

### 5. Security Headers (`internal/web/web.go`)

**Applied globally** to all responses:
```go
w.Header().Set("Cache-Control", "no-store")
w.Header().Set("X-Content-Type-Options", "nosniff")
w.Header().Set("Referrer-Policy", "no-referrer")
w.Header().Set("Content-Security-Policy", 
    "default-src 'self'; script-src 'none'; style-src 'self'; " +
    "img-src 'self'; form-action 'self'; frame-ancestors 'none'; base-uri 'none'")
```

**Cross-Origin Protection**:
- Uses `http.NewCrossOriginProtection()` (Go 1.23+)
- Prevents CSRF via CORS/fetch metadata

### 6. Input Validation & Limits

**Request Body**:
- **Max size**: 16KB for form submissions
- **Parser**: `http.MaxBytesReader()` enforces limit
- Returns 400 Bad Request on oversized forms

**Patient Input Validation**:
- Name length, format validation
- Birth date precision handling
- Email/phone format checks
- Gender enum validation

---

## HTTPS Reverse Proxy Integration Points

### Current Design Assumptions

The application is **designed to run behind a reverse proxy** (Caddy, nginx, Traefik) that handles:
- TLS termination
- Certificate management
- HTTP → HTTPS redirect
- Rate limiting (application-level login throttling supplements this)

### Integration Points

#### 1. Secure Cookie Flag

**Location**: `cmd/emr/main.go` lines 172-173, `internal/web/web.go` line 31

```go
// Read from environment
secureCookies := os.Getenv("SECURE_COOKIES") == "true"

// Passed to handler
handler, err := web.New(..., secureCookies, ...)

// Applied to cookies
Secure: h.secureCookies
```

**Production Requirement**:
- Set `SECURE_COOKIES=true` when running behind HTTPS
- Cookie marked `Secure` → browser only sends over HTTPS
- **Critical**: Without this, session cookies can leak over HTTP

#### 2. Reverse Proxy Headers

**X-Forwarded-For Handling**:
```go
// internal/rbac/middleware.go lines 104-121
func getClientIP(r *http.Request) string {
    if xff := r.Header.Get("X-Forwarded-For"); xff != "" {
        return xff  // Takes first value
    }
    if xri := r.Header.Get("X-Real-IP"); xri != "" {
        return xri
    }
    // Fallback to direct connection
    ip := r.RemoteAddr
    if host, _, err := net.SplitHostPort(ip); err == nil {
        return host
    }
    return ip
}
```

**Current Limitation**: Takes first value from X-Forwarded-For without validation. In production:
- **Recommendation**: Parse X-Forwarded-For more carefully (client could spoof)
- **Best practice**: Trust only the rightmost IP added by your reverse proxy
- **Alternative**: Use proxy protocol for guaranteed source IP

#### 3. Health Check Endpoint

**Location**: `internal/web/web.go` lines 88-91

```go
mux.HandleFunc("GET /healthz", func(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "text/plain; charset=utf-8")
    w.Write([]byte("ok\n"))
})
```

**Characteristics**:
- No authentication required
- Always returns 200 OK (doesn't check DB connectivity)
- Suitable for Kubernetes liveness probes, load balancer health checks

**Production Enhancement Opportunities**:
- Add `/readyz` endpoint that checks DB connectivity
- Add `/healthz/deep` with component checks (DB, session store)
- Current endpoint sufficient for load balancer health checks

#### 4. Listen Address Restriction

**Location**: `cmd/emr/main.go` lines 133-140

```go
host, _, err := net.SplitHostPort(addr)
if err != nil {
    return fmt.Errorf("use a listen address such as 127.0.0.1:8080")
}
ip := net.ParseIP(host)
if !allowLAN && host != "localhost" && (ip == nil || !ip.IsLoopback()) {
    return fmt.Errorf("this practice edition defaults to localhost; use --allow-lan explicitly for fictional-data LAN testing")
}
```

**Production Considerations**:
- **In containers**: Typically bind to `0.0.0.0:8080` (all interfaces)
- **Current check blocks this** unless `--allow-lan` is set
- **Options**:
  1. Use `--allow-lan` flag (simple, may need flag rename)
  2. Add production mode flag/env var
  3. Detect container environment (check for `/.dockerenv`, `KUBERNETES_*` vars)
  4. Remove check for production builds

---

## Monitoring Integration Points

### Current Infrastructure

**Logging**: `log/slog` with text handler to stderr
- Structured logging: `logger.Info("message", "key", value)`
- Used for: auth events, session cleanup, audit log errors
- **Location**: Throughout `cmd/emr/main.go`, middleware

**Existing Log Points**:
- Database connection failures
- Schema version mismatches
- Session cleanup results
- Authenticated request paths (debug level)
- CSRF validation failures
- Login throttling
- Audit log batch write failures

### Monitoring Integration Opportunities

#### 1. Metrics Endpoint (Prometheus)

**Suggested Location**: `internal/web/web.go` - new route

```go
mux.HandleFunc("GET /metrics", h.metrics)
```

**Key Metrics to Expose**:
- **HTTP**:
  - Request count by route, method, status
  - Request duration histogram
  - Active requests gauge
- **Sessions**:
  - Active sessions gauge
  - Session creation/expiration rate
  - Failed login attempts (by username hash)
- **Database**:
  - Connection pool stats (from `db.Stats()`)
  - Query duration histogram
  - Transaction failures
- **RBAC**:
  - Permission checks (granted/denied) by resource/operation
  - Audit log buffer depth
  - Audit log batch write duration
- **Patient Operations**:
  - Patient CRUD operation counts
  - Optimistic lock failures (version conflicts)
  - Search query duration

**Implementation Note**: Would require adding metrics collection to handlers and middleware

#### 2. Health Check Enhancements

**Current**: `/healthz` - simple 200 OK

**Suggested Additions**:

**Readiness Check** (`/readyz`):
```go
// Check DB connectivity with timeout
ctx, cancel := context.WithTimeout(r.Context(), 2*time.Second)
defer cancel()
err := db.PingContext(ctx)
if err != nil {
    w.WriteHeader(503)
    w.Write([]byte("not ready\n"))
    return
}
w.Write([]byte("ready\n"))
```

**Deep Health Check** (`/healthz/deep`):
```json
{
  "status": "healthy",
  "version": "0.1.0",
  "components": {
    "database": {
      "status": "up",
      "schema_version": 5,
      "connections_open": 3,
      "connections_idle": 1
    },
    "sessions": {
      "active_count": 42
    },
    "audit": {
      "buffer_depth": 15,
      "last_flush": "2024-12-03T10:30:45Z"
    }
  }
}
```

#### 3. Structured Logging Enhancement

**Current**: Text format to stderr

**Production Needs**:
- **JSON format** option via env var (e.g., `LOG_FORMAT=json`)
- **Log level** configuration (currently hardcoded)
- **Request ID** propagation through context
- **Sampling** for high-volume debug logs

**Implementation**:
```go
var handler slog.Handler
if os.Getenv("LOG_FORMAT") == "json" {
    handler = slog.NewJSONHandler(os.Stderr, &slog.HandlerOptions{
        Level: parseLogLevel(os.Getenv("LOG_LEVEL")),
    })
} else {
    handler = slog.NewTextHandler(os.Stderr, &slog.HandlerOptions{
        Level: parseLogLevel(os.Getenv("LOG_LEVEL")),
    })
}
logger := slog.New(handler)
```

#### 4. Audit Log Monitoring

**Current**: Async writes with error logging to stdout

**Production Enhancements**:
- **Alert on batch write failures**: Indicates DB issues or buffer overflow
- **Monitor buffer depth**: Metric exported via `/metrics`
- **Query interface**: Currently `GetAuditLogs()` exists but no HTTP endpoint

**Suggested Audit Query Endpoint** (admin-only):
```go
mux.Handle("GET /admin/audit-logs", 
    authMiddleware.Require(
        csrfMiddleware.Protect(
            rbacWrap(rbac.ResourceUser, rbac.OperationRead, h.auditLogs))))
```

#### 5. Database Connection Pool Monitoring

**Available via** `db.Stats()`:
```go
stats := db.Stats()
// stats.OpenConnections - currently open
// stats.InUse - currently in use
// stats.Idle - idle connections
// stats.WaitCount - waited for connection
// stats.WaitDuration - total wait time
// stats.MaxIdleClosed - closed due to SetMaxIdleConns
// stats.MaxLifetimeClosed - closed due to SetConnMaxLifetime
```

**Integration**: Expose these via `/metrics` endpoint

---

## Database Backup Integration Points

### Current Implementation (`internal/backup/backup.go`)

**CLI Commands**:
```bash
emr backup --out backups/clinic-2024-12-03.backup.zip
emr verify-backup --file backups/clinic-2024-12-03.backup.zip
emr restore --file backups/clinic-2024-12-03.backup.zip
```

**Architecture**:

1. **Backup Creation** (`Manager.Create()`):
   - Acquires advisory lock (same as migrations): `pg_advisory_lock(7345188201)`
   - Checks schema version (1 to LatestVersion)
   - Runs `pg_dump --format=custom --no-owner --no-privileges`
   - Computes SHA256 checksum of dump
   - Creates ZIP with `manifest.json` + `database.dump`
   - Manifest includes:
     - Format version: 1
     - App version (e.g., "0.1.0")
     - Schema version (e.g., 5)
     - PostgreSQL version
     - Timestamp
     - SHA256 checksum
   - **Atomicity**: Never overwrites existing backups (O_EXCL flag)

2. **Backup Verification** (`Verify()`):
   - Reads ZIP, extracts manifest
   - Recomputes SHA256 of database.dump
   - Compares with manifest checksum
   - **Does not connect to database**

3. **Backup Restoration** (`Manager.Restore()`):
   - Verifies backup first
   - Checks schema compatibility
   - **Requires empty destination database** (counts objects in public schema)
   - Checks PostgreSQL version compatibility (no downgrades)
   - Acquires advisory lock
   - Runs `pg_restore --exit-on-error --single-transaction`
   - Verifies restored schema version matches manifest
   - **Atomicity**: Single transaction means failed restore leaves DB empty

**Dependencies**:
- **PostgreSQL client tools**: `pg_dump`, `pg_restore`
- **Path**: Either in `PATH` or specified via `PG_BIN` env var
- **Authentication**: Reads from DSN or `PGPASSWORD` env var

### Automation Integration Points

#### 1. Scheduled Backups

**Option A: systemd Timer** (Linux)

**Service file** (`/etc/systemd/system/emr-backup.service`):
```ini
[Unit]
Description=Clinic EMR Backup
After=postgresql.service

[Service]
Type=oneshot
User=emr
Environment=DATABASE_URL=postgres://...
Environment=PG_BIN=/usr/bin
ExecStart=/usr/local/bin/emr backup --out /var/backups/emr/clinic-%Y-%m-%d-%H%M.backup.zip
```

**Timer file** (`/etc/systemd/system/emr-backup.timer`):
```ini
[Unit]
Description=Clinic EMR Backup Timer

[Timer]
OnCalendar=daily
OnCalendar=*:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

**Option B: Cron** (all platforms)
```cron
# Daily backup at 2 AM
0 2 * * * /usr/local/bin/emr backup --out /var/backups/emr/clinic-$(date +\%Y-\%m-\%d).backup.zip
```

**Option C: Application-Internal** (requires new feature)

Potential implementation:
```go
// In cmd/emr/main.go
if os.Getenv("BACKUP_SCHEDULE") != "" {
    go scheduleBackups(ctx, db, dsn, manager, os.Getenv("BACKUP_SCHEDULE"))
}

func scheduleBackups(ctx context.Context, ...) {
    schedule := parseSchedule(os.Getenv("BACKUP_SCHEDULE")) // e.g., "@daily"
    ticker := time.NewTicker(schedule)
    defer ticker.Stop()
    
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            path := fmt.Sprintf("%s/clinic-%s.backup.zip", 
                os.Getenv("BACKUP_DIR"), 
                time.Now().Format("2006-01-02-1504"))
            _, err := manager.Create(ctx, db, dsn, path)
            if err != nil {
                logger.Error("scheduled backup failed", "error", err)
            } else {
                logger.Info("scheduled backup completed", "path", path)
            }
        }
    }
}
```

#### 2. Backup Rotation

**Not currently implemented** - manual cleanup required

**Suggested Approaches**:

**A. Shell Script Wrapper**:
```bash
#!/bin/bash
BACKUP_DIR=/var/backups/emr
RETENTION_DAYS=30

# Create backup
emr backup --out "$BACKUP_DIR/clinic-$(date +%Y-%m-%d-%H%M).backup.zip"

# Delete old backups
find "$BACKUP_DIR" -name "clinic-*.backup.zip" -mtime +$RETENTION_DAYS -delete
```

**B. Application Feature** (requires implementation):
```go
emr backup --out backups/ --rotate-keep-days 30
```

#### 3. Off-site Backup Integration

**Current**: Backups stored locally only

**Integration Points**:
- **Post-backup hook**: After successful backup, copy to S3/Azure Blob/cloud storage
- **Verification**: Run `emr verify-backup` before upload
- **Example** (rclone):
  ```bash
  emr backup --out /tmp/clinic-backup.zip
  emr verify-backup --file /tmp/clinic-backup.zip
  rclone copy /tmp/clinic-backup.zip remote:emr-backups/
  ```

#### 4. Monitoring Integration

**Metrics to Expose**:
- Last successful backup timestamp
- Backup file size
- Backup duration
- Failed backup count

**Health Check Enhancement**:
```go
// GET /healthz/backup
{
  "last_backup": "2024-12-03T02:00:15Z",
  "last_backup_age_hours": 10,
  "last_backup_size_mb": 234,
  "status": "ok"  // or "warning" if >25 hours old
}
```

**Alert Triggers**:
- No successful backup in 25+ hours
- Backup failed
- Backup size changed drastically (may indicate data loss or corruption)

---

## Configuration Approach

### Current Configuration Methods

#### 1. Environment Variables

**Used for**:
- `DATABASE_URL`: PostgreSQL connection string (required)
- `RESTORE_DATABASE_URL`: Separate database for restore operations
- `PG_BIN`: Path to PostgreSQL client tools directory (optional)
- `SECURE_COOKIES`: Enable Secure flag on cookies ("true"/"false")

**Characteristics**:
- **Read at startup only** (not dynamic)
- **No validation** beyond presence checks
- **No defaults** (except SECURE_COOKIES → false)

#### 2. Command-Line Flags

**Used for**:
- `--addr`: Listen address (default: 127.0.0.1:8080)
- `--allow-lan`: Allow non-loopback addresses
- `--out`: Backup output path
- `--file`: Backup file input path

**Characteristics**:
- Command-specific flags
- Explicit, CLI-friendly
- Override-free (flags are the only source)

#### 3. Database Settings

**Used for**:
- `clinic_settings.patient_identifier_system`: FHIR namespace
- **Read at startup** via `database.IdentifierSystem()`

#### 4. Hard-Coded Constants

**Examples**:
- Session timeouts: 30min idle, 8hr absolute
- Database pool: 12 max open, 4 max idle, 30min lifetime
- HTTP server timeouts: 5s read header, 10s read, 20s write, 60s idle
- Login throttling: 3 concurrent, 15min window
- Audit log buffer: 1000 entries, 100 batch size, 1s flush interval
- Request body limit: 16KB

### Production Configuration Needs

#### Essential Additions for Milestone 4

1. **TLS/HTTPS Configuration** (if not using reverse proxy):
   - `TLS_CERT`: Certificate file path
   - `TLS_KEY`: Private key file path
   - `TLS_AUTO`: Enable automatic Let's Encrypt (if applicable)

2. **Logging Configuration**:
   - `LOG_LEVEL`: debug|info|warn|error (default: info)
   - `LOG_FORMAT`: text|json (default: text)
   - `LOG_OUTPUT`: stdout|stderr|file path (default: stderr)

3. **Session Configuration**:
   - `SESSION_IDLE_TIMEOUT`: Duration (default: 30m)
   - `SESSION_ABSOLUTE_TIMEOUT`: Duration (default: 8h)
   - `SESSION_CLEANUP_INTERVAL`: Duration (default: 15m)

4. **Database Pool Configuration**:
   - `DB_MAX_OPEN_CONNS`: Int (default: 12)
   - `DB_MAX_IDLE_CONNS`: Int (default: 4)
   - `DB_MAX_CONN_LIFETIME`: Duration (default: 30m)
   - `DB_PING_TIMEOUT`: Duration (default: 5s)

5. **HTTP Server Configuration**:
   - `HTTP_READ_TIMEOUT`: Duration (default: 10s)
   - `HTTP_WRITE_TIMEOUT`: Duration (default: 20s)
   - `HTTP_IDLE_TIMEOUT`: Duration (default: 60s)
   - `HTTP_MAX_HEADER_BYTES`: Int (default: 1MB)

6. **Rate Limiting Configuration**:
   - `THROTTLE_CONCURRENT_LIMIT`: Int (default: 3)
   - `THROTTLE_WINDOW`: Duration (default: 15m)
   - `THROTTLE_MAX_FAILURES`: Int (default: 5)

7. **Audit Configuration**:
   - `AUDIT_BUFFER_SIZE`: Int (default: 1000)
   - `AUDIT_BATCH_SIZE`: Int (default: 100)
   - `AUDIT_FLUSH_INTERVAL`: Duration (default: 1s)

8. **Backup Configuration**:
   - `BACKUP_SCHEDULE`: Cron expression (optional)
   - `BACKUP_DIR`: Directory path
   - `BACKUP_ROTATION_DAYS`: Int (optional)

9. **Monitoring Configuration**:
   - `METRICS_ENABLED`: Bool (default: false)
   - `METRICS_PATH`: String (default: /metrics)

#### Configuration File Support

**Recommended Format**: YAML or TOML

**Example** (`config.yaml`):
```yaml
server:
  addr: "127.0.0.1:8080"
  allow_lan: false
  read_timeout: "10s"
  write_timeout: "20s"
  idle_timeout: "60s"

database:
  url: "postgres://clinic:password@localhost/clinic"
  max_open_conns: 12
  max_idle_conns: 4
  max_conn_lifetime: "30m"

security:
  secure_cookies: true
  session_idle_timeout: "30m"
  session_absolute_timeout: "8h"

logging:
  level: "info"
  format: "json"
  output: "stderr"

monitoring:
  metrics_enabled: true
  metrics_path: "/metrics"

backup:
  schedule: "@daily"
  dir: "/var/backups/emr"
  rotation_days: 30
```

**Configuration Priority** (highest to lowest):
1. Command-line flags
2. Environment variables
3. Configuration file
4. Defaults

**Implementation Note**: Would require config parsing library (e.g., `viper`, `koanf`, or stdlib + manual parsing)

---

## Production Deployment Recommendations

### 1. Reverse Proxy Setup (HTTPS)

**Recommended**: Caddy (automatic HTTPS) or nginx

**Caddy Configuration** (`Caddyfile`):
```caddy
emr.clinic.example.com {
    # Automatic HTTPS with Let's Encrypt
    
    # Reverse proxy to EMR app
    reverse_proxy localhost:8080 {
        # Preserve client IP
        header_up X-Real-IP {remote_host}
        header_up X-Forwarded-For {remote_host}
        header_up X-Forwarded-Proto {scheme}
    }
    
    # Rate limiting (supplement app-level throttling)
    rate_limit {
        zone static_ip
        events 100
        window 1m
    }
    
    # Access logging
    log {
        output file /var/log/caddy/emr-access.log
        format json
    }
}
```

**nginx Configuration**:
```nginx
upstream emr_backend {
    server 127.0.0.1:8080;
    keepalive 32;
}

server {
    listen 443 ssl http2;
    server_name emr.clinic.example.com;
    
    ssl_certificate /etc/ssl/certs/emr.crt;
    ssl_certificate_key /etc/ssl/private/emr.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    
    # Client IP preservation
    real_ip_header X-Forwarded-For;
    real_ip_recursive on;
    set_real_ip_from 10.0.0.0/8;  # Trust internal network
    
    location / {
        proxy_pass http://emr_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeouts
        proxy_connect_timeout 5s;
        proxy_send_timeout 20s;
        proxy_read_timeout 30s;
    }
    
    # Rate limiting
    limit_req_zone $binary_remote_addr zone=emr_limit:10m rate=10r/s;
    limit_req zone=emr_limit burst=20 nodelay;
}
```

**Application Configuration**:
```bash
SECURE_COOKIES=true
```

### 2. Systemd Service (Linux)

**Service file** (`/etc/systemd/system/emr.service`):
```ini
[Unit]
Description=Clinic EMR Application
After=network.target postgresql.service
Requires=postgresql.service

[Service]
Type=simple
User=emr
Group=emr
WorkingDirectory=/opt/emr

# Environment
Environment=DATABASE_URL=postgres://clinic:PASSWORD@localhost/clinic?sslmode=require
Environment=SECURE_COOKIES=true
Environment=LOG_FORMAT=json
Environment=LOG_LEVEL=info

# Security hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/var/backups/emr
ReadOnlyPaths=/opt/emr

# Start command
ExecStart=/opt/emr/emr serve --addr 127.0.0.1:8080

# Restart policy
Restart=always
RestartSec=5s

# Resource limits
LimitNOFILE=65536
LimitNPROC=512

[Install]
WantedBy=multi-user.target
```

**Commands**:
```bash
systemctl daemon-reload
systemctl enable emr
systemctl start emr
systemctl status emr
journalctl -u emr -f  # View logs
```

### 3. Container Deployment (Docker)

**Dockerfile**:
```dockerfile
FROM golang:1.27 AS builder
WORKDIR /build
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o emr ./cmd/emr

FROM alpine:3.19
RUN apk add --no-cache postgresql-client ca-certificates
COPY --from=builder /build/emr /usr/local/bin/emr
USER nobody
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/emr"]
CMD ["serve", "--addr", "0.0.0.0:8080", "--allow-lan"]
```

**docker-compose.yml**:
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: clinic
      POSTGRES_USER: clinic
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "clinic"]
      interval: 10s
      timeout: 5s
      retries: 5

  emr:
    build: .
    ports:
      - "127.0.0.1:8080:8080"
    environment:
      DATABASE_URL: postgres://clinic:${DB_PASSWORD}@postgres/clinic?sslmode=disable
      SECURE_COOKIES: "true"
      LOG_FORMAT: json
    depends_on:
      postgres:
        condition: service_healthy
    restart: always

  caddy:
    image: caddy:2
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
      - caddy_config:/config
    restart: always

volumes:
  postgres_data:
  caddy_data:
  caddy_config:
```

**Note on `--allow-lan` flag**: Required for container deployments binding to `0.0.0.0`. Consider adding production mode detection or flag renaming.

### 4. Monitoring Setup (Prometheus + Grafana)

**Prometheus Configuration** (`prometheus.yml`):
```yaml
scrape_configs:
  - job_name: 'emr'
    static_configs:
      - targets: ['localhost:8080']
    metrics_path: '/metrics'
    scrape_interval: 15s
```

**Alert Rules** (`alerts.yml`):
```yaml
groups:
  - name: emr
    rules:
      - alert: EMRDown
        expr: up{job="emr"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "EMR application is down"
          
      - alert: HighFailedLogins
        expr: rate(emr_login_failures_total[5m]) > 10
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High rate of failed login attempts"
          
      - alert: AuditLogBackpressure
        expr: emr_audit_buffer_depth > 800
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Audit log buffer filling up"
          
      - alert: DatabaseConnectionPoolExhausted
        expr: emr_db_connections_wait_count_total > 100
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Frequent waits for database connections"
```

### 5. Backup Automation

**Systemd Timer** (recommended):
```ini
# /etc/systemd/system/emr-backup.timer
[Unit]
Description=EMR Daily Backup

[Timer]
OnCalendar=02:00
Persistent=true

[Install]
WantedBy=timers.target
```

```ini
# /etc/systemd/system/emr-backup.service
[Unit]
Description=EMR Backup Service
After=postgresql.service

[Service]
Type=oneshot
User=emr
Environment=DATABASE_URL=postgres://...
ExecStartPre=/bin/mkdir -p /var/backups/emr
ExecStart=/opt/emr/emr backup --out /var/backups/emr/clinic-%Y-%m-%d.backup.zip
ExecStartPost=/usr/local/bin/backup-to-s3.sh
```

**Backup rotation script** (`/usr/local/bin/cleanup-old-backups.sh`):
```bash
#!/bin/bash
find /var/backups/emr -name "clinic-*.backup.zip" -mtime +30 -delete
```

### 6. Database Configuration

**PostgreSQL** (`postgresql.conf` tuning):
```ini
# Connection limits (match app pool + overhead)
max_connections = 100

# Memory
shared_buffers = 256MB
effective_cache_size = 1GB
work_mem = 4MB
maintenance_work_mem = 64MB

# Write-ahead log (for PITR backups)
wal_level = replica
archive_mode = on
archive_command = 'cp %p /var/backups/postgres/wal/%f'

# SSL
ssl = on
ssl_cert_file = '/etc/ssl/certs/server.crt'
ssl_key_file = '/etc/ssl/private/server.key'
```

**Connection string with SSL**:
```bash
DATABASE_URL=postgres://clinic:PASSWORD@localhost/clinic?sslmode=verify-full&sslrootcert=/etc/ssl/certs/ca.crt
```

### 7. Security Checklist

- [ ] Set `SECURE_COOKIES=true`
- [ ] Use HTTPS (via reverse proxy or native TLS)
- [ ] Database connections use SSL (`sslmode=require` or higher)
- [ ] PostgreSQL not exposed to internet (bind to localhost or private network)
- [ ] Strong database passwords (not default)
- [ ] Regular security updates for OS, PostgreSQL, Go runtime
- [ ] Firewall rules (only 80/443 from internet, 22 from management network)
- [ ] Fail2ban or similar for SSH protection
- [ ] Audit logs monitored and retained per compliance requirements
- [ ] Backup encryption (filesystem-level or encrypted volumes)
- [ ] Off-site backups tested regularly
- [ ] Non-root user for application process
- [ ] File permissions (config files 0600, binaries 0755)
- [ ] SELinux/AppArmor policies (if applicable)

---

## Summary

### Architecture Strengths

1. **Clean separation**: Domain logic independent of web/DB
2. **Explicit boundaries**: Interface contracts between layers
3. **Security-first design**: CSRF, rate limiting, RBAC built-in
4. **Production-ready foundations**: Graceful shutdown, connection pooling, timeouts
5. **Auditability**: Comprehensive audit logging with async architecture

### Key Integration Points for Milestone 4

1. **HTTPS**: Application ready via `SECURE_COOKIES` flag - requires reverse proxy setup
2. **Monitoring**: `/healthz` exists, `/metrics` and deep health checks need implementation
3. **Backups**: CLI-based, automation via systemd timers or cron recommended
4. **Configuration**: Environment variables work, config file support would improve production deployment
5. **Logging**: Structured logging present, JSON format option needed for log aggregation

### Implementation Priorities

**High Priority** (required for production):
1. Set up reverse proxy (Caddy/nginx) with TLS
2. Enable `SECURE_COOKIES=true`
3. Implement automated backups (systemd timer + rotation)
4. Add JSON logging format support
5. Implement `/metrics` endpoint (Prometheus)

**Medium Priority** (improves operations):
1. Add `/readyz` endpoint with DB connectivity check
2. Implement configuration file support
3. Add configurable timeouts/limits via environment variables
4. Set up monitoring dashboards (Grafana)
5. Implement off-site backup integration

**Low Priority** (nice to have):
1. Deep health check endpoint (`/healthz/deep`)
2. Admin UI for audit log viewing
3. Built-in backup scheduling (alternative to external automation)
4. Hot-reload configuration (requires significant refactoring)
5. TLS support in application (alternative to reverse proxy)

### Architecture Modifications Needed

**Minimal** - The application is well-architected for production deployment:
- No major restructuring required
- Addition of features (metrics, enhanced logging) fits existing patterns
- Configuration improvements are additive, not breaking changes
- Monitoring integration can be implemented via middleware (non-invasive)

**Flag consideration**: `--allow-lan` naming may be misleading in production context. Consider:
- Rename to `--bind-all-interfaces`
- Add `--production` mode flag
- Auto-detect container environment
- Document intended usage clearly

---

**Document Version**: 1.0  
**Last Updated**: 2024-12-03  
**Next Review**: After Milestone 4 implementation planning
