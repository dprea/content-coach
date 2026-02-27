---
phase: 12-foundations
plan: 01
subsystem: coaching
tags: [coaching, anti-ai-ism, engagement, hooks, content-quality]

# Dependency graph
requires:
  - phase: 10-coach-command-registration
    provides: Working plugin with registered coaching skills
provides:
  - Coaching stance rules (peer-coach tone, questions-first, phrase-level suggestions)
  - Anti-AI-ism pattern list (23 vocabulary, 6 phrase, 6 structural patterns)
  - Engagement evaluation checklist (5 dimensions with coaching questions)
  - Hook calibration guide (controversy gauge, emotional drivers, calibration flow)
affects: [13-idea-coaching, 14-hook-calibration, 15-write-coaching, 16-edit-coaching, 17-conversational-coaching]

# Tech tracking
tech-stack:
  added: []
  patterns: [coaching-principles-loading, engagement-evaluation, hook-calibration-flow]

key-files:
  created:
    - .claude/plugins/coach/content/coaching/coaching-principles.md
    - .claude/plugins/coach/content/coaching/engagement-checklist.md
    - .claude/plugins/coach/content/coaching/hook-calibration.md
  modified: []

key-decisions:
  - "Anti-AI-ism patterns organized into 3 confidence tiers: vocabulary tells (HIGH), phrase tells (HIGH), structural patterns (MEDIUM)"
  - "Extensibility built into pattern list with explicit instructions for adding new entries"
  - "Engagement checklist uses markdown checkbox format for actionable evaluation"

patterns-established:
  - "Coaching reference file pattern: shared methodology files loaded by path from any skill"
  - "Anti-AI-ism detection: gentle observation model (flag, explain why, suggest alternative)"
  - "Hook calibration: establish author intent before evaluating"

# Metrics
duration: 3min
completed: 2026-02-27
---

# Phase 12 Plan 01: Coaching Reference Files Summary

**Three shared coaching methodology files: peer-coach stance with 6 tone rules, extensible anti-AI-ism pattern list (35 patterns across 3 tiers), 5-dimension engagement checklist, and hook calibration guide with controversy gauge and emotional drivers**

## Performance

- **Duration:** 3 min
- **Started:** 2026-02-27T21:22:32Z
- **Completed:** 2026-02-27T21:25:15Z
- **Tasks:** 2
- **Files created:** 3

## Accomplishments
- Created coaching-principles.md with 6 peer-coach stance rules and 35-entry anti-AI-ism pattern list across 3 confidence-tiered categories
- Created engagement-checklist.md with 5 evaluation dimensions (Open Loops, Tension, CTA, Comment-Driving, ICP Resonance) containing 22 checklist items
- Created hook-calibration.md with 4-level controversy gauge, 6 emotional drivers with examples, and calibration questions for establishing author intent

## Task Commits

Each task was committed atomically:

1. **Task 1: Create coaching-principles.md** - `7ca38aa` (feat)
2. **Task 2: Create engagement-checklist.md and hook-calibration.md** - `4595e2a` (feat)

## Files Created/Modified
- `.claude/plugins/coach/content/coaching/coaching-principles.md` - Coaching stance rules and extensible anti-AI-ism pattern list (vocabulary tells, phrase tells, structural patterns)
- `.claude/plugins/coach/content/coaching/engagement-checklist.md` - 5-dimension engagement evaluation with checklist items and coaching questions
- `.claude/plugins/coach/content/coaching/hook-calibration.md` - Controversy gauge (safe/warm/hot/spicy), emotional drivers (6 types), and calibration flow

## Decisions Made
- Anti-AI-ism patterns organized into 3 confidence tiers: vocabulary tells (HIGH, 23 entries), phrase tells (HIGH, 6 entries), structural patterns (MEDIUM, 6 entries)
- Each pattern includes the tell, why it flags as AI, and a human alternative or coaching response
- Extensibility instructions included so the list grows as new AI model tics emerge
- Engagement checklist uses markdown checkbox format for actionable step-by-step evaluation
- Hook calibration establishes author intent before any evaluation via upfront calibration questions

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- All three coaching reference files ready for loading by downstream skill rewrites (Phases 13-17)
- coaching-principles.md loadable at `.claude/plugins/coach/content/coaching/coaching-principles.md`
- engagement-checklist.md loadable at `.claude/plugins/coach/content/coaching/engagement-checklist.md`
- hook-calibration.md loadable at `.claude/plugins/coach/content/coaching/hook-calibration.md`
- Phase 12 Plan 02 (schema extensions) and Plan 03 (setup/bootstrap updates) can proceed

---
*Phase: 12-foundations*
*Completed: 2026-02-27*
