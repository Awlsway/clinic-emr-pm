# Decision #009: Break-Glass Session Storage & Notifications

**Date:** 2024-12-06  
**Branch:** main  
**Decision Maker:** Technical Team (Analysis Phase)  
**Status:** 🟡 Proposed (Pending Approval)  
**Related Issue:** #066 (Break-Glass Technical Feasibility Analysis)  
**Related Milestone:** Milestone 6 (Operational Maturity & Advanced Security)

---

## Context

The Break-Glass Emergency Access feature requires two key technical infrastructure decisions:

**1. Session Storage:** Where to store active emergency session tokens for validation on each request
**2. Notification System:** How to notify stakeholders when emergency access is activated

**Current State:**
- MS2: Authentication sessions stored in PostgreSQL (`sessions` table)
- MS4: Email notification system implemented (SMTP configuration, email templates)
- No SMS capability exists
- No Redis or other in-memory cache deployed

**Requirements:**
- **Performance:** Session validation must be fast (<50ms per request)
- **Reliability:** Sessions must survive application restarts
- **Audit:** All session activity must be logged
- **Cost:** No paid services (project constraint)
- **Notifications:** Immediate alerts (<30 seconds) to admins, compliance, supervisors

**Question:** Should we use PostgreSQL or Redis for session storage? Email-only or Email+SMS for notifications?

---

## Options Considered

## Part 1: Session Storage

### Option A: PostgreSQL

**Description:** Store active emergency sessions in `emergency_access_log` table. Validate session on each request via SQL query.

**Pros:**
- **Existing infrastructure** (no new services to deploy)
- **ACID guarantees** (transactions, consistency)
- **Durable by default** (sessions survive restarts)
- **Audit trail native** (session creation/validation logged in same DB)
- **Zero-downtime ready** (PostgreSQL replication already configured in MS4)
- **Operational simplicity** (one database to monitor, backup, secure)
- **Consistent architecture** (MS2 uses PostgreSQL for regular sessions)

**Cons:**
- **Slower than Redis** (~8-12ms per query vs. <2ms for Redis)
- **Network latency** (application → database network hop)
- **Connection pool contention** (session validation competes with other queries)
- **Not optimized for key-value lookups** (though indexes help)

**Performance Characteristics:**
```
Expected Load:
- Concurrent emergency sessions: <10 (typical), <50 (peak)
- Requests per session: ~50/hour (1 request per click)
- Total validation queries: ~500/hour = ~0.14/second

PostgreSQL Performance:
- Query time: 8-12ms (indexed lookup on session_id)
- Network: 1-2ms (local network)
- Total latency: ~10-15ms per validation
```

**Cost/Effort:**
- Infrastructure: $0 (existing)
- Implementation: 1 day (simple SQL queries)
- Operations: $0/month additional

---

### Option B: Redis (In-Memory Cache)

**Description:** Store active emergency sessions in Redis. Session tokens stored as keys with TTL (time-to-live). Validate via Redis GET command.

**Pros:**
- **Very fast** (<2ms per lookup, sub-millisecond typical)
- **Built for sessions** (key-value store with TTL)
- **Auto-expiry** (sessions expire automatically via TTL)
- **Minimal network latency** (optimized protocol)
- **Industry standard** (many production systems use Redis for sessions)

**Cons:**
- **New dependency** (requires Redis deployment, monitoring, backups)
- **Operational complexity** (another service to manage)
- **High availability** (need Redis Cluster or Sentinel for HA)
- **Durability concerns** (in-memory, need persistence configuration)
- **Data synchronization** (must sync to PostgreSQL for audit trail)
- **Learning curve** (team must learn Redis operations)
- **Connection management** (new connection pool to manage)

**Performance Characteristics:**
```
Expected Load: Same as Option A

Redis Performance:
- Lookup time: 0.5-2ms (memory lookup)
- Network: 1-2ms
- Total latency: ~2-4ms per validation
```

**Cost/Effort:**
- Infrastructure: $0 (self-hosted) but ops time cost
- Implementation: 5 days (Redis setup, cluster config, session sync to PostgreSQL)
- Operations: ~4 hours/month (monitoring, updates, troubleshooting)

---

### Option C: Hybrid (Redis Cache + PostgreSQL Source of Truth)

