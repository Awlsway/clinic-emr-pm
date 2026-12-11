# Issue #120: MS8 SDLC1 Requirements 03 - Dynamic Theming Requirements

**Milestone:** MS8 (Multi-Tenant Architecture - Phase 2: Branding & Customization)  
**Phase:** SDLC Phase 1 (Requirements)  
**Status:** 🔴 To Do  
**Created:** 2024-12-11  
**Owner:** ANSVK  
**Estimated Effort:** 2-3 hours

---

## Objective

Define requirements for dynamic CSS theming system that applies tenant-specific colors and branding throughout the UI. Specify how themes are generated, loaded, cached, and applied at runtime based on tenant context.

---

## Context

**Background:**
- Issue #118 defined branding scope (colors, logo placement, clinic name in UI)
- Issue #119 defined data model (5 colors: primary, secondary, accent, text, background)
- Need to apply tenant colors dynamically without code deployment
- Must work across all pages, components, and UI elements

**Current State:**
- Application uses hardcoded CSS with fixed colors
- No dynamic theming capability
- All tenants see identical color scheme

**Goal:**
- Each tenant sees their custom color scheme
- Theme loads automatically based on tenant context
- No page refresh required when admin changes branding

---

## Requirements

### TR-1: CSS Custom Properties (CSS Variables)

**Requirement:** Use CSS custom properties for all themeable colors:

**Implementation Approach:**
```css
/* Root variables injected per tenant */
:root {
    --color-primary: #2563eb;
    --color-secondary: #64748b;
    --color-accent: #10b981;
    --color-text: #1e293b;
    --color-background: #ffffff;
    
    /* Derived variables for consistency */
    --color-primary-hover: #1d4ed8;    /* Darker primary */
    --color-primary-light: #60a5fa;    /* Lighter primary */
    --color-border: #e2e8f0;
    --color-shadow: rgba(0, 0, 0, 0.1);
}

/* Application CSS uses variables */
.button-primary {
    background-color: var(--color-primary);
    color: var(--color-background);
}

.button-primary:hover {
    background-color: var(--color-primary-hover);
}

.header {
    background-color: var(--color-primary);
    color: var(--color-background);
}

.text {
    color: var(--color-text);
}
```

**Rationale:**
- CSS variables are runtime-modifiable (no CSS recompilation)
- Browser support: All modern browsers (95%+ coverage)
- Performance: Native browser feature, very fast
- Maintainability: Centralized color management

---

### TR-2: Theme Generation

**Requirement:** System shall generate tenant-specific CSS based on branding configuration:

**Generation Methods:**

**Option A: Inline Style Tag (Recommended)**
```html
<head>
    <link rel="stylesheet" href="/static/app.css">
    <style id="tenant-theme">
        :root {
            --color-primary: #2563eb;
            --color-secondary: #64748b;
            --color-accent: #10b981;
            --color-text: #1e293b;
            --color-background: #ffffff;
        }
    </style>
</head>
```
- Inject `<style>` tag in layout template
- Variables populated from branding context
- No separate HTTP request (faster)

**Option B: Dynamic CSS Endpoint**
```html
<head>
    <link rel="stylesheet" href="/static/app.css">
    <link rel="stylesheet" href="/api/branding/theme.css">
</head>
```
- Separate endpoint serves tenant-specific CSS
- Cacheable per tenant
- Requires additional HTTP request

**Decision:** Use **Option A (Inline Style Tag)** for MS8. Consider Option B for future optimization.

---

### TR-3: Theme Loading Strategy

**Requirement:** Define when and how themes are loaded:

**Loading Points:**
1. **Initial Page Load:**
   - Layout template includes tenant theme in `<head>`
   - Theme loaded from branding context (middleware)
   - Applied before page render (no flash of unstyled content)

2. **Admin Branding Changes:**
   - Admin saves branding → cache invalidated
   - Next page load → new theme applied
   - **Optional:** Live update without page refresh (future enhancement)

3. **Session Changes:**
   - User switches between tenants (superadmin) → new theme
   - Logout/login to different tenant → new theme

**Performance Requirements:**
- Theme loading: < 10ms overhead
- No flash of unstyled content (FOUC)
- CSS variables applied before first paint

---

### TR-4: Theme Caching

**Requirement:** Theme CSS shall be cached to avoid regeneration on every request:

**Caching Strategy:**

