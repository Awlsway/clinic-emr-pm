# Issue #065: Audit Log UI/Dashboard - Requirements & Specifications

**Milestone:** 6 (Operational Maturity & Advanced Security)  
**Phase:** 1 - Requirements  
**Issue Type:** Requirements Document (Feature-Specific)  
**Status:** ✅ Complete  
**Created:** 2024-12-06  
**Updated:** 2024-12-06  
**Parent Issue:** #062 (Operational Maturity Requirements Overview)

---

## Overview

This document defines requirements for a web-based Audit Log UI/Dashboard that enables authorized users to review, search, filter, and export audit logs without requiring direct database access. This addresses HIPAA compliance needs and operational visibility gaps.

**Feature Summary:** Web dashboard with advanced search, real-time streaming, compliance reporting, and export capabilities for audit log review.

**Compliance Impact:** Enables Information System Activity Review (HIPAA §164.308(a)(1)(ii)(D)) through accessible audit log interface.

---

## Problem Statement

### Current Audit Log Limitations

**Limitation 1: Database-Only Access**
- **Current State:** Audit logs stored in `audit_log` table (PostgreSQL)
- **Access Method:** Direct database queries (psql, pgAdmin, SQL scripts)
- **Who Can Access:** Only users with database credentials (typically IT admins, DBAs)
- **Problem:** Compliance officers, managers, auditors cannot review logs independently
- **Impact:** Compliance review requires IT intermediary, slow turnaround, bottleneck

**Limitation 2: No Search Capability**
- **Current:** Manual SQL queries required to find specific events
- **Example:** "Show all patient record accesses by Dr. Smith last week" requires writing SQL
- **User Burden:** Non-technical users (compliance officers) cannot perform searches
- **IT Burden:** IT must field ad-hoc query requests, write custom reports
- **Impact:** Slow incident response, delayed compliance reports

**Limitation 3: No Real-Time Monitoring**
- **Current:** Logs reviewed after-the-fact (days or weeks later)
- **Detection:** Suspicious activity only found during scheduled reviews
- **Response Time:** Hours or days to identify and respond to incidents
- **Impact:** Increased breach risk, compliance gaps, delayed remediation

**Limitation 4: No Export for External Analysis**
- **Current:** Logs trapped in database, manual export via SQL
- **Use Cases Blocked:**
  - Regulatory audits (need CSV for auditor analysis)
  - Legal discovery (need comprehensive records)
  - Trend analysis (need data for Excel/BI tools)
- **Impact:** Manual, error-prone export process, compliance friction

**Limitation 5: No Compliance Reporting Templates**
- **HIPAA Requirement:** Demonstrate systematic audit log review
- **Current:** No standard reports, inconsistent documentation
- **Auditor Questions:** "How often do you review access logs?" "Show me patient access audits."
- **Impact:** Difficult to prove compliance, potential audit findings

### Why Audit Log UI is Needed

1. **HIPAA Compliance:** Fulfill Information System Activity Review requirement
2. **Self-Service:** Enable authorized users to review logs without IT assistance
3. **Faster Incident Response:** Real-time monitoring detects suspicious activity immediately
4. **Operational Transparency:** Management visibility into system usage patterns
5. **Audit Readiness:** Pre-built compliance reports for regulatory audits
6. **Reduced IT Burden:** Compliance officers/managers can run their own queries

---

## User Personas & Scenarios

### Persona 1: Compliance Officer (Patricia Williams)

**Role:** Chief Compliance Officer  
**Scenario:** Preparing for annual HIPAA audit  
**Need:** Access reports showing audit log review process  
**Frequency:** Weekly reviews + ad-hoc incident investigations  
**Technical Skills:** Non-technical (cannot write SQL)

**User Story:**
> "As a compliance officer, I need to search audit logs by user and date range so I can prepare compliance reports for regulatory audits without asking IT to write custom queries."

**Typical Tasks:**
- Monthly review: Search for all "Patient.Read" actions, spot-check high-volume users
- Incident investigation: Find all actions by specific user after complaint
- Audit preparation: Export last 90 days of logs to CSV for auditor
- Trend analysis: Identify departments with unusual access patterns

