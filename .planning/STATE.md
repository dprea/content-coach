# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-02-26)

**Core value:** Eliminate the friction between "I should write something" and "here's a polished post" -- by providing an AI coach that already knows your voice, your frameworks, and what works for your audience.
**Current focus:** Phase 10: Coach Command Registration (in progress)

## Current Position

Phase: 10 of 11 (Coach Command Registration)
Plan: 1 of 2 in current phase
Status: In progress
Last activity: 2026-02-27 -- Completed 10-01-PLAN.md (plugin registration, draft reference cleanup, git cleanup)

Progress: [█████████░] ~96% (25 plans of ~26 total across 11 phases)

## Performance Metrics

**Velocity:**
- Total plans completed: 25
- Average duration: 2min
- Total execution time: 53min

**By Phase:**

| Phase | Plans | Total | Avg/Plan |
|-------|-------|-------|----------|
| 01-foundation | 3 | 14min | 5min |
| 01.1-brand-management | 2 | 4min | 2min |
| 02-content-library | 2 | 3min | 2min |
| 03-hook-database | 2 | 4min | 2min |
| 04-core-writing-skill | 2 | 4min | 2min |
| 05-edit-and-critique | 2 | 3min | 2min |
| 07-knowledge-base | 2 | 5min | 3min |
| 08-ideation-and-strategy | 2 | 4min | 2min |
| 06-hook-skill | 1 | 2min | 2min |
| 09-plugin-distribution-setup | 3 | 4min | 1min |
| 10-coach-command-registration | 1 | 2min | 2min |

**Recent Trend:**
- Last 5 plans: 09-03 (1min), 06-01 (2min), 09-02 (2min), 09-01 (1min), 10-01 (2min)
- Trend: Consistent 1-2min execution across skill and content plans

*Updated after each plan completion*

## Accumulated Context

### Decisions

Decisions are logged in PROJECT.md Key Decisions table.
Recent decisions affecting current work:

