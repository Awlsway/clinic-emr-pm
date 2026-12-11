# Issue #125: MS8 SDLC3 Design 01 - Tenant Branding Database Schema

**Milestone:** MS8 (Multi-Tenant Architecture - Phase 2: Branding & Customization)  
**Phase:** SDLC Phase 3 (Design)  
**Status:** ✅ Complete  
**Created:** 2024-12-11  
**Owner:** ANSVK  
**Estimated Effort:** 3-4 hours

---

## Objective

Design the complete database schema for tenant branding configuration, including the `tenant_branding` table, indexes, constraints, and migration script. This schema will store logo metadata, color schemes, clinic names, and branding configuration for each tenant.

---

## Context

**From Phase 1 (Requirements):**
- 5 colors per tenant: primary, secondary, accent, text, background
- Logo storage: PNG, JPG, SVG (max 2MB)
- Clinic name (1-200 chars), tagline (0-500 chars, optional)
- One-to-one relationship with `tenants` table

**From Phase 2 (Analysis):**
- Storage: Filesystem at `/var/data/emr/logos/{tenant-id}/logo.{ext}`
- Logo metadata stored in database, file on filesystem
- Storage abstraction layer for future S3 migration

---

## Database Schema Design

### Table: `tenant_branding`

```sql
-- Migration: 00009_add_tenant_branding.sql
-- Description: Add tenant branding configuration for white-label SaaS
-- Milestone: MS8 (Multi-Tenant Branding & Customization)
-- Dependencies: 00008_add_tenants.sql (MS7)

-- =============================================================================
-- CREATE TENANT BRANDING TABLE
-- =============================================================================

CREATE TABLE tenant_branding (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- Foreign Key to Tenants (MS7)
    tenant_id UUID NOT NULL UNIQUE REFERENCES tenants(id) ON DELETE CASCADE,
    
    -- Logo Metadata (file stored on filesystem)
    logo_filename VARCHAR(255),                    -- Original filename: "clinic-logo.png"
    logo_storage_path VARCHAR(500),                -- Full path: "/var/data/emr/logos/{uuid}/clinic-logo.png"
    logo_mime_type VARCHAR(100),                   -- "image/png", "image/jpeg", "image/svg+xml"
    logo_size_bytes INTEGER,                       -- File size in bytes (max 2097152 = 2MB)
    logo_width INTEGER,                            -- Image width in pixels
    logo_height INTEGER,                           -- Image height in pixels
    logo_uploaded_at TIMESTAMP WITH TIME ZONE,     -- When logo was uploaded
    
    -- Color Scheme (5 colors, hex format)
    color_primary VARCHAR(7) NOT NULL DEFAULT '#2563eb',      -- Primary brand color (blue)
    color_secondary VARCHAR(7) NOT NULL DEFAULT '#64748b',    -- Secondary color (gray)
    color_accent VARCHAR(7) NOT NULL DEFAULT '#10b981',       -- Accent color (green)
    color_text VARCHAR(7) NOT NULL DEFAULT '#1e293b',         -- Text color (dark gray)
    color_background VARCHAR(7) NOT NULL DEFAULT '#ffffff',   -- Background color (white)
    
    -- Text Branding
    clinic_name VARCHAR(200) NOT NULL,             -- Clinic display name
    clinic_tagline VARCHAR(500),                   -- Optional tagline/slogan
    
    -- Contact Information (Optional - for email/PDF footers)
    contact_email VARCHAR(255),                    -- Clinic contact email
    contact_phone VARCHAR(50),                     -- Clinic phone number
    contact_address TEXT,                          -- Clinic physical address
    
    -- Configuration Metadata
    is_active BOOLEAN NOT NULL DEFAULT true,       -- Enable/disable branding
    metadata JSONB,                                -- Future extensibility: social links, etc.
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    
    -- =============================================================================
    -- CONSTRAINTS
    -- =============================================================================
    
    -- Unique tenant constraint (one branding config per tenant)
    CONSTRAINT unique_tenant_branding UNIQUE(tenant_id),
    
    -- Logo size limit (2MB)
    CONSTRAINT check_logo_size CHECK (logo_size_bytes IS NULL OR logo_size_bytes <= 2097152),
    
    -- Logo dimensions (reasonable limits)
    CONSTRAINT check_logo_dimensions CHECK (
        (logo_width IS NULL AND logo_height IS NULL) OR
        (logo_width BETWEEN 1 AND 2000 AND logo_height BETWEEN 1 AND 500)
    ),
    
    -- Color format validation (hex format: #RRGGBB)
    CONSTRAINT check_color_format_primary CHECK (color_primary ~ '^#[0-9A-Fa-f]{6}$'),
    CONSTRAINT check_color_format_secondary CHECK (color_secondary ~ '^#[0-9A-Fa-f]{6}$'),
    CONSTRAINT check_color_format_accent CHECK (color_accent ~ '^#[0-9A-Fa-f]{6}$'),
    CONSTRAINT check_color_format_text CHECK (color_text ~ '^#[0-9A-Fa-f]{6}$'),
    CONSTRAINT check_color_format_background CHECK (color_background ~ '^#[0-9A-Fa-f]{6}$'),
    
    -- Clinic name length validation
    CONSTRAINT check_clinic_name_length CHECK (LENGTH(clinic_name) BETWEEN 1 AND 200),
    
    -- Clinic tagline length validation
    CONSTRAINT check_clinic_tagline_length CHECK (
        clinic_tagline IS NULL OR LENGTH(clinic_tagline) <= 500
    ),
    
    -- Email format validation (basic)
    CONSTRAINT check_contact_email_format CHECK (
        contact_email IS NULL OR contact_email ~ '^[^@]+@[^@]+\.[^@]+$'
    )
);

-- =============================================================================
-- INDEXES
-- =============================================================================

-- Primary lookup index (by tenant_id)
CREATE INDEX idx_tenant_branding_tenant_id ON tenant_branding(tenant_id);

-- Active branding filter
CREATE INDEX idx_tenant_branding_active ON tenant_branding(is_active);

-- Logo lookup (for cleanup queries)
CREATE INDEX idx_tenant_branding_logo_path ON tenant_branding(logo_storage_path)
    WHERE logo_storage_path IS NOT NULL;

-- Updated timestamp (for cache invalidation)
CREATE INDEX idx_tenant_branding_updated_at ON tenant_branding(updated_at DESC);

-- =============================================================================
-- TRIGGER: Update timestamp on modification
-- =============================================================================

CREATE OR REPLACE FUNCTION update_tenant_branding_timestamp()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_tenant_branding_timestamp
    BEFORE UPDATE ON tenant_branding
    FOR EACH ROW
    EXECUTE FUNCTION update_tenant_branding_timestamp();

-- =============================================================================
-- ROW-LEVEL SECURITY (RLS) - Apply MS7 patterns
-- =============================================================================

-- Enable RLS on tenant_branding table
ALTER TABLE tenant_branding ENABLE ROW LEVEL SECURITY;
ALTER TABLE tenant_branding FORCE ROW LEVEL SECURITY;

-- Policy: Tenants can only see/modify their own branding
CREATE POLICY tenant_branding_isolation ON tenant_branding
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id', true)::uuid)
    WITH CHECK (tenant_id = current_setting('app.current_tenant_id', true)::uuid);

-- =============================================================================
-- DEFAULT BRANDING (Optional - for new tenants)
-- =============================================================================

-- Function to create default branding for new tenant
CREATE OR REPLACE FUNCTION create_default_branding()
RETURNS TRIGGER AS $$
BEGIN
    -- Create default branding configuration for new tenant
    INSERT INTO tenant_branding (
        tenant_id,
        clinic_name,
        color_primary,
        color_secondary,
        color_accent,
        color_text,
        color_background
    ) VALUES (
        NEW.id,
        NEW.name,  -- Use tenant name as clinic name
        '#2563eb', -- Default blue
        '#64748b', -- Default gray
        '#10b981', -- Default green
        '#1e293b', -- Default dark gray
        '#ffffff'  -- Default white
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Trigger: Auto-create default branding when tenant is created
CREATE TRIGGER trigger_create_default_branding
    AFTER INSERT ON tenants
    FOR EACH ROW
    EXECUTE FUNCTION create_default_branding();

-- =============================================================================
-- COMMENTS (Documentation)
-- =============================================================================

COMMENT ON TABLE tenant_branding IS 'Tenant branding configuration for white-label SaaS (MS8)';
COMMENT ON COLUMN tenant_branding.tenant_id IS 'Foreign key to tenants table (one-to-one)';
COMMENT ON COLUMN tenant_branding.logo_storage_path IS 'Full filesystem path to logo file';
COMMENT ON COLUMN tenant_branding.logo_size_bytes IS 'File size in bytes (max 2MB = 2097152)';
COMMENT ON COLUMN tenant_branding.color_primary IS 'Primary brand color (hex: #RRGGBB)';
COMMENT ON COLUMN tenant_branding.clinic_name IS 'Clinic display name (replaces "Clinic EMR")';
COMMENT ON COLUMN tenant_branding.metadata IS 'JSONB for future extensibility (social links, etc.)';
COMMENT ON COLUMN tenant_branding.is_active IS 'Enable/disable branding (fallback to defaults if false)';
```

