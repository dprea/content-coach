---
phase: 18-metadata-and-structure-cleanup
plan: 02
subsystem: infra
tags: [marketplace, plugin-manifest, repo-layout, json]

# Dependency graph
requires:
  - phase: 18-01
    provides: "Initial .gitignore, placeholder fills, plugin files at plugins/coach/"
provides:
  - "Marketplace-as-repo directory layout with plugin at plugins/coach/"
  - "Marketplace manifest at .claude-plugin/marketplace.json with version 3.1.0"
  - "Plugin manifest with homepage and repository metadata"
  - "Previously-untracked skill files, content frameworks, and hook templates now committed"
affects: [19-path-resolution, 20-validation]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Marketplace-as-repo: .claude-plugin/marketplace.json at repo root, plugins/ directory for plugin subdirectories"
    - "Plugin source path convention: ./plugins/coach in marketplace.json"

key-files:
  created:
    - ".claude-plugin/marketplace.json"
    - "plugins/coach/skills/add-best-post/SKILL.md"
    - "plugins/coach/skills/add-proven-hook/SKILL.md"
    - "plugins/coach/skills/add-sample/SKILL.md"
    - "plugins/coach/skills/edit-brand/SKILL.md"
    - "plugins/coach/skills/list-brands/SKILL.md"
    - "plugins/coach/skills/write/linkedin-guide.md"
    - "plugins/coach/skills/write/newsletter-guide.md"
    - "plugins/coach/content/frameworks/formulas/*.md (10 files)"
    - "plugins/coach/content/frameworks/playbooks/*.md (2 files)"
    - "plugins/coach/content/hooks/templates/*.md (8 files)"
  modified:
    - ".claude-plugin/marketplace.json"
    - "plugins/coach/.claude-plugin/plugin.json"

key-decisions:
  - "Marketplace manifest at repo root .claude-plugin/ (marketplace-as-repo pattern)"
  - "Source path ./plugins/coach relative to repo root"
  - "Version 3.1.0 across both manifests"

patterns-established:
  - "Marketplace-as-repo layout: repo IS the marketplace, plugins live in plugins/ subdirectory"

# Metrics
duration: 4min
completed: 2026-02-27
---

# Phase 18 Plan 02: Repo-root Layout and Manifest Updates Summary

**Restructured repo to marketplace-as-repo layout with plugin at plugins/coach/, marketplace at .claude-plugin/, and both manifests updated to v3.1.0 with homepage/repository metadata**

## Performance

- **Duration:** 4 min
- **Started:** 2026-02-28T02:26:37Z
- **Completed:** 2026-02-28T02:30:52Z
- **Tasks:** 2
- **Files modified:** 30

## Accomplishments
- Established marketplace-as-repo directory layout with .claude-plugin/marketplace.json at repo root and plugin at plugins/coach/
- Committed 28 previously-untracked files: 5 skill directories, 10 writing formulas, 2 platform playbooks, 8 hook templates, 2 writing guides
- Updated marketplace.json with homepage, repository, source path ./plugins/coach, and version 3.1.0
- Updated plugin.json with homepage and repository fields
- Removed stale .claude/plugins/ directory (only .claude/settings.json remains)

## Task Commits

Each task was committed atomically:

1. **Task 1: Move plugin directory and marketplace manifest to repo-root layout** - `6169fc9` (feat)
2. **Task 2: Update marketplace.json and plugin.json with version and metadata** - `3950c73` (feat)

## Files Created/Modified
- `.claude-plugin/marketplace.json` - Marketplace manifest with v3.1.0, homepage, repository, source ./plugins/coach
- `plugins/coach/.claude-plugin/plugin.json` - Plugin manifest with homepage, repository
- `plugins/coach/skills/add-best-post/SKILL.md` - Previously-untracked skill (now committed)
- `plugins/coach/skills/add-proven-hook/SKILL.md` - Previously-untracked skill (now committed)
- `plugins/coach/skills/add-sample/SKILL.md` - Previously-untracked skill (now committed)
- `plugins/coach/skills/edit-brand/SKILL.md` - Previously-untracked skill (now committed)
- `plugins/coach/skills/list-brands/SKILL.md` - Previously-untracked skill (now committed)
- `plugins/coach/skills/write/linkedin-guide.md` - LinkedIn writing guide (now committed)
- `plugins/coach/skills/write/newsletter-guide.md` - Newsletter writing guide (now committed)
- `plugins/coach/content/frameworks/formulas/*.md` - 10 writing formula files (now committed)
- `plugins/coach/content/frameworks/playbooks/*.md` - 2 platform playbooks (now committed)
- `plugins/coach/content/hooks/templates/*.md` - 8 hook template files (now committed)

## Decisions Made
- Used marketplace-as-repo layout pattern: .claude-plugin/ at repo root, plugins/ subdirectory for plugins
- marketplace.json source field set to ./plugins/coach (relative to repo root)
- Version 3.1.0 used in both manifests for consistency

## Deviations from Plan

None - plan executed exactly as written.

Note: The plugin files were already at plugins/coach/ in git history (from plan 18-01), but the working tree still had them at .claude/plugins/coach. The physical cleanup of .claude/plugins/ and staging of previously-untracked files (frameworks, hooks, extra skills) were the primary new work.

## Issues Encountered
- The root .gitignore has a `content/` pattern (from plan 18-01 to ignore user data) that also matches `plugins/coach/content/`. Required `git add -f` for the already-tracked content files. This gitignore pattern should be reviewed in a future plan to avoid blocking plugin-bundled content from being tracked.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- Repo layout is now marketplace-standard: ready for path resolution work (Phase 19) and validation (Phase 20)
- The .gitignore `content/` pattern may need refinement to distinguish user content from plugin-bundled content -- flagged for Phase 19/20 attention
- 41 plugin files now tracked at plugins/coach/, 11 skills intact

---
*Phase: 18-metadata-and-structure-cleanup*
*Completed: 2026-02-27*
