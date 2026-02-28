# Roadmap: Redhook Content Coach

## Milestones

### Milestone 1: Plugin Foundation (COMPLETE)
Built the complete plugin skeleton — brand profiles, content library, hook database, writing/editing/ideation skills, knowledge base, and distribution packaging. Delivered a working tool with 11 skills covering the full content creation workflow.

### Milestone 2: Coaching Experience (CURRENT)
Rework the core experience from "AI generates drafts" to "AI coaches the author." The coach helps you think, organize, sharpen, and iterate — but you write. New capabilities: ideas bank, saved drafts, engagement coaching, hook calibration, post + comment pairing, and conversational coaching.

### Milestone 3: Community Release
Submit the plugin to the Claude Community Plugin directory for other creators to discover and use.

---

## Overview

Redhook Content Coach is a Claude Code plugin that acts as a content coach — not a ghostwriter. It knows the user's brands, voice, frameworks, and best-performing content so every session starts with full context. The coach helps authors think, organize, sharpen, and iterate on their own writing. It pushes for engagement — open loops, unresolved tension, hooks that drive comments, and CTAs that convert.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

### Milestone 1 (Complete)

- [x] **Phase 1: Foundation** - Project skeleton, CLAUDE.md routing, and brand profiles
- [x] **Phase 1.1: Brand Management** - INSERTED — brand management skills
- [x] **Phase 2: Content Library** - Writing samples and best-performing post archives per brand
- [x] **Phase 3: Hook Database** - Hook template library and proven hooks collection
- [x] **Phase 4: Core Writing Skill** - /write skill with hook-first flow and platform output
- [x] **Phase 5: Edit and Critique** - /edit skill with critique mode and guided writing
- [x] **Phase 6: Hook Skill** - Dedicated /hook browsing, search, and generation skill
- [x] **Phase 7: Knowledge Base** - Course frameworks and platform playbooks
- [x] **Phase 8: Ideation and Strategy** - /idea skill, transcript mining, funnel tagging, repurposing
- [x] **Phase 9: Plugin Distribution Setup** - Package plugin for marketplace distribution
- [x] **Phase 10: Coach Command Registration** - Plugin registration and command verification

### Milestone 2: Coaching Experience (Current)

- [x] **Phase 12: Foundations** - Coaching reference files, schema extensions, setup/bootstrap updates, anti-AI-ism guardrails
- [ ] **Phase 13: Idea Coaching + Ideas Bank** - /coach:idea rework to coaching-first ideation with persistent ideas bank and proactive retrieval
- [x] **Phase 14: Hook Calibration** - /coach:hook rework to collaborative hook building with controversy gauge and emotional driver analysis
- [x] **Phase 15: Write Coaching + Draft Persistence** - /coach:write rework to section-by-section coaching with saved drafts, session resumption, and post + comment pairing
- [x] **Phase 16: Edit Coaching + Engagement** - /coach:edit rework to question-first coaching with real-time engagement coaching
- [x] **Phase 17: Conversational Coaching** - CLAUDE.md behavioral rules for questions-first conversational mode with ideas bank integration

### Milestone 3: Community Release

- [ ] **Phase TBD: Community Plugin Submission** - Submit plugin to Claude Community Plugin directory

## Phase Details

<details>
<summary>Milestone 1 (Phases 1-10) -- Complete</summary>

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
- [x] 10-01-PLAN.md -- Plugin registration, draft-to-coach reference fixes, and git rm deleted files
- [x] 10-02-PLAN.md -- User verification that commands register after restart

</details>

### Phase 12: Foundations
**Goal**: All coaching methodology, schemas, and bootstrap infrastructure are in place so every subsequent skill rewrite has stable reference files to load and stable schemas to read/write
**Depends on**: Phase 10
**Requirements**: FNDS-01, FNDS-02, FNDS-03, RWRK-05
**Success Criteria** (what must be TRUE):
  1. Coaching reference files exist (engagement checklist, hook calibration guide, coaching principles with anti-AI-ism pattern list) and any skill can load them on demand by path
  2. Manifest documents ideas bank schema, extended draft schema (status, coaching history, source_idea backlink), and all new frontmatter fields
  3. /coach:setup and /coach:new-brand create ideas/ and drafts/ directories during bootstrap, and existing brands can be upgraded without data loss
  4. coaching-principles.md contains an extensible anti-AI-ism pattern list (em dash overuse, "it's not X, it's Y" constructions, and other telltale AI patterns) that all coaching skills reference
  5. plugin.json version is bumped to 3.0.0
