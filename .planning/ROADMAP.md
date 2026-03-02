# Roadmap: Redhook Content Coach

## Milestones

### v1.0 Plugin Foundation (COMPLETE)
Built the complete plugin skeleton -- brand profiles, content library, hook database, writing/editing/ideation skills, knowledge base, and distribution packaging. Delivered a working tool with 11 skills covering the full content creation workflow.

### v2.0 Coaching Experience (COMPLETE)
Reworked the core experience from "AI generates drafts" to "AI coaches the author." The coach helps you think, organize, sharpen, and iterate -- but you write. New capabilities: ideas bank, saved drafts, engagement coaching, hook calibration, post + comment pairing, and conversational coaching.

### v4.0 Distribution Ready (COMPLETE)
Cleaned up, documented, validated, and consolidated the plugin. Skills reduced from 11 to 4 single-word commands for autocomplete discoverability. Anyone can clone from GitHub, install, and start coaching without help.

---

## Overview

Redhook Content Coach is a Claude Code plugin that acts as a content coach -- not a ghostwriter. It knows the user's brands, voice, frameworks, and best-performing content so every session starts with full context. The coach helps authors think, organize, sharpen, and iterate on their own writing. It pushes for engagement -- open loops, unresolved tension, hooks that drive comments, and CTAs that convert.

## Phases

<details>
<summary>v1.0 Plugin Foundation (Phases 1-10) -- SHIPPED 2026-02-27</summary>

- [x] **Phase 1: Foundation** - Project skeleton, CLAUDE.md routing, and brand profiles
- [x] **Phase 1.1: Brand Management** - INSERTED -- brand management skills
- [x] **Phase 2: Content Library** - Writing samples and best-performing post archives per brand
- [x] **Phase 3: Hook Database** - Hook template library and proven hooks collection
- [x] **Phase 4: Core Writing Skill** - /write skill with hook-first flow and platform output
- [x] **Phase 5: Edit and Critique** - /edit skill with critique mode and guided writing
- [x] **Phase 6: Hook Skill** - Dedicated /hook browsing, search, and generation skill
- [x] **Phase 7: Knowledge Base** - Course frameworks and platform playbooks
- [x] **Phase 8: Ideation and Strategy** - /idea skill, transcript mining, funnel tagging, repurposing
- [x] **Phase 9: Plugin Distribution Setup** - Package plugin for marketplace distribution
- [x] **Phase 10: Coach Command Registration** - Plugin registration and command verification

See: `.planning/milestones/v1.0-ROADMAP.md` (if archived)

</details>

<details>
<summary>v2.0 Coaching Experience (Phases 12-17) -- SHIPPED 2026-02-27</summary>

- [x] **Phase 12: Foundations** - Coaching reference files, schema extensions, setup/bootstrap updates, anti-AI-ism guardrails
- [x] **Phase 13: Idea Coaching + Ideas Bank** - /coach:idea rework to coaching-first ideation with persistent ideas bank and proactive retrieval
- [x] **Phase 14: Hook Calibration** - /coach:hook rework to collaborative hook building with controversy gauge and emotional driver analysis
- [x] **Phase 15: Write Coaching + Draft Persistence** - /coach:write rework to section-by-section coaching with saved drafts, session resumption, and post + comment pairing
- [x] **Phase 16: Edit Coaching + Engagement** - /coach:edit rework to question-first coaching with real-time engagement coaching
- [x] **Phase 17: Conversational Coaching** - CLAUDE.md behavioral rules for questions-first conversational mode with ideas bank integration

See: `.planning/milestones/v2.0-ROADMAP.md`

</details>

### v4.0 Distribution Ready (Phases 18-20) -- SHIPPED 2026-03-02

- [x] **Phase 18: Metadata and Structure Cleanup** - Repo reorganization, placeholder removal, version sync, path audit
- [x] **Phase 19: Documentation Rewrite** - README rewritten for strangers, coaching philosophy, skills table, CHANGELOG completion
- [x] **Phase 20: Validation** - End-to-end install flow testing, skill consolidation (11→4), autocomplete prefix fix

## Phase Details

