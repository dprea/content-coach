---
phase: 04-core-writing-skill
plan: 01
subsystem: skills
tags: [linkedin, newsletter, formatting, platform-guides, write-skill]

# Dependency graph
requires:
  - phase: 01-foundation
    provides: "Plugin directory structure and SKILL.md stub for write skill"
provides:
  - "LinkedIn platform formatting guide (210-char fold, 3,000-char limit, short paragraphs)"
  - "Newsletter platform formatting guide (subject line, sections, 600-1,200 words, sign-off)"
affects: [04-core-writing-skill, write-skill-workflow]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Platform-specific supporting files loaded selectively by SKILL.md"
    - "Reference doc format: H1 title, numbered Structure section, rules section, conventions section, verification checklist"

key-files:
  created:
    - ".claude/plugins/draft/skills/write/linkedin-guide.md"
    - ".claude/plugins/draft/skills/write/newsletter-guide.md"
  modified: []

key-decisions:
  - "LinkedIn guide uses checkbox verification checklist for post-generation quality checks"
  - "Newsletter guide includes tone comparison section to highlight differences from LinkedIn"

patterns-established:
  - "Platform guide pattern: each platform gets its own supporting file in the skill directory, loaded only when that platform is the target"
  - "Verification checklist pattern: every platform guide ends with a post-generation checklist"

# Metrics
duration: 2min
completed: 2026-02-26
---

# Phase 4 Plan 1: Platform Formatting Guides Summary

**LinkedIn and newsletter formatting guides as progressive-disclosure supporting files for the write skill -- 210-char fold, 3,000-char limit, subject lines, section structure, and post-generation checklists**

## Performance

- **Duration:** 2 min
- **Started:** 2026-02-26T18:24:12Z
- **Completed:** 2026-02-26T18:25:42Z
- **Tasks:** 2
- **Files created:** 2

## Accomplishments

- Created LinkedIn formatting guide with 210-character "See more" fold constraint, 3,000-character hard limit, short paragraph structure, no-markdown conventions, and CTA patterns
- Created newsletter formatting guide with subject line generation, section-based structure with subheadings, 600-1,200 word optimal range, personal CTAs, and sign-off pattern
- Both guides are distinctly different output styles verified with zero cross-contamination

## Task Commits

Each task was committed atomically:

1. **Task 1: Create LinkedIn formatting guide** - `988d0e7` (feat)
2. **Task 2: Create newsletter formatting guide** - `eb55200` (feat)

## Files Created/Modified

- `.claude/plugins/draft/skills/write/linkedin-guide.md` - LinkedIn post formatting rules (44 lines): hook fold, character limits, paragraph structure, CTA patterns, verification checklist
- `.claude/plugins/draft/skills/write/newsletter-guide.md` - Newsletter/email formatting rules (51 lines): subject line, sections with headings, word count, personal CTAs, sign-off, verification checklist

## Decisions Made

- LinkedIn guide uses checkbox-style verification checklist (consistent with actionable reference doc format)
- Newsletter guide includes "Tone Differences from LinkedIn" section to explicitly contrast the two platforms for Claude's reference

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- Both platform guides ready for SKILL.md to reference in the platform formatting step (04-02)
- Write skill directory now has 3 files: SKILL.md (stub), linkedin-guide.md, newsletter-guide.md
- 04-02 can build the full write workflow in SKILL.md and wire up platform guide loading

---
*Phase: 04-core-writing-skill*
*Completed: 2026-02-26*
