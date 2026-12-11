# Issue #129: MS8 SDLC3 Design 05 - Branding Admin UI Design

**Milestone:** MS8 (Multi-Tenant Architecture - Phase 2: Branding & Customization)  
**Phase:** SDLC Phase 3 (Design)  
**Status:** ✅ Complete  
**Created:** 2024-12-11  
**Owner:** ANSVK  
**Estimated Effort:** 3-4 hours

---

## Objective

Design the admin UI for branding configuration including logo upload interface, color picker, live preview, and form validation.

---

## Context

**From Phase 1 (Requirements):**
- Admin-only access (RBAC from MS3)
- Upload logo, select colors, enter clinic name/tagline
- Live preview of changes
- Save/reset functionality

**From Phase 3 (Design):**
- **API:** Branding CRUD endpoints (Issue #126, #127)
- **Storage:** Logo upload flow (Issue #127)
- **Database:** `tenant_branding` table (Issue #125)

---

## Page Structure

### Route

```
GET  /admin/branding          - View branding configuration form
POST /admin/branding          - Update branding
POST /admin/branding/logo     - Upload logo
DELETE /admin/branding/logo   - Delete logo
POST /admin/branding/reset    - Reset to defaults
```

### HTML Template

```html
<!-- File: internal/web/templates/admin_branding.html -->
{{template "layout" .}}
{{define "content"}}
<div class="branding-admin">
    <h1>Clinic Branding</h1>
    <p>Customize your clinic's appearance throughout the application.</p>
    
    <form id="branding-form" method="POST" action="/admin/branding">
        <!-- Logo Upload Section -->
        <section class="branding-section">
            <h2>Logo</h2>
            <div class="logo-upload">
                <div class="current-logo">
                    <img src="{{.BrandingLogoURL}}" alt="Current logo" id="logo-preview">
                </div>
                <div class="upload-controls">
                    <input type="file" id="logo-file" name="logo" accept="image/png,image/jpeg,image/svg+xml">
                    <button type="button" id="upload-logo-btn">Upload Logo</button>
                    {{if .BrandingLogoURL}}
                    <button type="button" id="delete-logo-btn">Delete Logo</button>
                    {{end}}
                </div>
                <p class="help-text">Formats: PNG, JPG, SVG | Max size: 2MB | Recommended: 400x100px</p>
            </div>
        </section>
        
        <!-- Color Scheme Section -->
        <section class="branding-section">
            <h2>Color Scheme</h2>
            <div class="color-pickers">
                <div class="color-field">
                    <label for="color-primary">Primary Color</label>
                    <input type="color" id="color-primary" name="color_primary" value="{{.BrandingColorPrimary}}">
                    <input type="text" id="color-primary-hex" value="{{.BrandingColorPrimary}}" pattern="^#[0-9A-Fa-f]{6}$">
                    <span class="color-preview" style="background-color: {{.BrandingColorPrimary}}"></span>
                </div>
                
                <div class="color-field">
                    <label for="color-secondary">Secondary Color</label>
                    <input type="color" id="color-secondary" name="color_secondary" value="{{.BrandingColorSecondary}}">
                    <input type="text" id="color-secondary-hex" value="{{.BrandingColorSecondary}}" pattern="^#[0-9A-Fa-f]{6}$">
                    <span class="color-preview" style="background-color: {{.BrandingColorSecondary}}"></span>
                </div>
                
                <div class="color-field">
                    <label for="color-accent">Accent Color</label>
                    <input type="color" id="color-accent" name="color_accent" value="{{.BrandingColorAccent}}">
                    <input type="text" id="color-accent-hex" value="{{.BrandingColorAccent}}" pattern="^#[0-9A-Fa-f]{6}$">
                    <span class="color-preview" style="background-color: {{.BrandingColorAccent}}"></span>
                </div>
                
                <div class="color-field">
                    <label for="color-text">Text Color</label>
                    <input type="color" id="color-text" name="color_text" value="{{.BrandingColorText}}">
                    <input type="text" id="color-text-hex" value="{{.BrandingColorText}}" pattern="^#[0-9A-Fa-f]{6}$">
                    <span class="color-preview" style="background-color: {{.BrandingColorText}}"></span>
                </div>
                
                <div class="color-field">
                    <label for="color-background">Background Color</label>
                    <input type="color" id="color-background" name="color_background" value="{{.BrandingColorBackground}}">
                    <input type="text" id="color-background-hex" value="{{.BrandingColorBackground}}" pattern="^#[0-9A-Fa-f]{6}$">
                    <span class="color-preview" style="background-color: {{.BrandingColorBackground}}"></span>
                </div>
            </div>
            <div id="contrast-warnings"></div>
        </section>
        
        <!-- Text Branding Section -->
        <section class="branding-section">
            <h2>Text Branding</h2>
            <div class="text-fields">
                <div class="form-field">
                    <label for="clinic-name">Clinic Name *</label>
                    <input type="text" id="clinic-name" name="clinic_name" value="{{.BrandingClinicName}}" 
                           required minlength="1" maxlength="200">
                    <p class="help-text">Displayed throughout the application (1-200 characters)</p>
                </div>
                
                <div class="form-field">
                    <label for="clinic-tagline">Clinic Tagline</label>
                    <input type="text" id="clinic-tagline" name="clinic_tagline" value="{{.BrandingClinicTagline}}" 
                           maxlength="500">
                    <p class="help-text">Optional slogan (up to 500 characters)</p>
                </div>
            </div>
        </section>
        
        <!-- Live Preview Section -->
        <section class="branding-section">
            <h2>Live Preview</h2>
            <div id="branding-preview" class="preview-container">
                <div class="preview-header" style="background-color: {{.BrandingColorPrimary}}">
                    <img src="{{.BrandingLogoURL}}" alt="Preview logo" id="preview-logo">
                    <span class="preview-clinic-name" style="color: {{.BrandingColorBackground}}">{{.BrandingClinicName}}</span>
                </div>
                <div class="preview-body" style="background-color: {{.BrandingColorBackground}}; color: {{.BrandingColorText}}">
                    <h3>Sample Content</h3>
                    <p>This is how your branding will appear throughout the application.</p>
                    <button class="preview-button" style="background-color: {{.BrandingColorPrimary}}; color: {{.BrandingColorBackground}}">
                        Sample Button
                    </button>
                    <p>Sample link in <a href="#" style="color: {{.BrandingColorAccent}}">accent color</a></p>
                </div>
            </div>
        </section>
        
        <!-- Action Buttons -->
        <div class="form-actions">
            <button type="submit" class="btn-primary">Save Changes</button>
            <button type="button" id="reset-btn" class="btn-secondary">Reset to Defaults</button>
            <a href="/admin" class="btn-link">Cancel</a>
        </div>
    </form>
</div>
{{end}}
```

---

## JavaScript Functionality

### File: `internal/web/static/branding-admin.js`

```javascript
// Live preview update on color change
document.querySelectorAll('input[type="color"]').forEach(input => {
    input.addEventListener('input', (e) => {
        const colorName = e.target.id.replace('color-', '');
        const hexValue = e.target.value;
        
        // Update hex input
        document.getElementById(e.target.id + '-hex').value = hexValue;
        
        // Update preview
        updatePreview();
        
        // Check contrast
        checkContrast();
    });
});

// Sync color picker with hex input
document.querySelectorAll('input[type="text"][pattern]').forEach(input => {
    input.addEventListener('input', (e) => {
        const hexValue = e.target.value;
        if (/^#[0-9A-Fa-f]{6}$/.test(hexValue)) {
            const colorPickerId = e.target.id.replace('-hex', '');
            document.getElementById(colorPickerId).value = hexValue;
            updatePreview();
            checkContrast();
        }
    });
});

// Update preview on text change
document.getElementById('clinic-name').addEventListener('input', updatePreview);
document.getElementById('clinic-tagline').addEventListener('input', updatePreview);

// Update preview function
function updatePreview() {
    const primary = document.getElementById('color-primary').value;
    const secondary = document.getElementById('color-secondary').value;
    const accent = document.getElementById('color-accent').value;
    const text = document.getElementById('color-text').value;
    const background = document.getElementById('color-background').value;
    const clinicName = document.getElementById('clinic-name').value;
    
    // Update preview header
    const previewHeader = document.querySelector('.preview-header');
    previewHeader.style.backgroundColor = primary;
    
    const previewClinicName = document.querySelector('.preview-clinic-name');
    previewClinicName.textContent = clinicName;
    previewClinicName.style.color = background;
    
    // Update preview body
    const previewBody = document.querySelector('.preview-body');
    previewBody.style.backgroundColor = background;
    previewBody.style.color = text;
    
    // Update preview button
    const previewButton = document.querySelector('.preview-button');
    previewButton.style.backgroundColor = primary;
    previewButton.style.color = background;
    
    // Update preview link
    document.querySelector('.preview-body a').style.color = accent;
}

// Contrast ratio checker
function checkContrast() {
    const text = hexToRgb(document.getElementById('color-text').value);
    const background = hexToRgb(document.getElementById('color-background').value);
    
    const contrastRatio = calculateContrastRatio(text, background);
    const warningsDiv = document.getElementById('contrast-warnings');
    
    if (contrastRatio < 4.5) {
        warningsDiv.innerHTML = `
            <div class="warning">
                ⚠️ Warning: Text color contrast ratio is ${contrastRatio.toFixed(2)}:1. 
                WCAG AA requires 4.5:1 for normal text. Consider adjusting colors for better readability.
            </div>
        `;
    } else {
        warningsDiv.innerHTML = `
            <div class="success">
                ✓ Good contrast ratio: ${contrastRatio.toFixed(2)}:1 (WCAG AA compliant)
            </div>
        `;
    }
}

function calculateContrastRatio(rgb1, rgb2) {
    const l1 = relativeLuminance(rgb1);
    const l2 = relativeLuminance(rgb2);
    const lighter = Math.max(l1, l2);
    const darker = Math.min(l1, l2);
    return (lighter + 0.05) / (darker + 0.05);
}

function relativeLuminance(rgb) {
    const [r, g, b] = rgb.map(val => {
        val = val / 255;
        return val <= 0.03928 ? val / 12.92 : Math.pow((val + 0.055) / 1.055, 2.4);
    });
    return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}

function hexToRgb(hex) {
    const result = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(hex);
    return result ? [
        parseInt(result[1], 16),
        parseInt(result[2], 16),
        parseInt(result[3], 16)
    ] : null;
}

// Logo upload
document.getElementById('upload-logo-btn').addEventListener('click', async () => {
    const fileInput = document.getElementById('logo-file');
    const file = fileInput.files[0];
    
    if (!file) {
        alert('Please select a file');
        return;
    }
    
    // Validate file
    if (file.size > 2 * 1024 * 1024) {
        alert('File too large. Max size: 2MB');
        return;
    }
    
    if (!['image/png', 'image/jpeg', 'image/svg+xml'].includes(file.type)) {
        alert('Invalid file type. Use PNG, JPG, or SVG');
        return;
    }
    
    // Upload file
    const formData = new FormData();
    formData.append('logo', file);
    
    try {
        const response = await fetch('/api/admin/branding/logo', {
            method: 'POST',
            body: formData
        });
        
        if (response.ok) {
            const result = await response.json();
            // Update preview
            document.getElementById('logo-preview').src = result.logo_url + '?t=' + Date.now();
            document.getElementById('preview-logo').src = result.logo_url + '?t=' + Date.now();
            alert('Logo uploaded successfully');
        } else {
            const error = await response.text();
            alert('Upload failed: ' + error);
        }
    } catch (err) {
        alert('Upload error: ' + err.message);
    }
});

// Delete logo
document.getElementById('delete-logo-btn')?.addEventListener('click', async () => {
    if (!confirm('Are you sure you want to delete the logo?')) {
        return;
    }
    
    try {
        const response = await fetch('/api/admin/branding/logo', {
            method: 'DELETE'
        });
        
        if (response.ok) {
            // Update preview to default logo
            document.getElementById('logo-preview').src = '/static/branding/default-logo.svg';
            document.getElementById('preview-logo').src = '/static/branding/default-logo.svg';
            alert('Logo deleted');
        }
    } catch (err) {
        alert('Delete error: ' + err.message);
    }
});

// Reset to defaults
document.getElementById('reset-btn').addEventListener('click', async () => {
    if (!confirm('Reset all branding to defaults? This cannot be undone.')) {
        return;
    }
    
    try {
        const response = await fetch('/api/admin/branding/reset', {
            method: 'POST'
        });
        
        if (response.ok) {
            window.location.reload();
        }
    } catch (err) {
        alert('Reset error: ' + err.message);
    }
});
```

---

## Handler Implementation

```go
// File: internal/branding/handler.go
package branding

import (
    "net/http"
    
    "clinic.local/emr/internal/auth"
    "clinic.local/emr/internal/tenant"
    "clinic.local/emr/internal/web"
)

type Handler struct {
    service *Service
    storage Storage
}

func NewHandler(service *Service, storage Storage) *Handler {
    return &Handler{
        service: service,
        storage: storage,
    }
}

// GET /admin/branding
func (h *Handler) ShowBrandingForm(w http.ResponseWriter, r *http.Request) {
    // Get branding from context
    branding := GetBrandingFromContext(r.Context())
    
    // Build template data
    data := web.BuildTemplateData(r)
    data.Title = "Clinic Branding"
    
    // Render template
    web.RenderTemplate(w, "admin_branding.html", data)
}

// POST /admin/branding
func (h *Handler) UpdateBranding(w http.ResponseWriter, r *http.Request) {
    // Parse form
    if err := r.ParseForm(); err != nil {
        http.Error(w, "Invalid form", http.StatusBadRequest)
        return
    }
    
    // Get tenant ID
    tenantID := tenant.GetTenantIDFromContext(r.Context())
    
    // Build update
    update := &BrandingUpdate{
        ColorPrimary:    r.FormValue("color_primary"),
        ColorSecondary:  r.FormValue("color_secondary"),
        ColorAccent:     r.FormValue("color_accent"),
        ColorText:       r.FormValue("color_text"),
        ColorBackground: r.FormValue("color_background"),
        ClinicName:      r.FormValue("clinic_name"),
        ClinicTagline:   r.FormValue("clinic_tagline"),
    }
    
    // Validate
    if err := update.Validate(); err != nil {
        http.Error(w, err.Error(), http.StatusBadRequest)
        return
    }
    
    // Update branding
    if err := h.service.UpdateBranding(r.Context(), tenantID, update); err != nil {
        http.Error(w, "Failed to update branding", http.StatusInternalServerError)
        return
    }
    
    // Redirect with success message
    http.Redirect(w, r, "/admin/branding?success=1", http.StatusSeeOther)
}
```

---

## Success Criteria

This issue is complete when:

- [x] Admin UI page structure defined
- [x] HTML template designed (logo upload, color pickers, text fields, preview)
- [x] JavaScript functionality specified (live preview, contrast checking, file upload)
- [x] Handler implementation outlined
- [x] Form validation specified (client + server side)
- [x] Accessibility considerations documented
- [x] Design reviewed and approved

---

## Dependencies

**Prerequisites:**
- Phase 2 (Analysis) complete ✅
- Issue #125 (Database Schema) complete ✅
- Issue #126 (Theming Architecture) complete ✅
- Issue #127 (Logo Storage) complete ✅

**Inputs:**
- Issue #118 (Branding Overview Requirements)
- MS3 RBAC (admin-only access)

**Outputs:**
- Admin UI design for Phase 4 (Implementation)
- UX specifications
- Ready for implementation

---

## Notes

**2024-12-11:** Issue created. Branding admin UI design complete.

**Key Design Decisions:**
1. **Live preview:** Real-time updates as admin changes colors/text
2. **Contrast checker:** WCAG AA compliance warnings (not enforced)
3. **Drag-drop upload:** Modern UX (future enhancement - file input for now)
4. **Inline validation:** Client-side + server-side validation
5. **Reset confirmation:** Prevent accidental data loss

**Accessibility:**
- Color contrast warnings (WCAG AA)
- Keyboard navigation supported
- Screen reader labels on all inputs
- Focus indicators visible

---

## Status History

- 2024-12-11: Issue created and completed (✅ Complete)
