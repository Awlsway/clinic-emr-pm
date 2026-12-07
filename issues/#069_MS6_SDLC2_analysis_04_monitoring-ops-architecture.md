# Issue #069: Advanced Monitoring & Operational Enhancements - Architecture Analysis

**Milestone:** 6 (Operational Maturity & Advanced Security)  
**Phase:** 2 - Analysis  
**Issue Type:** Technical Analysis  
**Status:** 🔄 In Progress  
**Created:** 2024-12-06  
**Prerequisites:** Issue #062 (Requirements Overview)

---

## Overview

This document analyzes implementation options for Advanced Monitoring (APM) and Operational Enhancements to meet FR4 and FR5 requirements. The objective is to select appropriate tools, design distributed tracing architecture, and define automated health check and self-healing strategies.

**Key Deliverables:**
1. APM tool recommendation with comparison
2. Distributed tracing implementation approach
3. Error tracking and aggregation strategy
4. Health check system design
5. Self-healing capabilities specification
6. Circuit breaker implementation approach
7. Deployment automation feasibility assessment

---

## 1. APM Tool Evaluation

### 1.1 Requirements Summary

From FR4, the APM system must provide:
- Distributed request tracing (track request flow)
- Error tracking and aggregation (stack traces, error rates)
- Performance profiling (CPU, memory, database query times)
- Database query performance insights
- Integration with existing Prometheus/Grafana setup
- **Performance constraint:** <5% overhead (NFR2.4)
- **Retention:** 30 days performance data (FR4.7)

**Additional Constraints:**
- Open-source only (no paid services)
- Must work with Go, PostgreSQL, Ubuntu
- Single-server deployment initially
- Support <100 concurrent users, <1000 requests/minute (NFR6.2)

### 1.2 Candidate Solutions

#### Option 1: OpenTelemetry + Jaeger (Recommended)

**Architecture:**
- **OpenTelemetry SDK:** Instrumentation library for Go applications
- **OpenTelemetry Collector:** Receives, processes, and exports telemetry data
- **Jaeger:** Distributed tracing backend and UI
- **Storage:** Jaeger all-in-one with in-memory storage (dev/small prod) or PostgreSQL backend (production)

**Features:**
- ✅ Industry-standard, vendor-neutral instrumentation
- ✅ Excellent Go SDK with comprehensive support
- ✅ Distributed tracing with context propagation
- ✅ Span-level metrics (latency, errors)
- ✅ Native Prometheus exporter (metrics integration)
- ✅ Grafana data source for Jaeger (dashboard integration)
- ✅ Service dependency graphs
- ✅ Trace search and filtering
- ✅ Can use PostgreSQL for storage (aligns with existing stack)

**Performance:**
- Overhead: 2-5% with proper sampling
- Sampling strategies: Always, random rate, error-based, adaptive
- Async span export (non-blocking)

**Complexity:**
- **Low-Medium:** Well-documented, standard patterns
- Deployment: Can start with Jaeger all-in-one Docker image
- Upgrade path: Move to separate collector + storage later

**Integration:**
- Prometheus: OTel can export metrics directly
- Grafana: Native Jaeger data source, can visualize traces
- Existing alerts: Prometheus rules work unchanged

**Community & Support:**
- CNCF graduated project (highest maturity level)
- Large community, active development
- Backed by major vendors (Google, Microsoft, AWS)
- Extensive documentation and examples

**License:** Apache 2.0

**Cost (Resource):**
- Memory: ~200-500MB for Jaeger all-in-one
- CPU: Minimal (<5% with sampling)
- Storage: ~1-10GB for 30 days traces (depends on volume)

---

#### Option 2: Zipkin

**Architecture:**
- Zipkin server (all-in-one or separate components)
- Go instrumentation: `github.com/openzipkin/zipkin-go`
- Storage: In-memory, MySQL, PostgreSQL, Cassandra, Elasticsearch

**Features:**
- ✅ Simpler than Jaeger, easier initial setup
- ✅ Good Go SDK support
- ✅ Can use PostgreSQL for storage
- ✅ Distributed tracing with B3 propagation
- ✅ Basic UI for trace visualization
- ⚠️ Fewer features than Jaeger (no service graphs, limited search)
- ⚠️ Less active community than OpenTelemetry

**Performance:**
- Overhead: Similar to Jaeger (2-5%)
- Sampling: Random, rate-limited

**Complexity:**
- **Low:** Very straightforward setup
- Single binary deployment option

**Integration:**
- Prometheus: Can export via exporter, not native
- Grafana: Zipkin data source available
- Less seamless than OpenTelemetry ecosystem

**Community & Support:**
- Mature project, stable
- Smaller community than OpenTelemetry
- Development pace slower

**License:** Apache 2.0

**Cost (Resource):**
- Memory: ~100-300MB
- CPU: Minimal
- Storage: Similar to Jaeger

---

#### Option 3: Elastic APM

**Architecture:**
- Elasticsearch cluster (data store)
- APM Server (receives data)
- Kibana (UI)
- Go agent: `go.elastic.co/apm`

**Features:**
- ✅ Full observability stack (logs, metrics, traces unified)
- ✅ Powerful UI with advanced analytics
- ✅ Excellent Go agent
- ✅ Application performance metrics built-in
- ❌ Requires Elasticsearch (heavy resource requirement)
- ❌ License changed from Apache to SSPL/Elastic License (may not be truly "open")
- ❌ Significantly more complex to operate

**Performance:**
- Overhead: 5-10% (higher than others)
- Resource intensive

**Complexity:**
- **High:** Requires Elasticsearch cluster, APM server, Kibana
- Operational overhead significant for single-server deployment
- Elasticsearch alone requires 2-4GB RAM minimum

**Integration:**
- Prometheus: Can integrate but adds complexity
- Grafana: Can work but Kibana is primary UI
- Duplicates existing Prometheus/Grafana investment

**Community & Support:**
- Strong commercial backing (Elastic company)
- Good documentation
- License concerns for some use cases

**License:** SSPL + Elastic License (dual license, more restrictive than Apache 2.0)

**Cost (Resource):**
- Memory: 2-4GB+ (Elasticsearch requirement)
- CPU: Higher overhead
- Storage: 10-50GB+ (Elasticsearch indices)
- **Disqualified:** Exceeds single-server resource budget

---

### 1.3 Comparison Matrix

| Criterion | OpenTelemetry + Jaeger | Zipkin | Elastic APM |
|-----------|------------------------|--------|-------------|
| **Go SDK Quality** | Excellent (native) | Good | Excellent |
| **Feature Completeness** | High | Medium | Very High |
| **Performance Overhead** | 2-5% | 2-5% | 5-10% |
| **Resource Requirements** | Low-Medium | Low | High |
| **Prometheus Integration** | Native | Via exporter | Complex |
| **Grafana Integration** | Native data source | Data source | Limited |
| **Community Adoption** | Very High (industry standard) | Medium | High |
| **Operational Complexity** | Low-Medium | Low | High |
| **License** | Apache 2.0 | Apache 2.0 | SSPL/Elastic (restrictive) |
| **Future-Proof** | Yes (CNCF standard) | Moderate | Vendor-specific |
| **Storage Options** | PostgreSQL, Memory, Others | PostgreSQL, Memory, Others | Elasticsearch only |
| **Fit for Single Server** | ✅ Excellent | ✅ Good | ❌ Poor |

### 1.4 Recommendation: OpenTelemetry + Jaeger

**Primary Choice:** OpenTelemetry SDK for instrumentation + Jaeger for trace storage and visualization

**Rationale:**
1. **Industry Standard:** OpenTelemetry is the CNCF standard for observability, ensuring long-term support
2. **Best Integration:** Native Prometheus exporter and Grafana data source align perfectly with MS4 infrastructure
3. **Performance:** Meets <5% overhead requirement with proper sampling
4. **Resource Fit:** Can start with lightweight Jaeger all-in-one, scale to PostgreSQL storage later
5. **Go Support:** Excellent, well-maintained Go SDK with comprehensive documentation
6. **Flexibility:** Can switch backends later (Zipkin, Tempo, etc.) without changing instrumentation
7. **Community:** Largest ecosystem, active development, extensive examples

**Implementation Path:**
- **Phase 1 (Dev/Testing):** Jaeger all-in-one with in-memory storage
- **Phase 2 (Production):** Jaeger with PostgreSQL backend (reuse existing database)
- **Future:** Can add OpenTelemetry Collector for advanced processing if needed

**Alternative (Fallback):** If Jaeger proves too complex, Zipkin is acceptable but loses service graphs and advanced features.

