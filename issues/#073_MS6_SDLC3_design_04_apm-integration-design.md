# Issue #073: APM Integration Design (OpenTelemetry + Jaeger)

**Milestone:** 6 (Operational Maturity & Advanced Security)  
**Phase:** 3 - Design  
**Issue Type:** Technical Design  
**Status:** 🔄 In Progress  
**Created:** 2024-12-06  
**Prerequisites:** Issue #062 (Requirements), Issue #069 (Analysis)

---

## Overview

This document provides detailed design specifications for integrating Application Performance Monitoring (APM) using OpenTelemetry and Jaeger into the Clinic EMR system. The design addresses distributed tracing, error tracking, performance profiling, and integration with existing Prometheus/Grafana infrastructure from MS4.

**Key Design Decisions:**
- **APM Solution:** OpenTelemetry SDK + Jaeger backend
- **Storage:** PostgreSQL (reuse existing database infrastructure)
- **Sampling:** Adaptive (10% baseline + 100% errors + 100% slow requests)
- **Integration:** Native Prometheus metrics + Grafana dashboards
- **Deployment:** Phased rollout (HTTP → Database → Services)

**Design Goals:**
1. <5% performance overhead (NFR2.4 requirement)
2. 30-day trace retention (FR4.7 requirement)
3. Seamless integration with existing MS4 monitoring
4. Zero breaking changes to existing codebase
5. Production-ready observability

---

## 1. Dependencies

### 1.1 New Go Module Dependencies

**Core OpenTelemetry Packages:**
```go
require (
    // OpenTelemetry SDK (core tracing functionality)
    go.opentelemetry.io/otel v1.21.0
    go.opentelemetry.io/otel/sdk v1.21.0
    
    // Trace API and semantic conventions
    go.opentelemetry.io/otel/trace v1.21.0
    go.opentelemetry.io/otel/semconv/v1.21.0 v1.21.0
    
    // Jaeger exporter (send traces to Jaeger)
    go.opentelemetry.io/otel/exporters/jaeger v1.21.0
    
    // Prometheus exporter (metrics integration)
    go.opentelemetry.io/otel/exporters/prometheus v0.44.0
    
    // HTTP instrumentation (automatic tracing)
    go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp v0.46.0
    
    // Database instrumentation (pgx tracing)
    github.com/exaring/otelpgx v0.5.2
)
```

**Rationale:**
- **v1.21.0:** Latest stable OpenTelemetry release as of design date
- **Jaeger exporter:** Direct integration with Jaeger backend
- **Prometheus exporter:** Reuse existing Prometheus infrastructure from MS4
- **contrib packages:** Community-maintained instrumentation for HTTP and PostgreSQL

**Version Pinning Strategy:**
- Use exact versions (not `latest` or range operators)
- Update quarterly after testing in development environment
- Track OpenTelemetry security advisories

### 1.2 Integration with Existing Dependencies

**No Changes Required:**
- `github.com/jackc/pgx/v5` (database driver) - Already supports context propagation
- `github.com/prometheus/client_golang` (metrics) - OpenTelemetry exports to Prometheus
- Existing HTTP router - Wrapped with OTel middleware

**Compatibility Verification:**
- All existing context.Context usage compatible with OpenTelemetry
- No breaking changes to service signatures
- Middleware pattern already established in MS1-MS5

---

## 2. Instrumentation Design

### 2.1 HTTP Layer Instrumentation

**Automatic Instrumentation via Middleware:**

```go
// File: internal/middleware/tracing.go
package middleware

import (
    "net/http"
    "go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp"
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
    "go.opentelemetry.io/otel/codes"
    "go.opentelemetry.io/otel/trace"
)

// TracingMiddleware wraps HTTP handlers with OpenTelemetry tracing
func TracingMiddleware(next http.Handler) http.Handler {
    // Use otelhttp for automatic HTTP instrumentation
    handler := otelhttp.NewHandler(next, "http-request",
        otelhttp.WithSpanNameFormatter(formatSpanName),
        otelhttp.WithMessageEvents(otelhttp.ReadEvents, otelhttp.WriteEvents),
    )
    
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()
        span := trace.SpanFromContext(ctx)
        
        // Add custom attributes for clinic EMR context
        if userID := GetUserIDFromSession(r); userID != "" {
            span.SetAttributes(
                attribute.String("user.id", userID),
                attribute.String("user.role", GetUserRole(r)),
            )
        }
        
        // Capture request details (sanitized)
        span.SetAttributes(
            attribute.String("http.method", r.Method),
            attribute.String("http.route", GetRoutePath(r)), // /patients/:id not /patients/123
            attribute.String("http.user_agent", r.UserAgent()),
            attribute.Int64("http.request_content_length", r.ContentLength),
        )
        
        // Continue with request
        handler.ServeHTTP(w, r)
        
        // Response captured automatically by otelhttp
    })
}

// formatSpanName generates consistent span names
func formatSpanName(operation string, r *http.Request) string {
    // Format: "HTTP GET /api/patients"
    return r.Method + " " + GetRoutePath(r)
}
```

**Instrumentation Points:**
- **All HTTP endpoints** - Wrapped at router level
- **User context** - Added to spans when authenticated
- **Response status** - Automatically captured by otelhttp
- **Request/response events** - Logged for debugging

**Span Attributes:**
- `http.method`: GET, POST, PUT, DELETE
- `http.route`: Route template (not actual values)
- `http.status_code`: 200, 404, 500, etc.
- `http.user_agent`: Browser/client identifier
- `user.id`: UUID of authenticated user
- `user.role`: Doctor, Nurse, Admin, etc.

### 2.2 Database Layer Instrumentation

**Automatic pgx Instrumentation:**

```go
// File: internal/database/connection.go
package database

import (
    "context"
    "github.com/jackc/pgx/v5/pgxpool"
    "github.com/exaring/otelpgx"
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
)

// NewPool creates a database connection pool with tracing
func NewPool(ctx context.Context, connString string) (*pgxpool.Pool, error) {
    config, err := pgxpool.ParseConfig(connString)
    if err != nil {
        return nil, err
    }
    
    // Add OpenTelemetry tracing to pgx
    config.ConnConfig.Tracer = otelpgx.NewTracer(
        otelpgx.WithIncludeQueryParameters(), // Log query params (sanitized)
        otelpgx.WithTrimQuerySpanName(),      // Trim long queries in span names
    )
    
    pool, err := pgxpool.NewWithConfig(ctx, config)
    if err != nil {
        return nil, err
    }
    
    return pool, nil
}
```

**Manual Span Enhancement (Repository Layer):**

```go
// File: internal/repository/patient_repository.go
package repository

import (
    "context"
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
    "go.opentelemetry.io/otel/codes"
)

var tracer = otel.Tracer("clinic-emr.repository")

func (r *PatientRepository) GetByID(ctx context.Context, id string) (*Patient, error) {
    // Create child span for repository operation
    ctx, span := tracer.Start(ctx, "repository.patient.get_by_id",
        trace.WithSpanKind(trace.SpanKindInternal),
        trace.WithAttributes(
            attribute.String("db.operation", "SELECT"),
            attribute.String("db.table", "patients"),
        ))
    defer span.End()
    
    // Database query (automatically traced by otelpgx)
    patient, err := r.getPatientByID(ctx, id)
    if err != nil {
        span.RecordError(err)
        span.SetStatus(codes.Error, "failed to fetch patient")
        return nil, err
    }
    
    span.SetAttributes(
        attribute.Bool("record.found", patient != nil),
    )
    
    return patient, nil
}
```