- [Roadmap]: 8 phases derived from 20 requirements; foundation-first, then content library and hooks before skills, knowledge base before ideation
- [Roadmap]: Phases 2, 3, 5, 7 depend only on Phase 1; Phase 4 depends on 1+3; Phase 6 depends on 3; Phase 8 depends on 4+7
- [01-01]: Brand directories are isolated siblings -- no shared brand-level files (voice cross-contamination defense)
- [01-01]: Manifest is single source of truth for file schemas; skills construct paths from manifest patterns
- [01-01]: Sample frontmatter is minimal (brand, platform, date, topic); funnel_stage deferred to Phase 8
- [01-02]: CLAUDE.md uses path patterns (not @imports) for brand profiles -- profiles load on demand in skills
- [01-02]: Voice-guide rule loads unconditionally (no paths: filter) -- brand isolation is universal
- [01-02]: Skill names use hyphens (draft-write) not colons -- colons reserved for plugin namespacing
- [01-02]: SKILL.md descriptions include trigger words for auto-invocation routing
- [01-03]: Proven hooks moved to per-brand directories (content/brands/{name}/proven-hooks/) -- they are brand-specific voice artifacts, not shared content
- [01-03]: Personal brand profile includes future split note (personal + fractional-cto) -- create new directory when ready
- [01-03]: Brand profiles use [PLACEHOLDER: ...] markers only -- no fabricated brand content
- [Roadmap]: Phase 1.1 inserted -- brand management skills (/draft:new-brand, /draft:edit-brand, /draft:list-brands) to make brands self-managing from within Claude Code
- [Architecture]: Converted from project-level skills (.claude/skills/) to plugin structure (.claude/plugins/draft/) -- gives /draft:X colon-namespaced commands and enables distribution to other creators
- [01.1-01]: list-brands takes no arguments -- always lists all brands
- [01.1-01]: Fill status uses [PLACEHOLDER: count, not section-level checks
- [01.1-01]: Glob-based entity discovery pattern established for runtime brand detection
- [01.1-02]: new-brand collects only name, tagline, and platforms upfront -- defers voice content to edit-brand
- [01.1-02]: edit-brand uses Edit tool exclusively (no Write or Bash) for surgical section replacement
- [01.1-02]: Both new-brand and edit-brand use Glob for brand discovery -- no hardcoded brand names
- [02-01]: Content-first collection order: paste content before metadata (most valuable part first)
- [02-01]: Exact content preservation: skills explicitly prohibit modification of user-pasted content
- [02-01]: TODO placeholder for skipped annotations: preserves file structure while allowing deferred annotation
- [02-02]: Content counts use *.md Glob suffix to exclude .gitkeep files naturally
- [02-02]: list-brands Status column renamed to Profile Status to distinguish from content library counts
- [03-01]: Hook templates are generic formulas authored by the system -- not brand-specific content
- [03-01]: 7-8 templates per category balances variety with file size (27-30 lines each)
- [03-01]: Placeholder names use descriptive phrases ({professionals}, {common belief}) not single letters
- [03-02]: Proven hooks use single collection file per brand (hooks.md) rather than one file per hook
- [03-02]: Framework categories discovered dynamically via Glob (not hardcoded) -- new template files auto-appear
- [03-02]: Collection file pattern: Write for new file, Edit to append to existing
- [04-01]: Platform guide pattern: each platform gets its own supporting file loaded selectively by SKILL.md
- [04-01]: Every platform guide ends with a post-generation verification checklist
- [04-02]: Hook selection is inline (3 paths) rather than delegating to /draft:hook stub
- [04-02]: Anti-template rules embedded in drafting step, not a separate polish pass
- [04-02]: Platform guides loaded selectively -- only the target platform's guide is read
- [04-02]: Drafts presented in conversation, not auto-saved -- user opts in to file saving
- [05-01]: Inline signal format (-- separated) keeps rubric under 90 lines while preserving all evaluation criteria
- [05-01]: AI-tell phrase list embedded directly in Dimension 4 rather than externalized -- the list is stable and short enough to inline
- [09-01]: PLACEHOLDER marker pattern used for all user-specific distribution fields (author, homepage, repository, owner)
- [09-01]: Version 1.0.0 synchronized across plugin.json and marketplace.json -- must stay in sync for cache consistency
- [09-01]: Category "productivity" selected for marketplace listing
- [09-01]: MIT license for open-source distribution (most common for Claude plugins)
- [07-02]: LinkedIn playbook follows research example format exactly -- well-structured and concrete
- [07-02]: Newsletter playbook includes Structure Template section for write skill skeleton
- [07-02]: Schema sections ordered generic types together (Hook Template -> Framework Card -> Platform Playbook) before brand-specific types
- [05-02]: Brand is optional with 'skip' keyword -- first skill to support brand-free operation (4 of 5 dimensions)
- [05-02]: Guided mode uses brief per-step coaching (2-3 sentences + one rewrite) with comprehensive feedback reserved for final review
- [05-02]: Anti-ghostwriting rule constrains guided mode: coach, don't generate
- [05-02]: Both modes share voice/rewrite rules section to avoid duplication
- [07-01]: Framework cards use 4 structure heading variants: Steps (formulas), Checklist (4Cs), The Levels (awareness), The Stages (value-ladder)
- [07-01]: All cards strictly under 20 lines -- density constraint forces actionable, non-bloated reference cards
- [07-01]: Pairs With added to awareness card despite verbatim copy instruction -- cross-reference requirement takes precedence
- [08-01]: Content Pillars section positioned between ICP and Platform Preferences in brand profiles
- [08-01]: funnel_stage field is optional with backward compatibility -- existing samples without it remain valid
- [08-01]: Funnel taxonomy and repurpose map are plain markdown reference files (no frontmatter) consumed by SKILL.md on demand
- [09-02]: Setup skill handles three states: fresh project (create all), partial (fill gaps), complete (report and stop)
- [09-02]: CLAUDE.md generated by setup has empty brand table -- brands added via /draft:new-brand after setup
- [09-02]: Hook template format described by schema in SKILL.md rather than embedded -- keeps skill under 200 lines
- [06-01]: Brand argument optional for /draft:hook template-only operations (browse, search, random without proven hooks)
- [06-01]: Two-stage random gives proven hooks 50% representation despite being outnumbered 10:1 by templates
- [06-01]: Generate mode requires template scaffolding -- no free-form hook generation
- [06-01]: allowed-tools restricted to [Read, Glob, Grep] -- hook skill is read-only (removed Write from stub)
- [09-03]: README lists /draft:setup first in skills table -- entry point for new users
- [09-03]: CHANGELOG uses Keep a Changelog format with Semantic Versioning
- [09-03]: PLACEHOLDER markers for marketplace URL, copyright year/author, release date
- [08-02]: allowed-tools restricted to [Read, Glob, Grep] -- idea skill is read-only (generates ideas in conversation, not files)
- [08-02]: 4 modes presented as numbered menu with auto-detection of user intent from initial message
- [08-02]: Mode 1 diversity requirements enforce minimum 2 pillars, 2 stages, 2 frameworks, 2 platforms
- [08-02]: Mode 2 preserves exact source quotes from transcript in generated ideas for traceability
- [08-02]: Mode 4 produces full adapted drafts (not outlines) with explicit "not reformatting" instruction
- [10-01]: enabledPlugins uses directory type with path to plugin root (MEDIUM confidence format -- Plan 02 will test with --plugin-dir fallback)
- [10-01]: README "draft" references as gerunds/nouns (drafting, drafts, draft as piece of writing) intentionally preserved -- only plugin name/path references changed

### Pending Todos

- User should fill in real brand content in profile.md files (system works with placeholders but quality scales with real content)
- User must replace PLACEHOLDER values in plugin.json and marketplace.json before publishing (author, homepage, repository, owner)
- User should fill in Content Pillars in brand profiles (3-5 core themes per brand for ideation skill)
- User must replace PLACEHOLDER values in README.md (marketplace URL), LICENSE (year, author), and CHANGELOG.md (release date) before publishing

### Roadmap Evolution

- Phase 9 added: Plugin Distribution Setup -- package plugin for Claude Plugin marketplace distribution
- Phase 10 renumbered to 11: Community Plugin Submission -- submit plugin to Claude Community Plugin directory
- Phase 10 added: Coach Command Registration -- fix plugin structure so commands register as /coach:command-name

### Blockers/Concerns

- [Research]: Course material ingestion patterns (Phase 7) may need deeper research during planning
- [Resolved]: TOFU/MOFU/BOFU tracking mechanism (Phase 8) -- implemented via optional funnel_stage field and funnel-taxonomy.md reference

## Session Continuity

Last session: 2026-02-27T18:01Z
Stopped at: Completed 10-01-PLAN.md (plugin registration, draft reference cleanup, git cleanup)
Resume file: None (ready for 10-02-PLAN.md)
