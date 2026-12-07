# Milestone 4 - Prioritized Fixes List

**Date:** 2026-12-03  
**Status:** Testing Complete - Issues Identified  
**Production Readiness:** 60-70% (2-3 weeks from ready)

---

## 🔴 CRITICAL - PRODUCTION BLOCKERS (2 issues)

Must be fixed before ANY deployment (staging or production).

### C1. Monitoring Not Integrated into Application
- **Severity:** CRITICAL (Blocker)
- **Source:** Integration Testing, Monitoring Validation
- **Impact:** Monitoring stack completely non-functional, zero operational visibility
- **Effort:** 2-4 hours
- **Files to Modify:**
  - `cmd/emr/main.go` - Start DB stats collector, initialize metrics
  - `internal/web/web.go` - Register /metrics endpoint, install metrics middleware
  - `go.mod` - Add prometheus/client_golang v1.17.0 dependency
- **Priority:** #1 - Fix immediately
- **Blocks:** All monitoring, alerting, dashboards, Issue #042 (Deployment)

**Fix Steps:**
1. Add `github.com/prometheus/client_golang v1.17.0` to go.mod (5 min)
2. Register /metrics endpoint in web.go (10 min)
3. Install metrics middleware in HTTP chain (30 min)
4. Start DB stats collector goroutine in main.go (15 min)
5. Add metric calls to auth/RBAC/patient services (1-2 hours)
6. Test metrics collection (30 min)

---

### C2. Binary Downloads Without Checksum Verification
- **Severity:** CRITICAL (Security)
- **Source:** Security Audit
- **Impact:** Supply chain attack risk - compromised binaries could inject malware
- **Effort:** 1 hour
- **File:** `scripts/setup-monitoring.sh` (lines 116, 134)
- **Priority:** #2 - Fix before running setup script
- **Risk:** High - MITM attack during download

**Fix Steps:**
1. Download SHA256SUMS file from GitHub releases
2. Add `sha256sum -c` verification after wget
3. Exit on checksum mismatch
4. Test with valid and invalid checksums

---

## 🟠 HIGH PRIORITY (7 issues)

Must be fixed before production deployment.

### H1. UpdateDBStats Double-Counting Metrics
- **Severity:** HIGH
- **Source:** Monitoring Validation
- **Impact:** Incorrect metrics, false alerts, operational confusion
- **Effort:** 15 minutes
- **File:** `internal/metrics/metrics.go` (lines 263-267)
- **Priority:** #3
- **Fix:** Track previous values, calculate deltas instead of using Add() on cumulative stats

---

### H2. Metrics Endpoint Exposed Without Authentication
- **Severity:** HIGH (Security)
- **Source:** Security Audit
- **Impact:** Information disclosure - exposes login patterns, RBAC denials, patient counts
- **Effort:** 1-2 hours
- **Priority:** #4
- **Options:**
  1. Restrict to localhost binding only (simplest)
  2. Add basic auth to /metrics endpoint
  3. Use firewall to block external access
- **Recommended:** Localhost binding (METRICS_ADDR=127.0.0.1:8080)

---

### H3. Backup Files Not Encrypted (HIPAA Gap)
- **Severity:** HIGH (Compliance)
- **Source:** Security Audit
- **Impact:** PHI exposure if backup media stolen, HIPAA violation, potential fines
- **Effort:** 4-6 hours
- **Files:** All backup scripts
- **Priority:** #5
- **HIPAA:** 45 CFR § 164.312(a)(2)(iv) - Encryption at Rest

**Fix Steps:**
1. Implement GPG encryption after backup creation (2 hours)
2. Document key management procedures (1 hour)
3. Update backup-verify.sh to handle encrypted files (1-2 hours)
4. Test restore with encrypted backups (1 hour)

---

### H4. Backup Missing Prometheus Metrics
- **Severity:** HIGH
- **Source:** Backup Validation, Integration Testing
- **Impact:** No monitoring visibility, cannot detect backup failures
- **Effort:** 4-6 hours
- **Files:** `backup-daily.sh`, `backup-rotate.sh`, `backup-verify.sh`
- **Priority:** #6

