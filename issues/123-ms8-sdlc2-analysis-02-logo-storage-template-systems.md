# Issue #123: MS8 SDLC2 Analysis 02 - Logo Storage & Template Systems

**Status:** ✅ Complete
**Created:** 2024-12-11
**Owner:** Analysis Agent 2
**Milestone:** MS8 (Multi-Tenant Branding & Customization)
**Phase:** SDLC Phase 2 (Analysis)
**Estimated Effort:** 3-4 hours

---

## Executive Summary

This analysis evaluates three critical technical decisions for MS8 branding:

1. **Logo Storage:** Filesystem storage recommended for MS8, with abstraction layer for future S3 migration
2. **Email Templates:** Go html/template recommended for security, simplicity, and no external dependencies
3. **PDF Generation:** Enhance existing gofpdf library with branding (header/footer with logo and clinic name)

**Total Implementation Effort Estimate:** 12-16 hours for all three systems

---

## 1. Logo Storage Options

### Current Context

- **Requirements:** PNG, JPG, SVG formats, max 2MB per logo
- **Usage:** Header, footer, login page, emails, PDFs
- **MS7 Pattern:** Tenant context propagation via middleware (see `internal/tenant/service.go`)
- **Security:** Complete tenant isolation required (zero branding bleed)

### Option A: Filesystem Storage

**Architecture:**
```
/var/data/emr/logos/
├── {tenant-id-1}/
│   ├── logo.png          (original upload)
│   ├── logo-email.png    (200x80, optimized for email)
│   └── logo-pdf.png      (300 DPI, for PDF embedding)
├── {tenant-id-2}/
│   └── logo.svg
└── default/
    └── logo.svg          (fallback for tenants without custom logo)
```

**Implementation:**
```go
// internal/branding/storage/filesystem.go
type FilesystemStorage struct {
    basePath string // e.g., "/var/data/emr/logos"
}

func (fs *FilesystemStorage) Store(ctx context.Context, tenantID uuid.UUID, 
    filename string, data io.Reader) (string, error) {
    // Create tenant directory if not exists
    tenantDir := filepath.Join(fs.basePath, tenantID.String())
    os.MkdirAll(tenantDir, 0755)
    
    // Generate safe filename
    ext := filepath.Ext(filename)
    safeFilename := fmt.Sprintf("logo%s", ext)
    fullPath := filepath.Join(tenantDir, safeFilename)
    
    // Write file with restricted permissions
    file, err := os.OpenFile(fullPath, os.O_WRONLY|os.O_CREATE|os.O_TRUNC, 0644)
    if err != nil {
        return "", err
    }
    defer file.Close()
    
    if _, err := io.Copy(file, data); err != nil {
        return "", err
    }
    
    return fullPath, nil
}

func (fs *FilesystemStorage) Get(ctx context.Context, tenantID uuid.UUID) (string, error) {
    // Find logo file (try extensions in order)
    tenantDir := filepath.Join(fs.basePath, tenantID.String())
    for _, ext := range []string{".png", ".jpg", ".svg"} {
        path := filepath.Join(tenantDir, "logo"+ext)
        if _, err := os.Stat(path); err == nil {
            return path, nil
        }
    }
    
    // Fallback to default logo
    return filepath.Join(fs.basePath, "default", "logo.svg"), nil
}
```

**Pros:**
- ✅ Simple implementation (no external dependencies)
- ✅ Fast serving with nginx/Caddy static file serving
- ✅ No monthly costs (uses existing server storage)
- ✅ Works in MS7's on-premises deployment model
- ✅ Easy backup (included in server filesystem backups)
- ✅ Familiar operational model for solo developer

