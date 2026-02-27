---
phase: 10-coach-command-registration
plan: 01
subsystem: plugin-registration
tags: [claude-code, plugin, settings, git-cleanup]

# Dependency graph
requires:
  - phase: 09-plugin-distribution-setup
    provides: "Plugin structure at .claude/plugins/coach/ with 11 skills, manifests, and distribution docs"
provides:
  - "enabledPlugins registration in .claude/settings.json for project-scoped plugin discovery"
  - "All stale draft references replaced with coach across 4 project files"
  - "Clean git index with 53 previously-deleted files formally removed"
affects: [11-community-plugin-submission]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "enabledPlugins directory-based registration in .claude/settings.json"

key-files:
  created:
    - ".claude/settings.json"
  modified:
    - ".claude/plugins/coach/.claude-plugin/plugin.json"
    - ".claude/plugins/coach/skills/setup/SKILL.md"
    - "CHANGELOG.md"
    - "README.md"

key-decisions:
  - "enabledPlugins uses directory type with path to plugin root (MEDIUM confidence format -- Plan 02 will test with --plugin-dir fallback)"

patterns-established:
  - "Project-scoped plugin registration via .claude/settings.json enabledPlugins entry"

# Metrics
duration: 2min
completed: 2026-02-27
---

# Phase 10 Plan 01: Coach Plugin Registration Summary

**enabledPlugins registration in settings.json, 15 stale draft-to-coach reference fixes across 4 files, and 53 orphaned files formally removed from git**

## Performance

- **Duration:** 2 min
- **Started:** 2026-02-27T17:59:45Z
- **Completed:** 2026-02-27T18:01:34Z
- **Tasks:** 2
- **Files modified:** 5 modified + 53 deleted

## Accomplishments

- Created `.claude/settings.json` with enabledPlugins entry registering the coach plugin for project-scoped discovery
- Fixed 15 stale "draft" references across plugin.json (2), setup/SKILL.md (2), CHANGELOG.md (1), and README.md (8 changes plus 2 placeholder fixes)
- Formally removed 53 tracked-but-deleted files from git: old draft plugin (18), CLAUDE.md, voice-guide.md, and pre-made content directories (33)

## Task Commits

Each task was committed atomically:

1. **Task 1: Register plugin and fix stale draft references** - `30fc1c6` (feat)
2. **Task 2: Formally git rm all tracked-but-deleted files** - `c1eb165` (chore)

## Files Created/Modified

- `.claude/settings.json` - New file: plugin registration with enabledPlugins entry for coach
- `.claude/plugins/coach/.claude-plugin/plugin.json` - Fixed homepage/repository placeholders (draft-plugin -> coach-plugin)
- `.claude/plugins/coach/skills/setup/SKILL.md` - Fixed description and body text (draft plugin -> coach plugin)
- `CHANGELOG.md` - Fixed plugin path reference (plugins/draft -> plugins/coach)
- `README.md` - Fixed title, quick start, storage model, dual-search, and development sections (8 changes)
- 53 files deleted from git tracking (old draft plugin, CLAUDE.md, voice-guide.md, pre-made content)

## Decisions Made

- enabledPlugins uses `{ "type": "directory", "path": ".claude/plugins/coach" }` format (MEDIUM confidence from Phase 10 research -- Plan 02 will test with `--plugin-dir` CLI flag as fallback)
- README "draft" references as gerunds/nouns (drafting, drafts, draft as piece of writing) intentionally preserved -- only plugin name/path references changed

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- Plugin is registered in settings.json -- ready for Plan 02 functional testing
- If `enabledPlugins` directory format doesn't work at runtime, fallback to `--plugin-dir .claude/plugins/coach` CLI flag
- Git status is clean (no more " D" noise from orphaned files)
- All project files consistently reference "coach" (not "draft")

---
*Phase: 10-coach-command-registration*
*Completed: 2026-02-27*
