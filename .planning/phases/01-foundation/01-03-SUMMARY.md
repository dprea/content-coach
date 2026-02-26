---
phase: 01-foundation
plan: 03
subsystem: content
tags: [brand-profiles, voice, icp, golden-sentences, placeholders, brand-isolation]

# Dependency graph
requires: [01-01]
provides:
  - "Three brand profile files (agency, personal, freelance-dev) with structured placeholder content"
  - "Profile schema instantiated: Voice, Golden Sentences, ICP, Platform Preferences"
  - "Proven hooks directories co-located with each brand at content/brands/{name}/proven-hooks/"
affects: [02-content-library, 04-draft-write, 05-draft-edit, 06-draft-hook, 08-draft-idea]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Brand profile as single source of truth for voice, audience, and positioning"
    - "[PLACEHOLDER: ...] markers with instructive descriptions for user-provided content"
    - "Proven hooks co-located with brand (not shared) for voice isolation"

key-files:
  created:
    - content/brands/agency/profile.md
    - content/brands/personal/profile.md
    - content/brands/freelance-dev/profile.md
    - content/brands/agency/proven-hooks/.gitkeep
    - content/brands/personal/proven-hooks/.gitkeep
    - content/brands/freelance-dev/proven-hooks/.gitkeep
  modified:
    - CLAUDE.md
    - content/manifest.md

key-decisions:
  - "Proven hooks moved to brand directories (content/brands/{name}/proven-hooks/) -- they are brand-specific voice artifacts, not shared content"
  - "Personal brand profile includes note about potential future split into personal + fractional-cto brands"
  - "All profile content uses [PLACEHOLDER: ...] markers -- no fabricated brand voices or personas"

patterns-established:
  - "Brand profile structure: frontmatter (brand, tagline, platforms) + Voice + Golden Sentences + ICP + Platform Preferences"
  - "Instructive placeholder pattern: [PLACEHOLDER: specific guidance on what to fill in]"

# Metrics
duration: 10min
completed: 2026-02-26
---

# Phase 1 Plan 3: Brand Profiles Summary

**Three brand profile.md files (agency, personal, freelance-dev) with structured placeholder content for voice, golden sentences, ICP, and platform preferences; proven hooks relocated to per-brand directories**

## Performance

- **Duration:** 10 min (includes checkpoint pause for user review)
- **Started:** 2026-02-26T16:39Z
- **Completed:** 2026-02-26T16:49Z
- **Tasks:** 2 (1 auto + 1 checkpoint)
- **Files created:** 3 profiles + 3 proven-hooks directories

## Accomplishments

- Created brand profile files for agency, personal, and freelance-dev with complete structure matching manifest schema
- Each profile has instructive [PLACEHOLDER: ...] markers guiding the user on exactly what to fill in for each section
- User reviewed and approved the profile structure at checkpoint
- Proven hooks relocated from shared content/hooks/proven/ to per-brand content/brands/{name}/proven-hooks/ (structural change approved by user)

## Task Commits

Each task was committed atomically:

1. **Task 1: Create three brand profile files with placeholder content** - `d624cec` (feat)
2. **Task 2: Checkpoint -- user approved structure** - no commit (verification only)

**Related commit:** `3741bf3` - Proven hooks moved to brand directories (orchestrator commit based on user feedback)

## Files Created/Modified

- `content/brands/agency/profile.md` - Agency brand profile: B2B services, client work, case studies positioning with LinkedIn/newsletter focus
- `content/brands/personal/profile.md` - Personal/fractional CTO brand profile: thought leadership, tech leadership audience (includes future split note)
- `content/brands/freelance-dev/profile.md` - Freelance dev product brand profile: developer tools, freelance lifestyle, indie developer audience
- `content/brands/{agency,personal,freelance-dev}/proven-hooks/.gitkeep` - Per-brand proven hooks directories (via 3741bf3)
- `CLAUDE.md` - Updated proven hooks path reference (via 3741bf3)
- `content/manifest.md` - Updated proven hooks schema to reflect per-brand location (via 3741bf3)

## Decisions Made

- **Proven hooks co-located with brands:** User requested moving proven hooks from content/hooks/proven/ to content/brands/{name}/proven-hooks/. Proven hooks are brand-specific voice artifacts and belong with the brand for isolation. Generic hook content (templates, frameworks) stays at root level.
- **Personal brand future split noted:** The personal brand profile includes an explicit note about potential future split into personal + fractional-cto brands. Current structure accommodates this -- just create a new directory when ready.
- **Placeholder-only content:** All profiles use descriptive [PLACEHOLDER: ...] markers. No fabricated brand voices, golden sentences, or ICP details. The user provides real content; the system works with placeholders but output quality depends on real brand content.

## Deviations from Plan

None -- plan tasks executed exactly as written. The proven hooks relocation was a user-requested structural change handled by the orchestrator between checkpoint and continuation.

## Issues Encountered

None.

## User Setup Required

**Brand profiles need real content.** The profiles currently have placeholder content. For best output quality from content generation skills, the user should replace [PLACEHOLDER: ...] markers with:
- Voice tone and personality for each brand
- 3-5 golden sentences per brand (actual sentences capturing the brand voice)
- ICP details (who each brand writes for)
- Platform preferences (how writing differs across LinkedIn, newsletter, etc.)

The system works with placeholders, but generated content quality scales with profile completeness.

## Next Phase Readiness

- Phase 1 foundation is complete: directory structure, manifest, CLAUDE.md routing, skills, and brand profiles all in place
- All four draft skills can now load brand profiles via content/brands/{name}/profile.md
- Content library phases (2, 3) can populate brand-specific content directories
- User can fill in real brand content at any time -- profiles are ready for editing

---
*Phase: 01-foundation*
*Completed: 2026-02-26*
