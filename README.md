# Clinic EMR - Project Management Methodology

**Version:** 1.3 | **Updated:** 2026-12-05 | **For:** AI Agents, Developers, Collaborators

---

## 📋 AI Agents: Read First

**Read this document completely before starting any work.**

**Contents:** Development methodology (SDLC), repository structure, documentation standards, workflow process, quality expectations.

**Following this methodology is mandatory.**

---

## 📖 Documentation Navigation (Read in This Order)

**For AI Agents Starting Work:**

1. **This Document** (`.pm/README.md`) - Methodology and process ⭐ YOU ARE HERE
2. **Project Board** (`overview/project-board.md`) - Current status, active milestones, roadmap
3. **Decision Registry** (`DECISION-REGISTRY.md`) - Master index of all strategic decisions
4. **Current Milestone** (`milestones/milestone-X.md`) - Detailed plan for active work
5. **Product README** (`../README.md`) - What the EMR system does (root directory)

**Key Documents:**

| Document | Purpose | Location |
|----------|---------|----------|
| **Master Tracker** | Current project status and roadmap | `overview/project-board.md` |
| **Decision Index** | All architectural and planning decisions | `DECISION-REGISTRY.md` |
| **Milestones** | Detailed milestone plans (MS1-MS9+) | `milestones/milestone-N.md` |
| **Issues** | Individual issue tracking documents | `issues/#NNN_MSX_*.md` |
| **Decisions** | Individual decision records | `decisions/NNN-*.md` |
| **Meetings** | Meeting notes and discussions | `meetings/YYYY-MM-DD-*.md` |
| **Templates** | Document templates (DO NOT EDIT) | `*/_TEMPLATE.md` |

**Quick Status Check:**
- **Where are we?** → `overview/project-board.md` (Milestones Overview table)
- **What's next?** → `overview/project-board.md` (Current Focus section)
- **Why did we decide X?** → `DECISION-REGISTRY.md` (find decision, read details)
- **What's the plan for MS5?** → `milestones/milestone-5.md`

---

## 🎯 Repository Purpose

**Name:** `clinic-emr-pm`  
**Purpose:** PM workspace for Clinic EMR development

**Tracked:** Milestones, issues, decisions, meetings, project board  
**Not tracked:** Source code, technical docs, test results (in `clinic-emr` repo)

---

## 🏗️ Development Philosophy

**Core Principles:**
1. **Process Over Speed** - Follow SDLC systematically, never skip phases, document before implementing
2. **Documentation Mandatory** - Every feature has requirements, every decision recorded, every milestone reviewed
3. **Separation of Concerns** - PM tracking ≠ code, process docs ≠ technical docs, planning ≠ execution
4. **Discipline = Freedom** - Structure enables scaling, templates ensure consistency, standards prevent chaos

---

## 📂 Two-Repository Structure

### `clinic-emr` (Technical/Product) - Private
**URL:** https://github.com/Awlsway/clinic-emr  
**Contains:** Source code, technical docs (`requirements/`, `analysis/`, `design/`, `testing/`, `deployment/`), tests, build scripts  
**Audience:** Developers, users, clinics

### `clinic-emr-pm` (Project Management) - Public
**URL:** https://github.com/Awlsway/clinic-emr-pm  
**Local:** `D:\Native\.pm\`  
**Contains:** `overview/`, `milestones/`, `issues/`, `decisions/`, `meetings/`, templates  
**Audience:** PMs, stakeholders, process learners, AI agents

**Why Two?** Clean product repo, reusable PM structure, different audiences, independent evolution, portfolio showcase

---

## 🔄 SDLC Phases (Never Skip)

| Phase | Deliverables (PM Repo) | Deliverables (Tech Repo) | Key Questions |
|-------|------------------------|--------------------------|---------------|
| **1. Requirements** | `issues/#NNN_MS*_SDLC1_*` | `docs/requirements/*.md` | What problem? Success criteria? Scope? Constraints? |
| **2. Analysis** ⚠️ | `issues/#NNN_MS*_SDLC2_*`<br>`decisions/#NNN_MS*_*.md` | `docs/analysis/*-impact.md`<br>`docs/analysis/*-options.md` | Current state? 3-4 approaches? Pros/cons? Risks? Effort? |
| **3. Design** | `issues/#NNN_MS*_SDLC3_*` | `docs/design/*-architecture.md`<br>`docs/design/*-schema.md`<br>`docs/design/*-api.md` | How it works? Architecture? DB/API changes? Integration? |
| **4. Implementation** | `issues/#NNN_MS*_SDLC4_*` | Code + `docs/deployment/*-setup.md` | Code follows design? Tests written? Docs complete? |
| **5. Testing** | `issues/#NNN_MS*_SDLC5_*` | `docs/testing/*-test-plan.md`<br>`docs/testing/uat-*.md`<br>`docs/testing/*-results.md` | Test plan exists? All cases documented? Results recorded? |
| **6. Deployment** | `issues/#NNN_MS*_SDLC6_*` | `docs/deployment/*-setup.md`<br>`docs/deployment/*-troubleshooting.md` | Setup guide? Troubleshooting? Migration? |
| **7. Review** | `issues/#NNN_MS*_SDLC7_*`<br>`milestones/milestone-N-review.md` | - | What worked? What improve? Tech debt? Lessons? |

