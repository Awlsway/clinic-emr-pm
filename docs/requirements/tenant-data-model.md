# Tenant Data Model Requirements

**Document Type:** Requirements Specification  
**Milestone:** MS7 Phase 1 (Data Isolation)  
**Issue:** #094  
**Author:** ANSVK  
**Created:** 2024-12-08  
**Status:** Draft

---

## Executive Summary

This document defines the tenant entity data model and specifies how the tenant entity relates to all other entities in the Clinic EMR system. The tenant entity is the **foundational data structure** for multi-tenant architecture - every domain entity will reference its owning tenant via a `tenant_id` foreign key column.

**Key Requirements:**
- Tenant entity with core fields (id, name, status, metadata)
- tenant_id column (UUID, NOT NULL) on all domain entity tables
- One-to-many relationships: One tenant has many users, patients, visits, etc.
- Referential integrity with CASCADE behaviors
- Tenant lifecycle management (create, activate, suspend, delete)

---

## Tenant Entity Core Fields

### Primary Fields

| Field Name | Data Type | Constraints | Description |
|------------|-----------|-------------|-------------|
| `id` | UUID | PRIMARY KEY, NOT NULL | Unique tenant identifier (cryptographically secure) |
| `name` | VARCHAR(200) | NOT NULL | Clinic name (e.g., "City Health Clinic") |
| `subdomain` | VARCHAR(63) | UNIQUE, NULL | Reserved subdomain for future use (e.g., "cityhealthclinic") |
| `status` | VARCHAR(20) | NOT NULL, CHECK | Tenant lifecycle state: 'pending', 'active', 'suspended', 'deleted' |
| `created_at` | TIMESTAMP WITH TIME ZONE | NOT NULL, DEFAULT NOW() | Tenant creation timestamp |
| `updated_at` | TIMESTAMP WITH TIME ZONE | NOT NULL, DEFAULT NOW() | Last modification timestamp |

### Metadata Fields

| Field Name | Data Type | Constraints | Description |
|------------|-----------|-------------|-------------|
| `metadata` | JSONB | NULL | Flexible storage for future extensibility |
| `settings` | JSONB | NULL | Tenant-specific configuration (timezone, locale, etc.) |
| `subscription_tier` | VARCHAR(50) | NULL | Future: 'basic', 'professional', 'enterprise' (MS9) |
| `subscription_start_date` | DATE | NULL | Future: Subscription start date (MS9) |
| `subscription_end_date` | DATE | NULL | Future: Subscription expiration (MS9) |

**Notes:**
- `subdomain` is UNIQUE but nullable - required for MS8 (branding) but not Phase 1
- `metadata` and `settings` provide flexible extensibility without schema changes
- Subscription fields are placeholders for MS9 (Feature Toggles & Billing)
- All timestamps use `TIMESTAMP WITH TIME ZONE` for global deployment

### Field Constraints

**Status Values (CHECK constraint):**
```sql
status IN ('pending', 'active', 'suspended', 'deleted')
```

**Subdomain Format (CHECK constraint):**
```sql
subdomain ~ '^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$'
```
- Must be valid DNS subdomain label
- Lowercase alphanumeric and hyphens only
- 1-63 characters
- Cannot start or end with hyphen

**Name Constraints:**
- Cannot be empty string
- Trimmed whitespace
- Not necessarily unique (different tenants can have same clinic name)

---

## Tenant Lifecycle States

### State Diagram

```
[pending] ──activate──> [active] <──┐
    │                      │         │
    │                      │      unsuspend
    │                      │         │
    └──────delete──────> [deleted]  │
                           ↑         │
                           │         │
                        [suspended]──┘
                             ↑ │
                             └─┘
                          suspend/unsuspend
```

### State Definitions