---

## Migration Script Structure

### File: `internal/database/migrations/00009_add_tenant_branding.sql`

**Migration Phases:**
1. Create `tenant_branding` table with constraints
2. Create indexes for performance
3. Create update timestamp trigger
4. Enable RLS and create isolation policy
5. Create default branding trigger (auto-create for new tenants)
6. Add table/column comments

**Rollback Considerations:**
- Drop triggers first
- Drop table (CASCADE will remove dependent objects)
- Logo files remain on filesystem (manual cleanup if needed)

---

## Data Model Relationships

```
┌─────────────────┐
│    tenants      │  (MS7)
│─────────────────│
│ id (PK)         │
│ name            │───┐
│ subdomain       │   │
│ status          │   │
│ ...             │   │
└─────────────────┘   │
                      │ 1:1 relationship
                      │
                      ↓
┌─────────────────────────────┐
│    tenant_branding          │  (MS8)
│─────────────────────────────│
│ id (PK)                     │
│ tenant_id (FK, UNIQUE) ─────┘
│                             │
│ Logo Metadata:              │
│ - logo_filename             │
│ - logo_storage_path         │
│ - logo_mime_type            │
│ - logo_size_bytes           │
│ - logo_width                │
│ - logo_height               │
│ - logo_uploaded_at          │
│                             │
│ Colors:                     │
│ - color_primary             │
│ - color_secondary           │
│ - color_accent              │
│ - color_text                │
│ - color_background          │
│                             │
│ Text:                       │
│ - clinic_name               │
│ - clinic_tagline            │
│                             │
│ Contact:                    │
│ - contact_email             │
│ - contact_phone             │
│ - contact_address           │
│                             │
│ Metadata:                   │
│ - is_active                 │
│ - metadata (JSONB)          │
│ - created_at                │
│ - updated_at                │
└─────────────────────────────┘
```