**⚠️ Analysis Phase:** Mandatory - prevents wrong approach, missing risks, underestimating effort.

---

## 📊 Document Update Workflow by Phase

**Purpose:** Define which documents to update at each phase boundary and how agents access "locked" information from previous phases.

### Phase Completion Checklist

Each phase has two types of documents:
1. **Created**: New issue documents (tracking work in that phase)
2. **Updated**: Master tracking documents (project board, milestone file, decision registry)

| Phase | Documents Created | Documents Updated | Status Change |
|-------|-------------------|-------------------|---------------|
| **Phase 1: Requirements** | Issues #NNN_SDLC1_* (3-4 issues) | • project-board.md (Current Focus)<br>• milestone-X.md (mark started) | 🔴 Not Started → 🟡 In Progress |
| **Phase 2: Analysis** | Issues #NNN_SDLC2_* (2-3 issues) | • project-board.md (Current Focus)<br>• milestone-X.md (Phase 1 ✅) | Phase 1 ✅, Phase 2 🟡 |
| **Phase 3: Design** | Issues #NNN_SDLC3_* (3-5 issues)<br>Decisions #NNN-* (if needed) | • project-board.md (Current Focus)<br>• milestone-X.md (Phase 2 ✅)<br>• DECISION-REGISTRY.md (if decisions made) | Phase 2 ✅, Phase 3 🟡 |
| **Phase 4: Implementation** | Issues #NNN_SDLC4_* (4-6 issues) | • project-board.md (Current Focus)<br>• milestone-X.md (Phase 3 ✅) | Phase 3 ✅, Phase 4 🟡 |
| **Phase 5: Testing** | Issues #NNN_SDLC5_* (3-4 issues) | • project-board.md (Current Focus)<br>• milestone-X.md (Phase 4 ✅) | Phase 4 ✅, Phase 5 🟡 |
| **Phase 6: Deployment** | Issues #NNN_SDLC6_* (1-2 issues) | • project-board.md (Current Focus)<br>• milestone-X.md (Phase 5 ✅) | Phase 5 ✅, Phase 6 🟡 |
| **Phase 7: Review** | Issue #NNN_SDLC7_01_retrospective.md | • project-board.md (Milestone complete, move to next)<br>• milestone-X.md (Phase 6 ✅, add retrospective, mark complete)<br>• README.md (mark milestone complete)<br>• DECISION-REGISTRY.md (batch update) | Phase 6 ✅, Milestone ✅ Complete |

### "Locked" Information Concept

**Definition:** "Locked" = Phase complete ✅, information approved, treated as read-only by future phases.

**Rules:**
1. **Completed phases are READ-ONLY** - Changes require justification + documentation
2. **Later phases DEPEND on earlier phases** - Phase 4 (Implementation) uses Phase 3 (Design) specs
3. **Agents treat locked info as TRUTH** - No guessing, no assumptions
4. **Changes require updates** - If Phase 1 requirements change during Phase 4, update issue #NNN_SDLC1_* and document why

**What Gets Locked:**
- Phase 1: Requirements (what to build)
- Phase 2: Analysis (current state, constraints, feasibility)
- Phase 3: Design (how to build it, architecture decisions)
- Phase 4: Implementation (code written, APIs created)
- Phase 5: Testing (test results, bugs found/fixed)
- Phase 6: Deployment (deployment verification, production readiness)
- Phase 7: Review (lessons learned, retrospective)

### How Agents Access Previous Phase Information

**Information Hierarchy (Read Top → Bottom):**

