# Issue #121: MS8 SDLC1 Requirements 04 - Branded Templates Requirements

**Milestone:** MS8 (Multi-Tenant Architecture - Phase 2: Branding & Customization)  
**Phase:** SDLC Phase 1 (Requirements)  
**Status:** 🔴 To Do  
**Created:** 2024-12-11  
**Owner:** ANSVK  
**Estimated Effort:** 2-3 hours

---

## Objective

Define requirements for branded email templates and PDF exports. Specify how tenant branding (logo, colors, clinic name) is applied to emails and PDF documents to maintain consistent brand identity across all communication channels.

---

## Context

**Background:**
- Issue #118 defined branding scope (email templates, PDF exports)
- Issue #119 defined data model (logo storage, colors, clinic name)
- Issue #120 defined UI theming (CSS variables, logo display)
- Need to extend branding to emails and PDFs (outside the web UI)

**Current State:**
- Email templates exist but are generic (no tenant branding)
- PDF exports exist (MS5 FHIR exports) but are generic
- All tenants receive identical email/PDF styling

**Goal:**
- Emails sent to Tenant A users contain Tenant A's branding
- PDFs generated for Tenant A contain Tenant A's logo and colors
- Branding isolation: Tenant B never receives Tenant A's branding

---

## Requirements

### ET-1: Branded Email Templates

**Requirement:** System shall support tenant-branded email templates:

**Email Types to Brand:**

1. **Password Reset Email:**
   - Subject: "Reset your password - {{ClinicName}}"
   - Header: Clinic logo + clinic name
   - Body: Branded colors (primary, background, text)
   - Footer: Clinic name and contact info
   - CTA button: Primary color

2. **Welcome Email (New User):**
   - Subject: "Welcome to {{ClinicName}}"
   - Header: Clinic logo + welcome message
   - Body: Onboarding instructions with branding
   - Footer: Clinic contact info

3. **Notification Emails:**
   - Appointment reminders (future)
   - Lab results available (future)
   - System notifications
   - All use clinic branding

**Email Template Structure:**
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{{.Subject}}</title>
    <style>
        /* Inline CSS for email client compatibility */
        body { 
            font-family: Arial, sans-serif; 
            color: {{.BrandingColorText}};
            background-color: #f5f5f5;
        }
        .email-container {
            max-width: 600px;
            margin: 0 auto;
            background-color: {{.BrandingColorBackground}};
        }
        .email-header {
            background-color: {{.BrandingColorPrimary}};
            color: {{.BrandingColorBackground}};
            padding: 20px;
            text-align: center;
        }
        .email-logo {
            max-width: 200px;
            max-height: 80px;
            margin-bottom: 10px;
        }
        .email-body {
            padding: 30px 20px;
        }
        .cta-button {
            background-color: {{.BrandingColorPrimary}};
            color: {{.BrandingColorBackground}};
            padding: 12px 30px;
            text-decoration: none;
            border-radius: 4px;
            display: inline-block;
            margin: 20px 0;
        }
        .email-footer {
            background-color: #f0f0f0;
            padding: 20px;
            text-align: center;
            font-size: 12px;
            color: #666;
        }
    </style>
</head>
<body>
    <div class="email-container">
        <div class="email-header">
            <img src="{{.BrandingLogoURL}}" alt="{{.BrandingClinicName}}" class="email-logo">
            <h1>{{.BrandingClinicName}}</h1>
        </div>
        <div class="email-body">
            {{.EmailContent}}
        </div>
        <div class="email-footer">
            <p>&copy; 2024 {{.BrandingClinicName}}. All rights reserved.</p>
            {{if .BrandingClinicTagline}}
            <p>{{.BrandingClinicTagline}}</p>
            {{end}}
        </div>
    </div>