**Cons:**
- ❌ Not cloud-native (doesn't scale horizontally without shared filesystem)
- ❌ No CDN integration (slower for geographically distributed users)
- ❌ Requires filesystem management (disk space monitoring)
- ❌ Manual cleanup needed when tenants are deleted
- ❌ Not suitable for multi-server deployments without NFS/shared storage

**Performance:**
- Serving: ~1-5ms (nginx static file serving)
- Upload: ~10-20ms (write to local disk)
- Scalability: Single server limit (~10,000 logos = ~200MB-2GB)

**Configuration:**
```bash
# Environment variables
BRANDING_STORAGE_TYPE=filesystem
BRANDING_STORAGE_PATH=/var/data/emr/logos
```

---

### Option B: Database BYTEA

**Architecture:**
```sql
ALTER TABLE tenant_branding ADD COLUMN logo_data BYTEA;
```

**Implementation:**
```go
// Store logo directly in database
func (repo *PostgresRepository) StoreLogoBinary(ctx context.Context, 
    tenantID uuid.UUID, data []byte) error {
    _, err := repo.db.ExecContext(ctx, `
        UPDATE tenant_branding 
        SET logo_data = $1, updated_at = NOW()
        WHERE tenant_id = $2
    `, data, tenantID)
    return err
}
```

**Pros:**
- ✅ Single storage location (database)
- ✅ Transactional consistency (logo + metadata updated atomically)
- ✅ No separate file management needed
- ✅ Automatic cleanup when tenant deleted (CASCADE)
- ✅ Works with database backups automatically

**Cons:**
- ❌ Database bloat (100 tenants × 2MB = 200MB in database)
- ❌ Slower queries (logo data loaded even when not needed)
- ❌ Increased backup size and time
- ❌ Inefficient serving (database query vs. static file)
- ❌ No CDN caching (logos served through application, not static assets)
- ❌ Memory overhead (logo loaded into application memory on every request)

**Performance:**
- Serving: ~20-50ms (database query + data transfer)
- Upload: ~30-60ms (database write with large BYTEA)
- Scalability: Database size increases significantly

**NOT RECOMMENDED:** Poor performance and database bloat outweigh the convenience.

---

### Option C: S3/Object Storage

**Architecture:**
```
s3://clinic-emr-logos/
├── {tenant-id-1}/logo.png
├── {tenant-id-2}/logo.svg
└── default/logo.svg
```

**Implementation:**
```go
// internal/branding/storage/s3.go
type S3Storage struct {
    client *s3.Client
    bucket string
}

func (s3s *S3Storage) Store(ctx context.Context, tenantID uuid.UUID, 
    filename string, data io.Reader) (string, error) {
    key := fmt.Sprintf("%s/logo%s", tenantID.String(), filepath.Ext(filename))
    
    _, err := s3s.client.PutObject(ctx, &s3.PutObjectInput{
        Bucket: aws.String(s3s.bucket),
        Key:    aws.String(key),
        Body:   data,
        ACL:    types.ObjectCannedACLPrivate,
    })
    
    if err != nil {
        return "", err
    }
    
    // Generate presigned URL or CloudFront URL
    return fmt.Sprintf("https://%s.s3.amazonaws.com/%s", s3s.bucket, key), nil
}
```

**Service Options:**

| Provider | Cost (100 tenants, 2MB avg) | Features |
|----------|------------------------------|----------|
| **AWS S3** | ~$0.46/month storage + ~$0.90/month requests | CDN (CloudFront), 99.999% durability |
| **Backblaze B2** | ~$1.00/month storage + $0.01/GB egress | S3-compatible, lower cost |
| **MinIO (self-hosted)** | Server costs only | S3-compatible, full control, no vendor lock-in |

**Pros:**
- ✅ Highly scalable (virtually unlimited storage)
- ✅ CDN integration (fast global serving)
- ✅ Managed backups and replication
- ✅ Cloud-native (works with multi-server deployments)
- ✅ No filesystem management needed
- ✅ Industry standard for SaaS applications

**Cons:**
- ❌ External dependency (requires AWS account or MinIO setup)
- ❌ Monthly costs (small but ongoing)
- ❌ Increased complexity (SDK, credentials, IAM policies)
- ❌ Not needed for MS8's target scale (single-server deployment)
- ❌ Overkill for solo developer learning project

**Performance:**
- Serving: ~50-200ms first request, <10ms cached (via CDN)
- Upload: ~100-300ms (network to S3)
- Scalability: Unlimited

**Configuration:**
```bash
# Environment variables
BRANDING_STORAGE_TYPE=s3
AWS_S3_BUCKET=clinic-emr-logos
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
```

---

### Recommendation: Filesystem with Abstraction Layer

**Decision:** Use **Option A (Filesystem Storage)** for MS8, with abstraction layer supporting future S3 migration.

**Rationale:**

1. **Aligns with MS7 deployment model:** Current target is single-server or on-premises deployment
2. **Zero external dependencies:** No AWS account, no monthly costs, no vendor lock-in
3. **Performance:** Filesystem + nginx static serving is faster than S3 for single-server
4. **Operational simplicity:** Solo developer can manage filesystem easier than S3 IAM policies
5. **Future-proof:** Storage abstraction layer allows migration to S3 when scaling requires it
6. **Cost:** Free (uses existing server storage) vs. ongoing S3 costs

**Migration Path to S3:**
When horizontal scaling is needed (Phase 3 or MS10+):
1. Implement `S3Storage` struct (same interface)
2. Write migration script: copy logos from filesystem → S3
3. Update `BRANDING_STORAGE_TYPE=s3` environment variable
4. Zero code changes (interface abstraction)

---

## 2. Email Template Systems

### Current Context

- **Existing:** No email infrastructure found in codebase (MS2 password reset likely uses basic SMTP)
- **Requirements:** Password reset, welcome emails, notifications with tenant branding
- **Security:** XSS prevention, SQL injection prevention critical for healthcare data

### Option A: Go html/template (Recommended)

**Architecture:**
```
internal/email/
├── templates/
│   ├── base.html              (shared layout)
│   ├── password-reset.html
│   ├── password-reset.txt     (plain-text version)
│   ├── welcome.html
│   └── welcome.txt
├── renderer.go               (template rendering logic)
└── service.go                (email sending service)
```

**Implementation:**
```go
// internal/email/renderer.go
type TemplateData struct {
    // Branding (from tenant_branding table)
    BrandingLogoURL       string
    BrandingClinicName    string
    BrandingClinicTagline string
    BrandingColorPrimary  string
    BrandingColorText     string
    BrandingColorBackground string
    
    // Email-specific content
    Subject      string
    RecipientName string
    ResetToken   string  // for password reset
    ResetURL     string
}

func (r *Renderer) RenderPasswordReset(data TemplateData) (htmlBody, textBody string, err error) {
    // Parse templates
    tmpl, err := template.ParseFiles(
        "internal/email/templates/base.html",
        "internal/email/templates/password-reset.html",
    )
    if err != nil {
        return "", "", err
    }
    
    // Render HTML version
    var htmlBuf bytes.Buffer
    if err := tmpl.Execute(&htmlBuf, data); err != nil {
        return "", "", err
    }
    
    // Render text version
    textTmpl, err := template.ParseFiles("internal/email/templates/password-reset.txt")
    if err != nil {
        return "", "", err
    }
    
    var textBuf bytes.Buffer
    if err := textTmpl.Execute(&textBuf, data); err != nil {
        return "", "", err
    }
    
    return htmlBuf.String(), textBuf.String(), nil
}
```

**Template Example:**
```html
<!-- internal/email/templates/password-reset.html -->
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body style="font-family: Arial, sans-serif; color: {{.BrandingColorText}}; background-color: #f5f5f5;">
    <div style="max-width: 600px; margin: 0 auto; background-color: {{.BrandingColorBackground}};">
        <!-- Header -->
        <div style="background-color: {{.BrandingColorPrimary}}; color: {{.BrandingColorBackground}}; padding: 20px; text-align: center;">
            {{if .BrandingLogoURL}}
            <img src="{{.BrandingLogoURL}}" alt="{{.BrandingClinicName}}" style="max-width: 200px; max-height: 80px; margin-bottom: 10px;">
            {{end}}
            <h1 style="margin: 0;">{{.BrandingClinicName}}</h1>
        </div>
        
        <!-- Body -->
        <div style="padding: 30px 20px;">
            <h2>Reset Your Password</h2>
            <p>Hi {{.RecipientName}},</p>
            <p>We received a request to reset your password. Click the button below to create a new password:</p>
            
            <div style="text-align: center; margin: 30px 0;">
                <a href="{{.ResetURL}}" style="background-color: {{.BrandingColorPrimary}}; color: {{.BrandingColorBackground}}; padding: 12px 30px; text-decoration: none; border-radius: 4px; display: inline-block;">Reset Password</a>
            </div>
            
            <p>Or copy and paste this link into your browser:</p>
            <p style="word-break: break-all; color: #666;">{{.ResetURL}}</p>
            
            <p>If you didn't request this, you can safely ignore this email.</p>
            
            <p>This link will expire in 24 hours.</p>
        </div>
        
        <!-- Footer -->
        <div style="background-color: #f0f0f0; padding: 20px; text-align: center; font-size: 12px; color: #666;">
            <p>&copy; 2024 {{.BrandingClinicName}}. All rights reserved.</p>
            {{if .BrandingClinicTagline}}
            <p>{{.BrandingClinicTagline}}</p>
            {{end}}
        </div>
    </div>
</body>
</html>
```

**Pros:**
- ✅ **Built-in to Go standard library** (no external dependencies)
- ✅ **Automatic XSS protection** (html/template auto-escapes by default)
- ✅ **Type-safe** (compile-time template checking with Go 1.19+)
- ✅ **Version controlled** (templates in git, reviewed in PRs)
- ✅ **Fast rendering** (templates pre-compiled at startup)
- ✅ **Full control** (customize anything without vendor limitations)
- ✅ **Consistent with project** (same template engine as web UI templates)

**Cons:**
- ❌ Requires redeployment to change templates (not editable at runtime)
- ❌ No WYSIWYG editor for non-technical users
- ❌ Manual HTML/CSS writing (no drag-and-drop builder)
- ❌ Email client compatibility testing needed (Litmus/Email on Acid not included)

**Security:**
- Auto-escapes HTML by default (prevents XSS)
- Safe for user-provided data (clinic names, recipient names)
- No SQL injection risk (templates don't query database)

**Performance:**
- Template parsing: ~1-2ms (cached after first use)
- Rendering: <1ms per email
- Scalability: 10,000+ emails/hour per server

---

### Option B: Third-Party Template Services

**Services:**
- **SendGrid Dynamic Templates:** Email templates hosted by SendGrid
- **Mailgun Templates:** Email templates hosted by Mailgun
- **Postmark Templates:** Email templates hosted by Postmark

**Implementation:**
```go
// Use SendGrid API to send with template
func (s *SendGridService) SendPasswordReset(to, resetURL string, branding Branding) error {
    // SendGrid substitution syntax
    return s.client.SendEmail(&sendgrid.Email{
        To: to,
        TemplateID: "d-abc123...",  // SendGrid template ID
        DynamicTemplateData: map[string]interface{}{
            "clinic_name": branding.ClinicName,
            "logo_url":    branding.LogoURL,
            "reset_url":   resetURL,
            "primary_color": branding.ColorPrimary,
        },
    })
}
```

**Pros:**
- ✅ WYSIWYG editor for template design
- ✅ Email client compatibility testing built-in
- ✅ Analytics (open rates, click rates, bounces)
- ✅ Deliverability optimization (IP reputation, SPF/DKIM)
- ✅ No template rendering code needed

**Cons:**
- ❌ **Vendor lock-in** (templates owned by third-party)
- ❌ **Monthly costs** ($15-80/month for 10,000 emails)
- ❌ **External dependency** (service outage = no emails)
- ❌ **Data privacy concerns** (tenant branding data sent to third-party)
- ❌ **Complexity** (API keys, webhooks, rate limits)
- ❌ **Not self-hosted** (conflicts with on-premises deployment model)

**Cost Comparison (10,000 emails/month):**

| Provider | Cost | Features |
|----------|------|----------|
| **SendGrid** | $19.95/month | Templates, analytics, 100 emails/day free tier |
| **Mailgun** | $35/month | Templates, logs, validation |
| **Postmark** | $15/month | Templates, deliverability focus |

**NOT RECOMMENDED for MS8:** External dependency conflicts with solo developer, on-premises deployment model, and adds monthly costs.

---

### Option C: Database-Stored Templates

**Architecture:**
```sql
CREATE TABLE email_templates (
    id UUID PRIMARY KEY,
    name VARCHAR(100) NOT NULL,          -- 'password-reset', 'welcome'
    subject_template TEXT NOT NULL,
    html_body_template TEXT NOT NULL,
    text_body_template TEXT NOT NULL,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);

-- Optional: Per-tenant template customization
CREATE TABLE tenant_email_templates (
    id UUID PRIMARY KEY,
    tenant_id UUID REFERENCES tenants(id),
    template_name VARCHAR(100) NOT NULL,
    html_body_template TEXT NOT NULL,
    UNIQUE(tenant_id, template_name)
);
```

**Implementation:**
```go
func (s *EmailService) SendPasswordReset(ctx context.Context, tenantID uuid.UUID, to, resetURL string) error {
    // Load template from database
    var htmlTemplate, textTemplate string
    err := s.db.QueryRowContext(ctx, `
        SELECT html_body_template, text_body_template
        FROM email_templates
        WHERE name = 'password-reset'
    `).Scan(&htmlTemplate, &textTemplate)
    
    // Render template with Go html/template
    tmpl, err := template.New("email").Parse(htmlTemplate)
    // ... render and send
}
```

**Pros:**
- ✅ Editable without deployment (admin UI can update templates)
- ✅ Per-tenant customization possible (future: each tenant customizes templates)
- ✅ Version history in database (track template changes)
- ✅ Dynamic template loading

**Cons:**
- ❌ **SQL injection risk** (storing template code in database is dangerous)
- ❌ **XSS risk** (if templates not properly escaped)
- ❌ **Complexity** (template editor UI, validation, testing)
- ❌ **Performance** (database query on every email send)
- ❌ **No syntax validation** (templates could have errors)
- ❌ **Harder to review** (templates not in git, not in code review)

**NOT RECOMMENDED for MS8:** Security risks and complexity outweigh benefits. Defer to future (MS10+) if per-tenant template customization is needed.

---

### Recommendation: Go html/template

**Decision:** Use **Option A (Go html/template)** for MS8 email templates.

**Rationale:**

1. **Security:** Built-in XSS protection, no external data storage
2. **Zero dependencies:** Standard library, no vendor lock-in
3. **Version control:** Templates in git, reviewed in PRs
4. **Consistency:** Same template engine as existing web UI (`internal/web/templates/`)
5. **Performance:** Fast rendering, no external API calls
6. **Cost:** Free (no third-party service fees)
7. **Simplicity:** Solo developer can maintain HTML templates

**Future Migration Path:**
If per-tenant template customization is needed (MS10+):
- Keep Go html/template as base engine
- Add optional `tenant_email_template_overrides` table
- Render: Check override → fallback to filesystem template

---

## 3. PDF Generation Approaches

### Current State (MS6)

**Analysis of existing PDF generation:**

File: `internal/audit/pdf_export.go` (110 lines)

```go
// Uses: github.com/jung-kurt/gofpdf v1.16.2 (from go.mod)
func (s *DashboardService) exportPDF(entries []AuditLogEntry, writer io.Writer) error {
    pdf := gofpdf.New("L", "mm", "A4", "") // Landscape A4
    pdf.SetTitle("Audit Log Report", false)
    pdf.SetAuthor("Clinic EMR System", false)
    
    // Header
    pdf.SetFont("Arial", "B", 16)
    pdf.Cell(0, 10, "Audit Log Report")
    
    // Table with data...
    
    // Footer
    pdf.Cell(0, 6, "Clinic EMR System - Audit Log Report")
    
    return pdf.Output(writer)
}
```

**Characteristics:**
- Pure Go library (no external binary dependencies)
- Simple API for text, tables, images
- Hardcoded "Clinic EMR System" branding (not tenant-aware)
- No logo support currently
- Performance: Fast (~10ms for 100-row table)

**Gap:** No tenant branding integration (needs header with logo + clinic name).

---

### Option A: Enhance Existing gofpdf with Branding

**Implementation:**
```go
// internal/branding/pdf/generator.go
type BrandedPDFGenerator struct {
    branding *Branding
}

func (g *BrandedPDFGenerator) NewPDF(orientation string) *gofpdf.Fpdf {
    pdf := gofpdf.New(orientation, "mm", "A4", "")
    
    // Set metadata with tenant branding
    pdf.SetTitle("Clinical Report", false)
    pdf.SetAuthor(g.branding.ClinicName, false)
    
    return pdf
}

func (g *BrandedPDFGenerator) AddBrandedHeader(pdf *gofpdf.Fpdf) {
    // Add logo if available
    if g.branding.LogoPath != "" {
        // Determine image type
        ext := strings.ToLower(filepath.Ext(g.branding.LogoPath))
        var imageType string
        switch ext {
        case ".png":
            imageType = "PNG"
        case ".jpg", ".jpeg":
            imageType = "JPG"
        case ".svg":
            // SVG not directly supported by gofpdf
            // Convert to PNG or use logo-pdf.png (pre-converted)
            imageType = "PNG"
            g.branding.LogoPath = strings.Replace(g.branding.LogoPath, ".svg", "-pdf.png", 1)
        }
        
        // Add logo (top-left, 50mm wide, auto height)
        pdf.Image(g.branding.LogoPath, 10, 10, 50, 0, false, imageType, 0, "")
    }
    
    // Add clinic name next to logo
    pdf.SetXY(70, 10)
    pdf.SetFont("Arial", "B", 16)
    
    // Parse hex color and set text color
    r, gb, b := hexToRGB(g.branding.ColorPrimary)
    pdf.SetTextColor(r, g, b)
    
    pdf.Cell(0, 10, g.branding.ClinicName)
    
    // Reset color for body content
    r, g, b = hexToRGB(g.branding.ColorText)
    pdf.SetTextColor(r, g, b)
    
    // Add spacing after header
    pdf.Ln(15)
}

func (g *BrandedPDFGenerator) AddBrandedFooter(pdf *gofpdf.Fpdf, pageNum, totalPages int) {
    // Position at bottom
    pdf.SetY(-20)
    pdf.SetFont("Arial", "I", 10)
    pdf.SetTextColor(100, 100, 100)
    
    // Footer text
    footerText := fmt.Sprintf("© 2024 %s. Page %d of %d", 
        g.branding.ClinicName, pageNum, totalPages)
    pdf.Cell(0, 10, footerText)
    
    // Add tagline if present
    if g.branding.ClinicTagline != "" {
        pdf.Ln(5)
        pdf.Cell(0, 6, g.branding.ClinicTagline)
    }
}

// Helper: Convert hex color to RGB
func hexToRGB(hex string) (r, g, b int) {
    // Remove # prefix
    hex = strings.TrimPrefix(hex, "#")
    
    // Parse hex values
    fmt.Sscanf(hex, "%02x%02x%02x", &r, &g, &b)
    return
}
```

**Usage:**
```go
// Enhanced audit PDF export with branding
func (s *DashboardService) exportBrandedPDF(ctx context.Context, entries []AuditLogEntry, writer io.Writer) error {
    // Load tenant branding from context
    tenantID := GetTenantIDFromContext(ctx)
    branding := s.brandingService.GetBranding(ctx, tenantID)
    
    // Create PDF generator with branding
    generator := NewBrandedPDFGenerator(branding)
    pdf := generator.NewPDF("L")
    
    pdf.AddPage()
    
    // Add branded header
    generator.AddBrandedHeader(pdf)
    
    // ... add report content ...
    
    // Add branded footer
    generator.AddBrandedFooter(pdf, pdf.PageNo(), totalPages)
    
    return pdf.Output(writer)
}
```

**Pros:**
- ✅ **Zero new dependencies** (uses existing gofpdf library)
- ✅ **Consistent with existing code** (same library as audit PDF export)
- ✅ **Fast rendering** (pure Go, no external process)
- ✅ **Small implementation effort** (~200 lines of branding wrapper code)
- ✅ **Supports PNG/JPG logos** (direct embedding)
- ✅ **Lightweight** (no Chromium, no wkhtmltopdf binary)

**Cons:**
- ❌ **Limited styling** (no CSS, manual positioning)
- ❌ **SVG logo requires conversion** (gofpdf doesn't support SVG directly)
- ❌ **Manual layout** (no HTML template → PDF conversion)
- ❌ **Basic typography** (limited font options)

**Effort Estimate:** 4-6 hours
- 2 hours: Branding wrapper (header, footer, color support)
- 1 hour: Logo handling (PNG/JPG direct, SVG → PNG conversion)
- 1 hour: Integrate with existing audit PDF export
- 1-2 hours: Testing (various logo formats, clinic names)

---

### Option B: wkhtmltopdf (HTML to PDF)

**Architecture:**
External binary converts HTML templates to PDF using WebKit rendering engine.

**Implementation:**
```go
// internal/branding/pdf/wkhtmltopdf.go
type WKHTMLToPDFGenerator struct {
    binaryPath string // e.g., "/usr/bin/wkhtmltopdf"
}

func (w *WKHTMLToPDFGenerator) GeneratePDF(htmlContent string) ([]byte, error) {
    // Write HTML to temp file
    tmpHTML, _ := os.CreateTemp("", "report-*.html")
    tmpHTML.WriteString(htmlContent)
    tmpHTML.Close()
    
    tmpPDF, _ := os.CreateTemp("", "report-*.pdf")
    tmpPDF.Close()
    
    // Execute wkhtmltopdf
    cmd := exec.Command(w.binaryPath, 
        "--enable-local-file-access",
        "--print-media-type",
        tmpHTML.Name(),
        tmpPDF.Name())
    
    if err := cmd.Run(); err != nil {
        return nil, err
    }
    
    // Read generated PDF
    return os.ReadFile(tmpPDF.Name())
}
```

**HTML Template Approach:**
```html
<!-- internal/pdf/templates/patient-report.html -->
<!DOCTYPE html>
<html>
<head>
    <style>
        @page { margin: 2cm; }
        body { font-family: Arial, sans-serif; }
        .header {
            background-color: {{.BrandingColorPrimary}};
            color: white;
            padding: 20px;
        }
        .header img { max-width: 200px; }
    </style>
</head>
<body>
    <div class="header">
        <img src="{{.BrandingLogoPath}}" alt="{{.BrandingClinicName}}">
        <h1>{{.BrandingClinicName}}</h1>
    </div>
    <div class="content">
        <!-- Report content -->
    </div>
</body>
</html>
```

**Pros:**
- ✅ **Full CSS support** (flexbox, grid, modern CSS)
- ✅ **HTML templates** (reuse skills from web development)
- ✅ **SVG support** (native SVG rendering)
- ✅ **Complex layouts** (multi-column, responsive)
- ✅ **Professional typography** (web fonts, ligatures)

**Cons:**
- ❌ **External binary dependency** (must install wkhtmltopdf on server)
- ❌ **Slower rendering** (~500ms-2s per PDF vs. ~10ms with gofpdf)
- ❌ **Memory intensive** (WebKit engine loads full browser environment)
- ❌ **Security concerns** (executing external binary with user data)
- ❌ **Platform-specific** (different binaries for Linux, Windows, macOS)
- ❌ **Deployment complexity** (must install wkhtmltopdf in Docker, Ubuntu, etc.)

**Performance:**
- Rendering: ~500ms-2s per PDF (depends on content complexity)
- Memory: ~100-200MB per wkhtmltopdf process
- Scalability: 10-20 concurrent PDF generations recommended

**Deployment:**
```dockerfile
# Dockerfile addition
RUN apt-get update && apt-get install -y wkhtmltopdf
```

**Effort Estimate:** 6-8 hours
- 2 hours: wkhtmltopdf integration (command execution, temp files)
- 2 hours: HTML templates for PDFs (patient reports, FHIR exports)
- 1 hour: Error handling (binary not found, rendering failures)
- 1 hour: Performance testing
- 2 hours: Deployment documentation (install wkhtmltopdf on Ubuntu, Docker)

---

### Option C: Chromium Headless (HTML to PDF)

**Architecture:**
Use Chrome/Chromium in headless mode to render HTML and print to PDF.

**Implementation:**
```go
// Use chromedp library (github.com/chromedp/chromedp)
func GeneratePDFWithChrome(htmlContent string) ([]byte, error) {
    ctx, cancel := chromedp.NewContext(context.Background())
    defer cancel()
    
    var pdfBuf []byte
    
    err := chromedp.Run(ctx,
        chromedp.Navigate("data:text/html,"+url.PathEscape(htmlContent)),
        chromedp.ActionFunc(func(ctx context.Context) error {
            var err error
            pdfBuf, err = page.PrintToPDF().Do(ctx)
            return err
        }),
    )
    
    return pdfBuf, err
}
```

**Pros:**
- ✅ **Perfect HTML/CSS rendering** (Chrome rendering engine)
- ✅ **Modern web standards** (CSS Grid, Flexbox, SVG, Web Fonts)
- ✅ **JavaScript support** (dynamic charts, graphs)
- ✅ **Developer tools** (inspect rendering in real Chrome)
- ✅ **Industry standard** (Puppeteer, Playwright use same approach)

**Cons:**
- ❌ **Heaviest dependency** (Chromium binary ~200MB)
- ❌ **Memory intensive** (~150-300MB per Chrome instance)
- ❌ **Slowest rendering** (~1-3s per PDF)
- ❌ **Security concerns** (full browser environment with user data)
- ❌ **Deployment complexity** (Chromium installation, sandboxing)
- ❌ **Overkill for MS8** (simple text/table reports don't need Chrome)

**Performance:**
- Rendering: ~1-3s per PDF
- Memory: ~150-300MB per Chrome instance
- Scalability: 5-10 concurrent instances recommended

**Deployment:**
```dockerfile
# Dockerfile
RUN apt-get update && apt-get install -y \
    chromium-browser \
    chromium-chromedriver
```

**Effort Estimate:** 8-12 hours
- 3 hours: chromedp integration (context management, error handling)
- 2 hours: HTML templates
- 2 hours: Performance optimization (instance pooling, timeouts)
- 1 hour: Security review (sandboxing)
- 2-4 hours: Deployment (Chromium installation, testing)

**NOT RECOMMENDED for MS8:** Overkill for simple branded reports. Defer to future if complex PDF layouts needed.

---

### Recommendation: Enhance gofpdf with Branding

**Decision:** Use **Option A (Enhance gofpdf)** for MS8 PDF generation.

**Rationale:**

1. **Existing pattern:** MS6 already uses gofpdf for audit log PDFs
2. **Zero new dependencies:** No external binaries, no Chrome, no wkhtmltopdf
3. **Performance:** Fast rendering (~10-50ms vs. 500ms-3s for HTML-based)
4. **Simplicity:** Small wrapper code (~200 lines) vs. complex integration
5. **Deployment:** No additional installation steps (pure Go)
6. **Sufficient for MS8:** Reports are simple (text, tables, logo) - don't need CSS layouts

**What to Enhance:**
1. ✅ Add header with logo + clinic name
2. ✅ Add footer with clinic name + page numbers
3. ✅ Support PNG/JPG logos (direct embedding)
4. ✅ Support SVG logos (convert to PNG at upload time, store as `logo-pdf.png`)
5. ✅ Apply tenant color scheme (primary color for headings, text color for body)
6. ✅ Reusable `BrandedPDFGenerator` wrapper for all PDF exports

**Integration Points:**
- Enhance existing: `internal/audit/pdf_export.go` (audit log PDF)
- Future: Patient reports, clinical summaries (MS9+)
- Future: FHIR document exports with branding

**Future Migration Path:**
If complex layouts needed (MS10+):
- Keep gofpdf for simple reports
- Add wkhtmltopdf for complex reports (charts, graphs, multi-column)
- Choose generator based on report complexity

---

## 4. Storage Abstraction Layer Design

### Interface Specification

```go
// internal/branding/storage/storage.go

// Storage defines the interface for logo storage backends
type Storage interface {
    // Store saves a logo file and returns its storage path/URL
    Store(ctx context.Context, tenantID uuid.UUID, filename string, data io.Reader) (string, error)
    
    // Get retrieves the storage path/URL for a tenant's logo
    // Returns default logo path if tenant has no custom logo
    Get(ctx context.Context, tenantID uuid.UUID) (string, error)
    
    // Delete removes a tenant's logo
    Delete(ctx context.Context, tenantID uuid.UUID) error
    
    // GetPublicURL returns a publicly accessible URL for serving logos
    // For filesystem: /api/branding/logo?tenant_id=...
    // For S3: https://bucket.s3.amazonaws.com/...
    GetPublicURL(ctx context.Context, tenantID uuid.UUID) (string, error)
}

// Config holds storage configuration
type Config struct {
    Type     string // "filesystem" or "s3"
    BasePath string // For filesystem: "/var/data/emr/logos"
    
    // S3-specific (future)
    S3Bucket    string
    S3Region    string
    S3AccessKey string
    S3SecretKey string
}

// NewStorage creates a storage backend from configuration
func NewStorage(cfg Config) (Storage, error) {
    switch cfg.Type {
    case "filesystem", "":
        return NewFilesystemStorage(cfg.BasePath), nil
    case "s3":
        return NewS3Storage(cfg.S3Bucket, cfg.S3Region, cfg.S3AccessKey, cfg.S3SecretKey)
    default:
        return nil, fmt.Errorf("unknown storage type: %s", cfg.Type)
    }
}
```

### Filesystem Implementation

```go
// internal/branding/storage/filesystem.go

type FilesystemStorage struct {
    basePath string
}

func NewFilesystemStorage(basePath string) *FilesystemStorage {
    // Create base directory if not exists
    os.MkdirAll(basePath, 0755)
    os.MkdirAll(filepath.Join(basePath, "default"), 0755)
    
    return &FilesystemStorage{basePath: basePath}
}

func (fs *FilesystemStorage) Store(ctx context.Context, tenantID uuid.UUID, 
    filename string, data io.Reader) (string, error) {
    
    // Create tenant directory
    tenantDir := filepath.Join(fs.basePath, tenantID.String())
    if err := os.MkdirAll(tenantDir, 0755); err != nil {
        return "", fmt.Errorf("create tenant directory: %w", err)
    }
    
    // Sanitize filename and determine extension
    ext := strings.ToLower(filepath.Ext(filename))
    if ext != ".png" && ext != ".jpg" && ext != ".jpeg" && ext != ".svg" {
        return "", fmt.Errorf("unsupported file extension: %s", ext)
    }
    
    // Store original logo
    logoPath := filepath.Join(tenantDir, "logo"+ext)
    if err := fs.writeFile(logoPath, data); err != nil {
        return "", err
    }
    
    // Generate variants (email, PDF)
    if err := fs.generateVariants(logoPath, tenantDir, ext); err != nil {
        return "", fmt.Errorf("generate variants: %w", err)
    }
    
    return logoPath, nil
}

func (fs *FilesystemStorage) Get(ctx context.Context, tenantID uuid.UUID) (string, error) {
    tenantDir := filepath.Join(fs.basePath, tenantID.String())
    
    // Try to find logo with any extension
    for _, ext := range []string{".png", ".jpg", ".jpeg", ".svg"} {
        logoPath := filepath.Join(tenantDir, "logo"+ext)
        if _, err := os.Stat(logoPath); err == nil {
            return logoPath, nil
        }
    }
    
    // Fallback to default logo
    return filepath.Join(fs.basePath, "default", "logo.svg"), nil
}

func (fs *FilesystemStorage) Delete(ctx context.Context, tenantID uuid.UUID) error {
    tenantDir := filepath.Join(fs.basePath, tenantID.String())
    return os.RemoveAll(tenantDir)
}

func (fs *FilesystemStorage) GetPublicURL(ctx context.Context, tenantID uuid.UUID) (string, error) {
    // Return API endpoint for serving logos
    return fmt.Sprintf("/api/branding/logo?tenant_id=%s", tenantID.String()), nil
}

func (fs *FilesystemStorage) writeFile(path string, data io.Reader) error {
    file, err := os.OpenFile(path, os.O_WRONLY|os.O_CREATE|os.O_TRUNC, 0644)
    if err != nil {
        return err
    }
    defer file.Close()
    
    _, err = io.Copy(file, data)
    return err
}

func (fs *FilesystemStorage) generateVariants(originalPath, tenantDir, ext string) error {
    // For MS8: Store original only
    // Future (MS9): Generate optimized variants
    //   - logo-email.png (200x80, optimized for email)
    //   - logo-pdf.png (300 DPI, for PDF embedding)
    //   - logo-thumbnail.png (50x50, for admin UI)
    
    // Placeholder for future image processing
    // Could use: github.com/disintegration/imaging (pure Go image library)
    
    return nil
}
```

### S3 Implementation (Future)

```go
// internal/branding/storage/s3.go

type S3Storage struct {
    client *s3.Client
    bucket string
}

func NewS3Storage(bucket, region, accessKey, secretKey string) (*S3Storage, error) {
    cfg, err := config.LoadDefaultConfig(context.TODO(),
        config.WithRegion(region),
        config.WithCredentialsProvider(credentials.NewStaticCredentialsProvider(
            accessKey, secretKey, "")),
    )
    if err != nil {
        return nil, err
    }
    
    return &S3Storage{
        client: s3.NewFromConfig(cfg),
        bucket: bucket,
    }, nil
}

func (s3s *S3Storage) Store(ctx context.Context, tenantID uuid.UUID, 
    filename string, data io.Reader) (string, error) {
    
    ext := strings.ToLower(filepath.Ext(filename))
    key := fmt.Sprintf("%s/logo%s", tenantID.String(), ext)
    
    // Upload to S3
    _, err := s3s.client.PutObject(ctx, &s3.PutObjectInput{
        Bucket: aws.String(s3s.bucket),
        Key:    aws.String(key),
        Body:   data,
        ACL:    types.ObjectCannedACLPrivate,
    })
    
    if err != nil {
        return "", fmt.Errorf("upload to S3: %w", err)
    }
    
    return key, nil
}

func (s3s *S3Storage) Get(ctx context.Context, tenantID uuid.UUID) (string, error) {
    // List objects with tenant prefix
    prefix := fmt.Sprintf("%s/logo", tenantID.String())
    
    result, err := s3s.client.ListObjectsV2(ctx, &s3.ListObjectsV2Input{
        Bucket: aws.String(s3s.bucket),
        Prefix: aws.String(prefix),
        MaxKeys: aws.Int32(1),
    })
    
    if err != nil || len(result.Contents) == 0 {
        // Fallback to default
        return "default/logo.svg", nil
    }
    
    return *result.Contents[0].Key, nil
}

func (s3s *S3Storage) GetPublicURL(ctx context.Context, tenantID uuid.UUID) (string, error) {
    key, err := s3s.Get(ctx, tenantID)
    if err != nil {
        return "", err
    }
    
    // Generate presigned URL (valid for 1 hour)
    presignClient := s3.NewPresignClient(s3s.client)
    presignResult, err := presignClient.PresignGetObject(ctx, &s3.GetObjectInput{
        Bucket: aws.String(s3s.bucket),
        Key:    aws.String(key),
    }, s3.WithPresignExpires(1*time.Hour))
    
    if err != nil {
        return "", err
    }
    
    return presignResult.URL, nil
}

// ... Delete implementation ...
```

---

### Configuration Approach

**Environment Variables:**
```bash
# Storage configuration
BRANDING_STORAGE_TYPE=filesystem          # "filesystem" or "s3"
BRANDING_STORAGE_PATH=/var/data/emr/logos # Filesystem base path

# S3 configuration (future)
BRANDING_S3_BUCKET=clinic-emr-logos
BRANDING_S3_REGION=us-east-1
BRANDING_AWS_ACCESS_KEY_ID=AKIA...
BRANDING_AWS_SECRET_ACCESS_KEY=...
```

**Loading Configuration:**
```go
// internal/branding/config.go

func LoadStorageConfig() storage.Config {
    return storage.Config{
        Type:     getEnv("BRANDING_STORAGE_TYPE", "filesystem"),
        BasePath: getEnv("BRANDING_STORAGE_PATH", "/var/data/emr/logos"),
        
        // S3 (future)
        S3Bucket:    getEnv("BRANDING_S3_BUCKET", ""),
        S3Region:    getEnv("BRANDING_S3_REGION", "us-east-1"),
        S3AccessKey: getEnv("BRANDING_AWS_ACCESS_KEY_ID", ""),
        S3SecretKey: getEnv("BRANDING_AWS_SECRET_ACCESS_KEY", ""),
    }
}

func getEnv(key, defaultValue string) string {
    if value := os.Getenv(key); value != "" {
        return value
    }
    return defaultValue
}
```

**Service Integration:**
```go
// cmd/emr/main.go (application startup)

func main() {
    // Load storage configuration
    storageCfg := branding.LoadStorageConfig()
    
    // Create storage backend
    storage, err := storage.NewStorage(storageCfg)
    if err != nil {
        log.Fatal("Failed to initialize branding storage:", err)
    }
    
    // Create branding service
    brandingService := branding.NewService(storage, db)
    
    // ... rest of application setup ...
}
```

---

### Migration Path: Filesystem → S3

**Step 1: Enable S3 storage (no data migration yet)**
```bash
# Update environment variables
BRANDING_STORAGE_TYPE=s3
BRANDING_S3_BUCKET=clinic-emr-logos
# ... S3 credentials ...
```

**Step 2: Run migration script**
```go
// scripts/migrate-logos-to-s3.go

func main() {
    // Initialize both storage backends
    fsStorage := storage.NewFilesystemStorage("/var/data/emr/logos")
    s3Storage, _ := storage.NewS3Storage("clinic-emr-logos", "us-east-1", ...)
    
    // Get all tenants
    tenants, _ := db.Query("SELECT id FROM tenants WHERE deleted_at IS NULL")
    
    for tenants.Next() {
        var tenantID uuid.UUID
        tenants.Scan(&tenantID)
        
        // Get logo from filesystem
        fsPath, err := fsStorage.Get(context.Background(), tenantID)
        if err != nil || strings.Contains(fsPath, "default") {
            continue // Skip tenants without custom logos
        }
        
        // Open file
        file, _ := os.Open(fsPath)
        defer file.Close()
        
        // Upload to S3
        _, err = s3Storage.Store(context.Background(), tenantID, 
            filepath.Base(fsPath), file)
        
        if err != nil {
            log.Printf("Failed to migrate %s: %v", tenantID, err)
        } else {
            log.Printf("Migrated %s successfully", tenantID)
        }
    }
    
    log.Println("Migration complete")
}
```

**Step 3: Verify and cleanup**
```bash
# Verify all logos accessible via S3
# Test application with S3 storage
# After verification: Remove filesystem logos (optional)
rm -rf /var/data/emr/logos/*/logo.*
```

**Zero Downtime Migration:**
1. Deploy code with S3 support (but keep `BRANDING_STORAGE_TYPE=filesystem`)
2. Run migration script (copy logos to S3)
3. Switch environment variable to `BRANDING_STORAGE_TYPE=s3`
4. Restart application
5. Verify all logos loading correctly
6. Cleanup filesystem logos after 1-2 weeks

---

## 5. Decision Summary

### Logo Storage Decision

**Selected:** Filesystem Storage with Abstraction Layer

**Key Points:**
- Store logos at `/var/data/emr/logos/{tenant-id}/logo.{ext}`
- Storage interface supports future S3 migration without code changes
- Configuration via `BRANDING_STORAGE_TYPE` environment variable
- Serve via nginx static files or `/api/branding/logo?tenant_id=...` endpoint

**Implementation Priority:** High (required for all branding features)

---

### Email Template Decision

**Selected:** Go html/template (Standard Library)

**Key Points:**
- Templates stored in `internal/email/templates/` (version controlled)
- HTML + text versions for email client compatibility
- Automatic XSS protection via html/template escaping
- Zero external dependencies or monthly costs
- Branding injected at render time (logo URL, colors, clinic name)

**Implementation Priority:** Medium (required for password reset, welcome emails)

---

### PDF Generation Decision

**Selected:** Enhance Existing gofpdf with Branding

**Key Points:**
- Build on MS6's existing gofpdf usage (`internal/audit/pdf_export.go`)
- Create reusable `BrandedPDFGenerator` wrapper
- Add header (logo + clinic name) and footer (clinic name + page numbers)
- Support PNG/JPG logos directly, convert SVG to PNG at upload time
- Apply tenant color scheme (primary color for headings)

**Implementation Priority:** Medium (required for branded PDF exports)

---

### Total Effort Estimate

| Component | Effort | Priority |
|-----------|--------|----------|
| **Logo Storage** | 6-8 hours | High |
| - Storage abstraction layer | 2 hours | |
| - Filesystem implementation | 2 hours | |
| - Upload API endpoint | 1 hour | |
| - Serve logo endpoint | 1 hour | |
| - Testing & documentation | 1-2 hours | |
| **Email Templates** | 4-6 hours | Medium |
| - Template renderer | 2 hours | |
| - Password reset template (HTML + text) | 1 hour | |
| - Welcome email template | 1 hour | |
| - Testing (email client compatibility) | 1-2 hours | |
| **PDF Branding** | 4-6 hours | Medium |
| - BrandedPDFGenerator wrapper | 2 hours | |
| - Logo embedding (PNG/JPG/SVG) | 1 hour | |
| - Integrate with audit PDF export | 1 hour | |
| - Testing (various logos, colors) | 1-2 hours | |
| **TOTAL** | **14-20 hours** | |

**Recommended Phasing:**
1. **Phase 1 (MS8-A):** Logo storage + abstraction layer (6-8 hours)
2. **Phase 2 (MS8-B):** Email templates (4-6 hours)
3. **Phase 3 (MS8-C):** PDF branding (4-6 hours)

---

## 6. Technical Risks & Mitigations

### Risk 1: Logo Format Compatibility

**Risk:** SVG logos may not work in all contexts (PDF, email clients)

**Mitigation:**
- Store original SVG for web UI
- Generate PNG variants at upload time (`logo-email.png`, `logo-pdf.png`)
- Use image processing library: `github.com/disintegration/imaging` (pure Go)
- Fallback: If SVG → PNG conversion fails, reject upload and ask for PNG

---

### Risk 2: Email Client Rendering

**Risk:** Branded emails may render incorrectly in Outlook, Gmail, mobile clients

**Mitigation:**
- Use inline CSS only (no `<style>` tag in `<head>`)
- Use table-based layouts (not flexbox/grid)
- Test with Litmus or Email on Acid (manual testing)
- Provide plain-text fallback for all emails
- Document tested email clients in requirements

---

### Risk 3: PDF Logo Quality

**Risk:** Logos may appear pixelated or low-quality in PDFs

**Mitigation:**
- Recommend 400x100px minimum logo dimensions (upload validation)
- Generate 300 DPI variant for PDF embedding
- For SVG uploads: Convert to high-resolution PNG (800x200) for PDF use
- Document logo guidelines in admin UI ("Recommended: 400x100px, PNG or SVG")

---

### Risk 4: Storage Scalability

**Risk:** Filesystem storage may not scale beyond single server

**Mitigation:**
- Storage abstraction layer allows future S3 migration
- Document migration path in this analysis
- Monitor disk usage (alert at 80% capacity)
- Plan S3 migration before 500+ tenants (estimated ~1GB logos)

---

### Risk 5: Template Maintenance

**Risk:** Changing email templates requires redeployment

**Mitigation:**
- Keep templates simple (minimize changes needed)
- Document template modification process
- Consider database-stored templates in MS9+ if per-tenant customization needed
- Use feature flags for template A/B testing (future)

---

## 7. Next Steps

### For MS8 Phase 3 (Design)

1. **Design database schema:**
   - `tenant_branding` table with logo metadata
   - File path, mime type, dimensions, upload timestamp

2. **Design API endpoints:**
   - `POST /api/admin/branding/logo` (upload)
   - `GET /api/branding/logo?tenant_id=...` (serve)
   - `DELETE /api/admin/branding/logo` (remove)
   - `GET /api/admin/branding` (get current branding)

3. **Design branding service:**
   - `BrandingService` with storage abstraction
   - Branding context middleware (similar to tenant context)
   - Branding cache (5-minute TTL, invalidate on update)

4. **Create detailed implementation tasks:**
   - Break down into 10-15 issues for MS8 Phase 4

### For MS8 Phase 4 (Implementation)

1. Implement logo storage (filesystem + abstraction)
2. Implement email template system
3. Implement PDF branding wrapper
4. Integration testing (all three systems)
5. Documentation (admin guides, deployment procedures)

---

## 8. References

### Existing Code Analyzed

- `D:/Native/internal/audit/pdf_export.go` - MS6 PDF generation (gofpdf)
- `D:/Native/internal/tenant/service.go` - MS7 tenant service pattern
- `D:/Native/go.mod` - Dependencies (gofpdf v1.16.2 confirmed)
- `D:/Native/.pm/decisions/006-multi-tenant-strategy.md` - Multi-tenant strategy

### Requirements Documents

- Issue #118: White-Label Branding Overview
- Issue #119: Branding Data Model & Configuration
- Issue #121: Branded Templates Requirements

### External Libraries Referenced

- **gofpdf:** https://github.com/jung-kurt/gofpdf (pure Go PDF generation)
- **html/template:** Go standard library (email template rendering)
- **imaging:** https://github.com/disintegration/imaging (future: image processing)

---

## Status History

- 2024-12-11: Analysis started
- 2024-12-11: Codebase investigation completed
- 2024-12-11: Options analyzed and decisions made
- 2024-12-11: Document completed ✅

---

**Next Issue:** #124 - MS8 SDLC2 Analysis 03 - Branding Context & Middleware Design