```
📖 .pm/README.md
   ↓ "What's the process?" (methodology)
   
📊 overview/project-board.md
   ↓ "What's the current status?" (which phase are we in?)
   
📋 milestones/milestone-X.md
   ↓ "What's the milestone plan?" (objectives, scope, timeline)
   
📝 issues/#NNN_SDLCX_*
   ↓ "What are the details?" (requirements, design, results)
   
📖 decisions/NNN-*.md
   ↓ "Why this choice?" (architectural decisions explained)
```

**Example: Agent Starting Phase 4 (Implementation) for MS5**

**Agent reads in this order:**
1. `.pm/README.md` → Understand SDLC process
2. `overview/project-board.md` → Confirm MS5 is active, Phase 3 complete
3. `milestones/milestone-5.md` → Understand MS5 objectives and scope
4. `issues/#042-044_MS5_SDLC1_*` → **LOCKED requirements** (what to build)
5. `issues/#045-046_MS5_SDLC2_*` → **LOCKED analysis** (constraints, current state)
6. `issues/#047-050_MS5_SDLC3_*` → **LOCKED design** (database schema, APIs, workflows)
7. `decisions/007-008-*.md` → **LOCKED design decisions** (why these architectural choices)

**Agent now has COMPLETE CONTEXT** to implement without guessing.

### Master Document Update Details

#### When to Update `overview/project-board.md`:

**At every phase boundary:**
- Update "Current Focus" section → "MSX Phase Y: [Phase Name] in progress"
- Update "Active Issues" section → List current phase issues
- Update "Upcoming Milestones" if planning ahead

**After Phase 7 (Milestone Complete):**
- Move milestone from "In Progress" to "Complete" in Milestones Overview table
- Add completion date
- Update "Current Focus" → Next milestone planning
- Add milestone to "Completed Work" section
- Update "Recent Achievements" section

#### When to Update `milestones/milestone-X.md`:

**At Phase 1 start:**
- Update status: 🔴 Not Started → 🟡 In Progress
- Add actual start date
- Mark Phase 1 issues in progress

**At each phase boundary (1→2, 2→3, etc.):**
- Mark previous phase ✅ Complete
- Mark current phase 🟡 In Progress
- Update issue checklist

**After Phase 7 (Milestone Complete):**
- Update status: 🟡 In Progress → ✅ Complete
- Add completion date
- Copy retrospective from issue #NNN_SDLC7_01 to "Retrospective" section
- Mark all issues ✅ Complete
- Update "Status History" section

#### When to Update `DECISION-REGISTRY.md`:

**During Phase 3 (Design) - If decisions made:**
- Add new decisions to "Approved Decisions" section
- Update decision count statistics
- Add to "Decisions by Category" section

**After Phase 7 (Review) - Batch update:**
- Move implemented decisions from "Approved" to "Active"
- Update "Last Updated" date
- Review "Deferred Decisions" - remove any addressed in this milestone
- Update statistics

**When decisions are created in other phases:**
- Phase 2 (Analysis): If architectural analysis reveals decision point
- Phase 4 (Implementation): If implementation requires architectural choice (rare - should be in Phase 3)

#### When to Update `README.md` (root):

**After Phase 7 (Milestone Complete):**
- Update "Next development steps" section
- Mark completed milestone with ✅ and date
- Shows users/developers what's been built

### Information Flow Between Phases

**Sequential Flow (Output → Input):**

```
Phase 1: Requirements
   OUTPUT: What to build, success criteria, scope
   LOCKED IN: issues/#NNN_SDLC1_*
   ↓
Phase 2: Analysis
   INPUT: Requirements (from Phase 1)
   OUTPUT: Current state, constraints, feasibility, options
   LOCKED IN: issues/#NNN_SDLC2_*
   ↓
Phase 3: Design
   INPUT: Requirements (Phase 1) + Analysis (Phase 2)
   OUTPUT: Architecture, database schema, APIs, workflows
   LOCKED IN: issues/#NNN_SDLC3_*, decisions/#NNN-*
   ↓
Phase 4: Implementation
   INPUT: Requirements + Analysis + Design (Phases 1-3)
   OUTPUT: Working code, migrations, services, UI
   LOCKED IN: issues/#NNN_SDLC4_*, git commits
   ↓
Phase 5: Testing
   INPUT: Requirements + Implementation (Phases 1 + 4)
   OUTPUT: Test results, bug reports, UAT guide
   LOCKED IN: issues/#NNN_SDLC5_*, test files
   ↓
Phase 6: Deployment
   INPUT: Tested code (Phase 5)
   OUTPUT: Deployed system, deployment verification
   LOCKED IN: issues/#NNN_SDLC6_*
   ↓
Phase 7: Review
   INPUT: Entire milestone (Phases 1-6)
   OUTPUT: Retrospective, lessons learned, action items
   LOCKED IN: issue/#NNN_SDLC7_01, milestone-X.md
```

