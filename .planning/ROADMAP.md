# Roadmap: Redhook Content Coach

## Overview

Redhook Content Coach is a Claude Code skill that eliminates the blank-page problem for a multi-brand content creator. The roadmap moves from filesystem foundation and brand identity through a hook-first writing workflow, editing and coaching loop, knowledge enrichment, and finally ideation and strategy capabilities. Each phase delivers a coherent, usable capability -- the tool gets more valuable at every boundary, starting with "Claude knows my brands" and ending with "Claude coaches my entire content strategy."

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [x] **Phase 1: Foundation** - Project skeleton, CLAUDE.md routing, and brand profiles
- [x] **Phase 1.1: Brand Management** - INSERTED — /draft:new-brand, /draft:edit-brand, /draft:list-brands skills
- [x] **Phase 2: Content Library** - Writing samples and best-performing post archives per brand
- [x] **Phase 3: Hook Database** - Hook template library and proven hooks collection
- [x] **Phase 4: Core Writing Skill** - /draft:write skill with hook-first flow and platform output
- [x] **Phase 5: Edit and Critique** - /draft:edit skill with critique mode and guided writing
- [x] **Phase 6: Hook Skill** - Dedicated /draft:hook browsing, search, and generation skill
- [x] **Phase 7: Knowledge Base** - Course frameworks and platform playbooks
- [x] **Phase 8: Ideation and Strategy** - /draft:idea skill, transcript mining, funnel tagging, repurposing
- [x] **Phase 9: Plugin Distribution Setup** - Package plugin for Claude Plugin marketplace distribution
- [ ] **Phase 10: Coach Command Registration** - Fix plugin structure so commands register as /coach:command-name
- [ ] **Phase 11: Community Plugin Submission** - Submit plugin to Claude Community Plugin directory

## Phase Details

### Phase 1: Foundation
**Goal**: User can invoke Claude Code in the project and it recognizes the content coaching context, knows which brands exist, and navigates a well-structured content directory
**Depends on**: Nothing (first phase)
**Requirements**: FNDX-01, FNDX-02, FNDX-03
**Success Criteria** (what must be TRUE):
  1. Content directory structure exists with standardized markdown + YAML frontmatter format and a manifest file documenting the schema
  2. CLAUDE.md is under 100 lines, loads brand context automatically, and routes to skill entry points
  3. Brand profiles exist for all three brands (agency, personal/fractional CTO, freelance dev product) with voice, ICP, tone, golden sentences, and platform preferences
  4. Adding a fourth brand requires only creating a new directory and profile file -- no skill edits needed
  5. Brand profiles are stored in isolated directories so no cross-contamination is possible at the file level
**Plans:** 3 plans

Plans:
- [x] 01-01-PLAN.md -- Directory structure and content schema manifest
- [x] 01-02-PLAN.md -- CLAUDE.md routing layer, voice-guide rule, and skeleton skills
- [x] 01-03-PLAN.md -- Brand profiles for agency, personal, and freelance-dev

### Phase 1.1: Brand Management (INSERTED)
**Goal**: User can create, edit, and list brands entirely from within Claude Code — no manual file creation needed
**Depends on**: Phase 1
**Requirements**: BRND-01, BRND-02, BRND-03
**Success Criteria** (what must be TRUE):
  1. /draft:new-brand creates a complete brand directory (profile.md with schema from manifest, subdirectories, .gitkeep files) and adds the brand to CLAUDE.md's brand list
  2. /draft:edit-brand opens an existing brand's profile.md for interactive editing (voice, golden sentences, ICP, platform preferences)
  3. /draft:list-brands shows all available brands with key metadata (tagline, primary platforms, placeholder vs filled status)
  4. All three skills update the filesystem directly — changes persist and are immediately usable by other skills
  5. Brand management works for any number of brands (not hardcoded to the initial three)
**Plans:** 2 plans

Plans:
- [x] 01.1-01-PLAN.md -- CLAUDE.md updates (dynamic brand count, skill table) and list-brands skill
- [x] 01.1-02-PLAN.md -- new-brand and edit-brand skills

### Phase 2: Content Library
**Goal**: User has voice calibration material stored per brand so that every skill can reference real writing examples and proven winners
**Depends on**: Phase 1
**Requirements**: STOR-01, STOR-02
**Success Criteria** (what must be TRUE):
  1. Each brand has writing samples stored as markdown files with YAML frontmatter (platform, date, topic metadata)
  2. Each brand has a best-performing posts archive with structured annotations explaining why each post worked
  3. Skills can locate and read samples/best-posts for any brand using a consistent file path pattern
