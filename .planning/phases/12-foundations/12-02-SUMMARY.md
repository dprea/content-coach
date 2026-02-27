---
phase: 12-foundations
plan: 02
subsystem: content-schema
tags: [manifest, schema, ideas-bank, drafts, lifecycle, markdown]

# Dependency graph
requires:
  - phase: 01-10 (Milestone 1)
    provides: "Original manifest.md v1 with brand profile, sample, best-post, hook, framework, playbook, and proven-hook schemas"
provides:
  - "Idea Schema with 3-state lifecycle (raw/shaped/promoted-to-draft)"
  - "Extended Draft Schema with 4-state lifecycle (stub/in-progress/review/final) with backward compatibility"
  - "Updated directory structure documentation including ideas/ and drafts/ per brand"
affects: [13-ideas-bank, 15-write-rework, new-brand skill]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Append-only coaching logs in idea and draft files (dated H3 subsections)"
    - "Bidirectional linking between ideas and drafts (promoted_to / source_idea)"
    - "Status lifecycle progression for content artifacts"
    - "Backward compatibility mapping for schema evolution (draft -> in-progress)"

key-files:
  created: []
  modified:
    - ".claude/plugins/coach/content/manifest.md"

key-decisions:
  - "Idea source values: conversation | transcript | brain-dump | reaction | session -- covers all capture contexts"
  - "Draft backward compatibility: old status 'draft' maps to 'in-progress' rather than breaking existing files"
  - "Coaching history is append-only with dated H3 subsections -- preserves full coaching trail"

patterns-established:
  - "Schema versioning: bump version integer in manifest frontmatter on each schema change"
  - "Bidirectional linking: ideas link forward to drafts (promoted_to), drafts link back to ideas (source_idea)"
  - "Append-only coaching logs: both ideas (Coaching Notes) and drafts (Coaching History) use dated H3 subsections"

# Metrics
duration: 1min
completed: 2026-02-27
---

# Phase 12 Plan 02: Content Manifest v2 Summary

**Idea bank schema (3-state lifecycle) and extended draft schema (4-state lifecycle with backward compatibility) added to manifest.md, establishing stable contracts for Phases 13 and 15**

## Performance

- **Duration:** 1 min
- **Started:** 2026-02-27T21:23:21Z
- **Completed:** 2026-02-27T21:24:27Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Extended content manifest from v1 to v2 with two new schema sections
- Defined Idea Schema with required/optional frontmatter, Core Idea section, Coaching Notes, and 3-state status lifecycle (raw -> shaped -> promoted-to-draft)
- Defined Extended Draft Schema with required/optional frontmatter, Coaching History, 4-state status lifecycle (stub -> in-progress -> review -> final), and backward compatibility for old `status: draft`
- Updated Directory Structure table with ideas/ and drafts/ rows
- Updated "Adding a New Brand" instructions to include ideas/ and drafts/ directories

## Task Commits

Each task was committed atomically:

1. **Task 1: Update manifest.md with version bump, directory structure, and new schemas** - `0668ec4` (feat)

## Files Created/Modified
- `.claude/plugins/coach/content/manifest.md` - Content schema manifest bumped to v2 with Idea Schema and Extended Draft Schema sections

## Decisions Made
- Idea source enum covers 5 capture contexts: conversation, transcript, brain-dump, reaction, session
- Draft backward compatibility maps old `status: draft` to `in-progress` rather than requiring migration
- Both idea and draft schemas use append-only coaching logs with dated H3 subsections for full coaching trail preservation
- Bidirectional linking between ideas and drafts via promoted_to (forward) and source_idea (backlink)

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Manifest v2 provides stable schema contracts for Phase 13 (Ideas Bank) and Phase 15 (Write Rework)
- Ideas bank skills can reference the Idea Schema for file creation and validation
- Draft-related skills can reference the Extended Draft Schema for file creation and status management
- No blockers for subsequent plans in Phase 12

---
*Phase: 12-foundations*
*Completed: 2026-02-27*