**Server-Side Cache:**
- Cache key: `theme:{tenant_id}`
- Cache value: Generated CSS string
- TTL: 5 minutes (or until branding update)
- Cache invalidation: On branding update, delete cache entry

**Browser Cache:**
- Inline `<style>` tag: Browser caches page HTML
- External CSS (`/api/branding/theme.css`): Cache-Control header
- Cache busting: Version query param on branding update

**Implementation:**
```go
// Pseudo-code
func GetTenantThemeCSS(ctx context.Context, tenantID uuid.UUID) string {
    cacheKey := fmt.Sprintf("theme:%s", tenantID)
    
    // Check cache
    if cached, found := cache.Get(cacheKey); found {
        return cached.(string)
    }
    
    // Generate theme
    branding := GetBranding(ctx, tenantID)
    css := GenerateThemeCSS(branding)
    
    // Cache for 5 minutes
    cache.Set(cacheKey, css, 5*time.Minute)
    
    return css
}
```

---

### TR-5: Logo Display Requirements

**Requirement:** Tenant logo shall be displayed in key UI locations:

**Logo Locations:**
1. **Header (Navigation Bar):**
   - Position: Top-left corner
   - Size: Maximum 200px width, 60px height
   - Responsive: Scale down on mobile (maintain aspect ratio)
   - Link: Clicking logo navigates to dashboard

2. **Login Page:**
   - Position: Centered above login form
   - Size: Maximum 300px width, 100px height
   - Responsive: Scale down on mobile

3. **Footer:**
   - Position: Bottom-left (optional)
   - Size: Maximum 150px width, 50px height

**Logo Serving:**
```html
<!-- Logo in header -->
<img src="/api/branding/logo" alt="{{.BrandingClinicName}}" class="header-logo">

<!-- With tenant ID for superadmin -->
<img src="/api/branding/logo?tenant_id={{.TenantID}}" alt="Clinic Logo">
```

**Fallback:**
- If no custom logo → display default logo
- If logo fails to load → display clinic name text
- Never show broken image icon

---

### TR-6: Clinic Name Display

**Requirement:** Clinic name shall replace "Clinic EMR" throughout the UI:

**Display Locations:**
1. **Browser Tab Title:**
   ```html
   <title>{{.PageTitle}} · {{.BrandingClinicName}}</title>
   ```

2. **Header (Next to Logo):**
   ```html
   <span class="clinic-name">{{.BrandingClinicName}}</span>
   ```

3. **Login Page:**
   ```html
   <h1>Welcome to {{.BrandingClinicName}}</h1>
   ```

4. **Footer:**
   ```html
   <p>&copy; 2024 {{.BrandingClinicName}}. All rights reserved.</p>
   ```

5. **Navigation Breadcrumbs:**
   ```html
   <nav>
       <a href="/">{{.BrandingClinicName}}</a> / Patients / John Doe
   </nav>
   ```

**XSS Prevention:**
- Clinic name must be HTML-escaped in templates
- Use `{{.BrandingClinicName}}` (auto-escaped by Go templates)
- Never use `{{.BrandingClinicName | raw}}`

---

### TR-7: Responsive Theming

**Requirement:** Themes shall adapt to different screen sizes:

**Desktop (> 1024px):**
- Full logo display
- All branding elements visible
- Full color scheme applied

**Tablet (768px - 1024px):**
- Logo scaled appropriately
- Clinic name may wrap
- Colors maintain consistency

**Mobile (< 768px):**
- Logo scales to fit (max 150px width)
- Clinic name below logo or hidden
- Hamburger menu uses primary color

**Implementation:**
```css
/* Responsive logo sizing */
.header-logo {
    max-width: 200px;
    max-height: 60px;
    height: auto;
}

@media (max-width: 768px) {
    .header-logo {
        max-width: 150px;
        max-height: 45px;
    }
    
    .clinic-name {
        display: none; /* Hide on mobile, logo only */
    }
}
```

---

### TR-8: Theme Accessibility

**Requirement:** Themes shall maintain accessibility standards:

**Color Contrast Requirements:**
- Text on background: Minimum 4.5:1 contrast ratio (WCAG AA)
- Large text: Minimum 3:1 contrast ratio
- UI controls: Minimum 3:1 contrast ratio

