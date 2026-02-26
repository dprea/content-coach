---
phase: 05-edit-and-critique
plan: 02
subsystem: skills
tags: [edit, critique, guided-writing, coaching, rewrite-suggestions, dual-mode]

requires:
  - phase: 01-foundation
    provides: "Brand profile structure with golden sentences, dos/don'ts, tone adjectives"
  - phase: 02-content-library
    provides: "Writing samples and best-posts for voice comparison"
  - phase: 03-hook-database
    provides: "Hook templates for pattern identification in guided mode coaching"
  - phase: 05-edit-and-critique
    plan: 01
    provides: "Critique rubric with 5 evaluation dimensions and feedback template"
provides:
  - "Full /draft:edit dual-mode editing workflow (critique + guided writing)"
  - "Optional brand resolution pattern (first skill to make brand truly optional)"
  - "Guided writing coaching flow: hook, body, CTA phases with brief per-step feedback"
  - "Critique mode with structured feedback against all 5 rubric dimensions"
affects: [06-hook-skill, 08-ideation-and-strategy]

tech-stack:
  added: []
  patterns: ["Dual-mode skill pattern: shared setup steps (brand resolution, context loading) branching into distinct workflows"]

key-files:
  created: []
  modified: [".claude/plugins/draft/skills/edit/SKILL.md"]

key-decisions:
  - "Brand is optional with 'skip' keyword -- first skill to support brand-free operation (4 of 5 dimensions)"
  - "Guided mode uses brief per-step coaching (2-3 sentences + one rewrite) and reserves comprehensive feedback for final review only"
  - "Anti-ghostwriting rule explicitly constrains guided mode: coach, don't generate"
  - "Both modes share voice/rewrite rules section to avoid duplication"

patterns-established:
  - "Dual-mode skill: shared Steps 1-2 (resolve + load) then branching Step 4a/4b"
  - "Optional brand argument with graceful degradation (skip dimensions, not entire workflow)"

duration: 2min
completed: 2026-02-26
---

# Phase 5 Plan 2: Edit Skill Workflow Summary

**Full dual-mode /draft:edit skill: critique mode with structured rubric evaluation and guided writing mode with step-by-step hook/body/CTA coaching**

## Performance

- **Duration:** 2 min
- **Started:** 2026-02-26T18:37:56Z
- **Completed:** 2026-02-26T18:39:43Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments

- Replaced 18-line edit skill stub with full 191-line dual-mode workflow
- Critique mode: user pastes draft, gets structured feedback against all 5 rubric dimensions with verbal verdicts and concrete rewrite suggestions
- Guided writing mode: walks user through hook, body, CTA in separate phases with brief coaching at each step and comprehensive final review
- Brand resolution is optional -- user can type 'skip' to get feedback on 4 of 5 dimensions (skipping voice compliance)
- Placeholder detection warns user about unfilled brand profiles but continues with available context
- Coaching tone rules establish peer-coach voice ("This works because..." not "Your writing fails to...")
- Anti-ghostwriting rule prevents guided mode from replacing user content without explicit request
- References critique-rubric.md as external supporting file for evaluation criteria

## Task Commits

Each task was committed atomically:

1. **Task 1: Rewrite edit skill SKILL.md with dual-mode workflow** - `bc2c010` (feat)

## Files Created/Modified

- `.claude/plugins/draft/skills/edit/SKILL.md` - Full dual-mode editing workflow replacing the 18-line stub (191 lines)

## Decisions Made

- Brand is optional with 'skip' keyword -- first skill to support brand-free operation (evaluates 4 of 5 dimensions without brand)
- Guided mode uses brief per-step coaching (2-3 sentences + one rewrite suggestion) to avoid overwhelming the user mid-draft, with comprehensive feedback reserved for final review only
- Anti-ghostwriting rule explicitly stated for guided mode: provide rewrite suggestions as options, explain why improvement is needed, never replace content without request
- Voice and rewrite rules shared between both modes in a single section to avoid duplication

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- Phase 5 (Edit and Critique) is now complete: critique rubric (05-01) + edit skill workflow (05-02)
- The /draft:edit skill is ready for use with any existing brand or brand-free
- Next phases can build on the edit skill patterns:
  - Phase 6 (Hook Skill) can reference the hook coaching approach from guided mode Phase A
  - Phase 8 (Ideation and Strategy) may reference the feedback and iteration patterns established here

---
*Phase: 05-edit-and-critique*
*Completed: 2026-02-26*