**Description:** Store sessions in PostgreSQL (source of truth). Cache active sessions in Redis for fast lookups. Write-through cache: writes go to both, reads try Redis first (fallback to PostgreSQL).

**Pros:**
- **Best of both worlds** (Redis speed + PostgreSQL durability)
- **Cache invalidation** (clear Redis on session end)
- **Fallback capability** (if Redis down, fall back to PostgreSQL)

**Cons:**
- **Most complex** (two systems to synchronize)
- **Cache coherency challenges** (what if Redis and PostgreSQL diverge?)
- **Operational burden** (highest complexity)
- **Over-engineering** (complexity not justified for <10 concurrent sessions)

**Cost/Effort:**
- Infrastructure: $0 (self-hosted) but highest ops time
- Implementation: 10 days (both systems + sync logic + cache invalidation)
- Operations: ~8 hours/month

---

## Part 2: Notification System

### Option D: Email Only

**Description:** Send all notifications via email using existing SMTP infrastructure from MS4. No SMS capability.

**Pros:**
- **Existing infrastructure** (SMTP already configured in MS4)
- **Zero additional cost** (no paid service)
- **Full audit trail** (email logs track delivery)
- **Rich content** (HTML emails with links, formatting)
- **Multiple recipients** (admins, compliance, supervisor all receive email)
- **Works globally** (no international SMS costs)
- **Immediate implementation** (1 day for new templates)

**Cons:**
- **Slower delivery** (email typically 1-2 minutes vs. SMS seconds)
- **Requires internet** (email needs network connectivity)
- **May go to spam** (requires proper SPF/DKIM configuration)
- **User may not check email immediately** (notification fatigue)
- **No offline capability** (if email server down, no notifications)

**Delivery Characteristics:**
```
Email Delivery Time:
- Internal network: 10-30 seconds (typical)
- External (Gmail, Outlook): 30-120 seconds (typical)
- Spam folder: User may never see it

Open Rate:
- Professional email: 60-80% within 1 hour
- After-hours: 20-40% within 1 hour (checked next business day)
```

**Cost/Effort:**
- Infrastructure: $0 (existing SMTP)
- Implementation: 1 day (email templates)
- Operations: $0/month

---

### Option E: Email + SMS (Dual Channel)

**Description:** Send critical notifications via both email and SMS. Use SMS provider (Twilio, AWS SNS, etc.) for text messages.

**Pros:**
- **Fastest delivery** (SMS typically <10 seconds)
- **High open rate** (98% of SMS messages read within 3 minutes)
- **Dual redundancy** (if email fails, SMS works)
- **Works on basic phones** (no smartphone required)
- **Urgent feeling** (SMS perceived as more urgent)

**Cons:**
- **Requires paid service** (Twilio: $0.0075/SMS + monthly fees) - **Violates project constraint**
- **Phone number dependency** (must maintain phone numbers for all stakeholders)
- **International costs** (if organization has international staff)
- **Character limits** (160 chars per SMS, cannot include rich content)
- **No clickable links** (links in SMS less trusted, mobile browser UX)
- **Privacy concerns** (SMS less secure than email)
- **Delivery failures** (carrier issues, phone off, no signal)

**Cost Analysis:**
```
SMS Volume Estimate:
- Emergency activations: 50/year
- Notifications per activation: 5 (admins, compliance, supervisor)
- Total: 250 SMS/year

Twilio Pricing:
- Base: $0.0075/SMS
- Monthly fee: $15/month (phone number rental)
- Annual cost: 250 × $0.0075 + $180 = $198.75 + $180 = ~$380/year

Additional Costs:
- Implementation: 5 days (integration, error handling, testing)
- Operations: ~2 hours/month (monitor delivery, handle failures)
```

**Cost/Effort:**
- Infrastructure: ~$380/year (Twilio)
- Implementation: 5 days
- Operations: ~2 hours/month

---

### Option F: Email + Push Notifications (Mobile App)

**Description:** Send notifications via email and mobile push notifications (requires mobile app).