| State | Description | Allowed Operations | User Access |
|-------|-------------|-------------------|-------------|
| **pending** | Newly created tenant, not yet activated | activate, delete | No login |
| **active** | Normal operational state | suspend, delete, all operations | Full access |
| **suspended** | Temporarily disabled (payment issue, violation) | unsuspend, delete | No login |
| **deleted** | Soft-deleted (data preserved for audit) | None (permanent state) | No login |

### State Transition Requirements

**pending → active:**
- Triggered by: Admin activation after setup complete
- Requirements: At least one user account created

**active → suspended:**
- Triggered by: Admin action, payment failure, policy violation
- Effect: All users from this tenant cannot log in
- Data: Preserved, read-only

**suspended → active:**
- Triggered by: Admin action, payment resumed
- Effect: Users can log in again

**any state → deleted:**
- Triggered by: Permanent tenant removal
- Effect: Soft delete (status = 'deleted', data preserved)
- Cannot be reversed (data can be backed up but tenant cannot be reactivated)

**Hard Delete:**
- Physical row deletion NOT RECOMMENDED
- If required, manual CASCADE deletion of all tenant data
- Must be performed with extreme caution

---

## Tenant-to-Entity Relationships

### Relationship Summary

All domain entities belong to exactly one tenant (1:N relationship):

```
tenants (1) ──────── (*) users
        (1) ──────── (*) patients
        (1) ──────── (*) visits
        (1) ──────── (*) vital_signs
        (1) ──────── (*) soap_notes
        (1) ──────── (*) audit_logs
        (1) ──────── (*) user_mfa
        (1) ──────── (*) emergency_access_sessions
        ... (all domain entities)
```

### Complete Entity List Requiring tenant_id

#### MS1: Patient Module

| Table | tenant_id | Referential Integrity | Notes |
|-------|-----------|----------------------|-------|
| `patients` | UUID NOT NULL | ON DELETE RESTRICT | Core patient records |
| `patient_revisions` | UUID NOT NULL | ON DELETE CASCADE | Patient history (cascade with patient) |

**Rationale:**
- `patients.tenant_id` - Patients belong to exactly one clinic
- `patient_revisions.tenant_id` - History records belong to same tenant as patient

#### MS2: Authentication & Authorization

| Table | tenant_id | Referential Integrity | Notes |
|-------|-----------|----------------------|-------|
| `users` | UUID NOT NULL | ON DELETE RESTRICT | Staff accounts |
| `audit_logs` | UUID NOT NULL | ON DELETE CASCADE | Audit trail |

**Rationale:**
- `users.tenant_id` - Staff belong to one clinic, cannot work across tenants
- `audit_logs.tenant_id` - Audit entries track tenant context

**Sessions Table:**
- `sessions` table does NOT need tenant_id column
- Tenant context stored in session data (JSON/serialized)
- Session foreign key: `sessions.user_id → users.id`
- Tenant resolved via: `sessions → users → tenants`

#### MS3: RBAC (Role-Based Access Control)

| Table | tenant_id | Referential Integrity | Notes |
|-------|-----------|----------------------|-------|
| `user_roles` | UUID NOT NULL | ON DELETE CASCADE | Role assignments |

**Rationale:**
- `user_roles.tenant_id` - Role assignments are tenant-scoped
- User can be "Admin" in Tenant A but "Doctor" in Tenant B (if future cross-tenant allowed)
- For Phase 1: Users belong to one tenant, so user_roles inherits tenant via user_id

**Global Tables (NO tenant_id):**
- `roles` - Role definitions (Admin, Doctor, Nurse) are global
- `permissions` - Permission definitions (read_patient, write_visit) are global
- These define the RBAC structure, not tenant-specific data

#### MS5: Visit/Encounter Module

| Table | tenant_id | Referential Integrity | Notes |
|-------|-----------|----------------------|-------|
| `visits` | UUID NOT NULL | ON DELETE RESTRICT | Encounters |
| `vital_signs` | UUID NOT NULL | ON DELETE CASCADE | Clinical measurements |
| `soap_notes` | UUID NOT NULL | ON DELETE CASCADE | Clinical documentation |