### Phase 18: Metadata and Structure Cleanup
**Goal**: The repo is structurally correct for marketplace distribution -- a stranger could install it even before documentation is polished
**Depends on**: Nothing (first phase of v3.0)
**Requirements**: META-01, META-02, META-03, META-04, REPO-01, REPO-02, REPO-03, REPO-04
**Research**: Not needed -- all correct values are documented in official Claude Code docs; work is mechanical
**Success Criteria** (what must be TRUE):
  1. `grep -ri "placeholder" . --include="*.md" --include="LICENSE"` returns zero results across all distribution files (README, LICENSE, CHANGELOG, marketplace.json)
  2. `marketplace.json` and `plugin.json` both report version 3.1.0 and include `homepage` and `repository` fields
  3. Plugin directory lives at `plugins/coach/` and marketplace manifest lives at `.claude-plugin/marketplace.json` at repo root (marketplace-as-repo pattern)
  4. `.gitignore` exists and excludes user data (`content/`), dev artifacts (`.planning/`), and OS files (`.DS_Store`)
  5. All SKILL.md files reference plugin-bundled content using paths that survive marketplace install (no hardcoded `.claude/plugins/coach/content/` paths remain)
**Plans**: 3 plans

Plans:
- [x] 18-01-PLAN.md -- Fill PLACEHOLDER values in README/LICENSE/CHANGELOG, create .gitignore
- [x] 18-02-PLAN.md -- Move plugin to plugins/coach/, marketplace to .claude-plugin/, update manifests
- [x] 18-03-PLAN.md -- Audit and convert all hardcoded .claude/plugins/coach/ paths to plugins/coach/

### Phase 19: Documentation Rewrite
**Goal**: A stranger can read the README in 3 minutes and understand what the plugin is, why it is different, and how to install and use it
**Depends on**: Phase 18 (documentation must reference correct paths, versions, and install commands)
**Requirements**: DOCS-01, DOCS-02, DOCS-03, DOCS-04, DOCS-05, DOCS-06, DOCS-07
**Research**: Not needed -- README best practices are well-established; mchowning/claude-code-plugins is the validated structural model
**Success Criteria** (what must be TRUE):
  1. README opens with a one-liner value proposition and a "What Makes This Different" section that explains coaching-not-generation philosophy before any technical content
  2. Skills table lists all 11 skills with descriptions that accurately reflect coaching behavior (not generation language)
  3. Coaching agent section explains conversational mode, questions-first behavior, and ideas bank integration
  4. `grep -i "generat" README.md` returns zero results except where the plugin actually generates (hook templates only)
  5. CHANGELOG has entries for v1.0.0 (with real date), v2.0.0, v3.0.0, and v3.1.0; no placeholder dates remain
**Plans**: 2 plans

Plans:
- [x] 19-01-PLAN.md -- Rewrite README.md with outside-in structure, coaching philosophy, skills table, agent section, prerequisites
- [x] 19-02-PLAN.md -- Complete CHANGELOG with v3.0.0 and v3.1.0 entries

### Phase 20: Validation
**Goal**: A stranger can follow the README from fresh clone to working coaching session with zero help from the author
**Depends on**: Phase 18 and Phase 19 (cannot validate what has not been fixed and documented)
**Requirements**: VALD-01, VALD-02, VALD-03, VALD-04, VALD-05
**Research**: Complete (20-RESEARCH.md) -- path resolution for plugin-internal content via tool instructions will break after marketplace install; 30 references must be converted to portable formats before functional testing
**Success Criteria** (what must be TRUE):
  1. `claude plugin validate .` passes from repo root with zero errors
  2. Plugin loads all 11 skills when tested via `--plugin-dir` from a project directory that is NOT the content-coach repo, and plugin-bundled content paths resolve correctly
  3. Full marketplace install flow works from clean environment: `marketplace add dprea/content-coach` then `plugin install coach@content-coach`
  4. README Quick Start commands work verbatim from fresh install -- setup, new-brand, and write all complete successfully
  5. Coaching agent activates as default behavior after install (conversational mode, not skill-specific)
**Plans**: 2 plans

Plans:
- [x] 20-01-PLAN.md -- Fix content path references for marketplace portability + plugin validation (VALD-01)
- [x] 20-02-PLAN.md -- End-to-end functional validation from clean environment (VALD-02, VALD-03, VALD-04, VALD-05)

## Progress

| Phase | Milestone | Plans Complete | Status | Completed |
|-------|-----------|----------------|--------|-----------|
| 18. Metadata and Structure Cleanup | v4.0 | 3/3 | ✓ Complete | 2026-02-27 |
| 19. Documentation Rewrite | v4.0 | 2/2 | ✓ Complete | 2026-02-27 |
| 20. Validation | v4.0 | 2/2 | ✓ Complete | 2026-03-02 |

---
*Roadmap created: 2026-02-26*
*v1.0 shipped: 2026-02-27*
*v2.0 shipped: 2026-02-27*
*v3.0→v4.0 shipped: 2026-03-02*