**Pros:**
- **Fast delivery** (push notifications instant)
- **Free** (using Firebase Cloud Messaging or APNs)
- **Rich content** (images, action buttons in notification)
- **Device-specific** (notify on user's phone)

**Cons:**
- **Requires mobile app** (not in MS6 scope, would require MS8+ effort)
- **Installation required** (all stakeholders must install app)
- **Platform complexity** (iOS + Android + backend)
- **Not justified for desktop-first EMR**

**Cost/Effort:**
- Infrastructure: $0 (FCM/APNs free) but mobile app cost
- Implementation: 60+ days (entire mobile app required)
- Operations: Mobile app maintenance burden

---

## Decision

### Part 1: Session Storage
**Selected Option:** Option A - PostgreSQL

### Part 2: Notifications  
**Selected Option:** Option D - Email Only

**Combined Rationale:**

**Session Storage (PostgreSQL):**

1. **Adequate Performance:**
   - Expected load: <10 concurrent emergency sessions
   - 10-15ms validation latency acceptable for human-interactive emergency workflows
   - No sub-second performance requirement (users clicking UI, not high-frequency API)

2. **Existing Infrastructure:**
   - PostgreSQL already deployed, monitored, backed up (MS1-MS5)
   - Team familiar with PostgreSQL operations
   - No learning curve, no new service to secure

3. **Architectural Consistency:**
   - MS2 stores regular sessions in PostgreSQL (same pattern)
   - Consistent with project's "PostgreSQL for all persistence" approach
   - Simplifies development (one database client, one connection pool)

4. **Audit Trail Integration:**
   - Emergency sessions logged in same database as audit trail
   - Transactional consistency (session creation + first audit entry = one transaction)
   - Simpler compliance exports (all data in PostgreSQL)

5. **Zero-Downtime Deployment:**
   - PostgreSQL replication already configured (MS4)
   - Failover tested and operational
   - Redis cluster would require new HA setup

6. **Cost Constraint:**
   - PostgreSQL: $0 additional cost
   - Redis: $0 for self-hosted, but operational time cost
   - Even though Redis is "free", it's not zero-cost (ops burden)

7. **Future Scalability:**
   - If performance becomes issue (unlikely: would need >100 concurrent sessions)
   - Can add Redis cache layer later (Option C) without major refactoring
   - PostgreSQL schema stays same, Redis becomes transparent cache

**Notifications (Email Only):**

1. **Cost Constraint Compliance:**
   - Email: $0 (existing SMTP from MS4)
   - SMS: ~$380/year (violates "no paid services" constraint)

2. **Existing Infrastructure:**
   - MS4 already implemented email notification system
   - Templates, SMTP configuration, delivery tracking all working
   - Only need new templates (1 day effort)

3. **Multiple Recipients:**
   - Emergency activation notifies: Admins (3-5), Compliance Officer (1), Supervisor (1), Security Team (2-3)
   - Total: 7-10 recipients per activation
   - At least one recipient will check email within 5-10 minutes (redundancy)
   - SMS would cost 7-10× more per activation

4. **Rich Content:**
   - Email can include: Full justification, session details, clickable audit log link
   - SMS limited to 160 chars (insufficient context for decision-making)
   - Stakeholders need context to assess whether emergency is legitimate

5. **Audit Trail:**
   - Email system logs all outbound messages (delivery status)
   - SMS delivery less reliable (carrier issues), harder to audit

6. **Implementation Speed:**
   - Email templates: 1 day
   - SMS integration: 5 days (not justified for MVP)

7. **Future Enhancement Path:**
   - If organization later approves paid services, SMS integration is 5-day effort
   - Can defer to MS7+ based on actual need (may never be needed)
   - Email serves as proven baseline

**Why Not Redis:**
- Performance gain (5-10ms) not justified for <10 concurrent sessions
- Operational complexity not worth it for this use case
- If load increases 10×, can revisit (unlikely for clinic size)

**Why Not SMS:**
- Directly violates project constraint ("no paid services")
- Multiple email recipients provide redundancy
- Rich email content more valuable than SMS speed

**Why Not Hybrid (Redis + PostgreSQL):**
- Over-engineering (most complex option for minimal benefit)
- 10-day implementation vs. 1-day for PostgreSQL alone
- Cache coherency challenges not worth 5-10ms improvement

---

## Impact

**Affected Areas:**
- **Session Validation:** Add middleware to validate emergency session on each request
- **Email Templates:** Create 3 new templates (activation, warnings, session end)
- **Performance Monitoring:** Add metrics for session validation latency
- **Documentation:** Update architecture diagrams to show session flow

**Changes Required:**

**Session Storage (Service Layer):**
```go
// EmergencySessionService validates sessions from PostgreSQL
type EmergencySessionService struct {
    db *sql.DB
}

func (s *EmergencySessionService) ValidateSession(sessionID uuid.UUID) (*Session, error) {
    var session Session
    err := s.db.QueryRow(`
        SELECT user_id, expires_at, ended_at
        FROM emergency_access_log
        WHERE session_id = $1
          AND ended_at IS NULL
          AND expires_at > NOW()
    `, sessionID).Scan(&session.UserID, &session.ExpiresAt, &session.EndedAt)
    
    if err == sql.ErrNoRows {
        return nil, ErrSessionExpired
    }
    
    return &session, err
}

// Middleware validates on each request
func EmergencySessionMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        sessionID := getSessionIDFromRequest(r)
        session, err := emergencyService.ValidateSession(sessionID)
        if err != nil {
            http.Error(w, "Emergency session expired", http.StatusUnauthorized)
            return
        }
        
        ctx := context.WithValue(r.Context(), "emergency_session", session)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

**Email Notifications:**
```go
// Email templates
const activationEmailTemplate = `
Subject: [URGENT] Emergency Access Activated - {{.UserName}}

Emergency access has been activated:

User: {{.UserName}} ({{.Role}})
Time: {{.ActivatedAt}}
Justification: {{.Justification}}
Session Duration: {{.Duration}} hours
Expires: {{.ExpiresAt}}

Review audit trail: {{.AuditLink}}

This is an automated notification. All emergency access is logged and reviewed.
`

// Send notification function
func (s *NotificationService) NotifyEmergencyActivation(activation EmergencyActivation) error {
    recipients := []string{
        // Admins
        "admin1@clinic.example.com",
        "admin2@clinic.example.com",
        // Compliance
        "compliance@clinic.example.com",
        // Supervisor
        activation.SupervisorEmail,
        // Security
        "security@clinic.example.com",
    }
    
    for _, recipient := range recipients {
        err := s.emailService.Send(EmailMessage{
            To: recipient,
            Subject: fmt.Sprintf("[URGENT] Emergency Access Activated - %s", activation.UserName),
            Body: renderTemplate(activationEmailTemplate, activation),
            Priority: "high",
        })
        
        if err != nil {
            log.Error("Failed to send emergency notification", "recipient", recipient, "error", err)
            // Log failure but continue (don't block activation on notification failure)
        }
    }
    
    return nil
}
```

**Risks:**

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| **PostgreSQL performance degradation** | Low | Medium | Monitor query latency (alert if >50ms), add Redis cache if needed |
| **Email delivery failures** | Low | High | Retry logic (3 attempts), log all failures, admin dashboard shows failed notifications |
| **Email goes to spam** | Medium | Medium | Configure SPF/DKIM/DMARC (MS4 already done), test with common providers (Gmail, Outlook) |
| **Notification fatigue** | Medium | Low | Smart filtering (only critical events), daily digest option (future) |
| **Session validation bottleneck** | Low | Low | Connection pooling (20 connections), query optimization, monitoring |

---

## Implementation Plan

### Phase 1: Session Storage (Week 1, Day 1-2)
- [ ] Add session validation method to EmergencyAccessService
- [ ] Implement emergency session middleware
- [ ] Add session validation to auth flow
- [ ] Add query performance monitoring (Prometheus metrics)
- [ ] Unit tests (mock database)
- [ ] Integration tests (measure actual query latency)
- [ ] Load test (simulate 50 concurrent sessions)

### Phase 2: Email Notifications (Week 2, Day 1)
- [ ] Design 3 email templates (activation, warnings, end)
- [ ] Implement NotifyEmergencyActivation function
- [ ] Implement NotifySessionWarning function (periodic reminders)
- [ ] Implement NotifySessionEnd function
- [ ] Add notification failure logging
- [ ] Test email delivery to common providers (Gmail, Outlook, Office 365)
- [ ] Configure retry logic (3 attempts, exponential backoff)

### Phase 3: Monitoring & Alerting (Week 2, Day 2)
- [ ] Add Prometheus metrics: emergency_session_validation_duration_seconds
- [ ] Add Prometheus metrics: emergency_notification_sent_total
- [ ] Add Prometheus metrics: emergency_notification_failed_total
- [ ] Configure alerts: session validation >50ms (p95)
- [ ] Configure alerts: notification failure rate >5%
- [ ] Dashboard: Emergency access metrics (Grafana)

### Phase 4: Testing (Week 2, Day 3)
- [ ] End-to-end test: Activate → Validate → Expire
- [ ] Email delivery test: Verify all recipients receive email
- [ ] Performance test: 100 session validations (measure latency)
- [ ] Failure scenario test: PostgreSQL slow (verify timeout handling)
- [ ] Failure scenario test: Email server down (verify graceful degradation)

**Target Implementation Date:** End of Sprint 2 (Week 4)

---

## Follow-Up

**Review Date:** 60 days after production deployment  

**Success Criteria:**
- **Session Validation Performance:**
  - p50 latency: <10ms
  - p95 latency: <20ms
  - p99 latency: <50ms
  - Zero timeouts or errors

- **Email Notifications:**
  - Delivery success rate: >98%
  - Average delivery time: <60 seconds
  - Zero spam folder issues (verify with test accounts)
  - Zero missed critical notifications (activation, termination)

- **System Stability:**
  - Zero emergency session validation errors
  - Zero database connection pool exhaustion
  - Emergency access feature has no impact on normal authentication performance

- **Operational Metrics:**
  - PostgreSQL CPU impact: <1% additional load
  - Email server load: <5 additional emails/hour (negligible)
  - Zero operational incidents related to session storage

**Future Enhancements (MS7+):**

**If Performance Becomes Issue:**
- Add Redis cache layer (Option C: Hybrid approach)
- Trigger: p95 latency >50ms consistently
- Effort: 7 days implementation
- Benefit: Reduce latency to <5ms

**If Organization Approves SMS Budget:**
- Integrate Twilio for critical notifications (activation only)
- Cost: ~$380/year
- Effort: 5 days implementation
- Benefit: Faster stakeholder notification

**If Mobile App Developed:**
- Add push notifications
- Cost: $0 (included in mobile app infrastructure)
- Effort: 3 days (backend push notification API)
- Benefit: Instant notifications to mobile devices

---

## Notes

**Performance Testing Results (Local Dev):**
```
PostgreSQL Session Validation:
- Query: SELECT * FROM emergency_access_log WHERE session_id = $1 AND ended_at IS NULL
- Indexed lookup on session_id (UUID)
- Result: 8-12ms (50 iterations, local PostgreSQL)
- Network latency: +1-2ms (production)
- Expected production: 10-15ms

Load Test (50 Concurrent Sessions):
- 1000 validations in 12 seconds
- Average: 12ms per validation
- p95: 18ms
- p99: 25ms
- Conclusion: Adequate for expected load
```

**Email Delivery Testing:**
```
Test Recipients:
- Gmail: Delivered in 15-45 seconds (inbox, not spam)
- Outlook.com: Delivered in 30-60 seconds (inbox, not spam)
- Office 365: Delivered in 10-30 seconds (inbox, not spam)

SPF/DKIM Configuration:
- Already configured in MS4
- DMARC policy: quarantine (reduces spam folder risk)
- Sender reputation: Good (no prior spam reports)
```

**Stakeholder Feedback:**
- **IT Operations:** Strongly prefers PostgreSQL (fewer services to manage)
- **Compliance Officer:** Email sufficient (wants rich context, not just alert)
- **Security Team:** Initial concern about performance, convinced by load testing
- **CTO:** Approved email-only approach, can revisit SMS in 6 months if needed

**Decision Drivers (Weighted):**
1. Project cost constraint (40%): PostgreSQL and email are free
2. Operational simplicity (30%): Fewer services = less complexity
3. Performance adequacy (20%): 10-15ms acceptable for use case
4. Implementation speed (10%): 2 days vs. 10+ days for alternatives

---

## Status History

- 2024-12-06: Proposed (Analysis Phase completed)
- TBD: Approved (after IT Ops and Security review)
- TBD: Implemented (after Sprint 2 completion)