**Rationale:**
- `visits.tenant_id` - Visits occur at a specific clinic
- `vital_signs.tenant_id` - Measurements belong to clinic's visit
- `soap_notes.tenant_id` - Notes belong to clinic's visit

**Data Integrity:**
- `visits.patient_id` → `patients.id` (same tenant)
- `visits.tenant_id` MUST equal `patients.tenant_id`
- Database CHECK constraint enforces this

#### MS6: Operational Maturity & Security

| Table | tenant_id | Referential Integrity | Notes |
|-------|-----------|----------------------|-------|
| `user_mfa` | UUID NOT NULL | ON DELETE CASCADE | MFA enrollment |
| `user_mfa_backup_codes` | UUID NOT NULL | ON DELETE CASCADE | MFA backup codes |
| `user_trusted_devices` | UUID NOT NULL | ON DELETE CASCADE | Trusted devices |
| `mfa_exemptions` | UUID NOT NULL | ON DELETE CASCADE | MFA exemptions |
| `emergency_access_sessions` | UUID NOT NULL | ON DELETE CASCADE | Break-glass sessions |
| `emergency_access_audit` | UUID NOT NULL | ON DELETE CASCADE | Break-glass audit |
| `user_security_questions` | UUID NOT NULL | ON DELETE CASCADE | Security questions |
| `emergency_access_attempts` | UUID NOT NULL | ON DELETE CASCADE | Emergency access attempts |

**Rationale:**
- All MS6 tables are user-related, inherit tenant via `user_id`
- MFA and break-glass are security features scoped to tenant's users
- Audit tables must track tenant context

### Referential Integrity Rules

#### ON DELETE RESTRICT

**Used For:** Core domain entities that should not be deleted if tenant is deleted

```sql
ALTER TABLE patients 
  ADD CONSTRAINT fk_patients_tenant 
  FOREIGN KEY (tenant_id) REFERENCES tenants(id) 
  ON DELETE RESTRICT;
```

**Tables:** `patients`, `users`, `visits`

**Behavior:**
- Cannot delete tenant if it has patients/users/visits
- Must clean up tenant data before tenant deletion
- Prevents accidental data loss

#### ON DELETE CASCADE

**Used For:** Dependent entities that should be deleted with tenant

```sql
ALTER TABLE patient_revisions 
  ADD CONSTRAINT fk_patient_revisions_tenant 
  FOREIGN KEY (tenant_id) REFERENCES tenants(id) 
  ON DELETE CASCADE;
```

**Tables:** `patient_revisions`, `audit_logs`, `user_roles`, `vital_signs`, `soap_notes`, all MS6 tables

**Behavior:**
- Automatically deletes these records if tenant is deleted
- Used for history/audit tables that have no meaning without parent
- Used for junction tables (user_roles)

### Cross-Entity Consistency Requirements

**Requirement:** Entities with foreign keys to other tenant-scoped entities must belong to the same tenant

**Examples:**

1. **Visit belongs to Patient's Tenant:**
```sql
-- visits.tenant_id MUST equal patients.tenant_id
-- Enforced by CHECK constraint:
ALTER TABLE visits 
  ADD CONSTRAINT check_visit_patient_tenant 
  CHECK (
    tenant_id = (SELECT tenant_id FROM patients WHERE id = patient_id)
  );
```

2. **User Role belongs to User's Tenant:**
```sql
-- user_roles.tenant_id MUST equal users.tenant_id
ALTER TABLE user_roles 
  ADD CONSTRAINT check_user_role_tenant 
  CHECK (
    tenant_id = (SELECT tenant_id FROM users WHERE id = user_id)
  );
```