**Key Principle:** Each phase DEPENDS on previous phases. Never skip forward.

### Phase Boundary Checklist (Use Every Time)

**When completing ANY phase:**

- [ ] All phase issues marked ✅ Complete in milestone file
- [ ] Phase deliverables created (issue documents written)
- [ ] `overview/project-board.md` updated (Current Focus section)
- [ ] `milestones/milestone-X.md` updated (phase status)
- [ ] If Phase 3: Check if decisions created → update DECISION-REGISTRY.md
- [ ] If Phase 7: Update README.md, project-board.md (milestone complete), DECISION-REGISTRY.md (batch update)
- [ ] Git commit: "docs(MSX): complete SDLC Phase Y - [Phase Name]"
- [ ] Git push at planning boundary (Phases 1-3), execution boundary (Phases 4-5), or milestone boundary (Phases 6-7)

**Use this checklist to ensure consistent documentation across all milestones.**

---

## 📝 File Naming Conventions (Milestone 3+)

**PM Repo Issues:**
```
#[num]_MS[milestone]_SDLC[phase]_[phase-name]_[seq]_[description].md
```
- `#015` = Issue number
- `MS3` = Milestone 3
- `SDLC1` = Phase (1-7)
- `requirements` = Phase name (lowercase)
- `01` = Sequence within phase
- `rbac-overview` = Description (kebab-case)

**SDLC Phase Names:**
`requirements`, `analysis`, `design`, `implementation`, `testing`, `deployment`, `review`

**Examples:**
```
#015_MS3_SDLC1_requirements_01_rbac-overview.md
#018_MS3_SDLC2_analysis_01_current-state.md
#021_MS3_SDLC3_design_01_database-schema.md
#024_MS3_SDLC4_implementation_01_migrations.md
#027_MS3_SDLC5_testing_01_unit-tests.md
#030_MS3_SDLC6_deployment_01_setup-guide.md
#033_MS3_SDLC7_review_01_retrospective.md
```

**PM Repo Decisions:**
```
#[num]_MS[milestone]_[decision-topic].md
Example: #003_MS3_rbac-permission-model.md
```

**PM Repo Milestones:**
```
milestone-[N].md              (Planning)
milestone-[N]-review.md       (Retrospective)
```

**Tech Repo (Simple Names - No Prefix):**
```
docs/requirements/rbac.md
docs/analysis/rbac-impact.md, rbac-options.md
docs/design/rbac-architecture.md, rbac-schema.md, rbac-middleware.md
docs/testing/rbac-test-plan.md, uat-rbac.md, rbac-test-results.md
docs/deployment/rbac-setup-guide.md, rbac-troubleshooting.md
```

**Old Convention (MS1-2 Reference Only):**
```
NNN-phase-feature-name.md
Example: 001-requirements-authentication.md
```

---

## 🔄 Commit & Push Strategy (Hybrid Approach)

**Commit:** After each SDLC phase completes (local checkpoint)  
**Push:** At 3 breakpoints (backup to GitHub)

**Breakpoints:**
1. **After Planning** (Phases 1-3) - Requirements, Analysis, Design complete
2. **After Execution** (Phases 4-5) - Implementation, Testing complete
3. **After Milestone** (Phases 6-7) - Deployment, Review complete

**Commit Format:**
```
docs(MSX): complete SDLC Phase N - Phase Name

- Deliverable 1
- Deliverable 2
```

**Tech Repo Commit Format:**
```
feat(feature): implement feature name

- Change 1
- Change 2

Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
```

**Workflow:**
```
Phase 1 → commit → Phase 2 → commit → Phase 3 → commit → PUSH
Phase 4 → commit → Phase 5 → commit → PUSH
Phase 6 → commit → Phase 7 → commit → PUSH
```

---

## 📂 Repository File Structure

