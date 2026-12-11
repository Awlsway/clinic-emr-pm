# Issue #128: MS8 SDLC3 Design 04 - Branded Template System Design

**Milestone:** MS8 (Multi-Tenant Architecture - Phase 2: Branding & Customization)  
**Phase:** SDLC Phase 3 (Design)  
**Status:** ✅ Complete  
**Created:** 2024-12-11  
**Owner:** ANSVK  
**Estimated Effort:** 3-4 hours

---

## Objective

Design the branded email template and PDF export system. Define template structure, branding injection, and integration with existing email/PDF infrastructure.

---

## Context

**From Phase 2 (Analysis):**
- **Email:** Go html/template (4-6h effort)
- **PDF:** Enhance existing gofpdf from MS6 (4-6h effort)
- **Total effort:** 8-12 hours

**From Phase 3 (Design):**
- **Branding available:** Via context middleware (Issue #126)
- **Logo URL:** Public endpoint (Issue #127)

---

## Email Template System

### Directory Structure

```
internal/email/
├── email.go              # Email service
├── templates/
│   ├── base.html         # Base email layout
│   ├── base.txt          # Plain-text base
│   ├── password-reset.html
│   ├── password-reset.txt
│   ├── welcome.html
│   └── welcome.txt
└── service_test.go
```

### Base Template

```html
<!-- File: internal/email/templates/base.html -->
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        /* Inline CSS for email client compatibility */
        body { 
            font-family: Arial, sans-serif; 
            margin: 0;
            padding: 0;
            background-color: #f5f5f5;
        }
        .email-container {
            max-width: 600px;
            margin: 20px auto;
            background-color: {{.BrandingColorBackground}};
            border: 1px solid #e0e0e0;
        }
        .email-header {
            background-color: {{.BrandingColorPrimary}};
            color: {{.BrandingColorBackground}};
            padding: 30px 20px;
            text-align: center;
        }
        .email-logo {
            max-width: 200px;
            max-height: 80px;
            margin-bottom: 10px;
        }
        .email-body {
            padding: 30px 20px;
            color: {{.BrandingColorText}};
            line-height: 1.6;
        }
        .cta-button {
            display: inline-block;
            background-color: {{.BrandingColorPrimary}};
            color: {{.BrandingColorBackground}};
            padding: 12px 30px;
            text-decoration: none;
            border-radius: 4px;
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
            {{if .BrandingLogoURL}}
            <img src="{{.BrandingLogoURL}}" alt="{{.BrandingClinicName}}" class="email-logo">
            {{end}}
            <h1 style="margin: 0; font-size: 24px;">{{.BrandingClinicName}}</h1>
        </div>
        <div class="email-body">
            {{template "content" .}}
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

### Password Reset Template

```html
<!-- File: internal/email/templates/password-reset.html -->
{{define "content"}}
<h2>Reset Your Password</h2>
<p>Hi {{.RecipientName}},</p>
<p>We received a request to reset your password for your {{.BrandingClinicName}} account.</p>
<p>Click the button below to reset your password:</p>
<p style="text-align: center;">
    <a href="{{.ResetURL}}" class="cta-button">Reset Password</a>
</p>
<p>Or copy and paste this link into your browser:</p>
<p style="word-break: break-all; color: {{.BrandingColorAccent}};">{{.ResetURL}}</p>
<p>This link will expire in 1 hour.</p>
<p>If you didn't request a password reset, you can safely ignore this email.</p>
<p>Thanks,<br>The {{.BrandingClinicName}} Team</p>
{{end}}
```

### Plain-Text Version

```
{{- /* File: internal/email/templates/password-reset.txt */ -}}
{{.BrandingClinicName}}
------------------------

Reset Your Password

Hi {{.RecipientName}},

We received a request to reset your password for your {{.BrandingClinicName}} account.

Click this link to reset your password:
{{.ResetURL}}

This link will expire in 1 hour.

If you didn't request a password reset, you can safely ignore this email.

Thanks,
The {{.BrandingClinicName}} Team

---
© 2024 {{.BrandingClinicName}}. All rights reserved.
{{if .BrandingClinicTagline}}{{.BrandingClinicTagline}}{{end}}
```

### Email Service

```go
// File: internal/email/email.go
package email

import (
    "bytes"
    "context"
    "html/template"
    "net/smtp"
    
    "clinic.local/emr/internal/branding"
)

type Service struct {
    templates *template.Template
    smtpHost  string
    smtpPort  string
    smtpUser  string
    smtpPass  string
    fromEmail string
}

func NewService(templatesDir string, smtpHost, smtpPort, smtpUser, smtpPass, fromEmail string) (*Service, error) {
    templates, err := template.ParseGlob(templatesDir + "/*.html")
    if err != nil {
        return nil, err
    }
    
    return &Service{
        templates: templates,
        smtpHost:  smtpHost,
        smtpPort:  smtpPort,
        smtpUser:  smtpUser,
        smtpPass:  smtpPass,
        fromEmail: fromEmail,
    }, nil
}

func (s *Service) SendPasswordReset(ctx context.Context, branding *branding.Branding, to, name, resetURL string) error {
    data := struct {
        BrandingLogoURL       string
        BrandingClinicName    string
        BrandingClinicTagline string
        BrandingColorPrimary  string
        BrandingColorBackground string
        BrandingColorText     string
        BrandingColorAccent   string
        RecipientName         string
        ResetURL              string
    }{
        BrandingLogoURL:       branding.LogoURL,
        BrandingClinicName:    branding.ClinicName,
        BrandingClinicTagline: branding.ClinicTagline,
        BrandingColorPrimary:  branding.ColorPrimary,
        BrandingColorBackground: branding.ColorBackground,
        BrandingColorText:     branding.ColorText,
        BrandingColorAccent:   branding.ColorAccent,
        RecipientName:         name,
        ResetURL:              resetURL,
    }
    
    // Render HTML
    var htmlBuf bytes.Buffer
    if err := s.templates.ExecuteTemplate(&htmlBuf, "password-reset.html", data); err != nil {
        return err
    }
    
    // Render plain text (TODO: load text templates)
    textBody := s.renderPlainText(data)
    
    // Send email
    subject := fmt.Sprintf("Reset your password - %s", branding.ClinicName)
    fromName := branding.ClinicName
    
    return s.send(to, subject, fromName, htmlBuf.String(), textBody)
}

func (s *Service) send(to, subject, fromName, htmlBody, textBody string) error {
    // Construct MIME multipart email (HTML + plain text)
    // Send via SMTP
    // Implementation details...
}
```

---

## PDF Branding Integration

### Existing PDF Infrastructure (MS6)

From Phase 2 analysis, `internal/audit/pdf_export.go` uses `gofpdf`:

```go
// MS6 existing code
import "github.com/jung-kurt/gofpdf"

func GenerateAuditReportPDF(entries []AuditLog) ([]byte, error) {
    pdf := gofpdf.New("P", "mm", "A4", "")
    pdf.AddPage()
    // ... generate PDF
}
```

### Branded PDF Generator Wrapper

```go
// File: internal/branding/pdf.go
package branding

import (
    "fmt"
    "github.com/jung-kurt/gofpdf"
)

type BrandedPDFGenerator struct {
    branding *Branding
}

func NewBrandedPDFGenerator(branding *Branding) *BrandedPDFGenerator {
    return &BrandedPDFGenerator{branding: branding}
}

func (g *BrandedPDFGenerator) NewPDF() *gofpdf.Fpdf {
    pdf := gofpdf.New("P", "mm", "A4", "")
    pdf.SetHeaderFunc(func() { g.addHeader(pdf) })
    pdf.SetFooterFunc(func() { g.addFooter(pdf) })
    return pdf
}

func (g *BrandedPDFGenerator) addHeader(pdf *gofpdf.Fpdf) {
    // Add logo (if exists)
    if g.branding.LogoStoragePath != "" {
        // Convert logo path to absolute filesystem path
        pdf.Image(g.branding.LogoStoragePath, 10, 10, 50, 0, false, "", 0, "")
    }
    
    // Add clinic name
    pdf.SetXY(70, 15)
    pdf.SetFont("Arial", "B", 16)
    r, g2, b := hexToRGB(g.branding.ColorPrimary)
    pdf.SetTextColor(r, g2, b)
    pdf.Cell(0, 10, g.branding.ClinicName)
    
    // Line below header
    pdf.Ln(10)
    pdf.SetDrawColor(200, 200, 200)
    pdf.Line(10, pdf.GetY(), 200, pdf.GetY())
    pdf.Ln(5)
}

func (g *BrandedPDFGenerator) addFooter(pdf *gofpdf.Fpdf) {
    pdf.SetY(-20)
    pdf.SetFont("Arial", "I", 10)
    pdf.SetTextColor(100, 100, 100)
    
    // Page number
    pdf.CellFormat(0, 10, 
        fmt.Sprintf("© 2024 %s | Page %d", g.branding.ClinicName, pdf.PageNo()),
        "", 0, "C", false, 0, "")
}

func hexToRGB(hex string) (int, int, int) {
    // Convert #RRGGBB to R, G, B integers
    // Implementation...
}
```

### Usage in Existing Code

```go
// Update MS6 audit PDF export
func GenerateAuditReportPDF(ctx context.Context, entries []AuditLog) ([]byte, error) {
    // Get branding from context
    branding := branding.GetBrandingFromContext(ctx)
    
    // Create branded PDF generator
    generator := branding.NewBrandedPDFGenerator(branding)
    pdf := generator.NewPDF()
    
    // Add content (existing logic)
    pdf.AddPage()
    pdf.SetFont("Arial", "", 12)
    pdf.Cell(0, 10, "Audit Log Report")
    // ... rest of existing code
    
    return pdf.Output(dest)
}
```

---

## Success Criteria

This issue is complete when:

- [x] Email template structure defined (base + content templates)
- [x] Email template directory layout specified
- [x] HTML + plain-text templates designed
- [x] Email service interface defined
- [x] SMTP integration approach specified
- [x] Branded PDF generator wrapper designed
- [x] PDF header/footer branding specified
- [x] Integration with existing MS6 PDF code documented
- [x] Design reviewed and approved

---

## Dependencies

**Prerequisites:**
- Phase 2 (Analysis) complete ✅
- Issue #126 (Theming Architecture) complete ✅
- Issue #127 (Logo Storage) complete ✅

**Inputs:**
- Issue #121 (Branded Templates Requirements)
- Issue #123 (Template Systems Analysis)
- MS6 existing PDF export code

**Outputs:**
- Template system architecture for Phase 4 (Implementation)
- Email/PDF integration approach
- Input for Phase 4 (Implementation)

---

## Notes

**2024-12-11:** Issue created. Branded template system design complete.

**Key Design Decisions:**
1. **Go html/template:** Built-in, XSS-safe, consistent with web UI
2. **HTML + text versions:** Email client compatibility (all clients supported)
3. **Inline CSS:** Email client compatibility (not all support `<style>` tags)
4. **PDF wrapper pattern:** Minimal changes to existing MS6 code
5. **Branding from context:** Consistent with MS7/MS8 patterns

---

## Status History

- 2024-12-11: Issue created and completed (✅ Complete)