---

## Index Strategy

| Index Name | Columns | Purpose | Type |
|------------|---------|---------|------|
| `idx_tenant_branding_tenant_id` | tenant_id | Primary lookup (by tenant) | B-tree |
| `idx_tenant_branding_active` | is_active | Filter active branding | B-tree |
| `idx_tenant_branding_logo_path` | logo_storage_path | Logo file cleanup queries | B-tree (partial) |
| `idx_tenant_branding_updated_at` | updated_at DESC | Cache invalidation | B-tree |

**Query Performance:**
- Lookup by tenant_id: O(log n) with index
- Filter by is_active: O(log n) with index
- Updated timestamp: O(1) for most recent (DESC index)

---

## Default Branding Behavior

### Option A: Trigger-based (Recommended) ✅
- **Approach:** Trigger on `tenants` INSERT auto-creates branding row
- **Pros:** Every tenant always has branding (no NULL checks)
- **Cons:** Extra row per tenant (minimal overhead)
- **Implementation:** `trigger_create_default_branding` (included above)

### Option B: Application-level defaults
- **Approach:** App returns defaults if branding row doesn't exist
- **Pros:** No extra database rows
- **Cons:** Requires NULL checks in every query
- **Implementation:** Branding service layer

**Decision:** Use **Option A (Trigger-based)** - Simpler application code, consistent data model.

---

## RLS Policy

**Policy Name:** `tenant_branding_isolation`

**Policy Logic:**
```sql
USING (tenant_id = current_setting('app.current_tenant_id', true)::uuid)
WITH CHECK (tenant_id = current_setting('app.current_tenant_id', true)::uuid)
```

