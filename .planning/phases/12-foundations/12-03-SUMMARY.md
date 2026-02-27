---
phase: 12-foundations
plan: 03
subsystem: plugin-skills
tags: [setup, new-brand, upgrade, ideas-bank, drafts, plugin-versioning]

# Dependency graph
requires:
  - phase: 12-02
    provides: manifest v2 with ideas and drafts schemas, directory structure spec
provides:
  - setup skill upgrade path for existing brands (ideas/, drafts/ directories)
  - new-brand skill creates 5 subdirectories (samples, best-posts, proven-hooks, ideas, drafts)
  - plugin.json at version 3.0.0 signaling Milestone 2 breaking changes
affects: [13-ideas-bank, 15-write-rework, 17-distribution]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Idempotent upgrade pattern: mkdir -p + conditional .gitkeep for safe re-runs"
    - "Step 2.5 upgrade convention: non-destructive migration step between setup and summary"

key-files:
  created: []
  modified:
    - .claude/plugins/coach/skills/setup/SKILL.md
    - .claude/plugins/coach/skills/new-brand/SKILL.md
    - .claude/plugins/coach/.claude-plugin/plugin.json

key-decisions:
  - "Plugin version 3.0.0 signals Milestone 2 breaking schema changes (ideas bank, draft lifecycle)"
  - "Upgrade step (2.5) inserted between setup and summary rather than replacing existing steps"
  - ".gitkeep only in empty directories -- never overwrites existing content"

patterns-established:
  - "Upgrade step pattern: detect existing state, create missing structures, skip populated directories"

# Metrics
duration: 1min
completed: 2026-02-27
---

# Phase 12 Plan 03: Bootstrap Directories Summary

**Updated setup and new-brand skills with ideas/ and drafts/ directory creation, idempotent upgrade path for existing brands, plugin bumped to 3.0.0**

## Performance

- **Duration:** 1 min
- **Started:** 2026-02-27T21:28:05Z
- **Completed:** 2026-02-27T21:29:33Z
- **Tasks:** 2
- **Files modified:** 3

## Accomplishments
- Setup skill gains Step 2.5: upgrades existing brands with missing ideas/ and drafts/ directories using mkdir -p and conditional .gitkeep
- New-brand skill now creates 5 subdirectories (samples, best-posts, proven-hooks, ideas, drafts) with .gitkeep files
- Plugin version bumped from 2.0.0 to 3.0.0 with updated description reflecting Milestone 2 coaching focus
- Step 3 summary now lists coaching reference files alongside hook templates, frameworks, and playbooks

## Task Commits

Each task was committed atomically:

1. **Task 1: Update setup SKILL.md with upgrade step and coaching reference awareness** - `f7e413a` (feat)
2. **Task 2: Update new-brand SKILL.md and bump plugin.json to 3.0.0** - `e979c06` (feat)

## Files Created/Modified
- `.claude/plugins/coach/skills/setup/SKILL.md` - Added Step 2.5 (upgrade existing brands), updated Step 1 flow, added coaching references to Step 3
- `.claude/plugins/coach/skills/new-brand/SKILL.md` - Step 4 expanded from 3 to 5 directories with .gitkeep files
- `.claude/plugins/coach/.claude-plugin/plugin.json` - Version 2.0.0 to 3.0.0, updated description for coaching focus

## Decisions Made
- Plugin version 3.0.0 signals Milestone 2 breaking schema changes (ideas bank, draft lifecycle) -- major bump appropriate since directory structure changes are breaking for existing installs
- Upgrade step inserted as 2.5 (not replacing Step 2) to keep original setup flow intact while adding migration capability
- .gitkeep only added to empty directories -- protects users who already have content in ideas/ or drafts/

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- Phase 12 (Foundations) is now complete: coaching reference files (12-01), manifest v2 (12-02), bootstrap directories (12-03)
- Phase 13 (Ideas Bank) can proceed -- ideas/ directories will exist for both new and upgraded brands
- Phase 15 (Write Rework) can proceed -- drafts/ directories will exist for both new and upgraded brands
- Plugin version 3.0.0 ready for distribution updates in Phase 17

---
*Phase: 12-foundations*
*Completed: 2026-02-27*
