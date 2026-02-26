# Requirements: Redhook Content Coach

**Defined:** 2026-02-26
**Core Value:** Eliminate the friction between "I should write something" and "here's a polished post" -- by providing an AI coach that already knows your voice, your frameworks, and what works for your audience.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Foundation

- [x] **FNDX-01**: Content directory structure with standardized file formats (markdown + YAML frontmatter) and manifest files
- [x] **FNDX-02**: CLAUDE.md routing layer (<100 lines) that sets brand context and routes to skills
- [x] **FNDX-03**: Brand profile for each brand (agency, personal/fractional CTO, freelance dev product) with voice, ICP, tone, golden sentences, and platform preferences

### Brand Management

- [x] **BRND-01**: /draft:new-brand skill -- create new brand directory, profile with manifest schema, subdirectories, and CLAUDE.md entry
- [x] **BRND-02**: /draft:edit-brand skill -- interactively edit an existing brand's profile (voice, golden sentences, ICP, platform preferences)
- [x] **BRND-03**: /draft:list-brands skill -- list all available brands with tagline, platforms, and placeholder/filled status

### Skills

- [x] **SKLL-01**: /draft:write skill with hook-first flow -- pick brand, pick/generate hook, draft, polish
- [x] **SKLL-02**: /draft:hook skill -- browse, search, random, and generate hooks from the database
- [x] **SKLL-03**: /draft:edit skill -- paste a draft, get critique with specific improvements
- [x] **SKLL-04**: /draft:idea skill -- generate content ideas based on brand, content pillars, and funnel stage
- [x] **SKLL-05**: /draft:idea transcript mining -- process call transcripts (sales, coaching, client calls) to extract content ideas and themes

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

## v2 Requirements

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

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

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

**Coverage:**
- v1 requirements: 23 total
- Mapped to phases: 23
- Unmapped: 0

---
*Requirements defined: 2026-02-26*
*Last updated: 2026-02-26 after Phase 8 execution complete*
