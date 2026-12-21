# Issue #187: MS10 Multi-Visit Journey Test

**Status:** ⏳ Not Started - Dependencies Not Met  
**Branch:** main  
**Milestone:** Milestone 10  
**Created:** 2026-12-16  
**Updated:** 2026-12-20  
**Result:** Not executed - requires Issue #186 complete

**Reason:** Sequential dependency on Issue #186 (Patient Journey). Multi-visit journey testing must follow complete patient journey validation.  
**Assignee:** ANSVK  
**Priority:** High  
**Estimated Time:** 6-8 hours

---

## Description

Execute multi-visit scenario: Create patient → Create multiple visits with different statuses → Switch between visits → Verify data isolation and status management. Tests visit management with multiple active visits. Verify no data bleed between visits. This is SEQUENTIAL - requires Issues #178-180, #186 to complete first.

---

## Success Criteria

- [ ] Patient created successfully
- [ ] Multiple visits created for same patient (3+)
- [ ] Different visit statuses set correctly
- [ ] Switching between visits works correctly
- [ ] Data isolation verified (no data bleed between visits)
- [ ] Status management validated
- [ ] Navigation between multiple visits tested
- [ ] All findings documented in report format

---

## Tasks

- [ ] Start from logged-in state
- [ ] Create new patient
- [ ] Create Visit 1 (status: Scheduled)
- [ ] Create Visit 2 (status: In Progress)
- [ ] Create Visit 3 (status: Completed)
- [ ] Add vitals to Visit 1
- [ ] Add SOAP notes to Visit 1
- [ ] Switch to Visit 2
- [ ] Add different vitals to Visit 2
- [ ] Add different SOAP notes to Visit 2
- [ ] Switch back to Visit 1
- [ ] Verify Visit 1 data unchanged
- [ ] Switch to Visit 3
- [ ] Verify Visit 3 is empty (no vitals/SOAP yet)
- [ ] Test status changes (Scheduled → In Progress → Completed)
- [ ] Test status change (Scheduled → Cancelled)
- [ ] Verify data isolation between visits
- [ ] Test navigation between all visits
- [ ] Document any data bleed issues
- [ ] Document findings in report format

---

## Dependencies

**Requires:**
- Issue #178: Patient Management tests - 🔴 To Do (MUST complete first)
- Issue #179: Visit Management tests - 🔴 To Do (MUST complete first)
- Issue #180: Vitals & SOAP forms tests - 🔴 To Do (MUST complete first)
- Issue #186: Complete patient journey test - 🔴 To Do (MUST complete first)

**Blocks:**
- Issue #188: Error recovery journey test

---

## Notes

**2026-12-16:** This is SEQUENTIAL test - must wait for Issues #178-180, #186 to complete. Tests visit management with multiple active visits. Verify no data bleed between visits.

**IMPORTANT: SEQUENTIAL DEPENDENCY**
- Do NOT start until Issues #178, #179, #180, #186 complete
- Builds on successful patient journey test
- Tests more complex scenario (multiple visits)

**Multi-Visit Test Scenario:**
1. Create one patient
2. Create 3+ visits for that patient
3. Set different statuses
4. Add data to some visits
5. Switch between visits repeatedly
6. Verify data isolation

**Critical Testing Focus:**
- Data isolation (Visit 1 data ≠ Visit 2 data)
- No data bleed when switching visits
- Correct visit context maintained
- Status management with multiple visits
- Navigation between multiple visits

**Common Issues to Check:**
- Session/context confusion (wrong visit data shown)
- Data overwrite when switching visits
- Status confusion between visits
- Navigation bugs with multiple visits

---

## Decision Log

**2026-12-16:** Multi-visit journey scheduled as sequential integration test. Must wait for basic patient journey (#186) to complete first. Tests complex multi-visit scenarios.

---

## Related Documents

- Milestone 10: Deep Testing & Quality Assurance (D:\Native\.pm\milestones\milestone-10.md)
- Previous test: Issue #186 (single patient journey)
- Test plan: Issue #174
- Test scenarios: Issue #175

---

## Status History

- 2026-12-16: Created (🔴 To Do)