---

### Persona 2: Security Analyst (Mike Torres)

**Role:** Information Security Analyst  
**Scenario:** Investigating potential data breach  
**Need:** Real-time visibility into access patterns  
**Frequency:** Daily monitoring + urgent incident response  
**Technical Skills:** Technical (comfortable with filters, Boolean logic)

**User Story:**
> "As a security analyst, I need to monitor audit logs in real-time so I can detect and respond to suspicious access patterns immediately, before significant data exposure occurs."

**Typical Tasks:**
- Daily monitoring: Watch real-time stream for unusual activity
- Incident response: Filter logs by IP address after breach alert
- Threat hunting: Search for access patterns matching known attack indicators
- Forensic analysis: Export detailed logs for incident report

---

### Persona 3: Department Manager (Dr. Sarah Chen)

**Role:** Emergency Department Medical Director  
**Scenario:** Reviewing team's access to patient records  
**Need:** Understand staff access patterns for quality improvement  
**Frequency:** Monthly reviews  
**Technical Skills:** Non-technical (basic computer skills)

**User Story:**
> "As a department manager, I need to review my team's patient access logs so I can ensure staff are following minimum necessary access policies and identify training opportunities."

**Typical Tasks:**
- Monthly review: View all patient accesses by ED staff
- Quality improvement: Identify patterns of unnecessary access
- Training: Document examples for staff education
- Spot checks: Verify new hires are using system appropriately

---

## Detailed Requirements

### Dashboard Overview

**Requirement DO-1: Main Dashboard Page**
- **URL:** `/admin/audit-logs` or `/audit` (accessible to authorized roles)
- **Layout:**
  - **Header:** Page title "Audit Log Review", current user, timestamp
  - **Top Section:** Key metrics dashboard (widgets)
  - **Middle Section:** Search and filter controls
  - **Bottom Section:** Audit log entries table (paginated)
- **Responsive:** Works on desktop (primary) and tablets (secondary), not optimized for mobile

**Requirement DO-2: Dashboard Widgets (Key Metrics)**
- **Widget 1: Activity Summary**
  - Total events today
  - Events per hour (last 24 hours) - sparkline chart
  - Most active users (top 5)
  - Most accessed resources (top 5)
- **Widget 2: Security Alerts**
  - Failed login attempts (last 24 hours)
  - Emergency access activations (last 7 days)
  - Unusual activity flags (auto-detected patterns)
- **Widget 3: Compliance Metrics**
  - Audit log retention status (% capacity used)
  - Last review date (by compliance officer)
  - Export count (last 30 days)
- **Refresh:** Auto-refresh every 60 seconds (configurable)

---

### Search and Filter

**Requirement SF-1: Quick Search**
- **UI:** Search bar at top (prominent position)
- **Placeholder:** "Search by user, action, resource, or IP address..."
- **Behavior:**
  - Full-text search across all text fields (user, action, resource, details)
  - Case-insensitive
  - Results update as user types (debounced 500ms)
  - Highlight matching terms in results
- **Performance:** <2 seconds for typical queries (<100K results)

**Requirement SF-2: Advanced Filters**
- **UI:** Collapsible "Advanced Filters" panel (closed by default)
- **Filters:**
  - **Date Range:**
    - Presets: Today, Last 7 Days, Last 30 Days, Last 90 Days, Custom Range
    - Custom: Date picker (from/to)
    - Default: Last 7 Days
  - **User:**
    - Dropdown (autocomplete) with all users
    - Multi-select (search for multiple users)
  - **Role:**
    - Checkboxes: Admin, Doctor, Nurse, Pharmacist, Receptionist, Manager, Peer Counselor
    - Multi-select (show logs for selected roles)
  - **Action:**
    - Checkboxes: Create, Read, Update, Delete, Execute
    - Multi-select
  - **Resource:**
    - Checkboxes: Patient, Visit, User, Role, AuditLog, etc.
    - Multi-select
  - **Outcome:**
    - Radio buttons: All, Success, Failure
    - Useful for finding failed access attempts
  - **IP Address:**
    - Text input (supports partial match, e.g., "192.168")
  - **Emergency Access:**
    - Checkbox: "Show only emergency access sessions"
    - Filters to emergency access flag