---

## 2. Distributed Tracing Architecture

### 2.1 Instrumentation Strategy

#### 2.1.1 Automatic Instrumentation (Middleware)

**HTTP Request Tracing:**
```go
// Middleware to auto-instrument all HTTP handlers
func TracingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()
        
        // Start span from incoming request (extract parent context from headers)
        ctx, span := tracer.Start(ctx, r.URL.Path,
            trace.WithSpanKind(trace.SpanKindServer),
            trace.WithAttributes(
                attribute.String("http.method", r.Method),
                attribute.String("http.url", r.URL.String()),
                attribute.String("http.user_agent", r.UserAgent()),
            ))
        defer span.End()
        
        // Add user context if authenticated
        if userID := getUserFromSession(r); userID != "" {
            span.SetAttributes(
                attribute.String("user.id", userID),
                attribute.String("user.role", getUserRole(r)),
            )
        }
        
        // Wrap response writer to capture status code
        wrw := &responseWriter{ResponseWriter: w, statusCode: 200}
        
        // Continue request with traced context
        next.ServeHTTP(wrw, r.WithContext(ctx))
        
        // Record response attributes
        span.SetAttributes(
            attribute.Int("http.status_code", wrw.statusCode),
        )
        
        // Mark errors
        if wrw.statusCode >= 400 {
            span.SetStatus(codes.Error, fmt.Sprintf("HTTP %d", wrw.statusCode))
        }
    })
}
```

**Apply to All Routes:**
- Wrap router with TracingMiddleware
- Automatically traces all endpoints
- Zero code changes required for existing handlers

#### 2.1.2 Manual Instrumentation (Critical Operations)

**Database Queries:**
```go
func (s *PatientService) GetPatient(ctx context.Context, id string) (*Patient, error) {
    // Create child span for database operation
    ctx, span := tracer.Start(ctx, "db.query.patients",
        trace.WithAttributes(
            attribute.String("db.system", "postgresql"),
            attribute.String("db.statement", "SELECT * FROM patients WHERE id = $1"),
        ))
    defer span.End()
    
    patient, err := s.repo.GetByID(ctx, id)
    if err != nil {
        span.RecordError(err)
        span.SetStatus(codes.Error, err.Error())
        return nil, err
    }
    
    return patient, nil
}
```

**External Service Calls (Future):**
```go
func (c *HL7Client) SendMessage(ctx context.Context, msg HL7Message) error {
    ctx, span := tracer.Start(ctx, "hl7.send_message",
        trace.WithSpanKind(trace.SpanKindClient),
        trace.WithAttributes(
            attribute.String("hl7.message_type", msg.Type),
        ))
    defer span.End()
    
    // Make external call with traced context
    err := c.client.Send(ctx, msg)
    if err != nil {
        span.RecordError(err)
        span.SetStatus(codes.Error, err.Error())
    }
    return err
}
```

**Key Operations to Trace:**
- Database queries (SELECT, INSERT, UPDATE, DELETE)
- Authentication operations (login, session validation)
- Authorization checks (RBAC permission checks)
- Audit log writes
- File operations (export, import)
- Future: External API calls, HL7 integration

#### 2.1.3 Context Propagation

**Standard Go Context:**
- Use `context.Context` throughout application (already implemented in MS1-MS5)
- OpenTelemetry automatically propagates trace context through `context.Context`
- No changes required to existing context-passing patterns

**HTTP Header Propagation:**
- OpenTelemetry middleware automatically:
  - Extracts trace context from incoming HTTP headers (W3C Trace Context standard)
  - Injects trace context into outgoing HTTP requests
- Standard: `traceparent` and `tracestate` headers

**Database Connection Context:**
- Pass traced context to database operations
- Use `pgx` with context support (already in use from MS1)
- Example: `conn.QueryRow(ctx, query, args...)`

### 2.2 Trace Collection and Storage

#### 2.2.1 Collection Architecture

**Option A: Direct Export (Simple, Recommended for Start)**
```
Application (OTel SDK) → Jaeger Collector → Jaeger Storage (PostgreSQL/Memory)
```

**Option B: OpenTelemetry Collector (Future, More Flexible)**
```
Application (OTel SDK) → OTel Collector → Jaeger Backend
                                        → Prometheus (metrics)
                                        → Other backends
```

**Recommendation:** Start with Option A (direct export), migrate to Option B if need advanced processing (filtering, sampling, transformation)

#### 2.2.2 Storage Strategy

**Development/Testing:**
- Jaeger all-in-one with in-memory storage
- Zero persistence (restarts lose data)
- Fast, simple, no additional infrastructure
- Command: `docker run -d --name jaeger -p 16686:16686 -p 4318:4318 jaegertracing/all-in-one:latest`

**Production:**
- Jaeger with PostgreSQL storage
- Reuse existing PostgreSQL instance (separate database: `jaeger`)
- Schema: Jaeger provides migration scripts
- Retention: 30 days (configurable via `--span-storage.cassandra.ttl` or PostgreSQL job)

**Storage Sizing:**
- Assumption: 1000 requests/minute, 100% sampling
- Span count: ~10 spans/request = 10,000 spans/minute = 14.4M spans/day
- Storage per span: ~1-5KB (varies by attributes)
- Daily storage: 14.4M * 2KB = ~28GB/day
- 30-day retention: ~840GB (too large!)

**Conclusion:** 100% sampling not feasible for production. Must use sampling strategy (see section 2.3).

**Revised Sizing (10% sampling):**
- 1.44M spans/day
- Daily storage: ~2.8GB
- 30-day retention: ~84GB (acceptable)

### 2.3 Sampling Strategy

**Problem:** Storing 100% of traces is expensive and unnecessary. Most requests are normal; we care about errors and slow requests.

#### 2.3.1 Sampling Options

**1. Always-On Sampling (100%)**
- **Use Case:** Development, testing, debugging specific issues
- **Pros:** Complete visibility
- **Cons:** High storage cost, high overhead
- **Verdict:** Not for production

**2. Random Rate Sampling (e.g., 10%)**
- **Use Case:** Production monitoring, general performance insights
- **Pros:** Predictable overhead and storage, statistically representative
- **Cons:** Might miss rare errors
- **Configuration:** Set `0.1` (10%) in OpenTelemetry SDK
- **Verdict:** Good baseline for production

**3. Error-Based Sampling (Always trace errors)**
- **Use Case:** Always capture failed requests
- **Pros:** Never miss errors
- **Cons:** Need custom sampler implementation
- **Configuration:** Custom sampler that checks response status code
- **Verdict:** Essential for debugging

**4. Tail-Based Sampling (Decide after request completes)**
- **Use Case:** Sample based on latency or error after full trace
- **Pros:** More intelligent sampling (keep slow + error requests)
- **Cons:** Requires OpenTelemetry Collector, more complex
- **Verdict:** Future enhancement (Phase 2 if needed)

**5. Adaptive Sampling (Adjust rate based on load)**
- **Use Case:** High traffic systems
- **Pros:** Balances visibility and cost automatically
- **Cons:** Complex to implement and tune
- **Verdict:** Overkill for <1000 req/min system

#### 2.3.2 Recommended Strategy

**Production Sampling Configuration:**

```go
// Multi-stage sampler: Always trace errors, random sample others
sampler := trace.ParentBased(
    trace.TraceIDRatioBased(0.1), // 10% random sampling for normal requests
)

// In error handling middleware
if statusCode >= 400 {
    // Force sampling for this trace
    span.SetAttributes(attribute.Bool("sampled", true))
}
```

**Refined Approach:**
- **Baseline:** 10% random sampling for all requests
- **Override:** Always sample errors (status code ≥ 400)
- **Override:** Always sample slow requests (>2 seconds)
- **Result:** ~15-20% effective sampling rate (10% + errors + slow requests)

**Storage Impact:**
- 15% sampling = ~2M spans/day = ~4GB/day
- 30-day retention = ~120GB (manageable)

### 2.4 Visualization and Analysis

#### 2.4.1 Jaeger UI (Primary for Trace Inspection)

**Use Cases:**
- **Trace Search:** Find specific requests by trace ID, service, operation, duration
- **Trace Details:** View full request flow with timing breakdown
- **Service Dependencies:** Visualize service call graph (future: microservices)
- **Error Investigation:** Drill into failed requests with full context

**Access:**
- URL: `http://localhost:16686` (or production domain)
- Authentication: Can add reverse proxy authentication (Nginx + basic auth)
- Role-based access: Admin, Operations roles only (configure in Nginx)

