# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-02-27)

**Core value:** Eliminate the friction between "I have something to say" and "here's a polished post I actually wrote" -- by providing an AI coach that already knows your voice, your frameworks, and what works for your audience. The coach never writes for you; it helps you write better.
**Current focus:** Milestone 2: Coaching Experience -- COMPLETE. Ready for Milestone 3.

## Current Position

Milestone: 2 of 3 (Coaching Experience) -- COMPLETE
Phase: 17 of 17 (Conversational Coaching) -- COMPLETE
Plan: 01 of 01 in Phase 17 (all complete)
Status: Milestone 2 complete -- all 6 phases (12-17) delivered
Last activity: 2026-02-27 -- Completed 17-01-PLAN.md

Progress:
- Milestone 1: [##########] 100% (27/27 plans across 11 phases)
- Milestone 2: [##########] 100% (8/8 plans across 6 phases)
- Milestone 3: Deferred (Community Plugin Submission -- after Milestone 2)

## Milestone History

### Milestone 1: Plugin Foundation (Complete)
- 27 plans across 11 phases
- Total execution time: 53min
- Completed: 2026-02-27
- Delivered: Working plugin with 11 skills, brand management, content library, hook database, writing/editing/ideation skills, knowledge base, distribution packaging, and command registration

### Milestone 2: Coaching Experience (Complete)
- 8 plans across 6 phases
- Completed: 2026-02-27
- Delivered: Coaching-first rework of all core skills (idea, hook, write, edit), persistent ideas bank and drafts, engagement coaching, anti-AI-ism guardrails, and conversational coaching agent as default plugin behavior

## Accumulated Context

### Decisions

Decisions are logged in PROJECT.md Key Decisions table.
Recent decisions affecting current work:

- [Milestone transition]: Milestone 1 complete -- all 27 plans across 11 phases delivered
- [Vision shift]: Core experience changed from "AI generates drafts" to "AI coaches the author"
- [Anti-AI-ism]: RWRK-05 (anti-AI-ism guardrails) is cross-cutting -- addressed in Phase 12 foundations as coaching-principles.md, enforced in every subsequent skill rewrite
- [Retrieval with persistence]: Ideas bank retrieval ships in same phase as persistence (Phase 13), not deferred
- [Hook before write]: Hook calibration (Phase 14) must precede write rework (Phase 15) because write references calibration behavior
- [Schema versioning]: Manifest bumped from v1 to v2 with idea/draft schemas -- v3 reserved for future extensions
- [Bidirectional linking]: Ideas link forward to drafts (promoted_to), drafts link back to ideas (source_idea)
- [Backward compatibility]: Old draft status 'draft' maps to 'in-progress' -- no migration required for existing files
- [Plugin versioning]: Plugin bumped to 3.0.0 for Milestone 2 breaking schema changes (ideas bank, draft lifecycle)
- [Upgrade pattern]: Setup Step 2.5 provides non-destructive upgrade for existing brands (mkdir -p + conditional .gitkeep)
- [Mode removal]: Old idea Modes 3 (funnel mix) and 4 (repurpose content) removed from idea skill -- neither fits coaching-first ideation scope. Supporting files remain on disk.
- [Coaching-first discovery]: Idea skill uses Phase A/B/C/D discovery flow with explicit anti-generation prohibitions to override model defaults
- [Proactive surfacing]: Ideas bank surfaced at session start (count + 2-3 most recent) before mode selection
- [Build over Generate]: Hook skill Generate mode renamed to Build mode -- signals collaboration, not AI generation
- [Reflective calibration]: Calibration is reflective (not prescriptive) -- Safe is not worse than Spicy; coach reflects and confirms intent
- [Anti-generation prohibitions]: 6 explicit NEVER statements in Build mode prevent model from completing templates on author's behalf
- [Complete rewrite over patch]: Write skill required full replacement -- old Step 5 was generation-first, incremental patches would leave generation assumptions throughout
- [Light hook coaching in write]: Write skill provides brief calibration (controversy gauge, 2-3 sentences); deep hook work lives in dedicated /coach:hook
- [Coaching history as summary]: 5-10 lines per session covering intent, per-section notes, and next steps -- scannable, not comprehensive
- [Voice rules as evaluation criteria]: Same voice knowledge (golden sentences, AI-tells, sentence variation) now evaluates author's writing instead of governing content production
- [Complete rewrite for edit]: Edit skill required full replacement -- old dual-mode with rubric verdicts could not be incrementally patched to coaching-first
- [Single mode edit]: Mode 2 (Guided Writing) removed entirely from edit skill -- superseded by /coach:write
- [Rubric as lens]: critique-rubric.md preserved unchanged but SKILL.md explicitly prevents following its verdict template
- [Edit updates draft status]: Edit skill may mark pipeline drafts as 'final' to avoid forcing author back to /coach:write
- [Edit appends coaching history]: Edit sessions logged in draft coaching history for full coaching timeline
- [Agent as orchestrator]: Conversational coaching agent is 122 lines -- orchestrates, does not replicate skill workflows
- [Plugin default agent]: settings.json with {"agent": "coach"} activates the agent as main thread when plugin is enabled
- [Milestone 2 transition]: Milestone 2 complete -- all 8 plans across 6 phases delivered

### Pending Todos

- User should fill in real brand content in profile.md files
- User must replace PLACEHOLDER values in plugin.json, marketplace.json, README.md, LICENSE, CHANGELOG.md before publishing
- User should fill in Content Pillars in brand profiles (3-5 core themes per brand)

### Roadmap Evolution

- Milestone 1 completed with 11 phases (1, 1.1, 2-10)
- Milestone 2 completed with 6 phases (12-17), 16 requirements
- Milestone 3: Community Release -- deferred Phase 11 (Community Plugin Submission)

### Blockers/Concerns

None currently -- clean milestone transition. Ready for Milestone 3.

## Session Continuity

Last session: 2026-02-27
Stopped at: Milestone 2 complete -- Phase 17 delivered
Resume file: None
