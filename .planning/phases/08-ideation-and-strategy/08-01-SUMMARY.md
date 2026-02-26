---
phase: 08-ideation-and-strategy
plan: 01
subsystem: content-schema
tags: [funnel-stages, tofu, mofu, bofu, content-pillars, repurposing]

# Dependency graph
requires:
  - phase: 01-foundation
    provides: "Brand profile schema, manifest.md, brand directory structure"
provides:
  - "Content Pillars as required brand profile section in manifest schema"
  - "funnel_stage optional field in Writing Sample and Best-Post schemas"
  - "Funnel taxonomy reference file (TOFU/MOFU/BOFU definitions and mix guidance)"
  - "Repurpose map reference file (4 platform transformation rules)"
affects: [08-ideation-and-strategy-plan-02, idea-skill]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Reference file pattern: plain markdown knowledge docs consumed by skills at runtime"
    - "Schema extension pattern: optional fields added to existing frontmatter with backward compatibility"

key-files:
  created:
    - ".claude/plugins/draft/skills/idea/funnel-taxonomy.md"
    - ".claude/plugins/draft/skills/idea/repurpose-map.md"
  modified:
    - "content/manifest.md"
    - "content/brands/agency/profile.md"
    - "content/brands/personal/profile.md"
    - "content/brands/freelance-dev/profile.md"

key-decisions:
  - "Content Pillars section positioned between ICP and Platform Preferences in brand profiles"
  - "funnel_stage field is optional with backward compatibility -- existing samples without it remain valid"
  - "Funnel taxonomy and repurpose map are plain markdown (no frontmatter) -- reference files, not skill files"

patterns-established:
  - "Optional schema extension: new frontmatter fields added with backward compatibility note"
  - "Reference file pattern: knowledge docs in skill directory loaded on demand by SKILL.md"

# Metrics
duration: 2min
completed: 2026-02-26
---

# Phase 8 Plan 01: Ideation Schema Extensions Summary

**Content Pillars required section added to brand profile schema, funnel_stage field added to content file schemas, and TOFU/MOFU/BOFU taxonomy plus repurpose map created as idea skill reference files**

## Performance

- **Duration:** 2 min
- **Started:** 2026-02-26T18:38:53Z
- **Completed:** 2026-02-26T18:41:00Z
- **Tasks:** 2
- **Files modified:** 6

## Accomplishments
- Content Pillars added as required brand profile section in manifest schema and placeholder sections added to all 3 brand profiles
- funnel_stage optional field added to both Writing Sample and Best-Performing Post frontmatter schemas with backward compatibility
- Funnel taxonomy reference file with TOFU/MOFU/BOFU definitions, tagging criteria, and 40/40/20 recommended mix balance
- Repurpose map reference file with 4 platform transformation rules and repurposing principles

## Task Commits

Each task was committed atomically:

1. **Task 1: Update manifest schema and brand profiles with Content Pillars and funnel_stage** - `d286621` (feat)
2. **Task 2: Create funnel taxonomy and repurpose map supporting files** - `20a588b` (feat)

## Files Created/Modified
- `content/manifest.md` - Added Content Pillars to required sections, funnel_stage to sample and best-post schemas
- `content/brands/agency/profile.md` - Added ## Content Pillars placeholder section
- `content/brands/personal/profile.md` - Added ## Content Pillars placeholder section
- `content/brands/freelance-dev/profile.md` - Added ## Content Pillars placeholder section
- `.claude/plugins/draft/skills/idea/funnel-taxonomy.md` - TOFU/MOFU/BOFU stage definitions, tagging criteria, recommended mix
- `.claude/plugins/draft/skills/idea/repurpose-map.md` - 4 platform transformation rules with repurposing principles

## Decisions Made
- Content Pillars section positioned between ICP and Platform Preferences in brand profiles (follows logical flow: who they are -> what they talk about -> where they talk)
- funnel_stage field is optional with backward compatibility -- existing samples without it remain valid
- Funnel taxonomy and repurpose map are plain markdown reference files (no frontmatter) -- they are knowledge documents consumed by SKILL.md, not skills themselves

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- Schema extensions are in place for the idea skill (Plan 02) to consume
- All 3 brand profiles have Content Pillars placeholders ready for user to fill in
- funnel-taxonomy.md ready for SKILL.md to read in funnel analysis mode
- repurpose-map.md ready for SKILL.md to read in repurpose mode

---
*Phase: 08-ideation-and-strategy*
*Completed: 2026-02-26*