**Instrumentation Points:**
- **All database queries** - Automatic via otelpgx tracer
- **Repository methods** - Manual spans for business context
- **Transactions** - Traced as single span with child query spans
- **Connection pool** - Metrics exported to Prometheus

**Span Attributes:**
- `db.system`: "postgresql"
- `db.name`: "clinic_emr"
- `db.operation`: "SELECT", "INSERT", "UPDATE", "DELETE"
- `db.table`: Table name
- `db.statement`: SQL query (sanitized, no PHI)
- `db.rows_affected`: Number of rows modified

### 2.3 Service Layer Instrumentation

**Manual Spans for Business Logic:**

```go
// File: internal/service/patient_service.go
package service

import (
    "context"
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
    "go.opentelemetry.io/otel/codes"
    "go.opentelemetry.io/otel/trace"
)

var tracer = otel.Tracer("clinic-emr.service")

func (s *PatientService) CreatePatient(ctx context.Context, req CreatePatientRequest) (*Patient, error) {
    // Start span for service operation
    ctx, span := tracer.Start(ctx, "service.patient.create",
        trace.WithSpanKind(trace.SpanKindInternal))
    defer span.End()
    
    // Add business context
    span.SetAttributes(
        attribute.String("operation", "create_patient"),
        attribute.String("user_role", GetUserRole(ctx)),
    )
    
    // Validation (child span if complex)
    if err := s.validatePatient(ctx, req); err != nil {
        span.RecordError(err)
        span.SetStatus(codes.Error, "validation failed")
        return nil, err
    }
    
    // Repository call (automatically creates child span)
    patient, err := s.repo.Create(ctx, req)
    if err != nil {
        span.RecordError(err)
        span.SetStatus(codes.Error, "repository create failed")
        return nil, err
    }
    
    // Audit log (child span)
    s.auditLog(ctx, "patient_created", patient.ID)
    
    span.SetAttributes(
        attribute.String("patient.id", patient.ID),
        attribute.Bool("success", true),
    )
    
    return patient, nil
}
```

**Instrumentation Points:**
- **Service methods** - All public service methods traced
- **Validation** - Complex validation gets child spans
- **Authorization checks** - Traced separately for visibility
- **Audit logging** - Traced to measure overhead
- **External calls** - Future: HL7, external EHR (not in MS6)

**Span Attributes:**
- `operation`: Business operation name
- `resource.type`: "patient", "visit", "user", etc.
- `resource.id`: Resource UUID (when applicable)
- `user.role`: Role performing the operation
- `validation.passed`: true/false
- `authorization.granted`: true/false

### 2.4 Context Propagation Strategy

**Go Context Propagation:**
```go
// OpenTelemetry automatically propagates trace context through context.Context
// No code changes required for existing context-passing patterns

// Existing code (MS1-MS5):
func HandleRequest(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context() // Contains trace context from middleware
    patient, err := patientService.GetByID(ctx, id) // Context flows automatically
}

// Trace context flows: HTTP -> Service -> Repository -> Database
```

**HTTP Header Propagation (W3C Trace Context):**
```go
// Automatic by otelhttp middleware
// Incoming request headers:
//   traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
//   tracestate: vendor1=value1,vendor2=value2

// Outgoing request headers (future external calls):
client := &http.Client{
    Transport: otelhttp.NewTransport(http.DefaultTransport),
}
// Automatically injects traceparent/tracestate headers
```

**Database Context Propagation:**
```go
// pgx driver supports context.Context natively (already used in MS1-MS5)
// otelpgx tracer automatically extracts trace context from context.Context

row := conn.QueryRow(ctx, "SELECT * FROM patients WHERE id = $1", id)
// Trace context automatically available in span
```

---

## 3. Trace Architecture

### 3.1 Span Naming Conventions

**Standard Format:** `{component}.{resource}.{operation}`

**Examples:**
```
http.request.GET /api/patients          # HTTP layer
service.patient.create                  # Service layer
service.patient.get_by_id               # Service layer
repository.patient.create               # Repository layer
repository.patient.find_by_mrn          # Repository layer
db.query.patients.select                # Database layer (auto-generated)
auth.session.validate                   # Authentication
auth.rbac.check_permission              # Authorization
audit.log.write                         # Audit logging
```

**Rationale:**
- **Hierarchical structure** enables filtering by component
- **Resource-oriented** aligns with REST API patterns
- **Operation clarity** makes traces self-documenting

### 3.2 Trace Attributes (Standard + Custom)

**OpenTelemetry Semantic Conventions:**
```go
// HTTP attributes (automatic via otelhttp)
attribute.String("http.method", "GET")
attribute.String("http.route", "/api/patients/:id")
attribute.Int("http.status_code", 200)
attribute.String("http.user_agent", "...")

// Database attributes (automatic via otelpgx)
attribute.String("db.system", "postgresql")
attribute.String("db.name", "clinic_emr")
attribute.String("db.operation", "SELECT")
attribute.String("db.statement", "SELECT * FROM patients WHERE id = $1")
```

**Custom Clinic EMR Attributes:**
```go
// User context
attribute.String("user.id", "uuid-here")
attribute.String("user.role", "Doctor")
attribute.String("user.username", "dr.smith")

// Resource context
attribute.String("resource.type", "patient")
attribute.String("resource.id", "patient-uuid")
attribute.String("resource.mrn", "MRN001") // For correlation

// Business context
attribute.String("operation", "create_patient")
attribute.Bool("validation.passed", true)
attribute.Bool("authorization.granted", true)
attribute.String("authorization.permission", "patients:create")

// Performance context
attribute.Int64("db.rows_affected", 1)
attribute.Int64("query.duration_ms", 15)
```

**Sensitive Data Handling:**
- **Never log PHI** in span attributes (patient names, DOB, SSN, diagnoses)
- **Use IDs** instead of names (patient.id, not patient.name)
- **Sanitize queries** (use parameterized query placeholders, not actual values)
- **Example:** `SELECT * FROM patients WHERE id = $1` NOT `... WHERE id = 'abc-123'`

### 3.3 Error Recording

**Standard Error Recording Pattern:**
```go
ctx, span := tracer.Start(ctx, "operation.name")
defer span.End()

result, err := doSomething(ctx)
if err != nil {
    // Record error on span
    span.RecordError(err,
        trace.WithAttributes(
            attribute.String("error.type", getErrorType(err)),
        ))
    
    // Set span status to error
    span.SetStatus(codes.Error, err.Error())
    
    return nil, err
}

// Success
span.SetStatus(codes.Ok, "")
return result, nil
```

