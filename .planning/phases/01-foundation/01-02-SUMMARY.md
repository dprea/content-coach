---
phase: 01-foundation
plan: 02
subsystem: routing
tags: [claude-md, skills, voice-guide, slash-commands, persona, brand-isolation]

# Dependency graph
requires: [01-01]
provides:
  - "CLAUDE.md root prompt: content coaching persona with brand list and skill routing"
  - "Voice-guide rule: unconditional brand isolation enforcement"
  - "Four skeleton SKILL.md files registered for slash-command autocomplete"
  - "Naming convention established: draft-{write,hook,edit,idea} with hyphen separators"
affects: [01-03, 02-content-library, 03-hooks, 04-draft-write, 05-draft-edit, 06-draft-hook, 08-draft-idea]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "CLAUDE.md as persona and routing layer (under 100 lines)"
    - "SKILL.md frontmatter with name, description, argument-hint, allowed-tools"
    - "Unconditional rule files via description-only frontmatter (no paths:)"
    - "Brand profile loaded on-demand by skills, not imported into CLAUDE.md"

key-files:
  created:
    - CLAUDE.md
    - .claude/rules/voice-guide.md
    - .claude/skills/draft-write/SKILL.md
    - .claude/skills/draft-hook/SKILL.md
    - .claude/skills/draft-edit/SKILL.md
    - .claude/skills/draft-idea/SKILL.md
  modified: []

key-decisions:
  - "CLAUDE.md uses path patterns (not @imports) to reference brand profiles -- profiles load on demand"
  - "Voice-guide rule loads unconditionally via description-only frontmatter"
  - "Skill names use hyphens (draft-write) not colons (draft:write) -- colons reserved for plugin namespacing"
  - "SKILL.md descriptions include trigger words for auto-invocation routing"

patterns-established:
  - "SKILL.md skeleton pattern: frontmatter (name, description, argument-hint, allowed-tools) + stub steps"
  - "Step 1 convention: Load brand context via Read content/brands/$ARGUMENTS[0]/profile.md"
  - "Unconditional rule file pattern: description frontmatter only, no paths filter"

# Metrics
duration: 2min
completed: 2026-02-26
---

# Phase 1 Plan 2: CLAUDE.md Routing and Skills Summary

**57-line CLAUDE.md setting content coaching persona with 3 brands, 4 skill commands, 6 behavioral rules, and file structure reference; plus unconditional voice-guide rule and 4 skeleton SKILL.md files for slash-command autocomplete**

## Performance

- **Duration:** 2 min
- **Started:** 2026-02-26T16:39:41Z
- **Completed:** 2026-02-26T16:41:13Z
- **Tasks:** 2
- **Files created:** 6

## Accomplishments

- CLAUDE.md (57 lines): content coaching persona, 3-brand table, 4-skill command table, 6 behavioral rules, file structure reference
- Voice-guide rule: unconditional brand isolation enforcement with golden sentence anchoring and /clear suggestion
- Four skeleton SKILL.md files: draft-write (Phase 4), draft-hook (Phase 6), draft-edit (Phase 5), draft-idea (Phase 8)
- Each skill has descriptive frontmatter with trigger words for Claude's auto-invocation routing
- All skills reference brand profile loading via $ARGUMENTS[0] path pattern

## Task Commits

Each task was committed atomically:

1. **Task 1: Create CLAUDE.md and voice-guide rule** - `b807f1c` (feat)
2. **Task 2: Create four skeleton SKILL.md files** - `87ef328` (feat)

## Files Created/Modified

- `CLAUDE.md` - Root prompt: content coaching persona, brand list, skill routing, behavioral rules, file structure reference (57 lines)
- `.claude/rules/voice-guide.md` - Unconditional voice isolation rules: load profile before generating, never blend voices, golden sentence anchoring, /clear suggestion (16 lines)
- `.claude/skills/draft-write/SKILL.md` - Skeleton skill for content writing workflow (Phase 4), takes [brand] [platform]
- `.claude/skills/draft-hook/SKILL.md` - Skeleton skill for hook browsing and generation (Phase 6), takes [brand]
- `.claude/skills/draft-edit/SKILL.md` - Skeleton skill for draft critique and editing (Phase 5), takes [brand]
- `.claude/skills/draft-idea/SKILL.md` - Skeleton skill for content ideation (Phase 8), takes [brand]

## Decisions Made

- **Path patterns over @imports:** CLAUDE.md references brand profiles via path patterns (`content/brands/{name}/profile.md`) rather than @path imports. Profiles are loaded on demand by skills, preventing CLAUDE.md from growing as brands are added.
- **Unconditional voice-guide:** The voice-guide rule uses `description:` frontmatter only (no `paths:` filter), so it loads for every interaction. Brand isolation is a universal concern, not context-dependent.
- **Hyphen naming convention:** Skills use `draft-write` not `draft:write`. Colons are reserved for plugin namespacing in Claude Code's skill system.
- **Trigger-word descriptions:** Each SKILL.md description includes specific trigger words (e.g., "post, article, newsletter" for draft-write) so Claude can auto-invoke the right skill based on user intent.

## Deviations from Plan

None -- plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None -- no external service configuration required.

## Next Phase Readiness

- Plan 01-03 can now create brand profile.md files referenced by CLAUDE.md and the skills
- Phase 2+ skills can build on the skeleton SKILL.md files, replacing stub steps with full workflows
- Voice-guide rule is active and will enforce brand isolation as soon as brand profiles exist

---
*Phase: 01-foundation*
*Completed: 2026-02-26*