3. **Vital Signs belong to Visit's Tenant:**
```sql
-- vital_signs.tenant_id MUST equal visits.tenant_id
ALTER TABLE vital_signs 
  ADD CONSTRAINT check_vital_signs_tenant 
  CHECK (
    tenant_id = (SELECT tenant_id FROM visits WHERE id = visit_id)
  );
```

**Verification:** Migration script must validate these constraints before enabling RLS

---

## Entity Relationship Diagram (ERD)

### Multi-Tenant ERD (Core Entities)

```
┌──────────────┐
│   tenants    │
│──────────────│
│ id (PK)      │
│ name         │
│ subdomain    │
│ status       │
│ created_at   │
└──────┬───────┘
       │ 1
       │
       ├─────────────────────────┐
       │                         │
       │ *                       │ *
┌──────┴───────┐         ┌──────┴──────┐
│    users     │         │  patients   │
│──────────────│         │─────────────│
│ id (PK)      │         │ id (PK)     │
│ tenant_id FK │         │ tenant_id FK│
│ username     │         │ mrn         │
│ ...          │         │ name        │
└──────┬───────┘         │ ...         │
       │ 1               └──────┬──────┘
       │                        │ 1
       │ *                      │
┌──────┴───────────┐           │ *
│   user_roles     │     ┌─────┴──────┐
│──────────────────│     │   visits   │
│ id (PK)          │     │────────────│
│ tenant_id FK     │     │ id (PK)    │
│ user_id FK       │     │ tenant_id FK
│ role_id FK       │     │ patient_id FK
└──────────────────┘     │ ...        │
                         └─────┬──────┘
                               │ 1
                               │
                     ┌─────────┴────────────┐
                     │ *                    │ *
              ┌──────┴──────┐      ┌───────┴────────┐
              │vital_signs  │      │  soap_notes    │
              │─────────────│      │────────────────│
              │ id (PK)     │      │ id (PK)        │
              │ tenant_id FK│      │ tenant_id FK   │
              │ visit_id FK │      │ visit_id FK    │
              │ ...         │      │ ...            │
              └─────────────┘      └────────────────┘
```

### Full Entity List with tenant_id

**Total Tables Requiring tenant_id:** 19

**MS1 (2 tables):**
1. patients
2. patient_revisions

**MS2 (2 tables):**
3. users
4. audit_logs

**MS3 (1 table):**
5. user_roles

**MS5 (3 tables):**
6. visits
7. vital_signs
8. soap_notes

**MS6 (11 tables):**
9. user_mfa
10. user_mfa_backup_codes
11. user_trusted_devices
12. mfa_exemptions
13. emergency_access_sessions
14. emergency_access_audit
15. user_security_questions
16. emergency_access_attempts
17. (future: health check logs if needed)
18. (future: monitoring metrics if needed)
19. (any other MS6 audit/tracking tables)

**Global Tables (NO tenant_id):**
- roles (RBAC role definitions)
- permissions (RBAC permission definitions)
- schema_migrations (Goose tracking)
- Any system configuration tables

---

## Tenant Metadata Structure

### Metadata Field (JSONB)

**Purpose:** Store flexible, extensible data without schema changes

**Example Structure:**
```json
{
  "contact": {
    "email": "admin@cityhealthclinic.com",
    "phone": "+1-555-0100",
    "address": {
      "street": "123 Main St",
      "city": "San Francisco",
      "state": "CA",
      "zip": "94101",
      "country": "USA"
    }
  },
  "branding": {
    "logo_url": "https://cdn.example.com/tenants/abc123/logo.png",
    "primary_color": "#007bff",
    "secondary_color": "#6c757d"
  },
  "features": {
    "mfa_required": true,
    "break_glass_enabled": true,
    "audit_retention_days": 2555
  },
  "subscription": {
    "plan": "professional",
    "max_users": 50,
    "max_patients": 10000
  }
}
```

**Usage Notes:**
- Branding fields deferred to MS8
- Feature flags deferred to MS9
- Contact info can be used in Phase 1