**PM Repo:**
```
clinic-emr-pm/
├── README.md
├── overview/
│   ├── project-board.md
│   └── _PROJECT-BOARD-TEMPLATE.md
├── milestones/
│   ├── milestone-N.md
│   ├── milestone-N-review.md
│   └── _TEMPLATE.md
├── issues/
│   ├── #NNN_MSX_SDLCX_phasename_NN_description.md
│   └── _TEMPLATE.md
├── decisions/
│   ├── #NNN_MSX_decision-topic.md
│   └── _TEMPLATE.md
└── meetings/
    ├── YYYY-MM-DD-topic.md
    └── _TEMPLATE.md
```

**Tech Repo:**
```
clinic-emr/
└── docs/
    ├── requirements/feature.md
    ├── analysis/feature-impact.md, feature-options.md
    ├── design/feature-architecture.md, feature-schema.md, feature-api.md
    ├── testing/feature-test-plan.md, uat-feature.md, feature-results.md
    └── deployment/feature-setup.md, feature-troubleshooting.md
```

---

## ✅ Quality Checklist

**Before Closing Any Issue:**
- [ ] All tasks checked off
- [ ] All deliverables created
- [ ] Documentation written
- [ ] Committed and pushed to correct repo
- [ ] Cross-links added
- [ ] File naming convention followed
- [ ] Issue status = Complete

**Before Completing Milestone:**
- [ ] All issues closed
- [ ] All 7 SDLC phases complete
- [ ] Milestone review written
- [ ] Project board updated
- [ ] Technical docs complete
- [ ] Code tagged/versioned

**Before Any Commit:**
- [ ] Clear commit message
- [ ] Co-Authored-By attribution (if AI-assisted)
- [ ] Correct repository
- [ ] Related issue referenced

---

## ❌ Never Do

1. **Never skip Analysis** - Prevents wrong approach, missing risks, underestimating effort
2. **Never mix PM and technical docs** - PM → `clinic-emr-pm`, Code/tech → `clinic-emr`
3. **Never implement without design** - Requirements → Analysis → Design → Implementation
4. **Never close issue without docs** - Code done + docs written + tests pass = close
5. **Never push to wrong repo** - Check which repo before committing
6. **Never guess format** - Copy template, follow naming conventions

---

## 🤖 AI Agent Quick Reference

**When user says "Build Feature X":**
1. Read README (this doc)
2. Confirm: "Following SDLC: Requirements → Analysis → Design → Implementation → Testing → Deployment → Review"
3. Ask clarifying questions
4. Create Phase 1 issue: `#NNN_MSX_SDLC1_requirements_01_feature-x.md`
5. Write `docs/requirements/feature-x.md` (tech repo)
6. Close Phase 1 issue
7. Create Phase 2 issue: `#NNN_MSX_SDLC2_analysis_01_current-state.md`
8. Continue through all 7 phases

**When user says "Skip Analysis":**
"Analysis phase is mandatory per methodology. It prevents wrong approach and missing risks. Proceed with analysis or update methodology?"

**File Destination:**
- Tracking/process → PM repo
- Technical/code → Tech repo
- Decision record → PM repo
- Milestone/issue → PM repo

---

## 📚 Templates

**Copy from:**
- `milestones/_TEMPLATE.md` → new milestone
- `issues/_TEMPLATE.md` → new issue
- `decisions/_TEMPLATE.md` → new decision
- `meetings/_TEMPLATE.md` → new meeting

**Never edit templates directly.**

---

## 🔄 Version History

**v1.3 (2026-12-05):**
- Added "Document Update Workflow by Phase" section
- Documented phase completion checklist
- Documented "locked" information concept
- Documented how agents access previous phase information
- Documented master document update process (project-board, milestone files, decision registry)
- Documented information flow between phases
- Added phase boundary checklist for consistent documentation

**v1.2 (2026-12-05):**
- Added "Documentation Navigation" section with reading order
- Added key documents reference table
- Added quick status check guide
- Referenced Decision Registry (DECISION-REGISTRY.md)
- Highlighted project-board.md as master tracker
- Updated after MS4 completion

**v1.1 (2026-11-25):**
- Added file naming convention (MS3+ with SDLC prefix)
- Added commit & push strategy (hybrid approach)
- Updated for Milestone 3 workflow

**v1.0 (2026-11-21):**
- Initial version
- Established SDLC methodology
- Defined two-repository structure

---

**End of Methodology Documentation**

For detailed examples and full templates, see individual `_TEMPLATE.md` files in each folder.