**Plans**: 3 plans

Plans:
- [x] 12-01-PLAN.md -- Coaching reference files (coaching-principles.md, engagement-checklist.md, hook-calibration.md)
- [x] 12-02-PLAN.md -- Schema extensions and manifest update (ideas bank schema, extended draft schema, version bump to 2)
- [x] 12-03-PLAN.md -- Setup/new-brand skill updates (ideas/ and drafts/ directories) and plugin.json version bump to 3.0.0

### Phase 13: Idea Coaching + Ideas Bank
**Goal**: User can explore and develop content ideas through coached discovery -- the coach asks questions to draw out what the author actually thinks, and ideas persist across sessions for later development
**Depends on**: Phase 12
**Requirements**: RWRK-04, PRST-03, PRST-04
**Success Criteria** (what must be TRUE):
  1. /coach:idea starts with discovery questions ("What frustrated you this week?" "What did a client say that surprised you?") instead of generating idea lists
  2. Ideas are saved as markdown files per brand with status tracking (raw, shaped, promoted-to-draft) and the author can browse them by recency, source, or tag
  3. Coaching skills proactively surface existing ideas at session start -- the author sees relevant past ideas before starting new work
  4. The coaching interaction model is validated: the coach responds to what the author says, never generates ideas on the author's behalf
**Plans**: 1 plan

Plans:
- [x] 13-01-PLAN.md -- Coaching-first idea skill rewrite with 3 modes, ideas bank CRUD, and proactive surfacing

### Phase 14: Hook Calibration
**Goal**: User can build hooks collaboratively with the coach -- exploring core tension and emotion, filling in structural templates, and getting calibration feedback on controversy level and emotional register
**Depends on**: Phase 12
**Requirements**: RWRK-03, ENGM-02
**Success Criteria** (what must be TRUE):
  1. /coach:hook generate mode asks about the core tension and the emotion the author wants to evoke before showing any templates
  2. The author fills in hook templates themselves; the coach evaluates the result rather than generating completed hooks
  3. Hook calibration provides a qualitative controversy gauge and emotional driver analysis, then confirms intent with the author ("Is this the register you want for your audience?")
**Plans**: 1 plan

Plans:
- [x] 14-01-PLAN.md -- Rewrite hook SKILL.md with Build mode (4-phase coaching flow), calibration, and coaching-principles integration

### Phase 15: Write Coaching + Draft Persistence
**Goal**: User writes posts section-by-section with the coach providing phrase-level suggestions and full-post evaluation -- drafts persist across sessions so the author can write the hook today and the body tomorrow
**Depends on**: Phase 13, Phase 14
**Requirements**: RWRK-01, PRST-01, PRST-02, ENGM-03
**Success Criteria** (what must be TRUE):
  1. /coach:write walks the author through hook, body, and CTA one section at a time -- the author writes each section, the coach evaluates and suggests phrase-level improvements
  2. The coach asks upfront what emotion the author is going for and the goal of the post, then evaluates coherence, ICP resonance, and alignment to original idea throughout
  3. Drafts save with lifecycle states (stub, in-progress, review, final) and an append-only coaching history log that captures session context
  4. At session start, the coach detects in-progress drafts, offers to resume, and restores context from the coaching history without the author re-explaining anything
  5. When writing a reaction post, the coach helps the author craft both the standalone post AND an authentic comment on the original post
**Plans**: 1 plan

Plans:
- [x] 15-01-PLAN.md -- Rewrite write SKILL.md with coaching-first section-by-section flow, draft persistence, session resumption, and reaction post mode