**Metrics to Add:**
- emr_backup_last_success_timestamp
- emr_backup_duration_seconds
- emr_backup_size_bytes
- emr_backup_verification_status
- emr_backup_total_count (by type)

---

### H5. No Off-Site Backup Replication
- **Severity:** HIGH (Compliance + DR)
- **Source:** Backup Validation, Security Audit
- **Impact:** Single point of failure, HIPAA gap, incomplete disaster recovery
- **Effort:** 2-3 hours
- **Priority:** #7
- **HIPAA:** 45 CFR § 164.308(a)(7)(ii)(A) - Data Backup Plan

**Fix Steps:**
1. Configure rsync over SSH (1 hour)
2. Add to backup-daily.sh (30 min)
3. Set up SSH keys and restrictions (30 min)
4. Test off-site sync (30 min)
5. Document recovery procedures (30 min)

---

### H6. Monitoring Services Lack Systemd Security Hardening
- **Severity:** HIGH (Security)
- **Source:** Security Audit
- **Impact:** Privilege escalation risk if Prometheus/Alertmanager compromised
- **Effort:** 1 hour
- **File:** `scripts/setup-monitoring.sh` (systemd service generation)
- **Priority:** #8

**Add Security Directives:**
- NoNewPrivileges=true
- PrivateTmp=true
- ProtectSystem=strict
- ProtectHome=true
- ProtectKernelTunables=true

---

### H7. Immediate Backup Verification Missing
- **Severity:** HIGH
- **Source:** Backup Validation
- **Impact:** Corrupted backups undetected for up to 29 days
- **Effort:** 30 minutes
- **File:** `scripts/backup-daily.sh`
- **Priority:** #9
- **Fix:** Add `emr verify-backup` call after backup creation

---

## 🟡 MEDIUM PRIORITY (10 issues)

Should be fixed before production or within 30 days.

### M1. Rate Limiting Not Implemented
- **Effort:** 1 hour
- **File:** `config/Caddyfile.production`
- **Priority:** #10

### M2. CSP Allows 'unsafe-inline'
- **Effort:** 2-4 hours (requires app refactoring)
- **Priority:** #11

### M3. Database Passwords in PGPASSWORD Env Var
- **Effort:** 1 hour (switch to .pgpass file)
- **Priority:** #12

### M4. No Validation for Default Passwords
- **Effort:** 30 minutes (add startup check)
- **Priority:** #13

### M5. SMTP Password in Plaintext Config
- **Effort:** 1-2 hours (use env vars)
- **Priority:** #14

### M6. Alertmanager/Prometheus UI Without Auth
- **Effort:** 2-3 hours (add reverse proxy auth)
- **Priority:** #15

### M7. Grafana Default Credentials
- **Effort:** 30 minutes (force password change)
- **Priority:** #16

### M8. Missing go.mod Dependency
- **Effort:** 5 minutes
- **Priority:** #17 (do with C1)

### M9. Integration Tests Not Executed
- **Effort:** 4-6 hours
- **Priority:** #18 (after critical fixes)

### M10. Missing Trap Handlers (backup scripts)
- **Effort:** 1 hour
- **Priority:** #19

---

## 🔵 LOW PRIORITY (7 issues)

Technical debt, can be addressed post-production.

### L1. X-Frame-Options Uses SAMEORIGIN
- **Effort:** 5 minutes
- **Fix:** Change to DENY if iframes not needed

### L2. Setup Script Lacks DNS Validation
- **Effort:** 1 hour

### L3. Deprecated apt-key Command
- **Effort:** 30 minutes

### L4. Platform-Specific Commands (GNU date)
- **Effort:** 1-2 hours

### L5. Configuration File Placeholders
- **Effort:** 1 hour (validation script)

### L6. Missing Additional Systemd Protections
- **Effort:** 30 minutes

### L7. Missing Disk Space Alerts
- **Effort:** 30 minutes

---

## 📋 Recommended Fix Order

### Sprint 1: Critical Blockers (1-2 days)
1. **C1:** Monitoring integration (2-4 hours) - MUST DO FIRST
2. **C2:** Checksum verification (1 hour)
3. **H1:** Fix UpdateDBStats (15 min)
4. **M8:** Add go.mod dependency (5 min)