**Key Features:**
- Trace timeline view (waterfall chart)
- Span details with attributes and events
- Comparison mode (compare two traces)
- Search by tags (user.id, http.status_code, etc.)

#### 2.4.2 Grafana Integration (Aggregate Metrics)

**Use Cases:**
- **Performance Dashboards:** Request duration percentiles, throughput
- **Error Rate Monitoring:** Track error rates over time
- **SLO Tracking:** Monitor service level objectives (latency < 200ms, error rate < 1%)

**Configuration:**
1. Add Jaeger data source to Grafana
2. Create dashboards:
   - **Request Performance:** P50, P95, P99 latency by endpoint
   - **Error Rates:** 5xx errors, 4xx errors by endpoint
   - **Top Endpoints:** Most called, slowest, highest error rate
   - **User Activity:** Requests per user role

**Integration with Prometheus:**
- OpenTelemetry SDK can export metrics to Prometheus
- Metrics: Request count, duration histogram, error count
- Use existing Prometheus + Grafana setup from MS4
- Unified dashboard: Application metrics + trace links

**Trace-to-Metrics Linking:**
- Grafana can link from metric spike to Jaeger trace
- Click on anomaly in graph → "View Traces" → Jump to Jaeger with time range
- Powerful for root cause analysis

#### 2.4.3 Recommended Workflow

**Daily Monitoring:**
- Use Grafana dashboards (aggregate view)
- Monitor key metrics: Latency, error rate, throughput
- Alerting via Prometheus Alertmanager

**Investigation:**
- Anomaly detected in Grafana → Jump to Jaeger
- Search for traces in time window with specific attributes
- Drill into trace details to identify bottleneck or error cause

**Debugging:**
- Specific user report issue → Search Jaeger by user.id
- Performance issue → Search by slow traces (duration > 2s)
- Error investigation → Search by error status code

---

## 3. Error Tracking and Aggregation

### 3.1 Error Capture Strategy

#### 3.1.1 Sources of Errors

**1. HTTP Errors (4xx, 5xx status codes)**
- Captured by tracing middleware automatically
- Includes: Request path, method, user, status code

**2. Application Panics**
- Requires panic recovery middleware
- Capture: Stack trace, goroutine info, request context

**3. Database Errors**
- Connection failures, query errors, constraint violations
- Capture: Query (sanitized), parameters (redacted), error message

**4. Business Logic Errors**
- Validation failures, authorization denials
- Capture: Error message, user context, resource attempted

#### 3.1.2 Error Attributes to Capture

**Standard Fields:**
- `error.type`: Error category (e.g., "DatabaseError", "AuthorizationError", "ValidationError")
- `error.message`: Human-readable error message
- `error.stack_trace`: Full stack trace (for panics and unexpected errors)
- `error.fingerprint`: Hash of error location for grouping (file:line)

**Context Fields:**
- `request.id`: Trace ID (links to full trace in Jaeger)
- `request.path`: HTTP endpoint
- `request.method`: HTTP method
- `user.id`: User who triggered error (if authenticated)
- `user.role`: User role
- `timestamp`: When error occurred

**Example Error Record:**
```json
{
  "error_type": "DatabaseError",
  "error_message": "pq: duplicate key violates unique constraint \"patients_mrn_key\"",
  "error_fingerprint": "sha256(internal/repository/patient.go:123)",
  "stack_trace": "goroutine 42 [running]: ...",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "request_path": "/api/patients",
  "request_method": "POST",
  "user_id": "user_uuid",
  "user_role": "Doctor",
  "timestamp": "2024-12-06T10:30:45Z"
}
```

### 3.2 Error Storage and Aggregation

#### 3.2.1 Storage Schema

**PostgreSQL Table: `errors`**
```sql
CREATE TABLE errors (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    error_type VARCHAR(100) NOT NULL,
    error_message TEXT NOT NULL,
    error_fingerprint VARCHAR(64) NOT NULL, -- For grouping similar errors
    stack_trace TEXT,
    
    -- Request context
    trace_id VARCHAR(32), -- Links to Jaeger trace
    span_id VARCHAR(16),
    request_path VARCHAR(255),
    request_method VARCHAR(10),
    
    -- User context
    user_id UUID,
    user_role VARCHAR(50),
    
    -- Timestamps
    occurred_at TIMESTAMP NOT NULL DEFAULT NOW(),
    
    -- Aggregation fields (updated via trigger or application)
    first_seen TIMESTAMP,
    last_seen TIMESTAMP,
    occurrence_count INTEGER DEFAULT 1,
    
    -- Indexing for fast queries
    INDEX idx_errors_fingerprint (error_fingerprint),
    INDEX idx_errors_type (error_type),
    INDEX idx_errors_occurred_at (occurred_at),
    INDEX idx_errors_user (user_id)
);
```

**Aggregation Table: `error_groups`**
```sql
CREATE TABLE error_groups (
    fingerprint VARCHAR(64) PRIMARY KEY,
    error_type VARCHAR(100) NOT NULL,
    error_message_template TEXT NOT NULL, -- Example message
    stack_trace TEXT, -- Stack trace from first occurrence
    
    first_seen TIMESTAMP NOT NULL,
    last_seen TIMESTAMP NOT NULL,
    occurrence_count INTEGER NOT NULL,
    
    status VARCHAR(20) DEFAULT 'active', -- active, resolved, ignored
    resolved_at TIMESTAMP,
    resolved_by UUID, -- User who resolved
    
    INDEX idx_error_groups_last_seen (last_seen),
    INDEX idx_error_groups_status (status)
);
```

#### 3.2.2 Aggregation Logic

**On New Error:**
1. Calculate fingerprint: `SHA256(file:line_number)` or `SHA256(error_type + sanitized_message)`
2. Check if fingerprint exists in `error_groups`:
   - **Exists:** Update `last_seen`, increment `occurrence_count`, insert into `errors` table
   - **New:** Create new group in `error_groups`, insert into `errors` table

**Example Implementation:**
```go
func (s *ErrorTrackingService) RecordError(ctx context.Context, err error, reqCtx RequestContext) error {
    fingerprint := calculateFingerprint(err)
    
    // Upsert error group
    _, _ = s.db.Exec(ctx, `
        INSERT INTO error_groups (fingerprint, error_type, error_message_template, first_seen, last_seen, occurrence_count, stack_trace)
        VALUES ($1, $2, $3, NOW(), NOW(), 1, $4)
        ON CONFLICT (fingerprint) DO UPDATE SET
            last_seen = NOW(),
            occurrence_count = error_groups.occurrence_count + 1
    `, fingerprint, err.Type(), err.Message(), err.StackTrace())
    
    // Insert individual error occurrence
    _, _ = s.db.Exec(ctx, `
        INSERT INTO errors (error_fingerprint, error_type, error_message, stack_trace, trace_id, request_path, user_id, user_role)
        VALUES ($1, $2, $3, $4, $5, $6, $7, $8)
    `, fingerprint, err.Type(), err.Message(), err.StackTrace(), reqCtx.TraceID, reqCtx.Path, reqCtx.UserID, reqCtx.Role)
    
    return nil
}
```

### 3.3 Integration with Logging and Tracing

**Unified Error Handling:**
1. **Structured Logging:** Log error with structured fields (JSON format)
2. **Tracing:** Mark span with error status, attach error attributes
3. **Error Tracking:** Store in `errors` table for aggregation
4. **Metrics:** Increment Prometheus error counter

**Example Middleware:**
```go
func ErrorHandlingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()
        span := trace.SpanFromContext(ctx)
        
        defer func() {
            if recovered := recover(); recovered != nil {
                err := fmt.Errorf("panic: %v", recovered)
                stack := debug.Stack()
                
                // 1. Log error
                logger.Error("request panic",
                    "error", err,
                    "stack", string(stack),
                    "trace_id", span.SpanContext().TraceID(),
                )
                
                // 2. Mark span as error
                span.RecordError(err)
                span.SetStatus(codes.Error, "panic")
                
                // 3. Store in error tracking
                errorTracker.RecordError(ctx, &PanicError{
                    Message: err.Error(),
                    Stack: string(stack),
                }, extractRequestContext(r))
                
                // 4. Increment Prometheus counter
                errorCounter.WithLabelValues("panic", r.URL.Path).Inc()
                
                // 5. Return 500 to client
                http.Error(w, "Internal Server Error", 500)
            }
        }()
        
        next.ServeHTTP(w, r)
    })
}
```

### 3.4 Alert Thresholds

