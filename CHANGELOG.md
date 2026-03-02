# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [4.0.0] - 2026-03-02

### Changed

- **Consolidated 11 skills into 4 single-word skills** for full `/coach` autocomplete discoverability (hyphenated names were invisible to autocomplete)
- `/coach:write` is now a guided writing loop: Idea -> Hook -> Write -> Edit. Loads stage-specific coaching files on-demand to manage context. Replaces the separate `/coach:idea`, `/coach:hook`, `/coach:write`, and `/coach:edit` skills.
- `/coach:brands` is now the brand management hub: list brands, create new, or edit existing. Replaces `/coach:new-brand`, `/coach:edit-brand`, and `/coach:list-brands`.
- `/coach:vault` is now the content library hub: add writing samples, best-performing posts, or proven hooks. Replaces `/coach:add-sample`, `/coach:add-best-post`, and `/coach:add-proven-hook`.
- `/coach:setup` unchanged
- Agent routing table collapsed from 11 skills to 4
- All cross-skill references updated to new skill names

### Added

- `skills/write/idea-coaching.md` -- Idea stage sub-file (discovery, transcript mining, ideas bank)
- `skills/write/hook-coaching.md` -- Hook stage sub-file (browse, search, random, build, calibration)
- `skills/write/edit-coaching.md` -- Edit stage sub-file (intent-first critique, engagement coaching)
- `skills/write/critique-rubric.md` -- moved from `skills/edit/` to `skills/write/`
- Entry point detection in `/coach:write` that routes to the correct stage based on existing work
- Stage transitions within `/coach:write` (no more cross-skill suggestions like "run `/coach:hook`")

### Removed

- `skills/new-brand/` -- merged into `/coach:brands`
- `skills/edit-brand/` -- merged into `/coach:brands`
- `skills/list-brands/` -- merged into `/coach:brands`
- `skills/add-sample/` -- merged into `/coach:vault`
- `skills/add-best-post/` -- merged into `/coach:vault`
- `skills/add-proven-hook/` -- merged into `/coach:vault`
- `skills/idea/` -- merged into `/coach:write` (Idea stage)
- `skills/hook/` -- merged into `/coach:write` (Hook stage)
- `skills/edit/` -- merged into `/coach:write` (Edit stage)

## [3.1.0] - 2026-02-27

### Changed

- Repo restructured to marketplace-as-repo layout: plugin at `plugins/coach/`, marketplace manifest at `.claude-plugin/marketplace.json`
- All PLACEHOLDER values filled in README.md, LICENSE, and CHANGELOG.md
- marketplace.json and plugin.json updated to version 3.1.0 with `homepage` and `repository` metadata fields
- All skill and agent files updated from `.claude/plugins/coach/` paths to `plugins/coach/` paths

### Added

- `.gitignore` excluding user data (`content/`), dev artifacts (`.planning/`), and OS files

## [3.0.0] - 2026-02-27

### Added

- Coaching reference files loaded by all skills: coaching-principles.md, engagement-checklist.md, hook-calibration.md
- Anti-AI-ism guardrails: extensible pattern lists for vocabulary tells, phrase tells, and structural patterns with coaching responses
- Ideas bank: persistent per-brand ideas with lifecycle tracking (raw, developing, ready, promoted, parked) and proactive surfacing from prior sessions
- Saved drafts: work-in-progress posts with lifecycle states (in-progress, review, final, published, abandoned) and coaching history, resumable across sessions
- Post + comment pairing in `/coach:write`: coach both a standalone post and an authentic comment on the original
- Conversational coaching agent as default plugin behavior with questions-first stance and ideas bank integration

### Changed

- `/coach:idea` reworked to coached discovery: draws out ideas through questions, mines transcripts for themes, browses ideas bank -- no longer produces idea lists
- `/coach:hook` reworked to collaborative building: Build mode (renamed from Generate) explores core tension and emotion, shows structural templates to fill in, provides calibration feedback on controversy level and emotional register
- `/coach:write` reworked to section-by-section coaching: evaluates hook, body, and CTA with phrase-level suggestions, engagement analysis, and ICP resonance checks
- `/coach:edit` reworked to question-first coaching: asks about author intent before evaluating, provides phrase-level suggestions only, weaves engagement coaching (open loops, tension, CTAs) into every observation

## [2.0.0] - 2026-02-27

### Changed

- **Architecture: separated plugin code from user data.** The plugin no longer ships with pre-made brands or requires forking. Users create their own brands with `/coach:new-brand` after running `/coach:setup`.
- Hook templates and copywriting frameworks are now bundled inside `.claude/plugins/coach/content/` and auto-update with the plugin.
- Skills use dual-search: plugin-bundled templates + user extensions in `content/`. User files override plugin files on same filename.
- Setup skill simplified from 8 steps to 3 (no CLAUDE.md or voice-guide creation needed).
- New-brand skill no longer writes to CLAUDE.md (removed dependency).
- Voice isolation rules embedded directly in write, edit, idea, and hook skills.

### Removed

- Pre-made brand directories (agency, personal, freelance-dev) -- users create their own brands.
- Root CLAUDE.md requirement -- skills are self-contained.
- `.claude/rules/voice-guide.md` -- voice rules embedded in skills.
- Template/framework copying during setup -- plugin-bundled content is always available.

## [1.0.0] - 2026-02-27

### Added

- Brand management skills: `/coach:new-brand`, `/coach:edit-brand`, `/coach:list-brands`
- Content library skills: `/coach:add-sample`, `/coach:add-best-post`, `/coach:add-proven-hook`
- Writing skill: `/coach:write` with hook-first workflow and platform formatting
- Editing skill: `/coach:edit` with critique mode and guided writing
- Hook skill: `/coach:hook` for browsing, searching, and generating hooks
- Ideation skill: `/coach:idea` for content ideas and writer's block assistance
- Setup skill: `/coach:setup` for one-command project initialization
- Hook template library with 8 framework categories (contrarian, curiosity-gap, pain-point, question, social-proof, stat-surprise, story, value-promise)
- Content schema documentation via `content/manifest.md`
- Self-contained marketplace for distribution via `/plugin marketplace add`