**Deliverable:** Monitoring functional, can proceed to staging

---

### Sprint 2: Security & Compliance (3-5 days)
1. **H3:** Backup encryption (4-6 hours)
2. **H5:** Off-site replication (2-3 hours)
3. **H2:** Metrics endpoint auth (1-2 hours)
4. **H6:** Systemd hardening (1 hour)
5. **H4:** Backup metrics (4-6 hours)
6. **H7:** Immediate verification (30 min)

**Deliverable:** HIPAA compliant, security hardened

---

### Sprint 3: Testing & Validation (1 week)
1. **M9:** Execute integration tests (4-6 hours)
2. **M1:** Rate limiting (1 hour)
3. **M6:** Prometheus/Alertmanager auth (2-3 hours)
4. **M7:** Grafana password (30 min)
5. Performance benchmarking (1-2 hours)
6. Load testing (2-3 hours)

**Deliverable:** Fully tested, production-ready

---

### Sprint 4: Hardening & Polish (1 week)
1. **M2-M5, M10:** Medium priority items (6-8 hours)
2. **L1-L7:** Low priority items (5-7 hours)
3. 24-hour soak test
4. Disaster recovery drill
5. Documentation updates
6. Final security audit

**Deliverable:** Production deployment approved

---

## 🎯 Quick Win Fixes (Do First)

These are fast wins that significantly improve the system:

1. **5 minutes:** M8 - Add go.mod dependency
2. **15 minutes:** H1 - Fix UpdateDBStats
3. **30 minutes:** H7 - Add immediate backup verification
4. **30 minutes:** M4 - Default password validation
5. **30 minutes:** M7 - Force Grafana password change
6. **1 hour:** C2 - Checksum verification
7. **1 hour:** H6 - Systemd hardening
8. **1 hour:** M1 - Rate limiting

**Total: 5.5 hours for 8 fixes**

---

## 📊 Effort Summary

| Priority | Count | Min Effort | Max Effort | Avg |
|----------|-------|------------|------------|-----|
| Critical | 2 | 3 hours | 5 hours | 4 hours |
| High | 7 | 14 hours | 20 hours | 17 hours |
| Medium | 10 | 13 hours | 23 hours | 18 hours |
| Low | 7 | 5 hours | 7 hours | 6 hours |
| **Total** | **26** | **35 hours** | **55 hours** | **45 hours** |

**Realistic Timeline:**
- Sprint 1 (Critical): 1-2 days
- Sprint 2 (High Priority): 3-5 days
- Sprint 3 (Testing): 1 week
- Sprint 4 (Polish): 1 week
- **Total: 2-3 weeks**

---

## 🚦 Go/No-Go Decision Points

### Staging Deployment
**Required:**
- ✅ C1 - Monitoring integrated
- ✅ C2 - Checksum verification
- ✅ H1 - Metrics fix

**Optional:**
- Backup features can be validated in staging

---

### Production Deployment
**Required (All):**
- ✅ All Critical (C1-C2)
- ✅ All High Priority (H1-H7)
- ✅ M8 - go.mod dependency
- ✅ M9 - Integration tests executed
- ✅ HIPAA gaps closed (H3, H5)

**Optional:**
- Medium priority M1-M7, M10
- All Low priority items

---

## 📝 Notes

**Parallel Work Opportunities:**
- Backup encryption (H3) and off-site replication (H5) can be done in parallel
- Backup metrics (H4) and verification (H7) can be done in parallel
- Security hardening (H2, H6, M6, M7) can be batched together

**Dependencies:**
- M9 (Integration tests) requires C1 (Monitoring) to be fixed first
- H4 (Backup metrics) requires C1 (Monitoring) to be working
- Sprint 2 can start while Sprint 1 is in final testing

**Risk Items:**
- C1 (Monitoring integration) is on critical path - everything blocks on this
- H3 (Backup encryption) requires careful testing - backup/restore must work
- M9 (Integration tests) may uncover additional issues

---

**Document Version:** 1.0  
**Created:** 2026-12-03  
**Next Review:** After Sprint 1 completion  
**Owner:** Development Team + PM