**Immediate Alerts (Critical):**
- **Any panic/500 error:** Alert immediately (indicates application bug)
- **Database connection failure:** Alert immediately (system unavailable)
- **Authentication system failure:** Alert immediately (security-critical)

**Threshold Alerts (Warning):**
- **Error rate >5% for any endpoint:** Alert if sustained over 5 minutes
- **New error type introduced:** Alert on first occurrence of new fingerprint
- **Error spike:** Alert if error count increases 3x over 10-minute moving average

**Prometheus Alert Rules:**
```yaml
groups:
  - name: error_tracking
    interval: 30s
    rules:
      # Critical: Any 500 error
      - alert: ApplicationPanic
        expr: increase(http_requests_total{status="500"}[1m]) > 0
        for: 0m
        labels:
          severity: critical
        annotations:
          summary: "Application panic detected"
          description: "{{ $value }} panics in last minute"
      
      # Warning: High error rate
      - alert: HighErrorRate
        expr: (sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))) > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Error rate above 5%"
          description: "Current error rate: {{ $value | humanizePercentage }}"
      
      # Warning: Database errors
      - alert: DatabaseErrors
        expr: increase(database_errors_total[5m]) > 10
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Database errors detected"
          description: "{{ $value }} database errors in last 5 minutes"
```

**Notification Channels:**
- Email: Operations team, on-call engineer
- Integration: Alertmanager → Email (using existing notification system from MS4)
- Future: SMS, PagerDuty, Slack (if needed)

---

## 4. Health Check System

### 4.1 Health Check Endpoints Design

#### 4.1.1 Endpoint Definitions

**1. Liveness Probe: `/health/live`**

**Purpose:** Is the application process running?

**Checks:**
- HTTP server is responding
- No deadlocks (can process requests)

**Response:**
- **200 OK:** Application is alive
- **No response:** Application is dead (systemd should restart)

**Use Case:** systemd watchdog, Kubernetes liveness probe

**Implementation:**
```go
func LivenessHandler(w http.ResponseWriter, r *http.Request) {
    // Simple check: If this handler runs, app is alive
    w.WriteHeader(http.StatusOK)
    w.Write([]byte(`{"status":"alive","timestamp":"` + time.Now().Format(time.RFC3339) + `"}`))
}
```

---

**2. Readiness Probe: `/health/ready`**

**Purpose:** Can the application handle requests?

**Checks:**
- Database connection (can execute simple query)
- Critical dependencies available (filesystem writable, etc.)
- Application initialization complete

