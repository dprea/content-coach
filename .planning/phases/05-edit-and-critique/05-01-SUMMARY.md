---
phase: 05-edit-and-critique
plan: 01
subsystem: skills
tags: [critique, rubric, voice-compliance, rewrite-suggestions, edit-skill]

requires:
  - phase: 01-foundation
    provides: "Brand profile structure with golden sentences, dos/don'ts, tone adjectives"
  - phase: 02-content-library
    provides: "Writing samples and best-posts for voice comparison"
  - phase: 03-hook-database
    provides: "Hook templates for pattern identification and proven hooks for brand comparison"
provides:
  - "5-dimension critique rubric (hook strength, structure/pacing, CTA effectiveness, brand voice compliance, overall impact)"
  - "Feedback template with verbal verdicts (Strong / Needs Work / Weak) and mandatory rewrite suggestions"
  - "AI-tell phrase checklist for voice compliance evaluation"
  - "Graceful degradation for placeholder brand profiles"
affects: [05-02, 06-hook-skill]

tech-stack:
  added: []
  patterns: ["Condensed rubric format using inline signals (-- separated) instead of bullet lists for density"]

key-files:
  created: [".claude/plugins/draft/skills/edit/critique-rubric.md"]
  modified: []

key-decisions:
  - "Inline signal format (-- separated) keeps rubric under 90 lines while preserving all evaluation criteria"
  - "AI-tell phrase list embedded directly in Dimension 4 rather than externalized -- the list is stable and short enough to inline"

patterns-established:
  - "Rubric dimension pattern: intro sentence, strong signals, weak signals, rewrite guidance"

duration: 1min
completed: 2026-02-26
---

# Phase 5 Plan 1: Critique Rubric Summary

**5-dimension critique rubric with verbal verdicts, mandatory rewrite suggestions, AI-tell phrase checklist, and placeholder profile graceful degradation**

## Performance

- **Duration:** 1 min
- **Started:** 2026-02-26T18:34:07Z
- **Completed:** 2026-02-26T18:36:04Z
- **Tasks:** 1
- **Files created:** 1

## Accomplishments

- Created critique-rubric.md with 5 evaluation dimensions (hook strength, structure/pacing, CTA effectiveness, brand voice compliance, overall impact)
- Each dimension includes strength signals, weakness signals, and specific rewrite guidance
- Feedback template mandates concrete rewrite suggestions -- diagnosis without a rewrite is explicitly prohibited
- Brand voice compliance dimension includes AI-tell phrase checklist and golden sentence comparison strategy
- Graceful degradation: placeholder profiles skip voice dimension but still get 4 other dimensions evaluated

## Task Commits

Each task was committed atomically:

1. **Task 1: Create critique-rubric.md supporting file** - `fd69853` (feat)

## Files Created/Modified

- `.claude/plugins/draft/skills/edit/critique-rubric.md` - Structured evaluation criteria for draft critique with 5 dimensions and rewrite templates (82 lines)

## Decisions Made

- Used inline signal format (-- separated items) instead of bullet lists to keep rubric within 55-90 line target while preserving all evaluation criteria
- AI-tell phrase list embedded directly in Dimension 4 rather than externalized as a separate file -- the list is short and stable

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

- Initial draft was 138 lines (over the 55-90 target). Condensed by converting bullet lists to inline signal format and tightening dimension intros. Final: 82 lines.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- Critique rubric ready for SKILL.md to reference in Plan 05-02
- SKILL.md will load critique-rubric.md in critique mode and selectively in guided writing mode
- Both the feedback template format and dimension structure are established for the edit workflow

---
*Phase: 05-edit-and-critique*
*Completed: 2026-02-26*
