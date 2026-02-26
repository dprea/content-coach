---
phase: 04-core-writing-skill
plan: 02
subsystem: skills
tags: [writing-workflow, hooks, voice-matching, anti-template, linkedin, newsletter]

# Dependency graph
requires:
  - phase: 01-foundation
    provides: "Brand profiles, directory structure, manifest schemas"
  - phase: 02-content-library
    provides: "Writing samples and best-posts skills for voice calibration"
  - phase: 03-hook-database
    provides: "Hook templates and proven hooks for hook selection flow"
provides:
  - "Full /draft:write 7-step writing workflow skill"
  - "Inline hook selection with 3 paths (provide, browse, generate)"
  - "Anti-template drafting rules (golden sentence anchoring, AI-tell avoidance)"
  - "Platform-aware formatting via supporting guide files"
affects: [05-edit-skill, 06-hook-skill, 08-funnel-tracking]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Multi-step generative skill pattern (7 steps vs collection skills' 5-6 steps)"
    - "Inline hook selection rather than skill delegation"
    - "Anti-template rules embedded in drafting step, not post-hoc polish"
    - "Platform formatting via selectively-loaded supporting files"

key-files:
  created: []
  modified:
    - ".claude/plugins/draft/skills/write/SKILL.md"

key-decisions:
  - "Hook selection is inline (3 paths) rather than delegating to /draft:hook stub"
  - "Anti-template rules live in Step 5 (drafting), not a separate polish pass"
  - "Platform guides loaded selectively -- only the target platform's guide is read"
  - "Drafts presented in conversation, not auto-saved -- user explicitly requests file save"

patterns-established:
  - "Generative skill pattern: load context -> collect inputs -> generate -> format -> iterate"
  - "Graceful degradation: missing samples, best-posts, hook templates, proven hooks all handled with continue + suggest"
  - "Placeholder detection: Grep for [PLACEHOLDER: markers in profile before generating content"

# Metrics
duration: 2min
completed: 2026-02-26
---

# Phase 4 Plan 2: Write Skill Summary

**Full 7-step /draft:write workflow replacing 19-line stub -- hook selection, anti-template drafting, and platform formatting via supporting guides**

## Performance

- **Duration:** 2 min
- **Started:** 2026-02-26T18:26:20Z
- **Completed:** 2026-02-26T18:27:57Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Replaced 19-line write skill stub with 207-line full writing workflow
- Built 3-path inline hook selection (provide own, browse proven/templates, generate for topic)
- Embedded 7 anti-template rules directly in the drafting step (golden sentence anchoring, AI-tell phrase avoidance, sentence structure variation, formula breaking, sample mirroring, single-reader address, specificity)
- Platform formatting delegates to linkedin-guide.md and newsletter-guide.md (loaded selectively)
- Graceful degradation for all optional content (samples, best-posts, proven hooks, templates)

## Task Commits

Each task was committed atomically:

1. **Task 1: Rewrite write skill SKILL.md with full 7-step workflow** - `c033f59` (feat)

## Files Created/Modified
- `.claude/plugins/draft/skills/write/SKILL.md` - Full /draft:write 7-step writing workflow (207 lines, replacing 19-line stub)

## Decisions Made
- Hook selection is inline with 3 paths rather than delegating to /draft:hook (which is still a stub) -- this makes the write skill self-contained
- Anti-template rules are embedded in Step 5 (drafting), not a separate polish step -- voice matching happens during generation, not after
- Platform guides are loaded selectively (only the target platform's guide) to keep context focused
- Drafts are presented in conversation for iteration; file saving is opt-in when user approves

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- The /draft:write skill is complete and ties together all prior phases (brand profiles, writing samples, best-posts, hook templates, proven hooks)
- Ready for Phase 4 Plan 3 (if any) or next phase
- Supporting files (linkedin-guide.md, newsletter-guide.md) already exist from Plan 01
- The /draft:edit and /draft:hook skills remain stubs for future phases

---
*Phase: 04-core-writing-skill*
*Completed: 2026-02-26*