**Error Attributes:**
```go
// Automatic (from RecordError)
attribute.String("exception.type", "*errors.ValidationError")
attribute.String("exception.message", "invalid patient MRN")
attribute.String("exception.stacktrace", "...")

// Custom error classification
attribute.String("error.category", "validation") // validation, authorization, database, external
attribute.String("error.code", "INVALID_MRN")
attribute.Bool("error.user_facing", true) // vs internal error
```

**Error Sampling Override:**
```go
// Always sample errors (100% capture)
// Implemented in HTTP middleware:
if statusCode >= 400 {
    // Force this trace to be sampled
    trace.SpanFromContext(ctx).SetAttributes(
        attribute.Bool("sampled.override", true),
    )
}
```

### 3.4 Baggage for Cross-Service Context

**Baggage API (Future-Proofing):**
```go
import "go.opentelemetry.io/otel/baggage"

// Set baggage (propagates across service boundaries)
ctx = baggage.ContextWithValues(ctx,
    baggage.String("tenant.id", tenantID),     // Future: multi-tenancy
    baggage.String("user.role", role),
    baggage.Bool("is_emergency", isEmergency), // Future: break-glass context
)

// Read baggage in downstream service
bag := baggage.FromContext(ctx)
tenantID := bag.Member("tenant.id").Value()
```

**Use Cases (Future MS7+):**
- **Multi-tenancy:** Propagate tenant ID across services
- **Feature flags:** Propagate experiment context
- **Emergency access:** Flag break-glass operations in traces
- **Priority routing:** High-priority requests in traces

**Current MS6:** Not used (single-service monolith), but infrastructure ready.

---

## 4. Configuration Design

### 4.1 Environment Variables

**OpenTelemetry Configuration:**
```bash
# Service identification
OTEL_SERVICE_NAME="clinic-emr"
OTEL_SERVICE_VERSION="1.6.0"  # MS6 version
OTEL_DEPLOYMENT_ENVIRONMENT="production"  # or "development", "staging"

# Jaeger exporter configuration
JAEGER_ENDPOINT="http://localhost:14268/api/traces"  # Jaeger collector HTTP endpoint
JAEGER_AGENT_HOST="localhost"  # Optional: UDP agent (alternative to HTTP)
JAEGER_AGENT_PORT="6831"       # Optional: UDP agent port

# Sampling configuration
OTEL_TRACES_SAMPLER="parentbased_traceidratio"  # Parent-based sampling
OTEL_TRACES_SAMPLER_ARG="0.1"  # 10% baseline sampling rate

# Resource attributes (additional metadata)
OTEL_RESOURCE_ATTRIBUTES="deployment.environment=production,host.name=emr-prod-01"
```

**Application-Specific Configuration:**
```bash
# Tracing feature toggle
TRACING_ENABLED="true"  # Enable/disable tracing at runtime

# Error sampling (always trace errors)
TRACING_SAMPLE_ERRORS="true"  # 100% sampling for status >= 400

# Slow request sampling (always trace slow requests)
TRACING_SAMPLE_SLOW="true"      # 100% sampling for slow requests
TRACING_SLOW_THRESHOLD_MS="2000"  # 2 seconds threshold

# Performance tuning
TRACING_BATCH_TIMEOUT_MS="5000"  # Batch export timeout
TRACING_MAX_QUEUE_SIZE="2048"    # Max spans in queue
TRACING_MAX_EXPORT_BATCH_SIZE="512"  # Spans per export batch
```

**Development vs Production:**
```bash
# Development (Windows)
OTEL_SERVICE_NAME="clinic-emr-dev"
OTEL_DEPLOYMENT_ENVIRONMENT="development"
JAEGER_ENDPOINT="http://localhost:14268/api/traces"
OTEL_TRACES_SAMPLER_ARG="1.0"  # 100% sampling for dev

# Production (Ubuntu)
OTEL_SERVICE_NAME="clinic-emr"
OTEL_DEPLOYMENT_ENVIRONMENT="production"
JAEGER_ENDPOINT="http://localhost:14268/api/traces"
OTEL_TRACES_SAMPLER_ARG="0.1"  # 10% sampling for prod
```

### 4.2 Runtime Configuration

**Configuration Struct:**
```go
// File: internal/config/tracing.go
package config

type TracingConfig struct {
    Enabled              bool   `env:"TRACING_ENABLED" envDefault:"true"`
    ServiceName          string `env:"OTEL_SERVICE_NAME" envDefault:"clinic-emr"`
    ServiceVersion       string `env:"OTEL_SERVICE_VERSION"`
    Environment          string `env:"OTEL_DEPLOYMENT_ENVIRONMENT" envDefault:"development"`
    
    JaegerEndpoint       string `env:"JAEGER_ENDPOINT" envDefault:"http://localhost:14268/api/traces"`
    
    SamplingRate         float64 `env:"OTEL_TRACES_SAMPLER_ARG" envDefault:"0.1"`
    SampleErrors         bool    `env:"TRACING_SAMPLE_ERRORS" envDefault:"true"`
    SampleSlow           bool    `env:"TRACING_SAMPLE_SLOW" envDefault:"true"`
    SlowThresholdMS      int64   `env:"TRACING_SLOW_THRESHOLD_MS" envDefault:"2000"`
    
    BatchTimeoutMS       int     `env:"TRACING_BATCH_TIMEOUT_MS" envDefault:"5000"`
    MaxQueueSize         int     `env:"TRACING_MAX_QUEUE_SIZE" envDefault:"2048"`
    MaxExportBatchSize   int     `env:"TRACING_MAX_EXPORT_BATCH_SIZE" envDefault:"512"`
}
```

**Initialization:**
```go
// File: internal/tracing/init.go
package tracing

import (
    "context"
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/jaeger"
    "go.opentelemetry.io/otel/sdk/resource"
    "go.opentelemetry.io/otel/sdk/trace"
    semconv "go.opentelemetry.io/otel/semconv/v1.21.0"
)

func InitTracer(cfg *config.TracingConfig) (func(context.Context) error, error) {
    if !cfg.Enabled {
        return func(context.Context) error { return nil }, nil
    }
    
    // Create Jaeger exporter
    exp, err := jaeger.New(jaeger.WithCollectorEndpoint(
        jaeger.WithEndpoint(cfg.JaegerEndpoint),
    ))
    if err != nil {
        return nil, err
    }
    
    // Create resource with service metadata
    res, err := resource.Merge(
        resource.Default(),
        resource.NewWithAttributes(
            semconv.SchemaURL,
            semconv.ServiceName(cfg.ServiceName),
            semconv.ServiceVersion(cfg.ServiceVersion),
            semconv.DeploymentEnvironment(cfg.Environment),
        ),
    )
    if err != nil {
        return nil, err
    }
    
    // Create custom sampler (adaptive: baseline + errors + slow)
    sampler := NewAdaptiveSampler(cfg)
    
    // Create trace provider
    tp := trace.NewTracerProvider(
        trace.WithBatcher(exp,
            trace.WithBatchTimeout(time.Duration(cfg.BatchTimeoutMS)*time.Millisecond),
            trace.WithMaxQueueSize(cfg.MaxQueueSize),
            trace.WithMaxExportBatchSize(cfg.MaxExportBatchSize),
        ),
        trace.WithResource(res),
        trace.WithSampler(sampler),
    )
    
    // Set as global tracer provider
    otel.SetTracerProvider(tp)
    
    // Return shutdown function
    return tp.Shutdown, nil
}
```

