# Issue #183: MS10 Template Consistency Validation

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

Validate all HTML templates for field name consistency, structure correctness, and no mismatched references. Check for issues like today's .Input vs .VitalsInput mismatch. Automated code analysis of all template files in internal/web/templates/ directory.

---

## Success Criteria

- [ ] All templates analyzed systematically
- [ ] Field references validated against Go struct definitions
- [ ] Inconsistencies documented with file location and line number
- [ ] Common patterns identified (if issues found)
- [ ] Recommendations provided for fixes
- [ ] All findings documented in report format

---

## Tasks

- [ ] Enumerate all template files in internal/web/templates/
- [ ] Read each template file
- [ ] Extract field references ({{.FieldName}} patterns)
- [ ] Identify corresponding Go handler/struct files
- [ ] Validate field references match struct field names
- [ ] Check for common mismatch patterns (.Input vs specific types)
- [ ] Check for undefined field references
- [ ] Check for typos in field names
- [ ] Document all mismatches with location details
- [ ] Create recommendations for fixes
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

**2026-12-16:** Lesson from today: template field references must match Go struct field names exactly. Check all forms systematically. This is code analysis, not browser testing.

**Context from Today's Fix:**
- Issue: visit_detail.html and visit_form.html referenced {{.Input.Field}} 
- Problem: Handler passed .VitalsInput and .SOAPInput, not .Input
- Result: Binary data rendered instead of form
- Fix: Updated template references to match struct field names
- Commit: de372e5

**Analysis Strategy:**
1. List all .html files in internal/web/templates/
2. For each template, extract {{.FieldName}} patterns
3. Find corresponding handler (by convention: visit_detail.html → web.go visitDetail handler)
4. Check handler's template data structure
5. Validate field names match
6. Report mismatches

**Files to Analyze:**
- detail.html
- visit_detail.html
- visit_form.html
- visit_list.html
- Any other templates in directory

---

## Decision Log

**2026-12-16:** High priority due to today's binary rendering issue. This static analysis can prevent similar issues. Can run in parallel with other tests.

---

## Related Documents

- Milestone 10: Deep Testing & Quality Assurance (D:\Native\.pm\milestones\milestone-10.md)
- Recent commit: de372e5 (template field fix)
- Template directory: D:\Native\internal\web\templates\
- Handler file: D:\Native\internal\web\web.go (and related)

---

## Status History

- 2026-12-16: Created (🔴 To Do)