**Plans:** 2 plans

Plans:
- [x] 02-01-PLAN.md -- add-sample and add-best-post content ingestion skills
- [x] 02-02-PLAN.md -- CLAUDE.md skill table update and list-brands content count enhancement

### Phase 3: Hook Database
**Goal**: User has a browsable, searchable hook library with both fill-in-the-blank templates and their own proven hooks ready for the writing workflow
**Depends on**: Phase 1
**Requirements**: STOR-03, STOR-04
**Success Criteria** (what must be TRUE):
  1. Hook template library exists with fill-in-the-blank formulas organized by framework (PAS, contrarian, story, curiosity gap, etc.)
  2. Proven hooks collection exists per brand with hooks extracted from the user's own top-performing content
  3. Hooks are stored in a format that supports browsing by category, searching by keyword, and random selection
**Plans:** 2 plans

Plans:
- [x] 03-01-PLAN.md -- Hook template library (8 category files with fill-in-the-blank formulas)
- [x] 03-02-PLAN.md -- add-proven-hook skill and CLAUDE.md skill table update

### Phase 4: Core Writing Skill
**Goal**: User can run /draft:write and go from hook selection through full draft to platform-formatted output in a single session
**Depends on**: Phase 1, Phase 3
**Requirements**: SKLL-01, PLAT-01, PLAT-02
**Success Criteria** (what must be TRUE):
  1. User can invoke /draft:write, pick a brand, and enter a hook-first flow (pick or generate hook, draft body, polish, format)
  2. /draft:write produces LinkedIn-formatted output with proper line breaks, spacing, and character-count awareness
  3. /draft:write produces newsletter/email-formatted output suitable for direct-to-subscriber content
  4. /draft:write loads the target brand's profile and voice references before generating any content
  5. Anti-template instructions are baked into the skill so output sounds like the user, not a formula
**Plans:** 2 plans

Plans:
- [x] 04-01-PLAN.md -- LinkedIn and newsletter platform formatting guides (supporting files)
- [x] 04-02-PLAN.md -- Write skill SKILL.md full rewrite with 7-step workflow

### Phase 5: Edit and Critique
**Goal**: User can paste any draft and get actionable critique with specific rewrites, or be guided step-by-step through improving a piece
**Depends on**: Phase 1
**Requirements**: SKLL-03, COCH-01, COCH-02
**Success Criteria** (what must be TRUE):
  1. User can invoke /draft:edit, paste a draft, and receive critique covering hook strength, structure, pacing, CTA, and brand voice compliance
  2. Critique includes concrete rewrite suggestions (not just diagnosis) -- the user sees specific alternative sentences
  3. Guided writing mode walks the user step-by-step through hook, body, and CTA with coaching feedback at each step
  4. Both modes reference the active brand profile to evaluate voice consistency
**Plans:** 2 plans

Plans:
- [x] 05-01-PLAN.md -- Critique rubric supporting file (5-dimension evaluation framework)
- [x] 05-02-PLAN.md -- Edit skill SKILL.md full rewrite with dual-mode workflow (critique + guided writing)

### Phase 6: Hook Skill
**Goal**: User can browse, search, get random hooks, and generate new hooks from a dedicated skill without entering a full writing flow
**Depends on**: Phase 3
**Requirements**: SKLL-02
**Success Criteria** (what must be TRUE):
  1. User can invoke /draft:hook and browse hooks by framework category (PAS, contrarian, story, etc.)
  2. User can search hooks by keyword or topic across both templates and proven hooks
  3. User can request a random hook for inspiration (random template, random proven hook, or random from all)
  4. User can generate new hooks for a given topic using the template library as structural scaffolding
**Plans:** 1 plan

Plans:
- [x] 06-01-PLAN.md -- Rewrite hook SKILL.md with full 4-mode implementation (browse, search, random, generate)

### Phase 7: Knowledge Base
**Goal**: User has course frameworks and platform playbooks stored as reference material that enriches writing and coaching skills
**Depends on**: Phase 1
**Requirements**: KNOW-01, KNOW-02
**Success Criteria** (what must be TRUE):
  1. Course framework library contains distilled principle cards (under 20 lines each) for copywriting formulas and content strategy frameworks
  2. Platform playbooks exist for LinkedIn and newsletter with platform-specific best practices, formatting rules, and algorithmic considerations
  3. Framework and playbook files are accessible to writing and coaching skills on demand without loading the entire library into context
**Plans:** 2 plans

Plans:
- [x] 07-01-PLAN.md -- Framework card library (10 copywriting formula reference cards)
- [x] 07-02-PLAN.md -- Platform playbooks (LinkedIn + newsletter) and manifest schema update

