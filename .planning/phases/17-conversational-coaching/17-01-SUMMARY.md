---
phase: 17-conversational-coaching
plan: 01
subsystem: coaching
tags: [claude-code-plugin, agent, settings, conversational-coaching, idea-capture, skill-bridging]

# Dependency graph
requires:
  - phase: 12-foundations
    provides: coaching-principles.md, engagement-checklist.md, hook-calibration.md, idea/draft schemas, plugin v3.0.0
  - phase: 13-idea-coaching-ideas-bank
    provides: idea schema, ideas bank CRUD, idea SKILL.md
  - phase: 14-hook-calibration
    provides: hook SKILL.md with Build mode and calibration
  - phase: 15-write-coaching-draft-persistence
    provides: write SKILL.md with coaching-first flow, draft persistence
  - phase: 16-edit-coaching-engagement
    provides: edit SKILL.md with coaching-first critique, engagement coaching
provides:
  - Conversational coaching agent (agents/coach.md) defining default plugin behavior
  - Plugin settings (settings.json) activating agent as main thread
  - Plugin version 3.1.0
  - Question-first default behavior for open conversation
  - Idea capture from conversation with strong/weak signal taxonomy
  - Skill bridging reference table for all 11 /coach:* skills
  - Gentle redirection for stalled conversations
affects: [milestone-3-community-release]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "Plugin agent as default conversational behavior via agents/ directory + settings.json"
    - "Anti-generation prohibitions (6 NEVER statements) for open conversation mode"
    - "Strong/weak signal taxonomy for idea recognition in unstructured conversation"
    - "Skill bridging: agent suggests structured skills at natural action points"

key-files:
  created:
    - ".claude/plugins/coach/agents/coach.md"
    - ".claude/plugins/coach/settings.json"
  modified:
    - ".claude/plugins/coach/.claude-plugin/plugin.json"

key-decisions:
  - "Agent as orchestrator (122 lines) -- does not replicate skill workflows, only recognizes when to bridge"
  - "Session-start brand auto-detect: single brand loads silently, multiple brands ask when relevant, no brands suggests /coach:setup"
  - "Idea capture is surface-level only: recognize, offer to save as raw, move on -- deep discovery lives in /coach:idea"
  - "Plugin version 3.1.0 (minor bump): new capability without breaking existing skills"

patterns-established:
  - "Plugin default agent: settings.json with agent field activates agents/{name}.md as main thread"
  - "Conversational anti-generation: explicit NEVER statements override model helpfulness defaults"
  - "Signal taxonomy: strong signals trigger save offers, weak signals continue exploration"

# Metrics
duration: 2min
completed: 2026-02-27
---

# Phase 17 Plan 01: Conversational Coaching Summary

**Plugin agent (agents/coach.md) with question-first default, 6 anti-generation prohibitions, idea capture via signal taxonomy, skill bridging for all 11 skills, and settings.json activating agent as main thread at v3.1.0**

## Performance

- **Duration:** 2 min
- **Started:** 2026-02-28T00:00:14Z
- **Completed:** 2026-02-28T00:02:29Z
- **Tasks:** 2
- **Files modified:** 3

## Accomplishments
- Created conversational coaching agent defining the coach's default personality when no skill is invoked
- 122-line system prompt covers: identity, session start, question-first behavior, anti-generation prohibitions, idea recognition, skill bridging, and conversation momentum
- Plugin settings activate the agent as the main thread, making coaching behavior automatic
- Plugin version bumped to 3.1.0 reflecting the new conversational coaching capability

## Task Commits

Each task was committed atomically:

1. **Task 1: Create agents/coach.md conversational coaching agent** - `9deeb27` (feat)
2. **Task 2: Create settings.json and bump plugin.json version** - `13b1214` (feat)

## Files Created/Modified
- `.claude/plugins/coach/agents/coach.md` - Conversational coaching agent with system prompt defining default behavior
- `.claude/plugins/coach/settings.json` - Plugin default agent activation (`{"agent": "coach"}`)
- `.claude/plugins/coach/.claude-plugin/plugin.json` - Version bump from 3.0.0 to 3.1.0

## Decisions Made
- **Agent as orchestrator, not mega-skill:** System prompt kept to 122 lines. Agent recognizes situations and bridges to skills rather than replicating skill workflows.
- **Session-start brand detection pattern:** Auto-load single brand silently, ask for multi-brand, suggest setup for no-brands. Matches existing skill patterns adapted for conversational context.
- **Surface-level idea capture:** Agent recognizes strong signals and offers to save as raw ideas. Deep discovery, shaping, and promotion live in /coach:idea -- no duplication.
- **Minor version bump (3.1.0):** New capability (conversational coaching) is additive and backward compatible with all 11 existing skills.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness
- Milestone 2 is COMPLETE: all 6 phases (12-17) delivered
- The plugin now has: coaching foundations (Phase 12), idea coaching + ideas bank (Phase 13), hook calibration (Phase 14), write coaching + draft persistence (Phase 15), edit coaching + engagement (Phase 16), and conversational coaching (Phase 17)
- Ready for Milestone 3: Community Release (Plugin submission to Claude Community Plugin directory)

---
*Phase: 17-conversational-coaching*
*Completed: 2026-02-27*
