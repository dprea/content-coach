---
phase: 13-idea-coaching-ideas-bank
plan: 01
subsystem: coaching
tags: [coaching, ideation, ideas-bank, discovery, transcript-mining, persistence, crud]

# Dependency graph
requires:
  - phase: 12-foundations
    provides: "Manifest v2 idea/draft schemas, coaching-principles.md, ideas/ and drafts/ directories per brand, plugin v3.0.0"
provides:
  - "Coaching-first idea skill with 3 modes (Discovery, Transcript Mining, Ideas Bank Browser)"
  - "Ideas bank CRUD (create via Write, update via Edit, read via Glob+Read)"
  - "Proactive idea surfacing at session start"
  - "Idea shaping sub-flow with status lifecycle (raw -> shaped)"
  - "Idea-to-draft promotion with bidirectional linking (promoted_to + source_idea)"
  - "Anti-generation prohibitions overriding default model completion behavior"
affects: [15-write-rework, 14-hook-calibration, 16-cross-session-memory]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Coaching-first discovery flow: Phase A (open questions) -> B (dig deeper) -> C (capture/reflect) -> D (save)"
    - "Frontmatter-only reads for list views to prevent context bloat"
    - "Proactive surfacing pattern: count + 2-3 most recent before mode selection"
    - "Bidirectional file linking: idea promoted_to -> draft, draft source_idea -> idea"
    - "Slug generation: lowercase, hyphens, strip non-alphanumeric, 50-char truncate, dedup with -2/-3"

key-files:
  created: []
  modified:
    - ".claude/plugins/coach/skills/idea/SKILL.md"

key-decisions:
  - "Removed old Mode 3 (funnel mix) and Mode 4 (repurpose content) from idea skill -- neither fits coaching-first ideation scope"
  - "Coaching principles loaded once at Step 0 (not repeatedly) -- 85-line file loaded once and applied throughout"
  - "Discovery questions presented as a pool (not a menu) -- coach picks 1-2 contextually"
  - "Transcript mining surfaces moments as observations, not finished ideas -- author decides which matter"
  - "Shaping sub-flow is responsive to the idea, not a rigid checklist -- follow the author's energy"

patterns-established:
  - "Coaching-first skill structure: Step 0 (load principles) -> Steps 1-2 (resolve/load brand) -> Step 3 (proactive surfacing) -> Step 4 (mode selection) -> Modes"
  - "Anti-generation prohibitions as explicit NEVER statements to override model defaults"
  - "Reflecting vs generating: Phase C captures named versions of what the author said, not AI-generated ideas"

# Metrics
duration: 2min
completed: 2026-02-27
---

# Phase 13 Plan 01: Idea Coaching + Ideas Bank Summary

**Coaching-first idea skill rewrite with 3 modes (Discovery, Transcript Mining, Ideas Bank Browser), ideas bank CRUD, proactive surfacing, shaping sub-flow, and idea-to-draft promotion with bidirectional linking**

## Performance

- **Duration:** 2 min
- **Started:** 2026-02-27T21:54:46Z
- **Completed:** 2026-02-27T21:57:29Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Completely rewrote idea/SKILL.md from 4-mode AI-generates-ideas model to 3-mode coaching-first model (397 lines)
- Mode 1 (Discovery Coaching) uses Phase A/B/C/D interaction model with explicit anti-generation prohibitions
- Mode 2 (Transcript Mining) reframed as coached extraction -- surfaces moments for author to react to
- Mode 3 (Ideas Bank Browser) with frontmatter-only reads, filter support, and view/shape/promote actions
- Added Step 0 (coaching principles load) and Step 3 (proactive idea surfacing with count and 2-3 most recent)
- Added shaping sub-flow with status lifecycle updates and dated coaching notes append
- Added promotion flow creating bidirectionally linked idea + draft files
- Removed old Modes 3 (funnel mix) and 4 (repurpose content) entirely

## Task Commits

Each task was committed atomically:

1. **Task 1: Rewrite idea/SKILL.md as coaching-first skill** - `050e932` (feat)

## Files Created/Modified
- `.claude/plugins/coach/skills/idea/SKILL.md` - Complete rewrite: coaching-first ideation with 3 modes, ideas bank CRUD, proactive surfacing, shaping, promotion

## Decisions Made
- Removed old Mode 3 (funnel mix) and Mode 4 (repurpose content) -- these are analytical/transformation functions, not ideation coaching. funnel-taxonomy.md and repurpose-map.md remain on disk but are not referenced.
- Did not load funnel-taxonomy.md during shaping -- TOFU/MOFU/BOFU concepts are referenced conversationally from general knowledge, avoiding overhead of loading a file for a single optional tag.
- Coaching principles loaded once at Step 0, not per-interaction -- the 85-line file is internalized at session start.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- idea/SKILL.md is fully rewritten and ready for use
- Ideas bank CRUD operations depend on Write and Edit tools being available (added to allowed-tools)
- Promotion flow creates stub drafts that `/coach:write` (Phase 15) will fill in
- Phase 13-02 (if planned) can build on this foundation for additional idea skill features
- Hook calibration (Phase 14) and write rework (Phase 15) can proceed -- both reference ideas bank patterns established here

---
*Phase: 13-idea-coaching-ideas-bank*
*Completed: 2026-02-27*
