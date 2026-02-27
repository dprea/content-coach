# Requirements: Redhook Content Coach

**Defined:** 2026-02-26
**Core Value:** Eliminate the friction between "I have something to say" and "here's a polished post I actually wrote" -- by providing an AI coach that already knows your voice, your frameworks, and what works for your audience. The coach never writes for you; it helps you write better.

## Milestone 1 Requirements (Complete)

All 23 requirements shipped and validated in Milestone 1.

### Foundation

- [x] **FNDX-01**: Content directory structure with standardized file formats (markdown + YAML frontmatter) and manifest files
- [x] **FNDX-02**: CLAUDE.md routing layer (<100 lines) that sets brand context and routes to skills
- [x] **FNDX-03**: Brand profile for each brand (agency, personal/fractional CTO, freelance dev product) with voice, ICP, tone, golden sentences, and platform preferences

### Brand Management

- [x] **BRND-01**: /coach:new-brand skill -- create new brand directory, profile with manifest schema, subdirectories, and CLAUDE.md entry
- [x] **BRND-02**: /coach:edit-brand skill -- interactively edit an existing brand's profile (voice, golden sentences, ICP, platform preferences)
- [x] **BRND-03**: /coach:list-brands skill -- list all available brands with tagline, platforms, and placeholder/filled status

### Skills

- [x] **SKLL-01**: /coach:write skill with hook-first flow -- pick brand, pick/generate hook, draft, polish
- [x] **SKLL-02**: /coach:hook skill -- browse, search, random, and generate hooks from the database
- [x] **SKLL-03**: /coach:edit skill -- paste a draft, get critique with specific improvements
- [x] **SKLL-04**: /coach:idea skill -- generate content ideas based on brand, content pillars, and funnel stage
- [x] **SKLL-05**: /coach:idea transcript mining -- process call transcripts (sales, coaching, client calls) to extract content ideas and themes

### Content Storage

- [x] **STOR-01**: Writing samples per brand stored as voice/style reference
- [x] **STOR-02**: Best-performing posts archive per brand with notes on why they worked
- [x] **STOR-03**: Hook template library -- fill-in-the-blank formulas organized by framework (PAS, contrarian, story, etc.)
- [x] **STOR-04**: Proven hooks collection -- user's own top-performing hooks saved for remix

### Knowledge

- [x] **KNOW-01**: Course framework library -- store principles and frameworks from courses as reference cards
- [x] **KNOW-02**: Platform playbooks -- platform-specific best practices for LinkedIn and newsletter

### Platform Output

- [x] **PLAT-01**: LinkedIn post output -- long-form posts with proper formatting
- [x] **PLAT-02**: Newsletter/email output -- longer form direct-to-subscriber content

### Coaching

- [x] **COCH-01**: Draft critique mode -- analyze draft, identify weaknesses, suggest specific improvements
- [x] **COCH-02**: Guided writing mode -- step-by-step hook, body, CTA with coaching at each step
- [x] **COCH-03**: TOFU/MOFU/BOFU tagging -- tag posts by funnel stage, track content mix balance, optimize for target stage
- [x] **COCH-04**: Content repurposing -- take one piece and reshape for other platforms/formats

## Milestone 2 Requirements

Requirements for Coaching Experience milestone. Reworks core skills from generation to coaching and adds persistence + engagement capabilities.

### Foundations

- [x] **FNDS-01**: Coaching reference files -- engagement checklist, hook calibration guide, and shared coaching principles loaded on demand by skills
- [x] **FNDS-02**: Schema extensions -- ideas bank schema, extended draft schema (status, coaching history, source_idea backlink), manifest updates
- [x] **FNDS-03**: Setup and new-brand skill updates -- create ideas/ and drafts/ directories during bootstrap; plugin.json version bump to 3.0.0

### Coaching Rework

- [x] **RWRK-01**: /coach:write rewritten to coaching mode -- section-by-section (hook, body, CTA), author writes each section. Coach asks upfront what emotion the author is going for and the goal of the post. Coach provides phrase-level suggestions AND full-post evaluation (coherence, alignment to original idea, funnel stage fit if targeted). Coach evaluates whether content will resonate with the ICP -- the ICP is the hero, not the author; the author is the guide. Ensures the ICP is recognized and centered throughout.
- [ ] **RWRK-02**: /coach:edit rewritten to coaching mode -- question-first critique, removes full-draft rewrite offers, suggests specific phrase-level alternatives only
- [x] **RWRK-03**: /coach:hook generate mode reworked to "build a hook together" -- ask about core tension and emotion, show structural templates, author fills in, coach evaluates
- [x] **RWRK-04**: /coach:idea rewritten to coaching-first ideation -- discovery questions ("What frustrated you this week?") instead of AI-generated idea lists
- [x] **RWRK-05**: Anti-AI-ism guardrails -- coach flags AI-telling patterns in author's text (em dash overuse, "it's not X, it's Y" constructions, and other trademark AI giveaways) and ensures its own suggestions/templates sound human. Applies to all coaching skills and any content the coach generates or ideates. Extensible pattern list that can grow as new AI-isms are identified.

### Persistence

- [x] **PRST-01**: Saved drafts with lifecycle states (stub, in-progress, review, final) and coaching history append-only log for session context
- [x] **PRST-02**: Draft session resumption -- detect in-progress drafts at session start, offer to resume, restore context from coaching history
- [x] **PRST-03**: Ideas bank -- per-brand ideas stored as markdown with status tracking (raw, shaped, promoted-to-draft) and source tagging
- [x] **PRST-04**: Ideas bank retrieval -- proactive surfacing of existing ideas at session start in coaching skills, browsable by recency/source/tag

