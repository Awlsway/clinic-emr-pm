# Issue #119: MS8 SDLC1 Requirements 02 - Branding Data Model & Configuration

**Milestone:** MS8 (Multi-Tenant Architecture - Phase 2: Branding & Customization)  
**Phase:** SDLC Phase 1 (Requirements)  
**Status:** 🔴 To Do  
**Created:** 2024-12-11  
**Owner:** ANSVK  
**Estimated Effort:** 2-3 hours

---

## Objective

Define the data model requirements for storing tenant branding configuration. Specify database schema, storage mechanisms, and configuration management requirements for logos, colors, clinic names, and metadata.

---

## Context

**Background:**
- Issue #118 defined the branding scope (logo, colors, clinic name, tagline)
- Need to persist branding configuration per tenant
- Must integrate with existing MS7 tenant infrastructure
- Branding configuration must be queryable and cacheable

**Key Requirements from #118:**
- Logo storage (PNG, JPG, SVG, max 2MB)
- Color scheme (5 colors: primary, secondary, accent, text, background)
- Clinic name (1-200 characters)
- Tagline (0-500 characters, optional)
- Default branding for tenants without custom configuration

---

## Requirements

### DR-1: Tenant Branding Table

**Requirement:** Create a `tenant_branding` table to store branding configuration:

**Schema (Draft):**
```sql
CREATE TABLE tenant_branding (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    -- Logo
    logo_filename VARCHAR(255),           -- Original filename
    logo_storage_path VARCHAR(500),       -- Path to stored file
    logo_mime_type VARCHAR(100),          -- image/png, image/jpeg, image/svg+xml
    logo_size_bytes INTEGER,              -- File size in bytes
    logo_width INTEGER,                   -- Image width in pixels
    logo_height INTEGER,                  -- Image height in pixels
    logo_uploaded_at TIMESTAMP WITH TIME ZONE,
    
    -- Color Scheme
    color_primary VARCHAR(7),             -- Hex color: #2563eb
    color_secondary VARCHAR(7),           -- Hex color: #64748b
    color_accent VARCHAR(7),              -- Hex color: #10b981
    color_text VARCHAR(7),                -- Hex color: #1e293b
    color_background VARCHAR(7),          -- Hex color: #ffffff
    
    -- Text Branding
    clinic_name VARCHAR(200) NOT NULL,
    clinic_tagline VARCHAR(500),
    
    -- Metadata
    is_active BOOLEAN NOT NULL DEFAULT true,
    metadata JSONB,                       -- Future: contact info, social links
    
    -- Timestamps
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    
    -- Constraints
    CONSTRAINT unique_tenant_branding UNIQUE(tenant_id),
    CONSTRAINT check_logo_size CHECK (logo_size_bytes <= 2097152), -- 2MB
    CONSTRAINT check_color_format_primary CHECK (color_primary ~ '^#[0-9A-Fa-f]{6}$'),
    CONSTRAINT check_color_format_secondary CHECK (color_secondary ~ '^#[0-9A-Fa-f]{6}$'),
    CONSTRAINT check_color_format_accent CHECK (color_accent ~ '^#[0-9A-Fa-f]{6}$'),
    CONSTRAINT check_color_format_text CHECK (color_text ~ '^#[0-9A-Fa-f]{6}$'),
    CONSTRAINT check_color_format_background CHECK (color_background ~ '^#[0-9A-Fa-f]{6}$'),
    CONSTRAINT check_clinic_name_length CHECK (LENGTH(clinic_name) BETWEEN 1 AND 200),
    CONSTRAINT check_clinic_tagline_length CHECK (LENGTH(clinic_tagline) <= 500)
);

CREATE INDEX idx_tenant_branding_tenant_id ON tenant_branding(tenant_id);
CREATE INDEX idx_tenant_branding_active ON tenant_branding(is_active);
```

**Rationale:**
- One-to-one relationship with `tenants` table
- Logo metadata stored in database, file on filesystem
- Color validation at database level (hex format)
- JSONB metadata for future extensibility
- CASCADE delete when tenant is deleted

---