**Validation:**
- Warn admin if color contrast is poor
- Provide contrast ratio calculator in admin UI
- Allow admin to proceed (don't block, just warn)

**Example Warning:**
```
⚠️ Warning: Text color (#cccccc) on background (#ffffff) has poor contrast (1.8:1).
Recommended minimum: 4.5:1 for readability.
```

**Focus Indicators:**
- Ensure accent color has sufficient contrast for focus rings
- Keyboard navigation remains visible with custom themes

---

### TR-9: Theme Consistency Across Pages

**Requirement:** Theme shall apply consistently across all application pages:

**Page Coverage:**
- Dashboard
- Patient list/detail pages
- Visit/encounter pages
- Audit log dashboard
- MFA enrollment pages
- Break-glass emergency access pages
- Admin pages (user management, role assignment, branding config)
- Error pages (404, 500)
- Login/logout pages

**Component Coverage:**
- Buttons (primary, secondary, danger)
- Form inputs (text, select, checkbox, radio)
- Tables
- Modals/dialogs
- Navigation (header, sidebar, breadcrumbs)
- Alerts/notifications (success, warning, error, info)
- Loading spinners
- Tooltips
- Badges

**Testing:**
- Visual regression testing (before/after theme changes)
- Manual testing on key pages
- Automated screenshot comparison (future)

---

### TR-10: Theme Live Preview (Admin UI)

**Requirement:** Admin UI shall provide live preview of branding changes:

**Preview Functionality:**
- Color picker → see colors applied in real-time preview
- Logo upload → see logo displayed in preview
- Clinic name change → see name updated in preview

**Preview Components:**
- Miniature header (with logo and clinic name)
- Sample button (primary color)
- Sample text (text color on background)
- Sample link (accent color)

**Implementation:**
```html
<div class="branding-preview">
    <div class="preview-header" style="background-color: {{.ColorPrimary}}">
        <img src="{{.LogoPreviewURL}}" alt="Logo">
        <span style="color: {{.ColorBackground}}">{{.ClinicName}}</span>
    </div>
    <button style="background-color: {{.ColorPrimary}}; color: {{.ColorBackground}}">
        Sample Button
    </button>
    <p style="color: {{.ColorText}}; background-color: {{.ColorBackground}}">
        Sample text with <a style="color: {{.ColorAccent}}">a link</a>
    </p>
</div>
```

---

## Success Criteria

This issue is complete when:

- [ ] CSS custom properties strategy defined
- [ ] Theme generation approach documented (inline vs endpoint)
- [ ] Theme loading strategy specified (when themes load)
- [ ] Theme caching strategy defined (server + browser caching)
- [ ] Logo display requirements documented (locations, sizes, fallbacks)
- [ ] Clinic name display requirements specified (XSS prevention)
- [ ] Responsive theming requirements defined (desktop/tablet/mobile)
- [ ] Theme accessibility requirements specified (color contrast)
- [ ] Theme consistency requirements documented (pages, components)
- [ ] Live preview requirements defined (admin UI)
- [ ] Requirements reviewed and approved

---

## Dependencies

**Prerequisites:**
- Issue #118 (Branding Overview) complete ✅
- Issue #119 (Branding Data Model) in progress

**Inputs:**
- MS7 tenant context middleware
- Existing UI templates and CSS
- MS3 RBAC (admin-only branding management)

**Outputs:**
- Theming architecture for Phase 3 (Design)
- CSS refactoring requirements
- Input for Phase 4 (Implementation)

---

## Open Questions

1. **Derived colors:** Should we auto-generate hover/light/dark color variants?
   - **Answer:** TBD in Phase 2 (Analysis)

2. **Custom fonts:** Should tenants upload custom fonts?
   - **Answer:** Out of scope for MS8. Future enhancement.

3. **Dark mode:** Should themes support light/dark mode toggle?
   - **Answer:** Out of scope for MS8. Future enhancement (MS9+).

4. **Theme transitions:** Should color changes animate/fade in?
   - **Answer:** TBD in Phase 3 (Design). Nice-to-have, not required.

5. **Logo formats:** Should we convert SVG to PNG for email compatibility?
   - **Answer:** TBD in Issue #121 (Email Templates)

---

## Notes

**2024-12-11:** Issue created. Dynamic theming requirements pending.

**Key Design Considerations:**
- CSS custom properties: Modern, performant, widely supported
- Inline vs endpoint: Inline faster (no extra HTTP request)
- Caching critical: Avoid regenerating CSS on every request
- Accessibility: Warn about poor contrast, don't block
- XSS prevention: Always escape clinic name in templates

---

## Status History

- 2024-12-11: Issue created (🔴 To Do)