**Response:**
- **200 OK:** Application is ready to serve traffic
- **503 Service Unavailable:** Application is alive but not ready (don't send traffic)

**Use Case:** Load balancer health checks, Kubernetes readiness probe

**Implementation:**
```go
func ReadinessHandler(healthChecker *HealthChecker) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
        defer cancel()
        
        checks := make(map[string]string)
        allHealthy := true
        
        // Check 1: Database
        if err := healthChecker.CheckDatabase(ctx); err != nil {
            checks["database"] = "unhealthy: " + err.Error()
            allHealthy = false
        } else {
            checks["database"] = "healthy"
        }
        
        // Check 2: Filesystem
        if err := healthChecker.CheckFilesystem(ctx); err != nil {
            checks["filesystem"] = "unhealthy: " + err.Error()
            allHealthy = false
        } else {
            checks["filesystem"] = "healthy"
        }
        
        // Response
        status := http.StatusOK
        if !allHealthy {
            status = http.StatusServiceUnavailable
        }
        
        response := map[string]interface{}{
            "status": map[string]bool{"ready": allHealthy},
            "checks": checks,
            "timestamp": time.Now().Format(time.RFC3339),
        }
        
        w.Header().Set("Content-Type", "application/json")
        w.WriteHeader(status)
        json.NewEncoder(w).Encode(response)
    }
}
```

---

**3. Startup Probe: `/health/startup`**

**Purpose:** Has the application finished initialization?

**Checks:**
- Database migrations complete
- Caches warmed
- Configuration loaded

**Response:**
- **200 OK:** Application has started successfully
- **503 Service Unavailable:** Still starting

**Use Case:** Kubernetes startup probe (longer timeout than liveness)

**Implementation:**
```go
func StartupHandler(app *Application) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        if !app.IsStartupComplete() {
            w.WriteHeader(http.StatusServiceUnavailable)
            w.Write([]byte(`{"status":"starting"}`))
            return
        }
        
        w.WriteHeader(http.StatusOK)
        w.Write([]byte(`{"status":"started"}`))
    }
}
```

### 4.2 Health Check Implementation

#### 4.2.1 What to Check

**Application Layer:**
- ✅ HTTP server responding (liveness)
- ✅ Goroutines not deadlocked (implicit in liveness)

**Database Layer:**
- ✅ Connection pool has available connections
- ✅ Can execute simple query: `SELECT 1` or `SELECT NOW()`
- ⚠️ Check response time (<100ms expected)

**Filesystem Layer:**
- ✅ Required directories exist and are writable
- ✅ Disk space available (>10% free recommended)
- Example: Check export directory, log directory

**External Services (Future):**
- ⚠️ HL7 integration endpoint reachable (if implemented)
- ⚠️ External EHR API available (if implemented)

**Example Health Checker:**
```go
type HealthChecker struct {
    db *pgxpool.Pool
    exportDir string
}

func (hc *HealthChecker) CheckDatabase(ctx context.Context) error {
    // Try to execute simple query with timeout
    var result int
    err := hc.db.QueryRow(ctx, "SELECT 1").Scan(&result)
    if err != nil {
        return fmt.Errorf("database query failed: %w", err)
    }
    
    // Check pool stats
    stats := hc.db.Stat()
    if stats.AcquireCount() > 0 && stats.IdleConns() == 0 {
        return fmt.Errorf("database pool exhausted")
    }
    
    return nil
}

func (hc *HealthChecker) CheckFilesystem(ctx context.Context) error {
    // Check if export directory is writable
    testFile := filepath.Join(hc.exportDir, ".health_check")
    
    if err := os.WriteFile(testFile, []byte("test"), 0644); err != nil {
        return fmt.Errorf("filesystem not writable: %w", err)
    }
    
    os.Remove(testFile) // Clean up
    
    // Check disk space (optional, more complex)
    // Could use syscall.Statfs on Unix or similar
    
    return nil
}
```

### 4.3 Check Frequency

**Internal Health Checks (Background Goroutine):**
- **Frequency:** Every 30 seconds (matches FR5.1)
- **Purpose:** Internal monitoring, Prometheus metrics
- **Action:** Update health status metrics, log warnings

**External Health Endpoints:**
- **Frequency:** On-demand (called by monitoring tools)
- **Purpose:** systemd watchdog, load balancer, monitoring
- **Action:** Return current health status

**systemd Watchdog (Liveness):**
- **Frequency:** Every 30 seconds (application reports to systemd)
- **Purpose:** Detect deadlocks, hangs
- **Action:** systemd restarts if no report received

### 4.4 Integration Options

#### 4.4.1 Option 1: systemd Integration (Recommended)

**Configuration: `clinic-emr.service`**
```ini
[Unit]
Description=Clinic EMR Application
After=network.target postgresql.service

[Service]
Type=notify
ExecStart=/usr/local/bin/clinic-emr
Restart=on-failure
RestartSec=10s

# Restart limits (5 attempts in 5 minutes)
StartLimitBurst=5
StartLimitIntervalSec=300

# Watchdog configuration
WatchdogSec=60s
NotifyAccess=main

User=clinic-emr
Group=clinic-emr
WorkingDirectory=/var/lib/clinic-emr

Environment="PORT=8080"
Environment="DATABASE_URL=postgresql://..."

[Install]
WantedBy=multi-user.target
```

**Application Watchdog Reporting:**
```go
import "github.com/coreos/go-systemd/v22/daemon"

func startWatchdog() {
    interval, err := daemon.SdWatchdogEnabled(false)
    if err != nil || interval == 0 {
        // Not running under systemd or watchdog not enabled
        return
    }
    
    // Report health every interval/2 (more frequent than timeout)
    ticker := time.NewTicker(interval / 2)
    go func() {
        for range ticker.C {
            if isApplicationHealthy() {
                daemon.SdNotify(false, daemon.SdNotifyWatchdog)
            }
        }
    }()
}

func isApplicationHealthy() bool {
    // Check if application can process requests
    // If deadlocked or hung, this would not return true
    return true // Simple check: if this code runs, app is alive
}
```

**Advantages:**
- Native integration with Ubuntu systemd
- Automatic restart on failure
- No additional services needed
- Well-tested, production-proven

---

#### 4.4.2 Option 2: Standalone Health Check Service

**Implementation:**
- Separate goroutine running health checks
- Exposes metrics to Prometheus
- No systemd dependency (useful for Windows dev)

**Example:**
```go
func StartHealthCheckService(checker *HealthChecker) {
    ticker := time.NewTicker(30 * time.Second)
    
    go func() {
        for range ticker.C {
            ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
            
            // Run checks
            dbHealthy := checker.CheckDatabase(ctx) == nil
            fsHealthy := checker.CheckFilesystem(ctx) == nil
            
            // Update Prometheus metrics
            healthCheckGauge.WithLabelValues("database").Set(boolToFloat(dbHealthy))
            healthCheckGauge.WithLabelValues("filesystem").Set(boolToFloat(fsHealthy))
            
            // Log warnings
            if !dbHealthy {
                logger.Warn("database health check failed")
            }
            
            cancel()
        }
    }()
}
```

**Advantages:**
- Cross-platform (works on Windows dev environment)
- More flexible (custom health check logic)
- Integrates with Prometheus directly

---

#### 4.4.3 Recommendation

**Use Both:**
1. **systemd integration** for production Ubuntu deployment (watchdog, automatic restart)
2. **Standalone service** for cross-platform compatibility and Prometheus metrics

**Rationale:**
- systemd provides OS-level reliability (restarts, monitoring)
- Standalone service provides application-level metrics (Prometheus integration)
- Both are complementary, not exclusive

### 4.5 Prometheus Integration

**Metrics to Export:**
```go
var (
    healthCheckGauge = promauto.NewGaugeVec(
        prometheus.GaugeOpts{
            Name: "health_check_status",
            Help: "Health check status (1 = healthy, 0 = unhealthy)",
        },
        []string{"check_name"},
    )
    
    healthCheckDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name: "health_check_duration_seconds",
            Help: "Health check duration",
            Buckets: prometheus.DefBuckets,
        },
        []string{"check_name"},
    )
)
```

**Grafana Dashboard:**
- Panel: Health Status (green/red indicators)
- Panel: Health Check Duration (line graph)
- Panel: Health Check History (heatmap)

---

## 5. Self-Healing Capabilities

### 5.1 Automatic Restart Strategy

#### 5.1.1 systemd Restart Configuration

**Core Configuration:**
```ini
[Service]
Restart=on-failure        # Restart only on non-zero exit codes or signals
RestartSec=10s           # Wait 10 seconds before restarting

# Restart rate limiting
StartLimitBurst=5        # Allow up to 5 restarts
StartLimitIntervalSec=300 # In a 5-minute window

# After 5 failures in 5 minutes, systemd gives up and sets unit to "failed" state
```

**Restart Triggers:**
- Application exits with non-zero code (crash, panic)
- Application killed by signal (SIGKILL, SIGSEGV)
- Watchdog timeout (no health report within WatchdogSec)

**Not Restarted:**
- Clean exit (exit code 0)
- Stopped manually (`systemctl stop`)
- Disabled unit

#### 5.1.2 Restart Backoff Strategy

**systemd Built-in Backoff:**
- Exponential backoff not built-in to basic systemd
- Alternative: Use `RestartSec=10s` (constant delay)
- For exponential backoff, would need wrapper script (overkill)

**Recommended:**
- **Fixed delay:** 10 seconds (simple, predictable)
- **Burst limit:** 5 attempts in 5 minutes
- **Rationale:** If 5 restarts don't fix the issue, human intervention needed

#### 5.1.3 Restart Attempt Limits

**Limit Rationale:**
- Prevents infinite restart loops (e.g., bad configuration, missing database)
- After limit reached, systemd sets unit to "failed" state
- Administrator alerted via monitoring

**Configuration:**
```ini
StartLimitBurst=5
StartLimitIntervalSec=300
StartLimitAction=none     # Default: stop trying after limit reached
```

**Reset Restart Counter:**
- Automatically resets after `StartLimitIntervalSec` (5 minutes)
- Or manually: `systemctl reset-failed clinic-emr`

**Notification on Limit Reached:**
- Prometheus alert: `systemd_unit_state{name="clinic-emr",state="failed"} == 1`
- Alertmanager sends email to operations team

### 5.2 Graceful Shutdown

**Requirement:** Application must handle SIGTERM gracefully to avoid data corruption and incomplete requests.

**Implementation:**
```go
func main() {
    // Setup signal handling
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, os.Interrupt, syscall.SIGTERM)
    
    // Start HTTP server
    server := &http.Server{Addr: ":8080", Handler: router}
    go func() {
        if err := server.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatal(err)
        }
    }()
    
    // Wait for shutdown signal
    <-sigChan
    log.Info("Shutdown signal received, starting graceful shutdown")
    
    // Graceful shutdown with timeout
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    
    // 1. Stop accepting new requests
    if err := server.Shutdown(ctx); err != nil {
        log.Error("Server shutdown error", "error", err)
    }
    
    // 2. Close database connections
    dbPool.Close()
    
    // 3. Flush pending audit logs, traces, metrics
    flushPendingData()
    
    log.Info("Graceful shutdown complete")
}
```

**systemd Configuration:**
```ini
[Service]
TimeoutStopSec=30s  # Wait up to 30 seconds for graceful shutdown
KillMode=mixed      # First SIGTERM, then SIGKILL to remaining processes
```

### 5.3 Self-Healing Scenarios

#### 5.3.1 Scenario 1: Application Panic

**Trigger:** Unhandled panic in goroutine

**Detection:**
- Panic recovery middleware catches panic
- Logs panic with stack trace
- Application may continue (if panic in handler) or exit (if panic in main goroutine)

**Self-Healing:**
- If panic causes exit: systemd detects exit, restarts after 10 seconds
- If panic isolated to request: Request fails, but application continues

**Prevention:**
- Use panic recovery middleware for all handlers
- Proper error handling (avoid panics)

---

#### 5.3.2 Scenario 2: Database Connection Lost

**Trigger:** Network issue, PostgreSQL restart, connection timeout

**Detection:**
- Database query returns connection error
- Health check fails (`/health/ready` returns 503)

**Self-Healing:**
- **Connection Pool:** `pgx` connection pool auto-reconnects
- If repeated failures: Health check fails, watchdog triggers restart
- After restart: New connections established

**Prevention:**
- Use connection pool with health checks
- Set connection timeouts and retry logic
- Alerting on database connection errors

---

#### 5.3.3 Scenario 3: Memory Leak

**Trigger:** Gradual memory growth due to bug (e.g., goroutine leak, unbounded cache)

**Detection:**
- Prometheus metric: `go_memstats_alloc_bytes` increasing
- Alert: Memory usage >80% of system memory

**Self-Healing:**
- **Short-term:** systemd restart frees memory (temporary fix)
- **Long-term:** Fix memory leak in code (permanent fix)

**Prevention:**
- Memory profiling in development (pprof)
- Monitoring memory metrics in production
- Code review for goroutine leaks

---

#### 5.3.4 Scenario 4: Deadlock

**Trigger:** Mutual deadlock between goroutines

**Detection:**
- Application stops processing requests (but process still running)
- Watchdog timeout: Application doesn't report health to systemd

**Self-Healing:**
- systemd detects watchdog timeout (no report within 60 seconds)
- systemd sends SIGTERM, then SIGKILL
- systemd restarts application

**Prevention:**
- Avoid circular lock dependencies
- Use `context.Context` with timeouts
- Testing for deadlocks (race detector: `go test -race`)

### 5.4 Notification on Restart Events

**Integration with Prometheus Alertmanager:**

**Alert Rule:**
```yaml
groups:
  - name: self_healing
    interval: 30s
    rules:
      # Alert on application restart
      - alert: ApplicationRestarted
        expr: changes(process_start_time_seconds[5m]) > 0
        for: 0m
        labels:
          severity: warning
        annotations:
          summary: "Application restarted"
          description: "clinic-emr restarted at {{ $value | humanizeTimestamp }}"
      
      # Alert on restart limit reached
      - alert: RestartLimitReached
        expr: systemd_unit_state{name="clinic-emr",state="failed"} == 1
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Application restart limit reached"
          description: "clinic-emr failed after multiple restart attempts"
```

**Notification Content:**
- Subject: "[ALERT] Clinic EMR Application Restarted"
- Body:
  - Timestamp of restart
  - Restart count in last hour
  - Last error from logs (if available)
  - Link to Grafana dashboard
  - Link to Jaeger traces (last 10 minutes)

**Notification Channels:**
- Email: operations@clinic.example.com
- Future: SMS for critical alerts, Slack integration

---

## 6. Circuit Breaker Pattern

### 6.1 Use Cases

**When to Use Circuit Breaker:**

**External Dependencies (Primary Use Case):**
- ✅ External HL7 integration endpoint (future feature)
- ✅ External EHR API calls (future feature)
- ✅ Email/SMS notification services
- ✅ Payment gateway (future feature)

**Internal Services:**
- ⚠️ Database: Use connection pool + retry instead (not typical circuit breaker use case)
- ❌ Internal function calls: Overkill, use normal error handling

**Current System Status:**
- **Currently:** No external dependencies (self-contained system)
- **Future (MS7+):** HL7 integration, external EHR interoperability

**Recommendation:** Implement circuit breaker pattern and interface now, but only apply to future external integrations. Demonstrates operational maturity and prepares for future features.

### 6.2 Circuit Breaker States

**State Machine:**

```
         ┌─────────────┐
         │   CLOSED    │ (Normal operation, requests flow through)
         │             │
         └──────┬──────┘
                │ Failure threshold reached (5 failures or 50% error rate)
                ▼
         ┌─────────────┐
         │    OPEN     │ (Failing fast, block all requests)
         │             │
         └──────┬──────┘
                │ Timeout expired (30 seconds)
                ▼
         ┌─────────────┐
         │  HALF_OPEN  │ (Allow test requests)
         │             │
         └──────┬──────┘
                │
       Success │        │ Failure
                ▼        ▼
           CLOSED      OPEN
```

**State Descriptions:**

**CLOSED (Normal):**
- All requests pass through to dependency
- Failures tracked (count or percentage)
- Transition to OPEN if failure threshold reached

**OPEN (Failing Fast):**
- All requests immediately fail without calling dependency
- Prevents cascading failures, reduces load on failing service
- After timeout (e.g., 30 seconds), transition to HALF_OPEN

**HALF_OPEN (Testing):**
- Allow limited test requests (e.g., next 2 requests)
- If succeed: Transition to CLOSED (service recovered)
- If fail: Transition back to OPEN (service still down)

### 6.3 Failure Thresholds

**Recommended Thresholds:**

**Closed → Open:**
- **Consecutive failures:** 5 failures in a row, OR
- **Error rate:** 50% error rate over last 10 requests (minimum 10 requests)
- **Timeout:** Any request taking >5 seconds counts as failure

**Rationale:**
- 5 consecutive failures: Likely persistent issue (not transient)
- 50% error rate: Service is degraded but not completely down
- 10 request minimum: Avoid opening circuit due to low sample size

**Open → Half-Open:**
- **Timeout:** 30 seconds (allow time for service to recover)
- **Backoff:** Can increase timeout exponentially (30s, 60s, 120s) on repeated failures

**Half-Open → Closed:**
- **Success threshold:** 2 consecutive successful requests
- **Rationale:** Service appears recovered, resume normal operation

**Half-Open → Open:**
- **Failure threshold:** Any single failure
- **Rationale:** Service still unhealthy, don't risk more failures

### 6.4 Implementation Approach

#### 6.4.1 Option 1: Use Library (Recommended)

**Library:** `github.com/sony/gobreaker`

**Advantages:**
- ✅ Well-tested, production-proven
- ✅ MIT license (compatible)
- ✅ Simple API
- ✅ Configurable thresholds and timeouts
- ✅ Callback hooks (logging, metrics)

**Example Usage:**
```go
import "github.com/sony/gobreaker"

// Configure circuit breaker
cb := gobreaker.NewCircuitBreaker(gobreaker.Settings{
    Name:        "HL7_Integration",
    MaxRequests: 2,  // Max requests in HALF_OPEN state
    Interval:    0,  // Rolling window for error rate (0 = count consecutive)
    Timeout:     30 * time.Second, // Open → Half-Open timeout
    
    ReadyToTrip: func(counts gobreaker.Counts) bool {
        // Open circuit if 5 consecutive failures OR 50% error rate (min 10 requests)
        failureRatio := float64(counts.TotalFailures) / float64(counts.Requests)
        return counts.ConsecutiveFailures >= 5 || 
               (counts.Requests >= 10 && failureRatio >= 0.5)
    },
    
    OnStateChange: func(name string, from gobreaker.State, to gobreaker.State) {
        // Log state changes
        logger.Info("circuit breaker state change",
            "name", name,
            "from", from,
            "to", to,
        )
        
        // Update Prometheus metric
        circuitBreakerState.WithLabelValues(name).Set(float64(to))
    },
})

// Use circuit breaker
result, err := cb.Execute(func() (interface{}, error) {
    return hl7Client.SendMessage(msg)
})

if err != nil {
    if err == gobreaker.ErrOpenState {
        // Circuit breaker is open, failing fast
        return nil, fmt.Errorf("HL7 integration unavailable")
    }
    return nil, err
}
```

---

#### 6.4.2 Option 2: Custom Implementation

**Advantages:**
- Full control over logic
- No external dependency
- Learning exercise

**Disadvantages:**
- More code to maintain
- Potential bugs (edge cases)
- Reinventing wheel

**Recommendation:** Use library (`gobreaker`) unless specific customization needed.

### 6.5 Fallback Strategies

**When Circuit Breaker is OPEN (Dependency Unavailable):**

**Strategy 1: Return Cached Data (Read Operations)**
- Use case: Fetching reference data from external EHR
- Fallback: Return last known good data with staleness warning
- Example: "Data from cache (5 minutes old)"

**Strategy 2: Queue for Later (Write Operations)**
- Use case: Sending HL7 message to external system
- Fallback: Store in local queue, retry when circuit closes
- Example: "Message queued, will send when service recovers"

**Strategy 3: Degrade Gracefully (Optional Features)**
- Use case: Non-critical features (email notifications, analytics)
- Fallback: Skip feature, log warning, continue operation
- Example: "Email notification skipped (service unavailable)"

**Strategy 4: Return Error (Critical Operations)**
- Use case: Critical operations with no alternative
- Fallback: Return clear error message to user
- Example: "External EHR unavailable, please try again later"

**Example Implementation:**
```go
func (s *HL7Service) SendMessage(msg HL7Message) error {
    result, err := s.circuitBreaker.Execute(func() (interface{}, error) {
        return s.client.Send(msg)
    })
    
    if err == gobreaker.ErrOpenState {
        // Circuit open: Queue message for later retry
        s.messageQueue.Enqueue(msg)
        return fmt.Errorf("HL7 service unavailable, message queued for retry")
    }
    
    if err != nil {
        // Other error: Return to caller
        return fmt.Errorf("failed to send HL7 message: %w", err)
    }
    
    return nil
}
```

### 6.6 Monitoring and Metrics

**Prometheus Metrics:**
```go
var (
    circuitBreakerState = promauto.NewGaugeVec(
        prometheus.GaugeOpts{
            Name: "circuit_breaker_state",
            Help: "Circuit breaker state (0=closed, 1=half_open, 2=open)",
        },
        []string{"name"},
    )
    
    circuitBreakerRequests = promauto.NewCounterVec(
        prometheus.CounterOpts{
            Name: "circuit_breaker_requests_total",
            Help: "Total requests through circuit breaker",
        },
        []string{"name", "state", "outcome"},
    )
)
```

**Grafana Dashboard:**
- Panel: Circuit Breaker State (time series, color-coded)
- Panel: Request Success Rate (line graph)
- Panel: State Changes (annotation markers)

**Alerts:**
```yaml
- alert: CircuitBreakerOpen
  expr: circuit_breaker_state > 0
  for: 1m
  labels:
    severity: warning
  annotations:
    summary: "Circuit breaker {{ $labels.name }} is open"
    description: "Dependency is failing, requests are being blocked"
```

---

## 7. Deployment Automation

### 7.1 Deployment Constraints

**Current Infrastructure:**
- Single Ubuntu server (production)
- Single PostgreSQL instance
- No load balancer (direct Nginx → application)
- No container orchestration (native systemd)

**Resource Constraints:**
- Cannot easily run 2 full application instances simultaneously (memory/CPU limited)
- No separate staging environment (development is Windows, production is Ubuntu)

**Goal:** Zero-downtime or near-zero-downtime deployments with automated rollback.

### 7.2 Blue-Green Deployment

#### 7.2.1 Concept

**Standard Blue-Green:**
- **Blue environment:** Currently running production version
- **Green environment:** New version deployed alongside blue
- **Switch:** Route traffic from blue to green (instant cutover)
- **Rollback:** Route traffic back to blue if issues detected

**Resource Requirement:**
- Need to run BOTH environments simultaneously (2x resources)
- Need load balancer or reverse proxy to switch traffic

#### 7.2.2 Feasibility for Single-Server Deployment

**Option 1: Separate Server (Not Feasible)**
- Requires second physical/virtual machine
- **Verdict:** Outside current resource constraints

**Option 2: Port-Based on Single Server (Feasible with Limitations)**
- Run old version on port 8080 (blue)
- Deploy new version on port 8081 (green)
- Nginx switches upstream from 8080 to 8081
- After verification, stop blue (port 8080)

**Configuration Example:**
```nginx
upstream app_blue {
    server localhost:8080;
}

upstream app_green {
    server localhost:8081;
}

upstream app_active {
    server localhost:8080;  # Initially points to blue
}

server {
    listen 443 ssl;
    location / {
        proxy_pass http://app_active;
    }
}
```

**Switch Process:**
1. Deploy new version on port 8081, start service
2. Wait for health checks to pass on 8081
3. Update Nginx config: `app_active` → `localhost:8081`
4. Reload Nginx: `nginx -s reload` (zero-downtime)
5. Monitor for errors
6. If OK: Stop service on 8080 (blue)
7. If ERROR: Revert Nginx config to 8080, reload (rollback)

**Challenges:**
- **Resource overhead:** Running two instances doubles memory/CPU usage (even briefly)
- **Database migrations:** Must be backward-compatible (blue still running during green deployment)
- **Session handling:** Existing sessions on port 8080 may be disrupted on switch

**Verdict:** **Possible but requires careful resource management and backward-compatible migrations.**

#### 7.2.3 Recommendation for Blue-Green

**Current Milestone:** **Should-Have (Not Must-Have)**

**Rationale:**
- Resource constraints make it challenging on single server
- Canary deployment (see next section) is more practical for single-server
- Blue-green is valuable for future multi-server deployment

**Implementation Priority:** Medium (Phase 3 or future milestone if resources available)

### 7.3 Canary Deployment

#### 7.3.1 Concept

**Canary Deployment:**
- Deploy new version to small percentage of traffic (e.g., 10%)
- Monitor metrics (error rate, latency)
- Gradually increase percentage if healthy (10% → 50% → 100%)
- Rollback if issues detected

**Advantages over Blue-Green:**
- Lower resource requirement (only small percentage needs new version)
- Gradual rollout reduces blast radius of bugs
- Real user validation before full deployment

#### 7.3.2 Feasibility for Single-Server Deployment

**Implementation: Nginx Weighted Upstreams**

**Configuration:**
```nginx
upstream app_stable {
    server localhost:8080 weight=9;  # 90% traffic
}

upstream app_canary {
    server localhost:8081 weight=1;  # 10% traffic
}

upstream app_combined {
    server localhost:8080 weight=9;
    server localhost:8081 weight=1;
}

server {
    listen 443 ssl;
    location / {
        proxy_pass http://app_combined;
    }
}
```

**Deployment Process:**

**Phase 1: Initial Canary (10%)**
1. Start new version on port 8081
2. Wait for health checks to pass
3. Update Nginx: 90% → 8080, 10% → 8081
4. Reload Nginx
5. Monitor for 10-30 minutes

**Phase 2: Increase Canary (50%)**
6. If metrics OK: Update Nginx to 50/50 split
7. Reload Nginx
8. Monitor for 10-30 minutes

**Phase 3: Full Rollout (100%)**
9. If metrics OK: Update Nginx to 100% → 8081
10. Reload Nginx
11. Stop service on 8080

**Rollback (Any Phase):**
- Update Nginx: 100% → 8080 (stable version)
- Reload Nginx
- Stop service on 8081 (canary)

#### 7.3.3 Traffic Splitting Mechanism

**Option 1: Nginx Weighted Upstreams (Recommended)**
- Built-in Nginx feature
- Simple configuration
- No additional software

**Option 2: Nginx `split_clients` Directive**
- More precise percentage control
- Based on request variable (IP, cookie, random)

**Example:**
```nginx
split_clients "${remote_addr}" $backend {
    10%     canary;
    *       stable;
}

upstream stable {
    server localhost:8080;
}

upstream canary {
    server localhost:8081;
}

server {
    location / {
        proxy_pass http://$backend;
    }
}
```

**Verdict:** **Weighted upstreams simpler for basic canary; `split_clients` for more control.**

#### 7.3.4 Recommendation for Canary

**Current Milestone:** **Should-Have (High Priority)**

**Rationale:**
- Practical for single-server deployment
- Lower resource overhead than blue-green
- Gradual rollout reduces risk
- Aligns with operational maturity goals

**Implementation Priority:** High (Include in MS6 Phase 4 if time allows)

### 7.4 Automated Rollback

#### 7.4.1 Rollback Triggers

**Automated Triggers:**
1. **Health check failures:** New version fails `/health/ready` for >2 minutes
2. **Error rate threshold:** Error rate >10% (compared to <5% baseline)
3. **Restart loop:** New version restarts >3 times in 5 minutes
4. **Performance degradation:** P95 latency >2x baseline

**Manual Triggers:**
5. Operator triggers rollback script or command

#### 7.4.2 Rollback Mechanism

**Script: `rollback-deployment.sh`**
```bash
#!/bin/bash
set -e

echo "Initiating rollback to stable version..."

# 1. Update Nginx to route 100% traffic to stable (port 8080)
cat > /etc/nginx/conf.d/upstream.conf <<EOF
upstream app {
    server localhost:8080;
}
EOF

# 2. Reload Nginx (zero-downtime)
nginx -s reload

# 3. Stop canary service (port 8081)
systemctl stop clinic-emr-canary

echo "Rollback complete. All traffic routed to stable version."

# 4. Send notification
curl -X POST http://localhost:9093/api/v1/alerts \
    -d '[{"labels":{"alertname":"DeploymentRollback","severity":"warning"}}]'
```

**Integration with Monitoring:**
```yaml
# Prometheus alert rule
- alert: CanaryHighErrorRate
  expr: (sum(rate(http_requests_total{service="canary",status=~"5.."}[5m])) / sum(rate(http_requests_total{service="canary"}[5m]))) > 0.10
  for: 2m
  labels:
    severity: critical
  annotations:
    summary: "Canary deployment has high error rate"
    description: "Error rate: {{ $value | humanizePercentage }}"
```

**Alertmanager Webhook:**
- Alert triggers webhook to rollback script
- Alternative: Alertmanager sends notification, operator runs rollback manually

#### 7.4.3 Database Migration Considerations

**Challenge:** Database schema changes must be backward-compatible during rollback window.

**Strategy: Expand-Contract Pattern**

**Phase 1: Expand (Add New Schema)**
- Deploy migration that ADDS new columns/tables
- Old code ignores new columns (doesn't break)
- New code uses new columns

**Phase 2: Migrate Data**
- Background job migrates data from old to new schema
- Both schemas valid during migration

**Phase 3: Contract (Remove Old Schema)**
- After rollback window (e.g., 24 hours), remove old columns/tables
- Only after confirming new version stable

**Example:**
```sql
-- Phase 1: Expand (safe for rollback)
ALTER TABLE users ADD COLUMN phone_number VARCHAR(20);

-- Phase 2: Migrate (background job)
UPDATE users SET phone_number = old_phone WHERE phone_number IS NULL;

-- Phase 3: Contract (after rollback window)
-- ALTER TABLE users DROP COLUMN old_phone;  -- Run separately later
```

**Automated Rollback Limitation:**
- Can rollback application code
- **Cannot** rollback database migrations automatically (too risky)
- **Solution:** Reversible migrations only during canary window

#### 7.4.4 Recommendation for Automated Rollback

**Current Milestone:** **Should-Have**

**Implementation:**
- Rollback script: Must-Have (simple, low-effort)
- Automated triggering: Should-Have (requires monitoring integration)
- Reversible migrations: Must-Have practice (follow from MS1-MS5)

**Rationale:**
- Manual rollback script is straightforward and valuable
- Automated triggering adds complexity but high value
- Reversible migrations are best practice regardless of automation

---

## 8. Effort Estimation

### 8.1 APM Implementation (OpenTelemetry + Jaeger)

| Task | Effort | Notes |
|------|--------|-------|
| **OpenTelemetry SDK Integration** | 3-5 days | Add dependencies, configure SDK, initialize tracer |
| **HTTP Middleware Instrumentation** | 2-3 days | Auto-trace all endpoints, context propagation |
| **Manual Span Instrumentation** | 3-4 days | Database queries, critical operations |
| **Jaeger Deployment** | 1-2 days | Docker setup, PostgreSQL storage config |
| **Error Tracking System** | 3-4 days | Error capture, storage schema, aggregation logic |
| **Grafana Dashboard Integration** | 2-3 days | Add Jaeger data source, create dashboards |
| **Sampling Configuration** | 1-2 days | Implement sampling strategy, test overhead |
| **Testing and Performance Tuning** | 2-3 days | Verify <5% overhead, test trace accuracy |
| **Documentation** | 1-2 days | Setup guide, troubleshooting, usage examples |
| **TOTAL** | **18-28 days** | **~4-6 weeks** |

### 8.2 Operational Enhancements

| Task | Effort | Notes |
|------|--------|-------|
| **Health Check Endpoints** | 2-3 days | Implement /health/live, /ready, /startup |
| **Health Checker Service** | 2-3 days | Database check, filesystem check, background service |
| **systemd Integration** | 2-3 days | Watchdog configuration, restart policies |
| **Self-Healing Configuration** | 2-3 days | Restart limits, notifications, testing |
| **Circuit Breaker Implementation** | 3-4 days | Integrate gobreaker, wrapper patterns, testing |
| **Prometheus Metrics** | 2-3 days | Health status, circuit breaker state, metrics |
| **Canary Deployment Setup** | 4-5 days | Nginx configuration, deployment scripts, testing |
| **Automated Rollback** | 3-4 days | Rollback script, monitoring integration |
| **Testing (Integration)** | 3-4 days | Test self-healing, canary deployment, rollback |
| **Documentation** | 2-3 days | Operations guide, runbooks, troubleshooting |
| **TOTAL** | **25-35 days** | **~5-7 weeks** |

### 8.3 Overall MS6 Phase 4 (Monitoring & Operations)

**Core Features (Must-Have):**
- APM: 18-28 days
- Health Checks + Self-Healing: 15-20 days
- Circuit Breaker: 3-4 days
- **Subtotal:** 36-52 days

**Should-Have Additions:**
- Canary Deployment: 4-5 days
- Automated Rollback: 3-4 days
- **Subtotal:** 7-9 days

**Integration and Buffer:**
- Cross-feature integration: 3-5 days
- Bug fixes and adjustments: 3-5 days
- **Subtotal:** 6-10 days

**TOTAL EFFORT:** **49-71 days (10-14 weeks)**

**Realistic Schedule (1 developer):** **12-14 weeks**

**Parallel Execution (If 2 developers):**
- Developer 1: APM implementation
- Developer 2: Operational enhancements
- **Compressed schedule:** **7-9 weeks**

---

## 9. Recommendations Summary

### 9.1 Must-Have Recommendations

1. **APM Tool:** OpenTelemetry + Jaeger with PostgreSQL storage
2. **Sampling:** 10% random + always trace errors + slow requests
3. **Visualization:** Jaeger UI for traces + Grafana for metrics
4. **Error Tracking:** PostgreSQL-based aggregation with fingerprinting
5. **Health Checks:** Three endpoints (/live, /ready, /startup)
6. **Self-Healing:** systemd watchdog + automatic restart (5 attempts limit)
7. **Circuit Breaker:** Implement pattern with gobreaker library (ready for future integrations)
8. **Deployment:** Manual deployment initially, rollback script for safety

### 9.2 Should-Have Recommendations

1. **Canary Deployment:** Nginx-based traffic splitting (10% → 50% → 100%)
2. **Automated Rollback:** Monitoring-triggered rollback script
3. **Blue-Green:** Consider for future multi-server deployment

### 9.3 Architecture Decisions

**Decision 1: OpenTelemetry over Zipkin/Elastic APM**
- **Rationale:** Industry standard, best integration, future-proof
- **Trade-off:** Slightly more complex than Zipkin, but worth long-term benefits

**Decision 2: 10% Sampling + Error/Slow Tracing**
- **Rationale:** Balances visibility with storage cost
- **Trade-off:** May miss some rare issues, but statistically representative

**Decision 3: PostgreSQL Storage for Traces**
- **Rationale:** Reuse existing infrastructure, avoid Elasticsearch complexity
- **Trade-off:** Less scalable than Cassandra/Elasticsearch, but sufficient for <1000 req/min

**Decision 4: systemd for Self-Healing**
- **Rationale:** Native OS integration, proven reliability
- **Trade-off:** Ubuntu-specific, but matches production environment

**Decision 5: Canary over Blue-Green**
- **Rationale:** More practical for single-server, gradual rollout reduces risk
- **Trade-off:** Slower deployment than instant blue-green switch, but safer

---

## 10. Next Steps

### 10.1 Immediate Actions (Phase 2)

1. ✅ **Review this analysis** with team and stakeholders
2. **Create decision records** for key choices:
   - DR001: OpenTelemetry + Jaeger for APM
   - DR002: Sampling strategy (10% + errors)
   - DR003: Canary deployment approach
3. **Finalize requirements** based on analysis findings
4. **Update project timeline** with effort estimates

### 10.2 Phase 3 (Design)

1. **Detailed API Design:**
   - Health check endpoint specifications
   - Error tracking API (internal)
   - Circuit breaker interfaces

2. **Database Schema:**
   - Errors table, error_groups table
   - Jaeger schema (provided by Jaeger)

3. **Configuration Design:**
   - OpenTelemetry configuration (sampling, exporters)
   - systemd service files
   - Nginx canary deployment configs

4. **Monitoring Design:**
   - Prometheus metrics definitions
   - Grafana dashboard layouts
   - Alert rules

### 10.3 Phase 4 (Implementation)

**Suggested Implementation Order:**

**Week 1-2: Foundation**
- Set up OpenTelemetry SDK
- Implement basic tracing middleware
- Deploy Jaeger (dev environment)

**Week 3-4: APM Core**
- Manual span instrumentation
- Error tracking system
- Sampling configuration

**Week 5-6: Health & Self-Healing**
- Health check endpoints
- systemd integration
- Self-healing testing

**Week 7-8: Advanced Features**
- Circuit breaker implementation
- Grafana dashboards
- Prometheus alerts

**Week 9-10: Deployment Automation**
- Canary deployment scripts
- Automated rollback
- End-to-end testing

**Week 11-12: Integration & Polish**
- Performance tuning
- Documentation
- UAT preparation

---

## 11. Open Questions for Resolution

### 11.1 Technical Questions

1. **Jaeger Storage:** Use PostgreSQL or start with in-memory? (Recommend: PostgreSQL for production)
2. **Trace Retention:** 30 days sufficient or need longer? (30 days per requirements)
3. **Health Check Auth:** Should health endpoints require authentication? (Recommend: /live and /ready public, detailed /status authenticated)

### 11.2 Operational Questions

4. **Sampling Rate:** Start with 10% or higher? (Recommend: 10%, increase if needed)
5. **Restart Limit:** 5 attempts in 5 minutes appropriate? (Recommend: Yes, matches industry best practices)
6. **Canary Duration:** How long at each percentage? (Recommend: 10-30 minutes per phase)

### 11.3 Business Questions

7. **Canary Priority:** Include canary deployment in MS6 or defer? (Recommend: Should-Have, include if time allows)
8. **Blue-Green Priority:** Needed for MS6 or future? (Recommend: Future milestone when multi-server available)

---

## 12. References

**Standards and Protocols:**
- OpenTelemetry Specification: https://opentelemetry.io/docs/
- W3C Trace Context: https://www.w3.org/TR/trace-context/
- Prometheus Metric Types: https://prometheus.io/docs/concepts/metric_types/

**Tools and Libraries:**
- OpenTelemetry Go SDK: https://github.com/open-telemetry/opentelemetry-go
- Jaeger: https://www.jaegertracing.io/
- gobreaker: https://github.com/sony/gobreaker
- go-systemd: https://github.com/coreos/go-systemd

**Best Practices:**
- Google SRE Book (Circuit Breakers): https://sre.google/sre-book/handling-overload/
- Twelve-Factor App (Health Checks): https://12factor.net/
- Database Migration Patterns: https://www.martinfowler.com/articles/evodb.html

**Prior Work:**
- MS4: Prometheus + Grafana monitoring infrastructure
- MS3: Audit logging foundation
- MS5: Parallel execution lessons learned

---

**Status:** 🔄 Ready for Review  
**Next:** Decision Records + Phase 3 Design  
**Last Updated:** 2024-12-06