**Adaptive Sampler Implementation:**
```go
// File: internal/tracing/sampler.go
package tracing

import (
    "go.opentelemetry.io/otel/attribute"
    "go.opentelemetry.io/otel/sdk/trace"
)

type AdaptiveSampler struct {
    baseSampler  trace.Sampler
    sampleErrors bool
    sampleSlow   bool
    slowThreshold time.Duration
}

func NewAdaptiveSampler(cfg *config.TracingConfig) trace.Sampler {
    return &AdaptiveSampler{
        baseSampler:   trace.ParentBased(trace.TraceIDRatioBased(cfg.SamplingRate)),
        sampleErrors:  cfg.SampleErrors,
        sampleSlow:    cfg.SampleSlow,
        slowThreshold: time.Duration(cfg.SlowThresholdMS) * time.Millisecond,
    }
}

func (s *AdaptiveSampler) ShouldSample(p trace.SamplingParameters) trace.SamplingResult {
    // Check base sampling decision
    result := s.baseSampler.ShouldSample(p)
    
    // Override: Always sample errors
    if s.sampleErrors {
        for _, attr := range p.Attributes {
            if attr.Key == "http.status_code" {
                if statusCode := attr.Value.AsInt64(); statusCode >= 400 {
                    return trace.SamplingResult{
                        Decision:   trace.RecordAndSample,
                        Attributes: p.Attributes,
                    }
                }
            }
        }
    }
    
    // Override: Always sample slow requests (checked post-facto in span processor)
    // Note: Duration not available at sampling time, handled by span processor
    
    return result
}
```

---

## 5. Error Tracking Integration

### 5.1 Error Capture with Stack Traces

**Span Error Recording:**
```go
// Automatic stack trace capture
span.RecordError(err,
    trace.WithStackTrace(true),  // Capture stack trace
)
```

**Enhanced Error Tracking Service:**
```go
// File: internal/errortracking/tracker.go
package errortracking

type ErrorTracker struct {
    db     *pgxpool.Pool
    tracer trace.Tracer
}

func (t *ErrorTracker) RecordError(ctx context.Context, err error, reqCtx RequestContext) error {
    // Extract trace context
    span := trace.SpanFromContext(ctx)
    traceID := span.SpanContext().TraceID().String()
    spanID := span.SpanContext().SpanID().String()
    
    // Calculate fingerprint for grouping
    fingerprint := calculateFingerprint(err)
    
    // Record in span (OpenTelemetry)
    span.RecordError(err,
        trace.WithAttributes(
            attribute.String("error.fingerprint", fingerprint),
        ))
    span.SetStatus(codes.Error, err.Error())
    
    // Store in database (aggregation)
    return t.storeError(ctx, ErrorRecord{
        Fingerprint:  fingerprint,
        ErrorType:    getErrorType(err),
        ErrorMessage: err.Error(),
        StackTrace:   getStackTrace(err),
        TraceID:      traceID,
        SpanID:       spanID,
        RequestPath:  reqCtx.Path,
        RequestMethod: reqCtx.Method,
        UserID:       reqCtx.UserID,
        UserRole:     reqCtx.Role,
        OccurredAt:   time.Now(),
    })
}
```

### 5.2 Error Aggregation Strategy