### Engagement & Calibration

- [ ] **ENGM-01**: Engagement coaching -- real-time coaching on open loops, unresolved tension, comment-driving hooks, and CTA specificity during writing and editing
- [x] **ENGM-02**: Hook calibration -- qualitative controversy gauge + emotional driver analysis with author intent confirmation ("Is this the register you want?")
- [x] **ENGM-03**: Post + comment pairing -- when writing a reaction post, coach both the standalone post AND an authentic comment on the original

### Conversational

- [ ] **CONV-01**: Conversational coaching mode -- CLAUDE.md behavioral rules: default to questions, never generate unsolicited, save conversation outputs to ideas bank, bridge to structured skills at natural action points

## Future Requirements

Deferred to later milestones. Tracked but not in current roadmap.

### Content Organization

- **ORGN-01**: Brain dump parsing and topic splitting -- accept unstructured text, identify themes, propose splits, save to ideas bank
- **ORGN-02**: Writer's block prompt system -- actionable prompts that send the author into their life for raw material

### Platform Expansion

- **PLAT-03**: Twitter/X posts and threads
- **PLAT-04**: Video scripts -- short-form (TikTok/Shorts) and long-form (YouTube)

### Strategy

- **STRT-01**: Content calendar integration

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Post scheduling | Handled by existing scheduler tool |
| Analytics/metrics ingestion | User identifies best performing posts manually |
| Image/visual creation | Text content only |
| Social media API integrations | No platform account management |
| Team collaboration | Single-user tool |
| SEO optimization | Not relevant for social/newsletter content |
| Auto-generate full posts | Undermines coaching philosophy -- authenticity dies |
| Automatic hook optimization | AI rewrites author's hook, voice disappears |
| AI-written comments | LinkedIn detects manufactured engagement patterns |
| Engagement score predictions | Optimizes for metrics, not authentic expression |
| Fill-and-publish templates | Antithesis of coached authentic voice |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

### Milestone 1

| Requirement | Phase | Status |
|-------------|-------|--------|
| FNDX-01 | Phase 1: Foundation | Complete |
| FNDX-02 | Phase 1: Foundation | Complete |
| FNDX-03 | Phase 1: Foundation | Complete |
| BRND-01 | Phase 1.1: Brand Management | Complete |
| BRND-02 | Phase 1.1: Brand Management | Complete |
| BRND-03 | Phase 1.1: Brand Management | Complete |
| SKLL-01 | Phase 4: Core Writing Skill | Complete |
| SKLL-02 | Phase 6: Hook Skill | Complete |
| SKLL-03 | Phase 5: Edit and Critique | Complete |
| SKLL-04 | Phase 8: Ideation and Strategy | Complete |
| SKLL-05 | Phase 8: Ideation and Strategy | Complete |
| STOR-01 | Phase 2: Content Library | Complete |
| STOR-02 | Phase 2: Content Library | Complete |
| STOR-03 | Phase 3: Hook Database | Complete |
| STOR-04 | Phase 3: Hook Database | Complete |
| KNOW-01 | Phase 7: Knowledge Base | Complete |
| KNOW-02 | Phase 7: Knowledge Base | Complete |
| PLAT-01 | Phase 4: Core Writing Skill | Complete |
| PLAT-02 | Phase 4: Core Writing Skill | Complete |
| COCH-01 | Phase 5: Edit and Critique | Complete |
| COCH-02 | Phase 5: Edit and Critique | Complete |
| COCH-03 | Phase 8: Ideation and Strategy | Complete |
| COCH-04 | Phase 8: Ideation and Strategy | Complete |

### Milestone 2

| Requirement | Phase | Status |
|-------------|-------|--------|
| FNDS-01 | Phase 12: Foundations | Complete |
| FNDS-02 | Phase 12: Foundations | Complete |
| FNDS-03 | Phase 12: Foundations | Complete |
| RWRK-01 | Phase 15: Write Coaching + Draft Persistence | Complete |
| RWRK-02 | Phase 16: Edit Coaching + Engagement | Pending |
| RWRK-03 | Phase 14: Hook Calibration | Complete |
| RWRK-04 | Phase 13: Idea Coaching + Ideas Bank | Complete |
| RWRK-05 | Phase 12: Foundations | Complete |
| PRST-01 | Phase 15: Write Coaching + Draft Persistence | Complete |
| PRST-02 | Phase 15: Write Coaching + Draft Persistence | Complete |
| PRST-03 | Phase 13: Idea Coaching + Ideas Bank | Complete |
| PRST-04 | Phase 13: Idea Coaching + Ideas Bank | Complete |
| ENGM-01 | Phase 16: Edit Coaching + Engagement | Pending |
| ENGM-02 | Phase 14: Hook Calibration | Complete |
| ENGM-03 | Phase 15: Write Coaching + Draft Persistence | Complete |
| CONV-01 | Phase 17: Conversational Coaching | Pending |

**Coverage:**
- Milestone 1 requirements: 23 total (all complete)
- Milestone 2 requirements: 16 total
- Mapped to phases: 16/16
- Unmapped: 0

---
*Requirements defined: 2026-02-26*
*Last updated: 2026-02-27 -- Phase 15 requirements complete (RWRK-01, PRST-01, PRST-02, ENGM-03)*