### Phase 8: Ideation and Strategy
**Goal**: User can generate content ideas from multiple sources, mine transcripts for themes, tag content by funnel stage, and repurpose across platforms
**Depends on**: Phase 4, Phase 7
**Requirements**: SKLL-04, SKLL-05, COCH-03, COCH-04
**Success Criteria** (what must be TRUE):
  1. User can invoke /draft:idea and generate content ideas based on brand, content pillars, and funnel stage
  2. User can run /draft:idea with a pasted transcript (sales call, coaching call, client call) and get extracted content ideas and themes
  3. User can tag posts by TOFU/MOFU/BOFU funnel stage and see their content mix balance across brands
  4. User can take an existing piece of content and reshape it for a different platform or format
  5. /draft:idea draws on the knowledge base, hook database, and best-performing post archive when generating suggestions
**Plans:** 2 plans

Plans:
- [x] 08-01-PLAN.md -- Schema extensions (Content Pillars, funnel_stage) and supporting files (funnel taxonomy, repurpose map)
- [x] 08-02-PLAN.md -- Idea skill SKILL.md full rewrite with 4-mode workflow (ideation, transcript mining, funnel analysis, repurposing)

### Phase 9: Plugin Distribution Setup
**Goal**: Plugin is packaged and ready for distribution through the Claude Plugin marketplace
**Depends on**: Phase 8
**Success Criteria** (what must be TRUE):
  1. plugin.json contains enriched distribution metadata (version, author, license, keywords, homepage, repository)
  2. marketplace.json provides a self-contained marketplace catalog for `/plugin marketplace add` installation
  3. /draft:setup bootstraps the complete content directory, CLAUDE.md, and voice-guide in a fresh project
  4. README documents the full installation flow, all 11 skills, and the content directory structure
  5. LICENSE and CHANGELOG establish open-source terms and version history
  6. The plugin is structurally complete for marketplace distribution (packaging only -- submission is Phase 10)
**Plans:** 3 plans

Plans:
- [x] 09-01-PLAN.md -- Plugin manifests (enriched plugin.json + marketplace.json)
- [x] 09-02-PLAN.md -- Setup skill (/draft:setup bootstrap workflow + CLAUDE.md update)
- [x] 09-03-PLAN.md -- Distribution documentation (README, LICENSE, CHANGELOG)

### Phase 10: Coach Command Registration
**Goal**: Fix plugin structure so all skills register and are discoverable as /coach:command-name commands
**Depends on**: Phase 9
**Plans**: 2 plans

Plans:
- [ ] 10-01-PLAN.md -- Plugin registration, draft-to-coach reference fixes, and git rm deleted files
- [ ] 10-02-PLAN.md -- User verification that /coach: commands register after restart

### Phase 11: Community Plugin Submission
**Goal**: Plugin is submitted and listed in the Claude Community Plugin directory for other creators to discover and use
**Depends on**: Phase 10
**Plans**: TBD

Plans:
- [ ] TBD (run /gsd:plan-phase 11 to break down)

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 1.1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8 -> 9 -> 10 -> 11
Note: Phases 1.1, 2, 3, 5, and 7 depend only on Phase 1. After Phase 1 completes, they could theoretically run in parallel, but sequential execution is recommended for comprehensive depth.

| Phase | Plans Complete | Status | Completed |
|-------|---------------|--------|-----------|
| 1. Foundation | 3/3 | ✓ Complete | 2026-02-26 |
| 1.1 Brand Management | 2/2 | ✓ Complete | 2026-02-26 |
| 2. Content Library | 2/2 | ✓ Complete | 2026-02-26 |
| 3. Hook Database | 2/2 | ✓ Complete | 2026-02-26 |
| 4. Core Writing Skill | 2/2 | ✓ Complete | 2026-02-26 |
| 5. Edit and Critique | 2/2 | ✓ Complete | 2026-02-26 |
| 6. Hook Skill | 1/1 | ✓ Complete | 2026-02-26 |
| 7. Knowledge Base | 2/2 | ✓ Complete | 2026-02-26 |
| 8. Ideation and Strategy | 2/2 | ✓ Complete | 2026-02-26 |
| 9. Plugin Distribution Setup | 3/3 | ✓ Complete | 2026-02-26 |
| 10. Coach Command Registration | 0/? | Not started | - |
| 11. Community Plugin Submission | 0/? | Not started | - |

---
*Roadmap created: 2026-02-26*
*Last updated: 2026-02-26 after Phase 8 execution complete*