- **Combination:** All filters ANDed together
- **Clear Filters:** Button to reset all filters to defaults

**Requirement SF-3: Saved Searches**
- **Purpose:** Save frequently used filter combinations
- **UI:**
  - "Save Search" button (after applying filters)
  - Name the search (e.g., "Dr. Smith - Last 30 Days")
  - "Load Search" dropdown (shows saved searches)
- **Persistence:** Saved per-user (stored in database)
- **Sharing:** Admin can create organization-wide saved searches
- **Examples:**
  - "Failed Logins - Last 24h" (outcome=failure, action=login, date=today)
  - "Patient Accesses - ED Staff" (resource=Patient, users=[ED staff list])
  - "Emergency Access Review" (emergency access flag=true)

---

### Audit Log Table

**Requirement ALT-1: Table Columns**
- **Visible by Default:**
  - Timestamp (YYYY-MM-DD HH:MM:SS, local timezone)
  - User (name + role badge)
  - Action (Create/Read/Update/Delete/Execute)
  - Resource (Patient, Visit, User, etc.)
  - Outcome (✓ Success / ✗ Failure)
  - Details (truncated to 100 chars, expandable)
- **Hidden (Show via Column Selector):**
  - IP Address
  - User Agent (browser + OS)
  - Session ID
  - Request ID
  - Duration (ms)
  - Emergency Access flag
- **Column Customization:** User can show/hide columns, reorder columns (saved per-user)

**Requirement ALT-2: Row Display**
- **Default:** Newest first (descending timestamp)
- **Sortable:** Click column header to sort (timestamp, user, action, resource)
- **Row Styling:**
  - Failure outcomes: Light red background
  - Emergency access: Yellow badge "EMERGENCY"
  - High-privilege actions (admin operations): Blue left border
- **Hover:** Row highlights on hover (improves readability)

**Requirement ALT-3: Details Expansion**
- **Trigger:** Click row or "Details" link
- **Expanded View:**
  - Full details field (not truncated)
  - All hidden columns (IP, User Agent, Session ID, etc.)
  - Related actions: "Show all actions in this session" link
  - Resource link: "View Patient #12345" (if permission to view resource)
- **Collapse:** Click again to collapse

**Requirement ALT-4: Pagination**
- **Page Size Options:** 25, 50, 100, 250 results per page (default: 50)
- **Navigation:** « First < Previous [Page 5 of 123] Next > Last »
- **Jump to Page:** Text input "Go to page: __"
- **Performance:** Page loads <1 second (even for large datasets)
- **Result Count:** Show "Displaying 101-150 of 6,142 results"

---

### Real-Time Streaming

