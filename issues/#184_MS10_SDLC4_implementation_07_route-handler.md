# Issue #184: MS10 Route/Handler Mapping Verification

**Status:** 🔴 To Do  
**Branch:** main  
**Milestone:** Milestone 10  
**Created:** 2026-12-16  
**Updated:** 2026-12-16  
**Assignee:** ANSVK  
**Priority:** High  
**Estimated Time:** 4-5 hours

---

## Description

Verify all routes map to correct handlers, no broken routes, and no typos in route definitions. Check that all URL patterns work correctly. Enumerate routes from web.go and related files, test each route exists and maps to expected handler.

---

## Success Criteria

- [ ] All routes enumerated from code
- [ ] Each route verified functional
- [ ] Handler mappings validated
- [ ] Route typos identified (if any)
- [ ] Broken routes documented
- [ ] 404 errors identified and documented
- [ ] All findings documented in report format

---

## Tasks

- [ ] Enumerate all routes from internal/web/web.go
- [ ] Enumerate routes from other handler files (admin.go, visits.go)
- [ ] Create comprehensive route list
- [ ] Test each route (GET, POST, PUT, DELETE as appropriate)
- [ ] Verify routes return expected responses (200, 302, etc.)
- [ ] Identify any 404 Not Found errors
- [ ] Check for route typos (e.g., /ptient instead of /patient)
- [ ] Verify handler functions exist for all routes
- [ ] Check for duplicate route definitions
- [ ] Verify URL parameters handled correctly (e.g., /patient/:id)
- [ ] Document all broken routes with details
- [ ] Document findings in report format

---

## Dependencies

**Requires:**
- Issue #174: Master test plan and test coverage matrix - 🔴 To Do
- Issue #177: Parallel/sequential execution strategy design - 🔴 To Do

**Blocks:**
- None (independent analysis)

---

## Notes

**2026-12-16:** Check routes in internal/web/web.go and related files. Verify URL patterns match actual usage. This is code analysis plus basic HTTP testing.

**Key Files to Analyze:**
- internal/web/web.go (main router setup)
- internal/web/admin.go (admin routes)
- internal/web/visits.go (visit routes)
- Any other handler files

**Route Testing Strategy:**
1. Extract route definitions from code
2. Build complete route map (method + path + handler)
3. Test each route with appropriate HTTP method
4. Verify response codes
5. Check for 404 errors
6. Document broken routes

**Common Issues to Check:**
- Typos in route paths
- Missing handler implementations
- Incorrect HTTP methods
- Duplicate route definitions
- Unmapped routes in templates (links to non-existent routes)

---

## Decision Log

**2026-12-16:** Route verification scheduled as independent analysis task. Can run in parallel with other tests. Focuses on code and basic HTTP testing.

---

## Related Documents

- Milestone 10: Deep Testing & Quality Assurance (D:\Native\.pm\milestones\milestone-10.md)
- Router files: D:\Native\internal\web\web.go, admin.go, visits.go
- Test plan: Issue #174

---

## Status History

- 2026-12-16: Created (🔴 To Do)