**Behavior:**
- **SELECT:** Only see your tenant's branding
- **INSERT:** Can only insert with your tenant_id
- **UPDATE:** Can only update your tenant's branding
- **DELETE:** Can only delete your tenant's branding

**Superadmin Bypass:**
- Repository layer uses `BeginTxWithTenant()` pattern (MS7)
- Superadmin can pass different tenant_id to view/modify any tenant's branding
- RLS enforces isolation at database level

---

## Validation Rules

| Field | Validation | Enforced By |
|-------|------------|-------------|
| `tenant_id` | Must reference valid tenant | Foreign key constraint |
| `logo_size_bytes` | ≤ 2MB (2097152 bytes) | CHECK constraint |
| `logo_width` | 1-2000 pixels | CHECK constraint |
| `logo_height` | 1-500 pixels | CHECK constraint |
| `color_*` | Hex format: `#RRGGBB` | CHECK constraint (regex) |
| `clinic_name` | 1-200 characters | CHECK constraint |
| `clinic_tagline` | 0-500 characters | CHECK constraint |
| `contact_email` | Valid email format | CHECK constraint (regex) |

**Application-Level Validation:**
- Logo file type (PNG, JPG, SVG) - checked before upload
- Logo aspect ratio - recommended but not enforced
- Color contrast - warning only, not enforced

---

## Migration Execution Plan

**Prerequisites:**
- MS7 migration (`00008_add_tenants.sql`) must be applied
- Backup database before migration
- Test migration on staging environment first

**Execution Steps:**
1. **Apply migration:** `psql -U postgres -d clinic_emr -f 00009_add_tenant_branding.sql`
2. **Verify table created:** `\d tenant_branding`
3. **Verify trigger created:** `\df create_default_branding`
4. **Verify RLS enabled:** `SELECT * FROM pg_policies WHERE tablename = 'tenant_branding';`
5. **Test default branding:** Create new tenant, verify branding row created

**Rollback Script:**
```sql
-- Rollback: 00009_add_tenant_branding_rollback.sql

-- Drop triggers
DROP TRIGGER IF EXISTS trigger_create_default_branding ON tenants;
DROP FUNCTION IF EXISTS create_default_branding();

DROP TRIGGER IF EXISTS trigger_update_tenant_branding_timestamp ON tenant_branding;
DROP FUNCTION IF EXISTS update_tenant_branding_timestamp();

-- Drop table (CASCADE removes indexes, constraints, policies)
DROP TABLE IF EXISTS tenant_branding CASCADE;
```

---

## Success Criteria

This issue is complete when:

- [x] Database schema designed (table, columns, types)
- [x] Constraints defined (foreign keys, checks, unique)
- [x] Indexes specified (tenant_id, is_active, logo_path, updated_at)
- [x] RLS policy designed (tenant isolation)
- [x] Triggers designed (auto-create defaults, update timestamps)
- [x] Migration script documented
- [x] Rollback script documented
- [x] Validation rules specified
- [x] Design reviewed and approved

---

## Dependencies

**Prerequisites:**
- Phase 1 (Requirements) complete ✅
- Phase 2 (Analysis) complete ✅
- MS7 tenants table exists ✅

**Inputs:**
- Issue #119 (Branding Data Model Requirements)
- Issue #123 (Logo Storage Analysis)
- MS7 RLS patterns

**Outputs:**
- Database schema for Phase 4 (Implementation)
- Migration script template
- Input for Issue #126 (Theming Architecture)
- Input for Issue #127 (Logo Storage Design)

---

## Notes

**2024-12-11:** Issue created. Database schema design complete.

**Key Design Decisions:**
1. **Trigger-based defaults:** Every tenant gets default branding automatically
2. **Logo metadata only:** File stored on filesystem, metadata in database
3. **RLS enforcement:** Tenant isolation at database level (MS7 pattern)
4. **JSONB metadata:** Future extensibility without schema changes
5. **Contact info optional:** For email/PDF footers, not required

**Future Considerations:**
- Multiple logo variants (mobile, email, PDF) - future enhancement
- Branding versioning/history - future enhancement
- Custom font support - future enhancement (MS9+)

---

## Status History

- 2024-12-11: Issue created and completed (✅ Complete)