</body>
</html>
```

---

### ET-2: Email Client Compatibility

**Requirement:** Branded emails shall render correctly across major email clients:

**Supported Email Clients:**
- **Webmail:** Gmail, Outlook.com, Yahoo Mail
- **Desktop:** Outlook (Windows), Apple Mail, Thunderbird
- **Mobile:** iOS Mail, Gmail App, Outlook App

**Compatibility Requirements:**
1. **Inline CSS:** All styles must be inline (no `<style>` tag in `<head>`)
   - Many email clients strip `<style>` tags
   - Use inline `style` attributes on every element

2. **Table-Based Layouts:** Use `<table>` for layout (not flexbox/grid)
   - Modern CSS layout features not supported in email
   - Tables provide maximum compatibility

3. **Logo Embedding:**
   - **Option A:** CID (Content-ID) attachment (logo embedded in email)
   - **Option B:** Public URL (logo served from web server)
   - **Decision:** Use Option B (public URL) for simplicity

4. **Text Fallback:**
   - Provide plain-text version of every email
   - If HTML doesn't render, text version displays

**Example Plain-Text Version:**
```
{{.BrandingClinicName}}
------------------------

{{.EmailContent}}

---
(c) 2024 {{.BrandingClinicName}}. All rights reserved.
{{.BrandingClinicTagline}}
```

---

### ET-3: Email Branding Context

**Requirement:** Email templates shall have access to tenant branding:

**Template Data Structure:**
```go
type EmailTemplateData struct {
    // Branding
    BrandingLogoURL       string  // Public URL to logo
    BrandingClinicName    string
    BrandingClinicTagline string
    BrandingColorPrimary  string  // Hex color
    BrandingColorText     string
    BrandingColorBackground string
    
    // Email Content
    Subject      string
    EmailContent string  // HTML content
    CTAText      string  // "Reset Password", "Get Started"
    CTALink      string  // https://emr.example.com/reset?token=...
    
    // Recipient
    RecipientName  string
    RecipientEmail string
}
```

**Branding Loading:**
```go
// Pseudo-code
func SendBrandedEmail(ctx context.Context, tenantID uuid.UUID, emailType string, recipient string) error {
    // Load branding for tenant
    branding := GetBranding(ctx, tenantID)
    
    // Prepare template data
    data := EmailTemplateData{
        BrandingLogoURL:       branding.GetPublicLogoURL(),
        BrandingClinicName:    branding.ClinicName,
        BrandingClinicTagline: branding.ClinicTagline,
        BrandingColorPrimary:  branding.ColorPrimary,
        // ... other fields
    }
    
    // Render template
    htmlBody := RenderTemplate("email-password-reset.html", data)
    textBody := RenderTemplate("email-password-reset.txt", data)
    
    // Send email
    return emailService.Send(recipient, data.Subject, htmlBody, textBody)
}
```

---

### ET-4: Branded PDF Exports

**Requirement:** System shall generate tenant-branded PDFs:

**PDF Types to Brand:**

1. **Patient Reports:**
   - Clinical summaries
   - Visit history reports
   - Lab results (future)

2. **FHIR Documents (Existing from MS5):**
   - Patient FHIR resource exports
   - Encounter FHIR resource exports
   - Observation FHIR resource exports

3. **Administrative Documents:**
   - User lists (future)
   - Audit reports (future)

**PDF Branding Elements:**

**Header:**
```
+--------------------------------------------------+
|  [Clinic Logo]           Clinic Name             |
|                                                  |
+--------------------------------------------------+
```

**Footer:**
```
+--------------------------------------------------+
|  © 2024 Clinic Name. Page 1 of 3                |
|  Clinic Tagline                                  |
+--------------------------------------------------+
```

**Body:**
- Use primary color for headings
- Use text color for body content
- Use accent color for links (if any)
- Maintain professional appearance

---

### ET-5: PDF Generation Approach

**Requirement:** Define how PDFs are generated with branding:

**PDF Library Options:**

**Option A: wkhtmltopdf (HTML to PDF)**
- **Pros:** Render HTML templates with CSS, full styling control
- **Cons:** External binary dependency, rendering performance
- **Current:** Not used in project

**Option B: Go PDF libraries (jung-kurt/gofpdf, go-pdf/fpdf)**
- **Pros:** Pure Go, no external dependencies, fast
- **Cons:** Manual positioning, limited styling
- **Current:** Used in MS5 FHIR exports

**Option C: Chromium Headless (HTML to PDF)**
- **Pros:** Perfect HTML/CSS rendering, modern web standards
- **Cons:** Heavy dependency, memory usage
- **Current:** Not used in project

**Decision:** Enhance **Option B (Go PDF libraries)** with branding support for MS8.

**Branding Implementation:**
```go
// Pseudo-code
func GenerateBrandedPDF(ctx context.Context, tenantID uuid.UUID, content string) ([]byte, error) {
    // Load branding
    branding := GetBranding(ctx, tenantID)
    
    // Create PDF
    pdf := gofpdf.New("P", "mm", "A4", "")
    pdf.AddPage()
    
    // Add header
    if branding.LogoPath != "" {
        pdf.Image(branding.LogoPath, 10, 10, 50, 0, false, "", 0, "")
    }
    pdf.SetXY(70, 10)
    pdf.SetFont("Arial", "B", 16)
    pdf.SetTextColor(HexToRGB(branding.ColorPrimary))
    pdf.Cell(0, 10, branding.ClinicName)
    
    // Add content
    pdf.SetXY(10, 30)
    pdf.SetFont("Arial", "", 12)
    pdf.SetTextColor(HexToRGB(branding.ColorText))
    pdf.MultiCell(0, 5, content, "", "", false)
    
    // Add footer
    pdf.SetY(-20)
    pdf.SetFont("Arial", "I", 10)
    pdf.SetTextColor(100, 100, 100)
    pdf.Cell(0, 10, fmt.Sprintf("© 2024 %s. Page %d", branding.ClinicName, pdf.PageNo()))
    
    return pdf.Output(dest)
}
```

---

### ET-6: Logo Format for Email/PDF

**Requirement:** Define logo format requirements for email and PDF:

**Email Logo:**
- **Formats:** PNG, JPG (SVG not supported in many email clients)
- **Size:** Maximum 200px wide, 80px tall
- **File size:** < 100KB (avoid large email attachments)
- **Hosting:** Public URL (e.g., `https://emr.example.com/api/branding/logo?tenant_id=...`)
- **Alt text:** Clinic name (for accessibility)