**Database Schema (from Issue #069):**
```sql
-- Error occurrences (individual events)
CREATE TABLE errors (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    error_fingerprint VARCHAR(64) NOT NULL,
    error_type VARCHAR(100) NOT NULL,
    error_message TEXT NOT NULL,
    stack_trace TEXT,
    
    -- Trace context (link to Jaeger)
    trace_id VARCHAR(32) NOT NULL,
    span_id VARCHAR(16) NOT NULL,
    
    -- Request context
    request_path VARCHAR(255),
    request_method VARCHAR(10),
    
    -- User context
    user_id UUID,
    user_role VARCHAR(50),
    
    occurred_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_errors_fingerprint ON errors(error_fingerprint);
CREATE INDEX idx_errors_trace_id ON errors(trace_id);
CREATE INDEX idx_errors_occurred_at ON errors(occurred_at);

-- Error groups (aggregated by fingerprint)
CREATE TABLE error_groups (
    fingerprint VARCHAR(64) PRIMARY KEY,
    error_type VARCHAR(100) NOT NULL,
    error_message_template TEXT NOT NULL,
    stack_trace TEXT,
    
    first_seen TIMESTAMP NOT NULL,
    last_seen TIMESTAMP NOT NULL,
    occurrence_count INTEGER NOT NULL DEFAULT 1,
    
    status VARCHAR(20) DEFAULT 'active',  -- active, resolved, ignored
    resolved_at TIMESTAMP,
    resolved_by UUID
);

CREATE INDEX idx_error_groups_last_seen ON error_groups(last_seen);
CREATE INDEX idx_error_groups_status ON error_groups(status);
```

**Fingerprint Calculation:**
```go
func calculateFingerprint(err error) string {
    // Extract error location (file:line) from stack trace
    location := extractErrorLocation(err)
    if location == "" {
        // Fallback: hash error type + sanitized message
        location = fmt.Sprintf("%T:%s", err, sanitizeErrorMessage(err.Error()))
    }
    
    // SHA256 hash for consistent grouping
    hash := sha256.Sum256([]byte(location))
    return hex.EncodeToString(hash[:])
}
```

**Aggregation Logic:**
```go
func (t *ErrorTracker) storeError(ctx context.Context, record ErrorRecord) error {
    // Upsert error group (increment count, update last_seen)
    _, err := t.db.Exec(ctx, `
        INSERT INTO error_groups (
            fingerprint, error_type, error_message_template, 
            stack_trace, first_seen, last_seen, occurrence_count
        ) VALUES ($1, $2, $3, $4, NOW(), NOW(), 1)
        ON CONFLICT (fingerprint) DO UPDATE SET
            last_seen = NOW(),
            occurrence_count = error_groups.occurrence_count + 1
    `, record.Fingerprint, record.ErrorType, record.ErrorMessage, record.StackTrace)
    
    if err != nil {
        return err
    }
    
    // Insert individual error occurrence
    _, err = t.db.Exec(ctx, `
        INSERT INTO errors (
            error_fingerprint, error_type, error_message, stack_trace,
            trace_id, span_id, request_path, request_method,
            user_id, user_role
        ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10)
    `, record.Fingerprint, record.ErrorType, record.ErrorMessage, record.StackTrace,
       record.TraceID, record.SpanID, record.RequestPath, record.RequestMethod,
       record.UserID, record.UserRole)
    
    return err
}
```

### 5.3 Integration with Existing Logging

**Unified Error Handling Middleware:**
```go
// File: internal/middleware/error_handling.go
package middleware

func ErrorHandlingMiddleware(errorTracker *errortracking.ErrorTracker) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            ctx := r.Context()
            span := trace.SpanFromContext(ctx)
            
            // Panic recovery
            defer func() {
                if recovered := recover(); recovered != nil {
                    err := fmt.Errorf("panic: %v", recovered)
                    stack := debug.Stack()
                    
                    // 1. Structured logging (MS4)
                    logger.Error("request panic",
                        "error", err,
                        "stack", string(stack),
                        "trace_id", span.SpanContext().TraceID().String(),
                        "path", r.URL.Path,
                    )
                    
                    // 2. Tracing (OpenTelemetry)
                    span.RecordError(err, trace.WithStackTrace(true))
                    span.SetStatus(codes.Error, "panic")
                    
                    // 3. Error tracking (aggregation)
                    errorTracker.RecordError(ctx, &PanicError{
                        Message: err.Error(),
                        Stack:   string(stack),
                    }, extractRequestContext(r))
                    
                    // 4. Prometheus metrics (MS4)
                    errorCounter.WithLabelValues("panic", r.URL.Path).Inc()
                    
                    // 5. User response
                    http.Error(w, "Internal Server Error", 500)
                }
            }()
            
            next.ServeHTTP(w, r)
        })
    }
}
```

**Integration Summary:**
1. **Structured Logs (MS4):** JSON logs with trace IDs for correlation
2. **OpenTelemetry Traces:** Full request flow with error markers
3. **Error Tracking DB:** Aggregated errors for trending and prioritization
4. **Prometheus Metrics (MS4):** Error rate counters for alerting
5. **Jaeger UI:** Detailed trace inspection with error context

---

## 6. Performance Monitoring

### 6.1 Slow Query Detection

**Span Processor for Slow Requests:**
```go
// File: internal/tracing/slow_span_processor.go
package tracing

type SlowSpanProcessor struct {
    threshold time.Duration
    next      trace.SpanProcessor
}

func NewSlowSpanProcessor(threshold time.Duration, next trace.SpanProcessor) trace.SpanProcessor {
    return &SlowSpanProcessor{
        threshold: threshold,
        next:      next,
    }
}

func (p *SlowSpanProcessor) OnEnd(s trace.ReadOnlySpan) {
    duration := s.EndTime().Sub(s.StartTime())
    
    // Mark slow spans
    if duration > p.threshold {
        // Force sampling for slow requests
        // (retroactive - span already recorded, but ensures it's exported)
        s.SetAttributes(
            attribute.Bool("span.slow", true),
            attribute.Int64("span.duration_ms", duration.Milliseconds()),
        )
    }
    
    p.next.OnEnd(s)
}
```

**Database Query Threshold:**
```go
// Automatic via otelpgx - queries >100ms logged with warning
config.ConnConfig.Tracer = otelpgx.NewTracer(
    otelpgx.WithSlowQueryThreshold(100 * time.Millisecond),
)
```

### 6.2 Request Duration Percentiles

**Prometheus Metrics Export:**
```go
// File: internal/metrics/tracing_metrics.go
package metrics

import (
    "github.com/prometheus/client_golang/prometheus"
    "github.com/prometheus/client_golang/prometheus/promauto"
)

var (
    // Request duration histogram (for percentiles)
    requestDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name: "http_request_duration_seconds",
            Help: "HTTP request duration in seconds (p50, p95, p99)",
            Buckets: []float64{0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10},
        },
        []string{"method", "route", "status_code"},
    )
    
    // Database query duration histogram
    dbQueryDuration = promauto.NewHistogramVec(
        prometheus.HistogramOpts{
            Name: "db_query_duration_seconds",
            Help: "Database query duration in seconds",
            Buckets: []float64{0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1},
        },
        []string{"operation", "table"},
    )
)
```

**Grafana Queries:**
```promql
# P50 latency
histogram_quantile(0.50, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route))

# P95 latency
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route))

# P99 latency
histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route))
```

### 6.3 Database Connection Pool Metrics

**Connection Pool Instrumentation:**
```go
// File: internal/database/metrics.go
package database

func (p *Pool) ExportMetrics() {
    stats := p.pgxPool.Stat()
    
    // Export to Prometheus
    dbPoolSize.Set(float64(stats.TotalConns()))
    dbPoolAcquireCount.Set(float64(stats.AcquireCount()))
    dbPoolIdleConns.Set(float64(stats.IdleConns()))
    dbPoolAcquiredConns.Set(float64(stats.AcquiredConns()))
    dbPoolMaxConns.Set(float64(stats.MaxConns()))
}
```

**Prometheus Metrics:**
```go
var (
    dbPoolSize = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "db_connection_pool_total",
        Help: "Total database connections in pool",
    })
    
    dbPoolIdleConns = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "db_connection_pool_idle",
        Help: "Idle database connections",
    })
    
    dbPoolAcquiredConns = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "db_connection_pool_acquired",
        Help: "Acquired (in-use) database connections",
    })
)
```

### 6.4 Memory and CPU Profiling Hooks

**pprof Integration (Already in MS4):**
```go
// File: cmd/server/main.go

import (
    _ "net/http/pprof"  // Registers pprof handlers
)

// pprof endpoints automatically available:
// http://localhost:8080/debug/pprof/
// http://localhost:8080/debug/pprof/heap
// http://localhost:8080/debug/pprof/goroutine
// http://localhost:8080/debug/pprof/profile?seconds=30
```

**Continuous Profiling (Future Enhancement):**
```go
// Optional: Continuous profiling with Pyroscope (future MS7+)
// import "github.com/grafana/pyroscope-go"
```

---

## 7. Jaeger Deployment

### 7.1 Docker Compose Configuration

**Development Environment (In-Memory):**
```yaml
# File: docker-compose.jaeger-dev.yml
version: '3.8'

services:
  jaeger:
    image: jaegertracing/all-in-one:1.51
    container_name: jaeger-dev
    environment:
      - COLLECTOR_ZIPKIN_HOST_PORT=:9411
      - COLLECTOR_OTLP_ENABLED=true
    ports:
      - "5775:5775/udp"   # Zipkin compact thrift
      - "6831:6831/udp"   # Jaeger compact thrift
      - "6832:6832/udp"   # Jaeger binary thrift
      - "5778:5778"       # Agent config
      - "16686:16686"     # UI
      - "14268:14268"     # Collector HTTP
      - "14250:14250"     # Collector gRPC
      - "9411:9411"       # Zipkin
      - "4317:4317"       # OTLP gRPC
      - "4318:4318"       # OTLP HTTP
    networks:
      - emr-network
    restart: unless-stopped

networks:
  emr-network:
    external: true
```

**Production Environment (PostgreSQL Storage):**
```yaml
# File: docker-compose.jaeger-prod.yml
version: '3.8'

services:
  jaeger-collector:
    image: jaegertracing/jaeger-collector:1.51
    container_name: jaeger-collector
    environment:
      - SPAN_STORAGE_TYPE=grpc-plugin
      - GRPC_STORAGE_PLUGIN_BINARY=/plugin/jaeger-postgresql
      - GRPC_STORAGE_PLUGIN_CONFIGURATION_FILE=/plugin-config/config.yaml
    ports:
      - "14268:14268"  # HTTP collector
      - "14250:14250"  # gRPC collector
      - "4317:4317"    # OTLP gRPC
      - "4318:4318"    # OTLP HTTP
    volumes:
      - ./jaeger-postgresql-plugin:/plugin
      - ./jaeger-config.yaml:/plugin-config/config.yaml
    networks:
      - emr-network
    restart: unless-stopped
    depends_on:
      - postgres

  jaeger-query:
    image: jaegertracing/jaeger-query:1.51
    container_name: jaeger-query
    environment:
      - SPAN_STORAGE_TYPE=grpc-plugin
      - GRPC_STORAGE_PLUGIN_BINARY=/plugin/jaeger-postgresql
      - GRPC_STORAGE_PLUGIN_CONFIGURATION_FILE=/plugin-config/config.yaml
    ports:
      - "16686:16686"  # UI
      - "16687:16687"  # Admin port
    volumes:
      - ./jaeger-postgresql-plugin:/plugin
      - ./jaeger-config.yaml:/plugin-config/config.yaml
    networks:
      - emr-network
    restart: unless-stopped
    depends_on:
      - jaeger-collector

  postgres:
    image: postgres:17
    container_name: postgres-jaeger
    environment:
      - POSTGRES_DB=jaeger
      - POSTGRES_USER=jaeger
      - POSTGRES_PASSWORD=jaeger_password
    volumes:
      - jaeger-postgres-data:/var/lib/postgresql/data
    networks:
      - emr-network
    restart: unless-stopped

volumes:
  jaeger-postgres-data:

networks:
  emr-network:
    external: true
```

### 7.2 Storage Backend Configuration

**PostgreSQL Storage Plugin Config:**
```yaml
# File: jaeger-config.yaml
database:
  host: postgres
  port: 5432
  database: jaeger
  user: jaeger
  password: jaeger_password
  sslmode: disable
  
  # Connection pool
  max_open_conns: 25
  max_idle_conns: 10
  conn_max_lifetime: 60s

# Sampling (server-side)
sampling:
  default_strategy:
    type: probabilistic
    param: 0.1  # 10% sampling

# Retention (cleanup via cron job, see section 7.3)
```

**Alternative: Reuse Existing PostgreSQL:**
```yaml
# Option: Use existing clinic EMR PostgreSQL instance
# Create separate database: jaeger
# Pros: Fewer infrastructure components
# Cons: Shared resource with application database

database:
  host: localhost  # or emr-postgres container
  port: 5432
  database: jaeger  # Separate database
  user: jaeger      # Separate user
  password: ${JAEGER_DB_PASSWORD}
  sslmode: require
```

### 7.3 Retention Policy

**Automated Retention Cleanup:**
```bash
# File: scripts/cleanup-jaeger-traces.sh
#!/bin/bash
# Cleanup traces older than 30 days (FR4.7 requirement)

RETENTION_DAYS=30

psql -h localhost -U jaeger -d jaeger <<EOF
-- Delete old spans (Jaeger PostgreSQL schema)
DELETE FROM jaeger_spans 
WHERE timestamp < NOW() - INTERVAL '$RETENTION_DAYS days';

-- Vacuum to reclaim space
VACUUM ANALYZE jaeger_spans;
EOF
```

**Cron Job:**
```cron
# Run cleanup daily at 2 AM
0 2 * * * /opt/clinic-emr/scripts/cleanup-jaeger-traces.sh >> /var/log/jaeger-cleanup.log 2>&1
```

**Storage Estimation:**
- 10% sampling: ~2.8GB/day
- 30-day retention: ~84GB
- PostgreSQL with compression: ~60-70GB actual storage

---

## 8. Grafana Integration

### 8.1 Jaeger Data Source Configuration

**Grafana Data Source Setup:**
```yaml
# File: grafana/provisioning/datasources/jaeger.yml
apiVersion: 1

datasources:
  - name: Jaeger
    type: jaeger
    access: proxy
    url: http://jaeger-query:16686
    isDefault: false
    version: 1
    editable: true
    jsonData:
      tracesToLogsV2:
        # Link traces to logs (MS4 Loki integration)
        datasourceUid: 'loki'
        spanStartTimeShift: '-1h'
        spanEndTimeShift: '1h'
        tags: ['trace_id']
      tracesToMetrics:
        # Link traces to metrics (MS4 Prometheus)
        datasourceUid: 'prometheus'
        queries:
          - name: 'Request Rate'
            query: 'sum(rate(http_requests_total{trace_id="$${__span.traceId}"}[5m]))'
```

### 8.2 Dashboard Designs

**Dashboard 1: Request Latency by Endpoint**
```json
{
  "title": "Request Latency by Endpoint",
  "panels": [
    {
      "title": "P50/P95/P99 Latency",
      "targets": [
        {
          "expr": "histogram_quantile(0.50, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route))",
          "legendFormat": "p50 - {{route}}"
        },
        {
          "expr": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route))",
          "legendFormat": "p95 - {{route}}"
        },
        {
          "expr": "histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route))",
          "legendFormat": "p99 - {{route}}"
        }
      ]
    },
    {
      "title": "Slowest Endpoints (P99 > 1s)",
      "targets": [
        {
          "expr": "histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route)) > 1"
        }
      ]
    }
  ]
}
```

**Dashboard 2: Error Rate by Service Operation**
```json
{
  "title": "Error Rate by Operation",
  "panels": [
    {
      "title": "5xx Error Rate",
      "targets": [
        {
          "expr": "sum(rate(http_requests_total{status_code=~\"5..\"}[5m])) by (route) / sum(rate(http_requests_total[5m])) by (route)",
          "legendFormat": "{{route}}"
        }
      ]
    },
    {
      "title": "Top Error Groups",
      "targets": [
        {
          "query": "SELECT error_type, occurrence_count FROM error_groups WHERE status = 'active' ORDER BY last_seen DESC LIMIT 10",
          "format": "table"
        }
      ]
    }
  ]
}
```

**Dashboard 3: Database Query Performance**
```json
{
  "title": "Database Performance",
  "panels": [
    {
      "title": "Query Duration Heatmap",
      "targets": [
        {
          "expr": "rate(db_query_duration_seconds_bucket[5m])",
          "format": "heatmap"
        }
      ]
    },
    {
      "title": "Slow Queries (>100ms)",
      "targets": [
        {
          "expr": "histogram_quantile(0.99, sum(rate(db_query_duration_seconds_bucket[5m])) by (le, table)) > 0.1",
          "legendFormat": "{{table}}"
        }
      ]
    },
    {
      "title": "Connection Pool Usage",
      "targets": [
        {
          "expr": "db_connection_pool_acquired / db_connection_pool_total * 100",
          "legendFormat": "Pool Utilization %"
        }
      ]
    }
  ]
}
```

**Dashboard 4: Trace Search Interface**
```json
{
  "title": "Trace Explorer",
  "panels": [
    {
      "title": "Recent Traces",
      "type": "jaeger-search",
      "datasource": "Jaeger",
      "options": {
        "service": "clinic-emr",
        "operation": "",
        "tags": "",
        "lookback": "1h",
        "limit": 20
      }
    },
    {
      "title": "Error Traces",
      "type": "jaeger-search",
      "datasource": "Jaeger",
      "options": {
        "service": "clinic-emr",
        "tags": "error=true",
        "lookback": "1h",
        "limit": 50
      }
    }
  ]
}
```

### 8.3 Alert Rules

**Prometheus Alert Rules for APM:**
```yaml
# File: prometheus/alerts/apm-alerts.yml
groups:
  - name: apm_performance
    interval: 30s
    rules:
      # High error rate
      - alert: HighErrorRate
        expr: (sum(rate(http_requests_total{status_code=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))) > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High error rate detected"
          description: "Error rate is {{ $value | humanizePercentage }} (threshold: 5%)"
      
      # Slow endpoint
      - alert: SlowEndpoint
        expr: histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le, route)) > 2
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Slow endpoint detected: {{ $labels.route }}"
          description: "P95 latency is {{ $value }}s (threshold: 2s)"
      
      # Database connection pool exhaustion
      - alert: DBPoolExhausted
        expr: (db_connection_pool_acquired / db_connection_pool_total) > 0.9
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Database connection pool nearly exhausted"
          description: "Pool utilization: {{ $value | humanizePercentage }}"
      
      # New error group detected
      - alert: NewErrorGroupDetected
        expr: changes(error_groups_total[10m]) > 0
        for: 0m
        labels:
          severity: info
        annotations:
          summary: "New error type detected"
          description: "A new error fingerprint has been recorded"
```

---

## 9. Implementation Approach

### 9.1 Phased Rollout

**Phase 1: Foundation (Week 1-2)**
- Install OpenTelemetry dependencies
- Initialize tracer with Jaeger exporter
- Deploy Jaeger (dev environment, in-memory)
- Implement basic HTTP middleware tracing
- Verify: Traces visible in Jaeger UI

**Phase 2: Database Instrumentation (Week 3)**
- Add otelpgx tracer to connection pool
- Implement repository-level manual spans
- Test: Database query traces appear in Jaeger
- Verify: <5% performance overhead

**Phase 3: Service Layer (Week 4)**
- Add manual spans to service methods
- Implement error tracking integration
- Create error aggregation tables
- Test: End-to-end traces (HTTP → Service → Repository → DB)

**Phase 4: Error Tracking (Week 5)**
- Implement error fingerprinting
- Create error tracking service
- Integrate with unified error handling middleware
- Test: Errors aggregated by fingerprint

**Phase 5: Performance Monitoring (Week 6)**
- Implement slow span processor
- Add Prometheus metrics export
- Create Grafana dashboards
- Test: Percentile queries, slow query detection

**Phase 6: Production Deployment (Week 7)**
- Deploy Jaeger with PostgreSQL storage
- Configure retention policies
- Set up alerting rules
- Load testing: Verify <5% overhead at scale

**Phase 7: Integration & Polish (Week 8)**
- Grafana dashboard refinement
- Documentation (setup, troubleshooting)
- UAT preparation
- Performance tuning

### 9.2 Overhead Testing Plan

**Performance Test Scenarios:**
1. **Baseline (No Tracing):** Measure without OpenTelemetry
2. **100% Sampling:** Measure with all traces sampled
3. **10% Sampling:** Measure with production sampling rate
4. **Adaptive Sampling:** Measure with errors + slow requests

**Metrics to Measure:**
- CPU usage (target: <5% increase)
- Memory usage (target: <100MB increase)
- Request latency (target: <50ms P95 increase)
- Throughput (target: <5% decrease)

**Load Test Configuration:**
```bash
# Apache Bench: 1000 requests, 50 concurrent
ab -n 1000 -c 50 http://localhost:8080/api/patients

# Expected Results (10% sampling):
# - CPU overhead: 2-3%
# - Memory overhead: 50-80MB
# - Latency increase: 20-30ms (P95)
```

**Acceptance Criteria:**
- CPU overhead <5% ✓ (NFR2.4)
- Memory overhead <100MB ✓
- P95 latency increase <50ms ✓
- No errors or panics during load test ✓

### 9.3 Sampling Strategy Tuning

**Initial Configuration:**
- Baseline: 10% random sampling
- Errors: 100% sampling (status_code >= 400)
- Slow: 100% sampling (duration > 2s)

**Tuning Process:**
1. **Week 1-2:** Run with 100% sampling (development only)
2. **Week 3-4:** Switch to 10% + errors + slow (staging)
3. **Week 5+:** Monitor storage growth, adjust if needed

**Adjustment Criteria:**
- **Increase sampling** if missing critical traces
- **Decrease sampling** if storage exceeds 100GB/30 days
- **Adjust slow threshold** based on actual P95 latency

---

## 10. Integration Points

### 10.1 Existing Prometheus Metrics (MS4)

**Complementary Relationship:**
- **Prometheus:** Aggregate metrics (request count, error rate, latency percentiles)
- **OpenTelemetry:** Individual request traces (detailed flow, errors)

**Data Flow:**
```
Application
  ├─> OpenTelemetry SDK
  │     ├─> Jaeger (traces)
  │     └─> Prometheus Exporter (metrics)
  │
  └─> Prometheus Client (MS4)
        └─> Prometheus (existing metrics)
```

**Unified Metrics:**
```go
// OpenTelemetry metrics automatically exported to Prometheus
// No duplication - both systems use same underlying data
```

### 10.2 Existing Logging Infrastructure (MS4)

**Trace-Log Correlation:**
```go
// Structured logging with trace IDs
logger.Info("patient created",
    "patient_id", patient.ID,
    "user_id", userID,
    "trace_id", trace.SpanFromContext(ctx).SpanContext().TraceID().String(),
    "span_id", trace.SpanFromContext(ctx).SpanContext().SpanID().String(),
)
```

**Grafana Linking:**
- Logs (Loki) → Traces (Jaeger) via trace_id
- Traces (Jaeger) → Logs (Loki) via time range + trace_id
- Metrics (Prometheus) → Traces (Jaeger) via time range

### 10.3 Health Check System (Future - Issue #074)

**Tracing Health Checks:**
```go
// Health check endpoint traced like any other endpoint
func HealthCheckHandler(w http.ResponseWriter, r *http.Request) {
    ctx, span := tracer.Start(r.Context(), "health.check")
    defer span.End()
    
    // Check database
    if err := db.Ping(ctx); err != nil {
        span.RecordError(err)
        span.SetStatus(codes.Error, "database unavailable")
        http.Error(w, "unhealthy", 503)
        return
    }
    
    span.SetStatus(codes.Ok, "healthy")
    w.WriteHeader(200)
    w.Write([]byte(`{"status":"healthy"}`))
}
```

**Integration:**
- Health check failures appear in traces
- Prometheus alerts can reference trace IDs
- Jaeger shows health check timing trends

---

## 11. Security Considerations

### 11.1 Sensitive Data in Traces

**PHI Protection:**
- **Never log PHI** in span attributes (patient names, DOB, SSN, diagnoses)
- **Use IDs only** (patient.id, user.id - UUIDs are not PHI)
- **Sanitize SQL** (use $1, $2 placeholders, not actual parameter values)
- **Redact sensitive fields** in error messages

**Example - Safe Attributes:**
```go
span.SetAttributes(
    attribute.String("patient.id", "uuid-here"),        // ✓ Safe (UUID)
    attribute.String("user.role", "Doctor"),            // ✓ Safe (role)
    attribute.String("operation", "create_patient"),    // ✓ Safe (operation)
)

// ✗ NEVER:
// attribute.String("patient.name", "John Doe")
// attribute.String("patient.ssn", "123-45-6789")
// attribute.String("diagnosis", "Diabetes Type 2")
```

### 11.2 Trace Data Access Control

**Jaeger UI Access:**
- Deploy behind Nginx reverse proxy with authentication
- Restrict to Admin, Operations, Auditor roles only
- Use existing session-based auth from MS2

**Nginx Configuration:**
```nginx
location /jaeger/ {
    auth_request /auth/check;  # Existing auth system
    proxy_pass http://localhost:16686/;
}
```

### 11.3 Trace Retention and Deletion

**Compliance:**
- 30-day retention aligns with operational monitoring (not long-term audit)
- Traces do not contain PHI (safe to retain)
- Automated deletion via retention policy

**Audit Trail:**
- Trace access not logged separately (operational tool, not patient record)
- If future compliance requires: Add Jaeger access logging

---

## 12. Testing Strategy

### 12.1 Unit Tests

**Tracer Initialization:**
```go
func TestTracerInitialization(t *testing.T) {
    cfg := &config.TracingConfig{
        Enabled: true,
        ServiceName: "test-service",
        JaegerEndpoint: "http://localhost:14268/api/traces",
        SamplingRate: 1.0,
    }
    
    shutdown, err := tracing.InitTracer(cfg)
    assert.NoError(t, err)
    defer shutdown(context.Background())
    
    // Verify tracer is set
    tracer := otel.Tracer("test")
    assert.NotNil(t, tracer)
}
```

**Adaptive Sampler:**
```go
func TestAdaptiveSampler_AlwaysSampleErrors(t *testing.T) {
    sampler := tracing.NewAdaptiveSampler(&config.TracingConfig{
        SamplingRate: 0.0,  // 0% baseline
        SampleErrors: true,
    })
    
    params := trace.SamplingParameters{
        Attributes: []attribute.KeyValue{
            attribute.Int("http.status_code", 500),
        },
    }
    
    result := sampler.ShouldSample(params)
    assert.Equal(t, trace.RecordAndSample, result.Decision)
}
```

### 12.2 Integration Tests

**End-to-End Tracing:**
```go
func TestEndToEndTracing(t *testing.T) {
    // Setup in-memory Jaeger exporter
    exporter := setupTestExporter(t)
    
    // Make HTTP request
    resp := makeTestRequest("/api/patients/123")
    assert.Equal(t, 200, resp.StatusCode)
    
    // Verify spans exported
    spans := exporter.GetSpans()
    assert.GreaterOrEqual(t, len(spans), 3) // HTTP, Service, Repository
    
    // Verify span relationships
    assert.Equal(t, spans[1].ParentSpanID, spans[0].SpanID)
    assert.Equal(t, spans[2].ParentSpanID, spans[1].SpanID)
}
```

### 12.3 Performance Tests

**Overhead Measurement:**
```go
func BenchmarkWithoutTracing(b *testing.B) {
    // Disable tracing
    otel.SetTracerProvider(trace.NewNoopTracerProvider())
    
    for i := 0; i < b.N; i++ {
        makeTestRequest("/api/patients/123")
    }
}

func BenchmarkWithTracing(b *testing.B) {
    // Enable tracing with 10% sampling
    setupTracer(0.1)
    
    for i := 0; i < b.N; i++ {
        makeTestRequest("/api/patients/123")
    }
}

// Expected: <5% performance difference
```

---

## 13. Documentation Requirements

### 13.1 Setup Guide

**Topics:**
- Installing dependencies (go.mod)
- Deploying Jaeger (Docker Compose)
- Configuring environment variables
- Verifying traces in Jaeger UI
- Grafana dashboard import

### 13.2 Troubleshooting Guide

**Common Issues:**
- Traces not appearing in Jaeger
- High memory usage
- Slow query false positives
- Jaeger connection errors

### 13.3 Operations Runbook

**Daily Operations:**
- Monitoring trace volume
- Reviewing error groups
- Jaeger storage management
- Performance tuning

---

## 14. Success Criteria

### 14.1 Functional Requirements

- [ ] HTTP requests automatically traced
- [ ] Database queries traced with timing
- [ ] Service methods traced
- [ ] Errors captured with stack traces
- [ ] Error aggregation by fingerprint
- [ ] Traces visible in Jaeger UI
- [ ] Grafana dashboards functional
- [ ] Prometheus metrics exported
- [ ] 30-day trace retention working

### 14.2 Non-Functional Requirements

- [ ] <5% CPU overhead (NFR2.4)
- [ ] <100MB memory overhead
- [ ] P95 latency increase <50ms
- [ ] Traces searchable in <2 seconds
- [ ] No PHI in trace data
- [ ] Jaeger UI requires authentication
- [ ] 100% error sampling
- [ ] Slow query detection (>100ms)

### 14.3 Integration Requirements

- [ ] Compatible with existing Prometheus metrics
- [ ] Compatible with existing logging
- [ ] Compatible with existing authentication
- [ ] Zero breaking changes to MS1-MS5 code
- [ ] Works on Windows dev and Ubuntu prod

---

## 15. Future Enhancements (Post-MS6)

### 15.1 MS7+ Potential Features

**Advanced Tracing:**
- External API call tracing (HL7, external EHR)
- Cross-service tracing (if microservices adopted)
- Baggage propagation (tenant ID, feature flags)

**Advanced Monitoring:**
- Real user monitoring (RUM) with browser tracing
- Continuous profiling (Pyroscope integration)
- Distributed context propagation

**Operational:**
- Automated anomaly detection
- SLO/SLI tracking and reporting
- Capacity planning insights

---

## References

**OpenTelemetry:**
- OpenTelemetry Go SDK: https://opentelemetry.io/docs/instrumentation/go/
- W3C Trace Context: https://www.w3.org/TR/trace-context/
- Semantic Conventions: https://opentelemetry.io/docs/specs/semconv/

**Jaeger:**
- Jaeger Architecture: https://www.jaegertracing.io/docs/latest/architecture/
- Jaeger PostgreSQL Storage: https://github.com/jaegertracing/jaeger/tree/main/plugin/storage/grpc

**Prior Milestones:**
- MS4: Prometheus + Grafana monitoring infrastructure
- MS3: Audit logging foundation
- MS2: Session management and authentication
- MS5: Context propagation patterns

---

**Status:** 🔄 Ready for Review  
**Next:** Issue #074 (Health Checks Design)  
**Last Updated:** 2024-12-06