### DR-2: Logo Storage Strategy

**Requirement:** Define where and how logo files are stored:

**Storage Options:**

**Option A: Filesystem Storage (Recommended for MS8)**
- **Location:** Configurable directory (e.g., `/var/data/emr/logos/`)
- **Path structure:** `{storage_root}/{tenant_id}/{filename}`
- **Example:** `/var/data/emr/logos/uuid-123/clinic-logo.png`
- **Pros:** Simple, no external dependencies, fast serving with nginx/caddy
- **Cons:** Requires filesystem management, not cloud-native

**Option B: S3/Object Storage (Future Migration Path)**
- **Location:** AWS S3 or S3-compatible storage (MinIO, Backblaze B2)
- **Path structure:** `s3://bucket/logos/{tenant_id}/{filename}`
- **Pros:** Scalable, CDN integration, managed backups
- **Cons:** External dependency, monthly costs, complexity

**Option C: Database BYTEA (Not Recommended)**
- **Location:** `logo_data BYTEA` column in `tenant_branding` table
- **Pros:** Single storage location, transactional consistency
- **Cons:** Database bloat, slow queries, backup complexity

**Decision:** Use **Option A (Filesystem)** for MS8, design for future migration to **Option B (S3)**.

**Implementation:**
- Storage abstraction layer: `internal/branding/storage/storage.go`
- Interface supports filesystem and future S3 implementation
- Configuration: `BRANDING_STORAGE_PATH` environment variable
- Default: `/var/data/emr/logos/` (configurable)

---

### DR-3: Default Branding Configuration

**Requirement:** Define default branding values when tenant has not configured custom branding:

**Default Values:**
```go
type DefaultBranding struct {
    LogoFilename:      "default-logo.svg",
    LogoStoragePath:   "/static/branding/default-logo.svg",
    LogoMimeType:      "image/svg+xml",
    ColorPrimary:      "#2563eb",  // Blue
    ColorSecondary:    "#64748b",  // Gray
    ColorAccent:       "#10b981",  // Green
    ColorText:         "#1e293b",  // Dark gray
    ColorBackground:   "#ffffff",  // White
    ClinicName:        "Clinic EMR",
    ClinicTagline:     "",
    IsActive:          true,
}
```

**Behavior:**
- New tenants created without branding → use defaults
- Branding service checks: custom branding exists? → use it, else → use defaults
- Defaults embedded in application code (not database)
- Admin UI shows "Using default branding" indicator

---

### DR-4: Branding Configuration API

**Requirement:** Define API endpoints for branding CRUD operations:

**API Endpoints:**

**1. Get Tenant Branding**
```
GET /api/admin/branding
GET /api/admin/tenants/{tenant_id}/branding  (superadmin only)
```
- Returns current tenant's branding (or specified tenant)
- Includes logo URL, colors, clinic name
- Returns defaults if no custom branding configured

**2. Upload Logo**
```
POST /api/admin/branding/logo
Content-Type: multipart/form-data
```
- Accepts file upload (PNG, JPG, SVG, max 2MB)
- Validates file type, size, dimensions
- Stores file and updates database
- Returns logo URL

**3. Update Branding**
```
PATCH /api/admin/branding
Content-Type: application/json
{
    "color_primary": "#2563eb",
    "color_secondary": "#64748b",
    "color_accent": "#10b981",
    "color_text": "#1e293b",
    "color_background": "#ffffff",
    "clinic_name": "Sunrise Health Clinic",
    "clinic_tagline": "Your health, our priority"
}
```
- Updates color scheme and text branding
- Validates colors (hex format)
- Validates text lengths
- Returns updated branding

**4. Reset to Defaults**
```
POST /api/admin/branding/reset
```
- Deletes custom logo file
- Removes tenant_branding record (or sets is_active=false)
- System falls back to defaults

**5. Delete Logo**
```
DELETE /api/admin/branding/logo
```
- Removes logo file
- Sets logo fields to NULL in database
- Keeps colors and text branding

---

### DR-5: Branding Context Propagation

**Requirement:** Branding configuration must be available throughout the application:

**Context Requirements:**
- Branding loaded once per request (cached for performance)
- Branding available in middleware, handlers, templates
- Branding context similar to tenant context (MS7 pattern)
- Branding changes apply immediately (cache invalidation)

**Implementation Approach:**
```go
// Middleware: Load branding into context
func BrandingContextMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        tenantID := GetTenantIDFromContext(r.Context())
        branding := brandingService.GetBranding(r.Context(), tenantID)
        ctx := context.WithValue(r.Context(), "branding", branding)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

// Helper: Get branding from context
func GetBrandingFromContext(ctx context.Context) *Branding {
    branding, _ := ctx.Value("branding").(*Branding)
    return branding
}
```

**Caching Strategy:**
- In-memory cache: branding per tenant (TTL: 5 minutes)
- Cache invalidation: on branding update, delete cache entry
- Fallback: if cache miss, query database

---

### DR-6: Branding Audit Logging

**Requirement:** All branding changes must be audited:

**Audit Events:**
- `branding.logo_uploaded` - Logo file uploaded
- `branding.logo_deleted` - Logo file deleted
- `branding.colors_updated` - Color scheme changed
- `branding.text_updated` - Clinic name or tagline changed
- `branding.reset` - Branding reset to defaults

**Audit Log Fields:**
- `tenant_id` - Which tenant's branding
- `user_id` - Who made the change
- `action` - What changed
- `old_value` - Previous value (JSONB)
- `new_value` - New value (JSONB)
- `ip_address` - Request IP
- `user_agent` - Request user agent
- `timestamp` - When the change occurred

**Example Audit Log Entry:**
```json
{
    "tenant_id": "uuid-123",
    "user_id": "uuid-456",
    "action": "branding.colors_updated",
    "old_value": {
        "color_primary": "#2563eb",
        "color_secondary": "#64748b"
    },
    "new_value": {
        "color_primary": "#dc2626",
        "color_secondary": "#991b1b"
    },
    "ip_address": "192.168.1.100",
    "timestamp": "2024-12-11T10:30:00Z"
}
```

---

## Success Criteria

This issue is complete when:

- [ ] Tenant branding table schema defined
- [ ] Logo storage strategy decided and documented
- [ ] Default branding values specified
- [ ] API endpoints defined (CRUD operations)
- [ ] Branding context propagation approach documented
- [ ] Audit logging requirements specified
- [ ] Data model reviewed and approved

---

## Dependencies

**Prerequisites:**
- Issue #118 (Branding Overview) complete ✅

**Inputs:**
- MS7 tenant infrastructure (`tenants` table, tenant context)
- MS2 audit logging infrastructure (`audit_logs` table)
- MS3 RBAC (admin-only branding management)

**Outputs:**
- Database schema for Phase 3 (Design)
- API specifications for Phase 3 (Design)
- Input for Issue #120 (Dynamic Theming)
- Input for Issue #121 (Branded Templates)

---

## Open Questions

1. **Logo versioning:** Should we keep old logo files when replacing?
   - **Answer:** TBD in Phase 2 (Analysis)

2. **Multiple logo variants:** Should clinics upload mobile/desktop logo variants?
   - **Answer:** TBD in Phase 2 (Analysis)

3. **Storage migration:** How to migrate from filesystem to S3 in production?
   - **Answer:** TBD in Phase 3 (Design) - out of scope for MS8

4. **Branding presets:** Should we provide color scheme presets (blue, red, green)?
   - **Answer:** TBD in Phase 3 (Design)

5. **Logo optimization:** Should we auto-resize/optimize uploaded logos?
   - **Answer:** TBD in Phase 2 (Analysis)

---

## Notes

**2024-12-11:** Issue created. Data model requirements pending.

**Key Design Considerations:**
- One-to-one relationship: Each tenant has one branding configuration
- Storage abstraction: Design for filesystem now, S3 migration later
- Performance: Caching required (branding loaded once per request)
- Security: Logo files need access control (prevent cross-tenant access)
- Validation: Database constraints + application validation

---

## Status History

- 2024-12-11: Issue created (🔴 To Do)