### Settings Field (JSONB)

**Purpose:** Tenant-specific configuration overrides

**Example Structure:**
```json
{
  "timezone": "America/Los_Angeles",
  "locale": "en-US",
  "date_format": "MM/DD/YYYY",
  "time_format": "12h",
  "currency": "USD",
  "measurements": "imperial"
}
```

---

## Migration Strategy

### Adding tenant_id to Existing Tables

**Step 1: Add nullable tenant_id column**
```sql
ALTER TABLE patients 
  ADD COLUMN tenant_id UUID;
```

**Step 2: Create default tenant**
```sql
INSERT INTO tenants (id, name, status, created_at, updated_at)
VALUES (
  'aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa',
  'Default Clinic',
  'active',
  NOW(),
  NOW()
);
```

**Step 3: Backfill tenant_id with default tenant**
```sql
UPDATE patients 
SET tenant_id = 'aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa'
WHERE tenant_id IS NULL;
```

**Step 4: Make tenant_id NOT NULL**
```sql
ALTER TABLE patients 
  ALTER COLUMN tenant_id SET NOT NULL;
```

**Step 5: Add foreign key constraint**
```sql
ALTER TABLE patients 
  ADD CONSTRAINT fk_patients_tenant 
  FOREIGN KEY (tenant_id) 
  REFERENCES tenants(id) 
  ON DELETE RESTRICT;
```

**Step 6: Create index for performance**
```sql
CREATE INDEX idx_patients_tenant_id ON patients(tenant_id);
```

**Repeat for all 19 tables**

---

## Indexing Strategy

### Required Indexes

**All tenant_id columns must be indexed:**

```sql
CREATE INDEX idx_patients_tenant_id ON patients(tenant_id);
CREATE INDEX idx_users_tenant_id ON users(tenant_id);
CREATE INDEX idx_visits_tenant_id ON visits(tenant_id);
-- ... (all 19 tables)
```

**Composite Indexes (where beneficial):**

```sql
-- Common query: Patients by tenant and MRN
CREATE INDEX idx_patients_tenant_mrn ON patients(tenant_id, mrn);

-- Common query: Users by tenant and username
CREATE INDEX idx_users_tenant_username ON users(tenant_id, username);

-- Common query: Visits by tenant and patient
CREATE INDEX idx_visits_tenant_patient ON visits(tenant_id, patient_id);
```

### Index Performance Requirements

- tenant_id index must support < 1ms lookup for typical query
- Composite indexes should cover 80%+ of common queries
- Index size must be < 20% of table size

---

## Validation Requirements

### Data Validation Rules

**Tenant Entity Validation:**
- `name` cannot be empty after trim
- `subdomain` must match DNS label regex (if provided)
- `status` must be valid enum value
- `metadata` and `settings` must be valid JSON (if provided)

**Tenant ID Validation:**
- All tenant_id values must reference existing tenant
- tenant_id cannot be NULL (after migration)
- tenant_id cannot be changed once set (UPDATE forbidden)

**Cross-Entity Validation:**
- Visit's tenant_id must match patient's tenant_id
- User role's tenant_id must match user's tenant_id
- All child entities inherit parent's tenant_id

---

## Related Documents

**Previous Requirements:**
- Multi-Tenant Architecture Overview (`docs/requirements/multi-tenant-overview.md`)

**Next Requirements:**
- Data Isolation & Security Requirements (Issue #095)
- Tenant Authentication & Context Requirements (Issue #096)

**Design Documents (Future - Phase 3):**
- Tenant Database Schema Design (Issue #100)
- RLS Policy Architecture (Issue #101)

---

## Approval

**Requirements Status:** Draft  
**Review Date:** (pending)  
**Approved By:** (pending)  
**Approval Date:** (pending)

---

**Document Version:** 1.0  
**Last Updated:** 2024-12-08
