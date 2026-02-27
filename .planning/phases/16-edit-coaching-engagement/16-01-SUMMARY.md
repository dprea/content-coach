---
phase: 16-edit-coaching-engagement
plan: 01
subsystem: coaching
tags: [edit, critique, engagement, coaching-first, phrase-level, draft-pipeline]

# Dependency graph
requires:
  - phase: 12-foundations
    provides: coaching-principles.md, engagement-checklist.md, hook-calibration.md
  - phase: 14-hook-skill
    provides: hook-calibration patterns, anti-generation prohibitions pattern
  - phase: 15-write-coaching-draft-persistence
    provides: write skill with draft persistence, coaching history format, coaching observation pattern
provides:
  - "Coaching-first edit skill with question-first critique, engagement coaching integration, phrase-level-only suggestions, and draft pipeline handoff"
  - "Seamless /coach:write -> /coach:edit handoff via draft detection and intent pre-loading"
affects: [17-full-coaching-experience]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Question-first intent establishment before evaluation (adapted for existing drafts)"
    - "Engagement coaching woven into observations (not bolted on as separate section)"
    - "Draft pipeline handoff with frontmatter intent pre-loading"
    - "Coaching history append for edit sessions on pipeline drafts"

key-files:
  created: []
  modified:
    - ".claude/plugins/coach/skills/edit/SKILL.md"

key-decisions:
  - "Complete rewrite over incremental patch: old dual-mode structure with rubric verdicts required full replacement"
  - "Single mode only: removed Mode 2 (Guided Writing) entirely since /coach:write now covers that use case"
  - "Rubric as lens not template: critique-rubric.md preserved unchanged but SKILL.md explicitly instructs to use dimensions as internal lenses, not output format"
  - "Edit skill may update draft status: offers to mark pipeline drafts as 'final' to avoid forcing author back to /coach:write for status change"
  - "Edit skill appends coaching history: maintains full coaching timeline across write and edit sessions"

patterns-established:
  - "Engagement coaching integration: woven into main coaching observations, never a separate checklist section"
  - "Cross-skill draft handoff: edit skill detects and loads drafts from write pipeline, pre-populates intent from frontmatter"

# Metrics
duration: 3min
completed: 2026-02-27
---

# Phase 16 Plan 01: Edit Coaching + Engagement Summary

**Coaching-first edit skill with question-first intent, engagement checklist integration, phrase-level-only suggestions, and /coach:write draft pipeline handoff**

## Performance

- **Duration:** 3 min
- **Started:** 2026-02-27T23:33:44Z
- **Completed:** 2026-02-27T23:36:57Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Completely replaced dual-mode edit skill (critique + guided writing) with single coaching-first critique flow
- Added question-first intent establishment (Step 4) that calibrates all feedback against what the author was TRYING to do
- Integrated engagement-checklist.md, critique-rubric.md, and hook-calibration.md as internal evaluation lenses presented as 3-5 coaching observations
- Added draft detection from /coach:write pipeline with frontmatter intent pre-loading for seamless write-to-edit handoff
- Restricted all suggestions to phrase-level only with 10 anti-generation NEVER prohibitions

## Task Commits

Each task was committed atomically:

1. **Task 1: Rewrite edit/SKILL.md** - `a1d0e59` (feat)

## Files Created/Modified
- `.claude/plugins/coach/skills/edit/SKILL.md` - Complete rewrite: 293 lines, coaching-first critique with engagement integration, draft pipeline handoff, phrase-level-only suggestions

## Decisions Made
- **Complete rewrite over patch:** Old skill had dual-mode (critique + guided writing) with rubric-verdict output and full-rewrite offers -- incremental patches would leave generation assumptions throughout
- **Single mode only:** Removed Mode 2 (Guided Writing) entirely since `/coach:write` (Phase 15) now covers section-by-section coaching
- **Rubric as lens not template:** critique-rubric.md preserved unchanged but SKILL.md explicitly prevents the model from following its feedback template or assigning Strong/Needs Work/Weak verdicts
- **Edit skill may update draft status:** Offers to mark pipeline drafts as "final" to avoid forcing the author back to `/coach:write` just for a status change
- **Edit skill appends coaching history:** When editing a pipeline draft, offers to append an edit session entry matching the write skill's coaching history format

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- Edit coaching complete with full engagement integration -- satisfies RWRK-02 and ENGM-01
- All coaching skills (idea, hook, write, edit) now follow coaching-first patterns with shared principles
- Ready for Phase 17 (full coaching experience integration) if planned
- critique-rubric.md preserved unchanged -- available as evaluation reference for any future skill

---
*Phase: 16-edit-coaching-engagement*
*Completed: 2026-02-27*