### Phase 16: Edit Coaching + Engagement
**Goal**: User receives question-first critique that teaches engagement techniques -- the coach asks "what were you trying to do here?" before suggesting changes, and coaches on open loops, tension, and CTAs in real time
**Depends on**: Phase 15
**Requirements**: RWRK-02, ENGM-01
**Success Criteria** (what must be TRUE):
  1. /coach:edit opens with questions about the author's intent before providing any critique -- "What is this post supposed to make the reader feel?" "What action do you want them to take?"
  2. Critique suggests specific phrase-level alternatives only -- the coach never offers to rewrite full paragraphs or full drafts
  3. Engagement coaching surfaces during writing and editing: the coach identifies where open loops could be stronger, where tension resolves too early, where the CTA could be more specific
  4. The author learns engagement techniques through the coaching rather than receiving "engaging" text written for them
**Plans**: 1 plan

Plans:
- [x] 16-01-PLAN.md -- Rewrite edit/SKILL.md with coaching-first critique, engagement coaching integration, and draft pipeline handoff

### Phase 17: Conversational Coaching
**Goal**: User can have natural coaching conversations outside structured skills -- the coach defaults to questions, saves useful outputs to the ideas bank, and bridges to structured skills when the author is ready to act
**Depends on**: Phase 16
**Requirements**: CONV-01
**Success Criteria** (what must be TRUE):
  1. The coach defaults to asking questions in open conversation -- it never generates unsolicited content (posts, hooks, outlines)
  2. When a conversation produces a usable idea, the coach offers to save it to the ideas bank with appropriate tagging
  3. At natural action points ("I think I want to write about this"), the coach bridges to the appropriate structured skill (/coach:write, /coach:hook, etc.)
  4. After extended conversation without concrete output, the coach gently redirects toward saving an idea or starting a structured workflow
**Plans**: 1 plan

Plans:
- [x] 17-01-PLAN.md -- Create conversational coaching agent, plugin settings, and version bump

## Milestone 1 Progress

| Phase | Plans Complete | Status | Completed |
|-------|---------------|--------|-----------|
| 1. Foundation | 3/3 | Complete | 2026-02-26 |
| 1.1 Brand Management | 2/2 | Complete | 2026-02-26 |
| 2. Content Library | 2/2 | Complete | 2026-02-26 |
| 3. Hook Database | 2/2 | Complete | 2026-02-26 |
| 4. Core Writing Skill | 2/2 | Complete | 2026-02-26 |
| 5. Edit and Critique | 2/2 | Complete | 2026-02-26 |
| 6. Hook Skill | 1/1 | Complete | 2026-02-26 |
| 7. Knowledge Base | 2/2 | Complete | 2026-02-26 |
| 8. Ideation and Strategy | 2/2 | Complete | 2026-02-26 |
| 9. Plugin Distribution Setup | 3/3 | Complete | 2026-02-26 |
| 10. Coach Command Registration | 2/2 | Complete | 2026-02-27 |

**Milestone 1 Total:** 27 plans across 11 phases -- all complete.

## Milestone 2 Progress

| Phase | Plans Complete | Status | Completed |
|-------|---------------|--------|-----------|
| 12. Foundations | 3/3 | Complete | 2026-02-27 |
| 13. Idea Coaching + Ideas Bank | 1/1 | Complete | 2026-02-27 |
| 14. Hook Calibration | 1/1 | Complete | 2026-02-27 |
| 15. Write Coaching + Draft Persistence | 1/1 | Complete | 2026-02-27 |
| 16. Edit Coaching + Engagement | 1/1 | Complete | 2026-02-27 |
| 17. Conversational Coaching | 1/1 | Complete | 2026-02-27 |

**Milestone 2 Total:** 6 phases, 16 requirements mapped.

---
*Roadmap created: 2026-02-26*
*Milestone 1 completed: 2026-02-27*
*Milestone 2 roadmap created: 2026-02-27*
*Last updated: 2026-02-27*
*Phase 12 completed: 2026-02-27*
*Phase 13 completed: 2026-02-27*
*Phase 14 completed: 2026-02-27*
*Phase 15 completed: 2026-02-27*
*Phase 16 completed: 2026-02-27*
*Phase 17 completed: 2026-02-27*
