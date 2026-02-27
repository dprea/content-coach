---
phase: 14-hook-calibration
plan: 01
subsystem: coaching
tags: [hooks, calibration, controversy-gauge, emotional-drivers, coaching-first, build-mode]

# Dependency graph
requires:
  - phase: 12-foundations
    provides: "coaching-principles.md, hook-calibration.md, engagement-checklist.md"
  - phase: 13-idea-coaching-ideas-bank
    provides: "coaching-first skill pattern (Phase A/B/C/D, anti-generation prohibitions, Step 0)"
provides:
  - "Coaching-first hook skill with 4 modes (Browse, Search, Random, Build)"
  - "Collaborative hook building with 4-phase flow (Intent Discovery, Template Selection, Author Fills In, Calibration)"
  - "Controversy gauge (Safe/Warm/Hot/Spicy) and emotional driver analysis integrated into hook workflow"
  - "Calibration Sub-Flow accessible from Browse/Search/Random modes"
affects:
  - "15-write-rework (write skill references hook calibration behavior)"
  - "16-edit-critique (edit skill may reference calibration patterns)"

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "4-phase Build mode flow: Intent Discovery -> Template Selection -> Author Fills In -> Calibration"
    - "Calibration Sub-Flow as standalone section reachable from multiple modes"
    - "Anti-generation prohibitions (6 NEVER statements) to override model completion tendencies"
    - "Emotional driver to template category mapping as inline guidance"

key-files:
  created: []
  modified:
    - ".claude/plugins/coach/skills/hook/SKILL.md"

key-decisions:
  - "Renamed 'Generate' mode to 'Build' mode throughout to signal collaboration over AI generation"
  - "Calibration is mandatory in Build mode but optional in Browse/Search/Random"
  - "Emotional driver to template mapping is approximate guidance, not a rigid filter"
  - "6 explicit NEVER statements prevent model from completing templates on author's behalf"
  - "Calibration is reflective (not prescriptive) -- Safe is not worse than Spicy"

patterns-established:
  - "Calibration Sub-Flow: establish author intent before evaluating, then reflect and confirm"
  - "Template presentation with visible placeholders in blockquote/code block format"
  - "Redirect pattern for author requests to generate: acknowledge desire, explain why coaching is better, redirect to author's own words"

# Metrics
duration: 3min
completed: 2026-02-27
---

# Phase 14 Plan 01: Hook Calibration Summary

**Coaching-first hook skill rewrite with Build mode (4-phase collaborative flow), controversy gauge + emotional driver calibration, and anti-generation prohibitions**

## Performance

- **Duration:** 3 min
- **Started:** 2026-02-27T22:33:10Z
- **Completed:** 2026-02-27T22:36:27Z
- **Tasks:** 1/1
- **Files modified:** 1

## Accomplishments
- Completely rewrote hook/SKILL.md replacing AI-generation flow with coaching-first Build mode
- Build mode follows 4-phase flow: Phase A (Intent Discovery with conversational questions), Phase B (Template Selection with visible placeholders), Phase C (Author Fills In with explicit wait/redirect), Phase D (Calibration with controversy gauge and emotional driver analysis)
- Added Calibration Sub-Flow accessible from Browse/Search/Random modes with intent-before-evaluation protocol
- Added 6 explicit anti-generation NEVER prohibitions to prevent model from completing templates
- Embedded emotional driver to template category mapping as inline guidance in Phase B
- Preserved Browse/Search/Random modes with minimal changes (calibration added as optional next action)
- Preserved dual-search template discovery pattern (Glob both plugin and user directories)

## Task Commits

Each task was committed atomically:

1. **Task 1: Rewrite hook/SKILL.md with Build mode, calibration, and coaching-first flow** - `06978ac` (feat)

## Files Created/Modified
- `.claude/plugins/coach/skills/hook/SKILL.md` - Complete rewrite: coaching-first hook skill with Browse, Search, Random, Build modes, Calibration Sub-Flow, and anti-generation prohibitions (417 lines)

## Decisions Made
- **Build over Generate:** Renamed mode from "Generate" to "Build" throughout to signal collaboration rather than AI generation. "Build a hook together" in menu, not "Generate new hooks."
- **Calibration mandatory in Build, optional elsewhere:** Build mode always provides calibration (Phase D) because it is the core value proposition. Browse/Search/Random offer calibration as an optional next action to keep those modes lightweight.
- **Reflective calibration:** Safe is not worse than Spicy. Calibration reflects what the coach observes and asks if it matches the author's intent. No pushing toward "bolder" hooks.
- **6 NEVER statements:** Anti-generation prohibitions are explicit and strongly worded because they override the model's strongest impulse (completing templates with visible blanks).
- **Approximate mapping:** Emotional driver to template category mapping is guidance, not a rigid filter. A contrarian hook can trigger curiosity. The author may choose any template.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Hook calibration skill complete and ready for use
- Phase 15 (write rework) can reference calibration behavior established here
- All coaching infrastructure from Phase 12 confirmed working (coaching-principles.md, hook-calibration.md, engagement-checklist.md loaded by path reference)
- No blockers for subsequent phases

---
*Phase: 14-hook-calibration*
*Completed: 2026-02-27*
