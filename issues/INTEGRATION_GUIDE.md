# Audit Dashboard Integration Guide

## Route Integration

Add these routes to `internal/web/web.go` in the `New()` function:

```go
// In the New() function, after loading other templates, add audit templates:

// Load audit templates
auditTemplates := []string{"audit_dashboard"}
for _, name := range auditTemplates {
    t, err := template.New("").Funcs(template.FuncMap{
        "json": func(v interface{}) string {
            b, _ := json.Marshal(v)
            return string(b)
        },
    }).ParseFS(assets, "templates/layout.html", "templates/"+name+".html")
    if err != nil {
        return nil, err
    }
    h.templates[name] = t
}

// Create audit handler
auditHandler := handlers.NewAuditHandler(
    db,
    auditService,
    permissionService,
    h.templates,
    logger,
)

// Register audit routes (after other routes, before mux wrapping)
mux.Handle("GET /audit/dashboard", authMiddleware.Require(csrfMiddleware.Protect(rbacWrap(rbac.ResourceAuditLog, rbac.OperationRead, auditHandler.Dashboard))))
mux.Handle("GET /api/audit-logs", authMiddleware.Require(rbacWrap(rbac.ResourceAuditLog, rbac.OperationRead, auditHandler.SearchAPI)))
mux.Handle("GET /audit/export", authMiddleware.Require(rbacWrap(rbac.ResourceAuditLog, rbac.OperationExecute, auditHandler.Export)))
mux.Handle("GET /audit/logs/{id}", authMiddleware.Require(csrfMiddleware.Protect(rbacWrap(rbac.ResourceAuditLog, rbac.OperationRead, auditHandler.Details))))
```

## Navigation Link

Add to the topbar in `templates/layout.html`:

```html
{{if or (eq .UserRole "Admin") (eq .UserRole "Manager")}}
<a href="/audit/dashboard" style="margin-left: 1rem; color: #fff; text-decoration: none;">📊 Audit</a>
{{end}}
```

## Required Chart.js Library

Download Chart.js and place in `internal/web/static/js/chart.min.js`:

```bash
curl -o internal/web/static/js/chart.min.js https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js
```

Or add the CDN link to the template:

```html
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
```

## Database Prerequisites

The audit dashboard uses the existing `audit_log` table from MS3. Ensure migrations 00004 and 00005 are applied.

## Testing the Dashboard

1. Start the server
2. Login as Admin or Manager
3. Navigate to `/audit/dashboard`
4. Test search, filtering, and export functionality

## API Endpoints

- `GET /audit/dashboard` - Main dashboard page (HTML)
- `GET /api/audit-logs` - Search API (JSON)
  - Query parameters: `limit`, `offset`, `start_date`, `end_date`, `outcome`, `roles`, `actions`, `resources`, `search`, `order_by`, `order_dir`
- `GET /audit/export` - Export audit logs (CSV/JSON)
  - Query parameter: `format=csv` or `format=json`
- `GET /audit/logs/{id}` - Single entry details (HTML/JSON)

## RBAC Permissions

Required permissions:
- `AuditLog.read` - View dashboard and search logs (Admin, Manager)
- `AuditLog.execute` - Export logs (Admin, Manager)

These permissions are already configured in migration 00004.

## Performance Notes

- Dashboard stats are computed on-demand (consider caching for production)
- Search results are paginated (default 50, max 1000 per page)
- Export is limited to 100K rows for safety
- Queries use existing indexes on audit_log table

## Future Enhancements

Out of scope for this implementation:
- Real-time updates via Server-Sent Events (SSE)
- Saved searches functionality
- Advanced compliance reports (PDF generation)
- Export encryption
- Full-text search with PostgreSQL FTS indexes
- Audit log retention policies
- Email notifications
