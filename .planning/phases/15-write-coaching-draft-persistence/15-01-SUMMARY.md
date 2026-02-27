---
phase: 15-write-coaching-draft-persistence
plan: 01
subsystem: coaching
tags: [write-skill, section-by-section-coaching, draft-persistence, session-resumption, reaction-post]

# Dependency graph
requires:
  - phase: 12-foundations
    provides: coaching-principles.md, engagement-checklist.md, hook-calibration.md, manifest v2 with draft schema
  - phase: 13-idea-coaching-ideas-bank
    provides: idea schema with promoted_to field, source_idea backlink pattern
  - phase: 14-hook-calibration
    provides: hook skill Build mode pattern, anti-generation prohibitions pattern, controversy gauge
provides:
  - Coaching-first write skill with section-by-section coaching (hook, body, CTA)
  - Draft persistence with lifecycle states (stub, in-progress, review, final) and coaching history
  - Session resumption from in-progress drafts with context restoration
  - Reaction Post Mode for standalone post + authentic comment coaching
  - Intent establishment (emotion + goal) before writing with alignment evaluation throughout
affects: [16-edit-rework, 17-distribution]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Section-by-section coaching: author writes each section, coach evaluates with phrase-level suggestions"
    - "Progressive auto-save: draft file updated after each section without asking"
    - "Session resumption: detect in-progress drafts at session start, restore context from coaching history"
    - "Reaction Post Mode: standalone post + authentic comment as a variant of the standard writing flow"
    - "Anti-generation prohibitions: 6 NEVER statements to override model defaults"

key-files:
  created: []
  modified:
    - ".claude/plugins/coach/skills/write/SKILL.md"

key-decisions:
  - "Complete rewrite over incremental edit: old skill's Step 5 was generation-first, requiring full replacement rather than patching"
  - "Hook coaching lighter than /coach:hook: brief calibration in write flow, deep hook work in dedicated hook skill"
  - "Coaching history as summary not transcript: 5-10 lines per session for scannable resumption context"
  - "Voice rules transformed to evaluation criteria: same knowledge applied to judge author's writing instead of producing content"
  - "Comment coaching evaluates authenticity: flags generic engagement phrases, requires specificity and substance"

patterns-established:
  - "Write skill coaching flow: Step 0 (principles) -> Step 1 (brand) -> Step 2 (context + draft detection) -> Step 3 (intent) -> Steps 4-6 (section coaching) -> Step 7 (full evaluation) -> Step 8 (save + history)"
  - "Draft file progressive save: create as stub at intent, update to in-progress at first section, auto-save each section"
  - "Session resumption protocol: glob drafts, read frontmatter only, present resumable, restore context from coaching history, jump to appropriate step"

# Metrics
duration: 4min
completed: 2026-02-27
---

# Phase 15 Plan 01: Write Coaching + Draft Persistence Summary

**Coaching-first write skill with section-by-section hook/body/CTA coaching, draft persistence with lifecycle states and coaching history, session resumption, and reaction post mode**

## Performance

- **Duration:** 4 min
- **Started:** 2026-02-27T23:06:33Z
- **Completed:** 2026-02-27T23:11:14Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Completely rewrote write/SKILL.md from generation-first (AI drafts the post) to coaching-first (author writes each section, coach evaluates)
- Added draft persistence with manifest v2 Extended Draft Schema, lifecycle states (stub/in-progress/review/final), and append-only coaching history
- Added session resumption that detects in-progress drafts at session start, restores context from coaching history, and jumps to the appropriate step
- Added Reaction Post Mode that coaches both a standalone post and an authentic comment on the original
- Added 6 explicit NEVER prohibitions to prevent the model from reverting to generation behavior
- Transformed voice and anti-template rules from generation instructions to evaluation criteria
- Added intent establishment (emotion + goal) before any writing, with alignment evaluation throughout all coaching steps

## Task Commits

Each task was committed atomically:

1. **Task 1: Rewrite write/SKILL.md with coaching-first section-by-section flow** - `0ad8fa5` (feat)

## Files Created/Modified
- `.claude/plugins/coach/skills/write/SKILL.md` - Complete rewrite: 438-line coaching-first section-by-section writing skill with draft persistence, session resumption, reaction post mode, and anti-generation prohibitions

## Decisions Made
- **Complete rewrite over incremental edit:** The old skill's Step 5 literally said "Generate the full draft" -- patching individual sections would have left generation assumptions throughout. A full replacement ensures clean coaching-first semantics.
- **Hook coaching lighter than /coach:hook:** The write skill provides brief calibration (controversy gauge, emotional driver, 2-3 sentences). Deep hook work (full Build mode with 4 phases) lives in the dedicated hook skill. This avoids scope creep within the writing flow.
- **Coaching history as summary:** Each session entry is 5-10 lines covering intent, per-section coaching notes, and next steps. This is enough for session resumption without bloating the draft file.
- **Voice rules as evaluation criteria:** The same voice knowledge (golden sentences, AI-tell detection, sentence variation) now evaluates the author's writing rather than governing content production. The rules are preserved but reframed.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Write skill fully rewritten and committed
- Draft persistence infrastructure ready (schema defined in manifest v2, skill creates/updates files)
- Session resumption operational (detects drafts, reads coaching history, restores context)
- Reaction Post Mode ready for post + comment pairing
- Ready for Phase 16 (edit rework) which can reference write skill patterns

---
*Phase: 15-write-coaching-draft-persistence*
*Completed: 2026-02-27*