**Requirement RTS-1: Live Update Mode**
- **UI:** Toggle switch "Live Updates: ON/OFF" (top right)
- **Behavior:**
  - ON: New audit events auto-added to top of table (every 5 seconds)
  - OFF: Table static (must click "Refresh" to update)
  - Auto-scroll disabled (doesn't jump while user reading)
  - New row animation (fade-in, then highlight for 2 seconds)
- **Use Case:** Security analyst monitoring for suspicious activity
- **Performance:** <100ms latency from event creation to UI display

**Requirement RTS-2: Notification for Critical Events**
- **Trigger:** Critical events detected (failed logins, emergency access, admin actions)
- **UI:** Toast notification (top right corner, auto-dismiss after 10 seconds)
- **Content:**
  - Icon (🔴 for failures, ⚠️ for emergency access)
  - Brief description: "Failed login attempt by user@example.com"
  - Action: Click to filter to related events
- **Sound:** Optional alert sound (configurable per-user)
- **Purpose:** Draw attention during live monitoring

---

### Export Functionality

**Requirement EF-1: Export Formats**
- **Supported Formats:**
  - **CSV:** For Excel, data analysis (most common)
  - **JSON:** For programmatic processing, API integration
  - **PDF:** For printing, paper records (compliance archives)
- **UI:** "Export" button (top right)
- **Dialog:** Select format, confirm date range and filters
- **Filename:** `audit_log_YYYYMMDD_HHMMSS.{csv|json|pdf}`

**Requirement EF-2: CSV Export**
- **Columns:** All visible + hidden columns (comprehensive export)
- **Encoding:** UTF-8 (supports international characters)
- **Date Format:** ISO 8601 (YYYY-MM-DDTHH:MM:SSZ)
- **Delimiter:** Comma (standard)
- **Quoting:** Double quotes for fields containing commas/newlines
- **Size Limit:** Up to 100,000 rows per export (prevent memory issues)
- **Large Exports:** >100K rows → User gets email with download link when ready

**Requirement EF-3: JSON Export**
- **Structure:** Array of audit log objects
  ```json
  [
    {
      "id": "uuid",
      "timestamp": "2024-12-06T14:32:15Z",
      "user": {"id": "uuid", "username": "jsmith", "role": "Doctor"},
      "action": "Read",
      "resource": "Patient",
      "resource_id": "uuid",
      "outcome": "Success",
      "details": "Viewed patient record",
      "ip_address": "192.168.1.100",
      "session_id": "uuid"
    }
  ]
  ```
- **Pretty Print:** Yes (readable)
- **Size Limit:** Same as CSV (100K rows)

**Requirement EF-4: PDF Export**
- **Format:** Paginated report with header/footer
- **Header:**
  - Organization name: "Clinic EMR"
  - Report title: "Audit Log Report"
  - Date range: "2024-11-01 to 2024-11-30"
  - Generated by: "Patricia Williams (Compliance Officer)"
  - Generated on: "2024-12-06 14:32:15"
- **Body:** Table with selected columns (max 7 columns fit on page)
- **Footer:** Page numbers "Page 5 of 23"
- **Size Limit:** Up to 10,000 rows (PDF generation slow/large)
- **Use Case:** Print for paper compliance files

**Requirement EF-5: Export Audit Trail**
- **Purpose:** Log all exports for compliance (who exported what when)
- **Logged Fields:**
  - User who exported
  - Export format (CSV/JSON/PDF)
  - Date range exported
  - Filter criteria used
  - Row count
  - Timestamp
- **Storage:** Separate `audit_log_exports` table

---

### Compliance Reporting

**Requirement CR-1: Pre-Built Reports**
- **Report Templates:**
  1. **Monthly Access Summary**
     - Total events by action type (Create/Read/Update/Delete)
     - Top 10 users by activity
     - Top 10 accessed patients
     - Failed access attempts
     - Generated: First of each month (automated)
  2. **Patient Access Audit**
     - All accesses to specific patient (enter patient ID)
     - Shows: Who, when, what action, from where
     - Use Case: Patient requests access log
  3. **Emergency Access Review**
     - All emergency access sessions
     - Shows: Who, when, justification, duration, actions taken
     - Use Case: Compliance officer monthly review
  4. **Failed Login Report**
     - All failed login attempts
     - Grouped by user, IP address
     - Flags: Multiple failures (potential brute force)
  5. **User Activity Report**
     - All actions by specific user
     - Date range selectable
     - Use Case: Investigation after complaint
- **UI:** Reports → Select Report → Enter Parameters → Generate
- **Output:** View on screen or export to CSV/PDF

**Requirement CR-2: Custom Report Builder**
- **Purpose:** Advanced users create custom reports
- **UI:** Visual query builder (no SQL required)
- **Steps:**
  1. Select columns to include
  2. Set filters (same as advanced filters)
  3. Group by (optional): User, Role, Action, Resource
  4. Sort by: Timestamp, User, etc.
  5. Preview (shows first 100 rows)
  6. Save or Export
- **Saved Reports:** Can save custom reports, run repeatedly
- **Sharing:** Admin can share reports with other users

**Requirement CR-3: Scheduled Reports**
- **Purpose:** Automate recurring compliance reports
- **UI:** Schedule Report → Select Report → Set Frequency → Set Recipients
- **Frequency Options:**
  - Daily (at specified time)
  - Weekly (on specified day)
  - Monthly (on specified date)
- **Recipients:** Email addresses (comma-separated)
- **Format:** PDF or CSV (attached to email)
- **Example:** Monthly Access Summary emailed to compliance officer first of month

---

### Access Control

**Requirement AC-1: Role-Based Access**
- **Who Can Access Audit Log UI:**
  - **Admin:** Full access (all features)
  - **Manager:** Read-only access (search, filter, export)
  - **Future: Auditor Role:** Dedicated compliance role (read-only + reporting)
- **Who Cannot Access:**
  - Doctor, Nurse, Pharmacist, Receptionist, Peer Counselor (unless promoted to Manager)
  - Rationale: Clinical staff shouldn't review audit logs of colleagues (privacy)

**Requirement AC-2: Data Filtering by Role**
- **Admin:** Sees all audit logs (no restrictions)
- **Manager:** Sees logs for their department only (future: multi-tenant, department filtering)
  - **MVP (MS6):** Managers see all logs (single-tenant assumption)
  - **Future:** Filter to manager's department/location
- **Auditor:** Sees all logs, read-only (no admin actions)

**Requirement AC-3: Audit Log of Audit Log Access**
- **Requirement:** Log who accessed audit log UI
- **Purpose:** Meta-audit trail (who reviewed the logs?)
- **Logged Actions:**
  - User accessed audit log dashboard
  - User searched audit logs (search criteria recorded)
  - User exported audit logs (export details recorded)
  - User generated report (report type recorded)
- **Storage:** Same `audit_log` table, action="AuditLog.Read", resource="AuditLog"

---

### Performance Requirements

**Requirement PR-1: Query Performance**
- **Goal:** <2 seconds for typical queries
- **Typical Query:** Last 7 days, filtered by user (returns <10K rows)
- **Large Query:** 90 days, no filters (returns >100K rows) → <10 seconds
- **Optimization:**
  - Database indexes on timestamp, user_id, action, resource
  - Pagination (don't load all results at once)
  - Query result caching (5-minute TTL)

**Requirement PR-2: Real-Time Streaming Performance**
- **Latency:** <100ms from event creation to UI display
- **Implementation:** WebSocket or Server-Sent Events (SSE)
- **Fallback:** Polling every 5 seconds (if WebSocket unavailable)
- **Resource Usage:** <5MB memory per connected user

**Requirement PR-3: Export Performance**
- **Small Export (<10K rows):** <5 seconds
- **Medium Export (10K-100K rows):** <30 seconds
- **Large Export (>100K rows):** Background job, email link when ready
- **Concurrency:** Handle 5 concurrent exports without degradation

**Requirement PR-4: Scalability**
- **Audit Log Size:** Support up to 10 million records
- **Concurrent Users:** Handle 20 concurrent users (managers/compliance reviewing simultaneously)
- **Data Growth:** 100K new audit events per month (typical clinic)
- **Retention:** 7-year retention (HIPAA) = ~8.4 million records

---

## User Experience Considerations

### Usability Goals

1. **Learnability:** Non-technical user (compliance officer) can search logs within 10 minutes
2. **Efficiency:** Typical search completes in <30 seconds (find, filter, review)
3. **Discoverability:** Key features (search, filters, export) visible without scrolling
4. **Error Prevention:** Clear validation messages, confirmation for destructive actions (none yet)
5. **Accessibility:** WCAG 2.1 AA compliance (keyboard navigation, screen reader support)

### UI/UX Design Principles

**Principle 1: Progressive Disclosure**
- Simple search bar prominent (most common use case)
- Advanced filters hidden until needed (reduces clutter)
- Details expanded on demand (don't overwhelm with data)

**Principle 2: Sensible Defaults**
- Date range: Last 7 Days (most common review period)
- Page size: 50 (balance between overview and detail)
- Columns: Show most relevant, hide technical (IP, User Agent)

**Principle 3: Visual Hierarchy**
- Failures stand out (red background)
- Emergency access highly visible (yellow badge)
- Metrics dashboard draws attention to anomalies

**Principle 4: Responsive Feedback**
- Loading spinners during search
- Progress bar during export
- Toast notifications for background tasks

---

## Open Questions for Phase 2 (Analysis)

### UI Framework
1. **Framework choice:** Plain HTML/CSS/JS (match existing) or add React/Vue? (Probably plain for consistency)
2. **Charting library:** Chart.js for sparklines? (Lightweight)
3. **Table library:** DataTables.js or custom? (DataTables has built-in sorting/pagination)

### Real-Time Streaming
4. **WebSocket vs SSE:** Which to use? (SSE simpler, WebSocket if bidirectional needed)
5. **Connection handling:** Reconnect automatically on disconnect?
6. **Scaling:** How many concurrent streaming connections can server handle?

### Performance
7. **Database indexing:** Which indexes needed? (timestamp, user_id, action, resource, outcome)
8. **Query optimization:** Partitioning audit_log table by date? (If >10M records)
9. **Caching strategy:** Cache query results? (5-minute TTL reasonable?)

### Reporting
10. **Report storage:** Store generated reports or regenerate each time? (Regenerate for freshness)
11. **Scheduled reports:** Use existing cron system or new scheduler? (Existing cron from MS4)
12. **Report customization:** How flexible should custom report builder be? (Tradeoff: flexibility vs complexity)

### Security
13. **Rate limiting:** Limit export frequency to prevent abuse? (5 exports per hour per user?)
14. **Data masking:** Mask PHI in audit log details? (No - auditors need full details)
15. **Export encryption:** Encrypt exported files? (Optional, for email/download)

---

## Success Criteria

**Must-Have for MS6:**
- [ ] Dashboard accessible to Admin and Manager roles
- [ ] Quick search works (full-text across all fields)
- [ ] Advanced filters functional (date, user, role, action, resource, outcome)
- [ ] Audit log table displays with pagination (50 rows/page default)
- [ ] Row details expandable (show full details)
- [ ] Real-time streaming works (WebSocket or SSE, 5-second updates)
- [ ] Export to CSV functional (up to 100K rows)
- [ ] Export to JSON functional
- [ ] Export to PDF functional (up to 10K rows)
- [ ] Pre-built reports: Monthly Access Summary, Emergency Access Review
- [ ] Access control enforced (only Admin/Manager can access)
- [ ] Audit log of audit log access (meta-audit trail)
- [ ] Query performance <2 seconds for typical searches
- [ ] Export performance <30 seconds for <100K rows
- [ ] User documentation complete (how to search, interpret results)

**Should-Have (High Priority):**
- [ ] Dashboard widgets (activity summary, security alerts)
- [ ] Saved searches (save frequently used filters)
- [ ] Custom report builder (visual query builder)
- [ ] Notification for critical events (toast alerts)
- [ ] Column customization (show/hide, reorder)

**Nice-to-Have (Future):**
- [ ] Scheduled reports (automated email delivery)
- [ ] Advanced analytics (trend charts, anomaly detection)
- [ ] Mobile optimization (currently desktop-only)
- [ ] Integration with SIEM tools (export to Splunk, ELK)

---

## Next Steps

1. **Phase 2 (Analysis):** Research UI frameworks, evaluate table libraries, prototype search
2. **Phase 3 (Design):** UI mockups for dashboard, search, export flows
3. **Phase 4 (Implementation):** Code dashboard, search API, export service, real-time streaming
4. **Phase 5 (Testing):** Test with large datasets (1M+ records), test export formats, usability testing
5. **Phase 6 (Deployment):** Create audit log review policy, train compliance officer/managers

---

## References

**HIPAA Regulations:**
- 45 CFR §164.308(a)(1)(ii)(D) - Information System Activity Review
- 45 CFR §164.312(b) - Audit Controls

**Industry Standards:**
- NIST SP 800-92: Guide to Computer Security Log Management
- NIST SP 800-53 Rev 5: AU-6 - Audit Review, Analysis, and Reporting

**Prior Work:**
- MS3: Audit logging infrastructure (audit_log table)
- MS4: Monitoring infrastructure (can integrate metrics)

---

**Status:** ✅ Requirements documented, ready for Phase 2 (Analysis)  
**Phase 1 Complete:** All 4 requirements documents finished  
**Last Updated:** 2024-12-06
