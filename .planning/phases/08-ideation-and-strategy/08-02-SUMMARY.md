---
phase: 08-ideation-and-strategy
plan: 02
subsystem: content-skills
tags: [ideation, transcript-mining, funnel-analysis, content-repurposing, TOFU, MOFU, BOFU]

# Dependency graph
requires:
  - phase: 08-ideation-and-strategy-01
    provides: "Schema extensions (funnel_stage field, Content Pillars section) and supporting files (funnel-taxonomy.md, repurpose-map.md)"
  - phase: 04-core-writing-skill
    provides: "Write skill pattern (brand resolution, conditional loading, platform formatting)"
  - phase: 07-knowledge-base
    provides: "Framework cards and platform playbooks consumed as enrichment sources"
provides:
  - "Full 4-mode ideation workflow: generate ideas, mine transcripts, check funnel mix, repurpose content"
  - "/draft:idea skill replacing 18-line stub with 247-line complete workflow"
affects: [09-plugin-distribution-setup, 10-community-plugin-submission]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Multi-mode skill pattern: single SKILL.md with mode selection step and 4 independent workflows"
    - "Conditional enrichment loading: Glob-first existence check before Read for optional data sources"
    - "Graceful degradation cascade: missing pillars, empty content library, no frameworks each have specific fallback messages"

key-files:
  created: []
  modified:
    - ".claude/plugins/draft/skills/idea/SKILL.md"

key-decisions:
  - "allowed-tools restricted to [Read, Glob, Grep] -- idea skill is read-only (generates ideas in conversation, not files)"
  - "4 modes presented as numbered menu with auto-detection of user intent from initial message"
  - "Mode 1 diversity requirements enforce minimum 2 pillars, 2 stages, 2 frameworks, 2 platforms across generated ideas"
  - "Mode 2 uses 6 extraction categories (pain points, quotable moments, recurring themes, stories, questions, counterintuitive insights) with source quotes preserved"
  - "Mode 3 scans both samples and best-posts directories via Glob, reads frontmatter for funnel_stage field"
  - "Mode 4 produces full adapted draft (not outline) using transformation rules from repurpose-map.md"

patterns-established:
  - "Multi-mode skill: single entry point with mode selection dispatching to independent workflows"
  - "Read-only skill: conversation output only, no file creation or modification"
  - "Enrichment cascade: brand profile (required) -> content library (conditional) -> hook templates (conditional) -> frameworks (conditional)"

# Metrics
duration: 2min
completed: 2026-02-26
---

# Phase 8 Plan 2: Idea Skill Workflow Summary

**Full 4-mode ideation workflow: pillar-based idea generation with multi-source enrichment, transcript mining with 6 extraction categories, TOFU/MOFU/BOFU funnel analysis with gap detection, and cross-platform content repurposing with transformation rules**

## Performance

- **Duration:** 2 min
- **Started:** 2026-02-26T18:45:07Z
- **Completed:** 2026-02-26T18:47:07Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Rewrote idea SKILL.md from 18-line stub to 247-line complete 4-mode ideation workflow
- Mode 1 generates 5-7 diversified ideas with enforced diversity across pillars, stages, frameworks, and platforms
- Mode 2 mines transcripts through 6 structured extraction categories, preserving source quotes in generated ideas
- Mode 3 scans content library for funnel_stage frontmatter and presents distribution table with gap analysis against 40/40/20 target
- Mode 4 produces full adapted drafts using platform transformation rules from repurpose-map.md
- All modes include graceful degradation for missing data sources (pillars, content library, frameworks)

## Task Commits

Each task was committed atomically:

1. **Task 1: Rewrite idea SKILL.md with complete 4-mode ideation workflow** - `37b74f0` (feat)

## Files Created/Modified
- `.claude/plugins/draft/skills/idea/SKILL.md` - Full 4-mode ideation workflow (generate ideas, mine transcripts, check funnel mix, repurpose content)

## Decisions Made
- allowed-tools restricted to [Read, Glob, Grep] -- idea skill generates ideas in conversation output, never creates or modifies files
- 4 modes presented as numbered menu with auto-detection bypass when user intent is clear from initial message
- Mode 1 enforces diversity requirements (2+ pillars, 2+ stages, 2+ frameworks, 2+ platforms) to prevent repetitive suggestions
- Mode 2 preserves exact source quotes from transcript in generated ideas for traceability
- Mode 3 scans both samples/ and best-posts/ directories for funnel_stage frontmatter coverage
- Mode 4 produces full adapted drafts (not outlines) with explicit "this is not reformatting" instruction

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Phase 8 (Ideation and Strategy) is now complete with both plans executed
- All 4 ideation modes operational and connected to supporting files (funnel-taxonomy.md, repurpose-map.md)
- Content Pillars in brand profiles should be filled for best Mode 1 results (currently placeholder)
- No blockers for remaining phases (09, 10)

---
*Phase: 08-ideation-and-strategy*
*Completed: 2026-02-26*