**PDF Logo:**
- **Formats:** PNG, JPG (SVG convertible to PNG for embedding)
- **Resolution:** 300 DPI for print quality
- **Size:** Scales to fit header (typically 50mm x 20mm)
- **Embedding:** Logo embedded in PDF (not external reference)

**Logo Conversion:**
- If tenant uploads SVG → convert to PNG for email
- Keep original SVG for web UI
- Generate PNG at different resolutions (web, email, PDF)

---

### ET-7: Email/PDF Branding Isolation

**Requirement:** Branding isolation must extend to emails and PDFs:

**Isolation Requirements:**
1. **Email sent to Tenant A user:**
   - Contains Tenant A's logo and colors
   - Never contains Tenant B's branding
   - Subject line uses Tenant A's clinic name

2. **PDF generated for Tenant A:**
   - Header contains Tenant A's logo
   - Footer contains Tenant A's clinic name
   - Never contains Tenant B's branding

3. **Testing:**
   - Generate email/PDF for Tenant A
   - Generate email/PDF for Tenant B
   - Verify no cross-tenant branding bleed
   - Automated tests for email/PDF generation

---

### ET-8: Email Template Management

**Requirement:** Define how email templates are stored and managed:

**Template Storage:**

**Option A: Filesystem Templates (Recommended)**
- **Location:** `internal/email/templates/`
- **Files:**
  - `password-reset.html` (HTML version)
  - `password-reset.txt` (plain-text version)
  - `welcome.html`
  - `welcome.txt`
  - `base.html` (shared layout)
- **Pros:** Version controlled, easy to edit, compile-time validation
- **Cons:** Requires redeployment to change templates

**Option B: Database Templates**
- **Location:** `email_templates` table
- **Pros:** Editable without deployment, per-tenant customization (future)
- **Cons:** More complexity, potential SQL injection risks

**Decision:** Use **Option A (Filesystem)** for MS8. Consider Option B for future (tenant-specific templates).

**Template Rendering:**
- Use Go `html/template` package
- Escape all user input (clinic name, recipient name)
- Inject branding variables at render time

---

### ET-9: Email Sending Infrastructure

**Requirement:** Define email sending requirements:

**SMTP Configuration:**
- Use existing email infrastructure (from MS2 password reset)
- Configuration via environment variables:
  - `SMTP_HOST` (e.g., smtp.gmail.com)
  - `SMTP_PORT` (e.g., 587)
  - `SMTP_USERNAME`
  - `SMTP_PASSWORD`
  - `SMTP_FROM_NAME` (use clinic name: `{{ClinicName}}`)
  - `SMTP_FROM_EMAIL` (e.g., noreply@emr.example.com)

**From Address:**
- **Option A:** Dynamic per tenant: `noreply@tenant1.emr.com`
- **Option B:** Static with display name: `"Clinic Name" <noreply@emr.example.com>`
- **Decision:** Use **Option B** (simpler, no subdomain setup required)

**Email Delivery:**
- Emails sent asynchronously (background job)
- Retry on failure (exponential backoff)
- Track delivery status (future: email_delivery_log table)

---

### ET-10: PDF Download Endpoints

**Requirement:** Define endpoints for PDF downloads:

**API Endpoints:**

1. **Patient Report PDF:**
   ```
   GET /api/patients/{id}/report.pdf
   ```
   - Generates branded PDF report for patient
   - Includes patient demographics, visit history, clinical summary
   - Branding: Tenant's logo, colors, clinic name

2. **FHIR Export PDF (Existing from MS5):**
   ```
   GET /api/patients/{id}/fhir.pdf
   GET /api/visits/{id}/fhir.pdf
   ```
   - Enhance existing FHIR PDF exports with branding
   - Add header with clinic logo
   - Add footer with clinic name

3. **Custom Report PDF (Future):**
   ```
   POST /api/reports/generate
   Content-Type: application/json
   {
       "report_type": "patient_list",
       "filters": {...}
   }
   ```
   - Generate custom reports with branding

**Response:**
- Content-Type: `application/pdf`
- Content-Disposition: `attachment; filename="patient-report.pdf"`
- Branding applied based on tenant context

---

## Success Criteria

This issue is complete when:

- [ ] Branded email template requirements defined
- [ ] Email client compatibility requirements specified
- [ ] Email branding context documented
- [ ] Branded PDF requirements defined
- [ ] PDF generation approach decided
- [ ] Logo format requirements for email/PDF specified
- [ ] Email/PDF branding isolation requirements documented
- [ ] Email template management approach defined
- [ ] Email sending infrastructure requirements specified
- [ ] PDF download endpoints defined
- [ ] Requirements reviewed and approved

---

## Dependencies

**Prerequisites:**
- Issue #118 (Branding Overview) complete ✅
- Issue #119 (Branding Data Model) in progress
- Issue #120 (Dynamic Theming) in progress

**Inputs:**
- MS2 email infrastructure (password reset emails)
- MS5 FHIR PDF exports (existing PDF generation)
- Go `html/template` package (email template rendering)
- Go PDF library (gofpdf or similar)

**Outputs:**
- Email template specifications for Phase 3 (Design)
- PDF branding specifications for Phase 3 (Design)
- Input for Phase 4 (Implementation)

---

## Open Questions

1. **Logo conversion:** Should we auto-convert SVG to PNG for email?
   - **Answer:** TBD in Phase 2 (Analysis)

2. **Email tracking:** Should we track email opens/clicks?
   - **Answer:** Out of scope for MS8. Future enhancement.

3. **PDF templates:** Should we use HTML-to-PDF or native PDF library?
   - **Answer:** Native PDF library (gofpdf) for MS8. HTML-to-PDF deferred.

4. **Email unsubscribe:** Should notification emails have unsubscribe links?
   - **Answer:** Out of scope for MS8 (no notification emails yet).

5. **PDF digital signatures:** Should PDFs be digitally signed?
   - **Answer:** Out of scope for MS8. Future enhancement.

---

## Notes

**2024-12-11:** Issue created. Branded templates requirements pending.

**Key Design Considerations:**
- Email client compatibility: Inline CSS, table layouts, public logo URLs
- PDF branding: Enhance existing gofpdf integration, add header/footer
- Branding isolation: Same pattern as UI (tenant context propagation)
- Template management: Filesystem for MS8, database in future
- Performance: Logo conversion cached, templates pre-compiled

---

## Status History

- 2024-12-11: Issue created (🔴 To Do)
