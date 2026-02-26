# Project Research Summary

**Project:** Redhook Content Coaching Skill
**Domain:** Claude Code skill — multi-brand content coaching assistant with filesystem-based persistence
**Researched:** 2026-02-26
**Confidence:** HIGH

## Executive Summary

This project is not a traditional software product. It is a Claude Code skill — a set of SKILL.md-defined workflows backed by a structured filesystem acting as the database. The entire system runs locally: no servers, no APIs, no dependencies. The recommended approach is to build four focused skills (`/write`, `/hook`, `/edit`, `/coach`) that read brand profiles, hook databases, and copywriting frameworks on demand from a `content/` directory. CLAUDE.md serves as a lightweight session-start prompt (under 100 lines), not as a knowledge base. This architecture follows Claude Code's official progressive disclosure pattern and keeps context usage proportional to the task at hand.

The biggest competitive advantage of this approach over SaaS tools (Jasper, Taplio, AuthoredUp) is the hook-first workflow: content creation begins with hook selection or generation, then expands outward. No existing tool makes hooks the primary creative entry point with a browsable database, generative layer, and structural connection to full post drafting. Combined with personalized course framework application and "why it worked" annotated post archives, this CLI tool can deliver coaching that no SaaS product can replicate at the individual creator level.

The critical risks are all architectural: context window saturation from over-loading reference material, brand voice cross-contamination in multi-brand sessions, CLAUDE.md bloat causing instruction amnesia, and filesystem schema lock-in after content accumulates. Every one of these risks is a Phase 1 concern — the file structure and skill design decisions made at the start are permanent. Get the foundation right before populating a single hook or brand profile.

## Key Findings

### Recommended Stack

This is a Claude Code skill, not a software project. See [STACK.md](.planning/research/STACK.md) for full detail.

The "stack" is file organization plus Claude Code's skill system. There is no code to compile, no server to run, no packages to install. Skills are SKILL.md directories under `.claude/skills/`. Persistent data lives in markdown and YAML files on the local filesystem. Git provides version control.

**Core technologies:**
- **Claude Code Skills (`SKILL.md` directories):** Slash command + auto-invocation definitions — the official, current skill system, superseding the legacy `.claude/commands/` pattern
- **CLAUDE.md (project root):** Loaded every session; the single source of global coaching rules and skill routing hints — must stay under 100 lines
- **Markdown + YAML frontmatter:** Content storage for all brand profiles, hooks, writing samples, and frameworks — human-readable, git-diffable, zero tooling required
- **Filesystem directory structure:** The "database" — directories as tables, files as records, YAML frontmatter as schema; Claude's Grep/Glob/Read tools serve as the query engine
- **Git:** Version control for all content and configuration — already initialized in the project

**What to avoid:** SQLite or any database, JSON for content files, MCP servers for local data, complex templating engines, subagents for conversational workflows (subagents fork context and lose conversation history, which kills the coaching loop).

### Expected Features

See [FEATURES.md](.planning/research/FEATURES.md) for full competitor analysis and feature prioritization matrix.

**Must have (v1 table stakes):**
- Brand profile storage (3 brands: agency, personal, freelance-dev) — without this the skill is just generic Claude
- Hook database seeded with fill-in-the-blank templates + user's own proven hooks
- Hook-first writing workflow: pick/generate hook → expand to body → format for platform
- Writing frameworks (PAS, AIDA, BAB) baked into the writing skill
- Draft critique mode — the #1 coaching feature; must include concrete rewrites, not just diagnosis
- Multi-platform output formatting: LinkedIn, X, newsletter at minimum

**Should have (v1.x after core loop validates):**
- Course framework library (personalized methodology, not generic templates — major differentiator)
- Writing sample library per brand for voice calibration
- Best-performing post archive with "why it worked" annotations
- Coaching mode switching: critique / guide / suggest
- Writer's block assistance (angle suggestions, hook riffing, remix past winners)
- Video script structure for short-form and long-form

**Defer (v2+):**
- TOFU/MOFU/BOFU funnel tracking — needs a populated post archive before it is meaningful
- Content repurposing across platforms — requires all platform formats to be mature
- Hook effectiveness tracking — needs the annotation habit established first
- Cross-brand content adaptation — requires deep voice mastery across all brands

**Anti-features (deliberately excluded):** Post scheduling/publishing, analytics ingestion, image/carousel generation, SEO optimization, content calendars, real-time collaboration. These either require fragile external API integrations, are the wrong interface for CLI, or duplicate tools the user already has.

### Architecture Approach

The system separates **behavior** (skills that define what Claude does) from **knowledge** (content files that skills read on demand). This is the critical design principle. Skills load their supporting files progressively — only SKILL.md frontmatter descriptions (~100 tokens each) load at session start; full skill content and knowledge files load only when invoked. See [ARCHITECTURE.md](.planning/research/ARCHITECTURE.md) for data flows, token budgets, and component diagrams.

**Major components:**
1. **CLAUDE.md (root):** Coaching persona, global behavior rules, skill routing hints — kept under 100 lines; never contains domain knowledge
2. **`.claude/skills/`:** Five skill directories (`write/`, `hook/`, `edit/`, `idea/`, `coach/`), each with SKILL.md plus supporting files (platform templates, editing rubric)
3. **`content/brands/{name}/`:** One directory per brand with `profile.md` (voice, ICP, tone), `samples/` (writing examples), and `best-posts/` (annotated winners) — brand profile is the single source of truth for voice
4. **`content/hooks/`:** `templates.md` (fill-in-the-blank) plus `proven/{brand}.md` (hooks extracted from real posts) — separated by purpose
5. **`content/frameworks/`:** Copywriting formulas, platform playbooks, course notes — loaded on demand by the coaching and writing skills
6. **`content/funnel/taxonomy.md`:** TOFU/MOFU/BOFU definitions and tagging rules

**Brand context injection** is the key pattern: every content-producing skill reads the target brand's `profile.md` before generating output. Skills are brand-agnostic — they construct file paths from the brand argument, so adding a fourth brand requires only a new directory, not skill edits.

### Critical Pitfalls

See [PITFALLS.md](.planning/research/PITFALLS.md) for full prevention strategies, recovery costs, and phase mapping.

1. **Context window saturation from eagerly-loaded reference material** — Structure skills for on-demand loading from day one. Keep SKILL.md under 500 lines; move reference material to supporting files. A full `/write` workflow should load 5-8 files totaling ~1,500 tokens, not the entire content library. Must be designed in Phase 1; retrofitting is painful.

2. **Brand voice cross-contamination across multi-brand sessions** — One brand per session as a hard rule. Include 3-5 "golden sentences" per brand that anchor the LLM's voice pattern. Store brands in isolated directories (never a combined file). Test brand-switching explicitly in Phase 2 before populating content.

3. **CLAUDE.md bloat causing instruction amnesia** — Enforce a hard 100-line limit. Every piece of domain knowledge goes into a skill, not CLAUDE.md. Official docs are explicit: instruction-following quality degrades uniformly as CLAUDE.md grows. Audit at every phase boundary.

4. **Template-dependent output that kills authentic voice** — Bake anti-template instructions into skill prompts: "Use this framework as structural guide, then break the pattern in at least one place." The writing samples (not the templates) provide voice. The coaching skill must critique for sounding templated, not just for structural compliance. Address in Phase 3.

5. **Filesystem schema lock-in without migration path** — Design the directory structure for the known future (personal/CTO brand split is coming). Use a manifest or index file so skills reference logical names, not hardcoded paths. Choose markdown over JSON. Document the structure in a dedicated reference file. This decision is permanent — get it right in Phase 1.

## Implications for Roadmap

The architecture research provides an explicit build order based on real dependencies. The following phase structure derives directly from that dependency graph, reinforced by the pitfall-to-phase mapping in PITFALLS.md.

### Phase 1: Foundation
**Rationale:** Every other component depends on the directory structure, CLAUDE.md, and at least one brand profile existing first. This phase has the highest long-term consequence — wrong decisions here require painful retrofits. Three of five critical pitfalls (context saturation, CLAUDE.md bloat, schema lock-in) must be addressed in this phase.
**Delivers:** Working project skeleton with correct file layout, CLAUDE.md under 100 lines, one brand profile, a documented structure reference, and a test verifying a fourth brand can be added by creating a directory only.
**Addresses (from FEATURES.md):** Brand profile storage (P1), file format standards for all subsequent content
**Avoids (from PITFALLS.md):** Schema lock-in, CLAUDE.md bloat, context saturation architecture errors

### Phase 2: Brand Profiles
**Rationale:** Brand context injection is the prerequisite for every content-producing skill. Voice cross-contamination is a Phase 1/2 concern — the isolated file structure is set in Phase 1, but voice anchoring (golden sentences, canonical samples) requires actual profile content.
**Delivers:** Complete brand profiles for all three brands (agency, personal, freelance-dev) with voice descriptors, ICP, tone rules, dos/don'ts, and 3-5 golden sentences each. Minimal writing samples (3-5 per brand) seeded for voice calibration.
**Addresses (from FEATURES.md):** Brand voice awareness (table stakes), multi-brand context switching (differentiator)
**Avoids (from PITFALLS.md):** Brand voice cross-contamination — test explicitly with sequential brand invocations

### Phase 3: Core Writing Workflow
**Rationale:** The `/write` skill is the primary daily workflow. Hook database must exist before the hook-first workflow makes sense. Platform templates come alongside `/write` as supporting files.
**Delivers:** `/write` skill with hook-first flow (browse proven hooks → expand to body → format for platform), seed hook template library, LinkedIn + X + newsletter platform templates, funnel taxonomy file with TOFU/MOFU/BOFU definitions.
**Addresses (from FEATURES.md):** Hook generation (P1), hook-first workflow (P1 differentiator), writing frameworks PAS/AIDA/BAB (P1), multi-platform formatting (P1)
**Avoids (from PITFALLS.md):** Template-dependent output — bake anti-template instructions into `/write` skill at build time, not as an afterthought

### Phase 4: Refinement Loop
**Rationale:** You cannot edit without drafts, but the editing skill is the second most-used daily workflow. The `/hook` skill adds dedicated hook browsing and generation beyond what `/write` offers inline.
**Delivers:** `/edit` skill with editing rubric (hook strength, structure, pacing, CTA, brand voice compliance), `/hook` skill for browsable hook database with random/browse/generate modes.
**Addresses (from FEATURES.md):** Draft critique mode (P1), writer's block assistance (P2), coaching modes (P2)
**Avoids (from PITFALLS.md):** Coaching mode too rigid — critique must always include concrete rewrites; verify user with NO starting point can get help

### Phase 5: Knowledge Expansion
**Rationale:** Course frameworks and best-performing post archives are high-value differentiators but require the core writing loop to be validated first. These enhance rather than enable.
**Delivers:** Copywriting framework library (PAS/AIDA/BAB distilled into principle cards under 20 lines each), platform playbooks for each channel, best-performing post archive structure with annotation format, course notes ingestion pattern.
**Addresses (from FEATURES.md):** Course framework application (P2 differentiator), best-performing post archive (P2), framework-aware coaching
**Avoids (from PITFALLS.md):** Unprocessed course material — distill into principle cards, not raw dumps; enforce under 20 lines per framework

### Phase 6: Coaching and Ideation
**Rationale:** The `/coach` and `/idea` skills are catch-alls that depend on the full knowledge base being populated. Open-ended coaching is only as good as the content it can draw on.
**Delivers:** `/coach` skill for open-ended strategy and creative direction, `/idea` skill for writer's block and angle generation, video script templates (short-form and long-form), coaching mode switching (critique / guide / suggest).
**Addresses (from FEATURES.md):** Conversational coaching (P1 — native to Claude Code), writer's block assistance (P2), video script structure (P2), coaching modes (P2)
**Avoids (from PITFALLS.md):** Over-structured workflow — match user's natural process; offer structure optionally

### Phase 7: Secondary Brands + Polish
**Rationale:** Once the full workflow is validated with the primary brand, extend the pattern to brands 2 and 3. Repeat Phase 2-4 for each additional brand.
**Delivers:** Complete brand profiles, samples, proven hooks, and validation testing for all three brands. TOFU/MOFU/BOFU tracking capability once post archive is populated. Content repurposing groundwork.
**Addresses (from FEATURES.md):** Multi-brand context switching (fully realized), TOFU/MOFU/BOFU tagging (v2 readiness), cross-brand adaptation (v2 foundation)
**Avoids (from PITFALLS.md):** Brand voice cross-contamination across all three — run cross-brand testing before declaring complete

### Phase Ordering Rationale

- **Foundation before brand profiles:** You cannot build a brand profile file if you do not know where it will live and what format it will use. Schema decisions are permanent.
- **Brand profiles before any skill:** Every content-producing skill reads `profile.md` first. An empty or missing profile produces generic output that undermines the tool's entire value proposition.
- **Writing before editing:** Nothing to edit without drafts. The `/write` skill is the content source; `/edit` is the refinement step.
- **Hooks alongside writing, not before:** A minimal template library can bootstrap the hook-first workflow; the hook database grows through use.
- **Knowledge expansion after core loop validates:** Course frameworks and post archives are enhancers. Adding them before the writing loop is proven wastes effort if the loop needs redesign.
- **Coaching last:** The `/coach` and `/idea` skills are most valuable when they can draw on a populated knowledge base.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 5 (Knowledge Expansion):** Course material ingestion patterns are underspecified. The principle card format (under 20 lines per framework) is the recommendation, but how to structure the ingestion workflow for raw PDFs and notes may need a dedicated research pass.
- **Phase 7 (Secondary Brands + Polish):** TOFU/MOFU/BOFU funnel mix tracking has sparse documentation at the individual creator level. The taxonomy is clear; the tracking mechanism and rebalancing suggestions are less validated.

Phases with well-documented patterns (standard implementation, skip additional research):
- **Phase 1 (Foundation):** Claude Code skill structure is thoroughly documented in official docs. Directory layout, CLAUDE.md sizing, and file format conventions are unambiguous.
- **Phase 2 (Brand Profiles):** YAML profile format and golden sentence voice anchoring are established patterns with good official and community documentation.
- **Phase 3 (Core Writing Workflow):** Brand context injection, hook-first flow, and platform templates are all well-documented in official Claude Code skill authoring best practices.
- **Phase 4 (Refinement Loop):** Editing rubric and hook skill architecture follow standard progressive disclosure patterns.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | All core recommendations sourced from official Claude Code docs (Skills, Memory, Best Practices, Sub-agents). No version uncertainties — this is a file-format system, not a versioned dependency graph. |
| Features | MEDIUM-HIGH | Table stakes and differentiators are well-grounded in competitor analysis (Jasper, Taplio, AuthoredUp, Typeshare, Supergrow). CLI-specific advantages are architectural assessments, not market-verified. Anti-features are principled exclusions, not validated against actual user demand. |
| Architecture | HIGH | Official Claude Code skill authoring best practices are explicit about SKILL.md sizing, progressive disclosure, supporting files, and context budgets. Component boundaries and data flow patterns have multiple confirming sources including community examples. |
| Pitfalls | HIGH (structural pitfalls) / MEDIUM (brand voice) | Context saturation, CLAUDE.md bloat, and schema lock-in are confirmed by official docs and practical community analysis. Brand voice cross-contamination patterns are from AI brand voice research (multiple sources, academic including IEEE) but not Claude Code-specific studies. |

**Overall confidence:** HIGH

### Gaps to Address

- **Personal brand vs. freelance-dev brand distinction:** Research uses these as distinct brands, but ARCHITECTURE.md notes the "personal/CTO brand split is coming." The current profile and file structure should accommodate this from Phase 2, but the exact voice differentiation between these two adjacent identities needs user input during requirements, not research.
- **Course material format and volume:** The type of course material (PDFs vs. raw notes vs. video transcripts) and how much exists is unknown. The principle card ingestion pattern is the recommended approach, but Phase 5 planning should start with an audit of actual available material.
- **Hook seed library content:** The technical structure for hooks is clear. The actual content of the initial fill-in-the-blank template set needs to be sourced (from the user's existing knowledge, course material, or reference libraries like AuthoredUp's 200+ hook templates).
- **Proven hooks baseline:** The proven hooks database starts empty. The user's existing top-performing posts need to be identified and annotated before the hook-first workflow delivers full value. This is a content task, not a build task, but it is a dependency on Phase 3's full value being realized.

## Sources

### Primary (HIGH confidence)
- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills) — skill architecture, frontmatter fields, progressive disclosure, supporting files, context budget (2% / 16K chars)
- [Claude Code Memory Documentation](https://code.claude.com/docs/en/memory) — CLAUDE.md hierarchy, auto-memory, rules, imports, `@path` syntax
- [Claude Code Sub-agents Documentation](https://code.claude.com/docs/en/sub-agents) — when to use skills vs. subagents, context forking implications
- [Claude Code Best Practices](https://code.claude.com/docs/en/best-practices) — CLAUDE.md sizing, instruction-following degradation, context management
- [Anthropic Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) — SKILL.md structure, progressive disclosure, file organization, token budgets

### Secondary (MEDIUM confidence)
- [Jasper AI](https://www.jasper.ai/) / [DemandSage Jasper Review](https://www.demandsage.com/jasper-ai-review/) — feature comparison, pricing baseline
- [Taplio](https://taplio.com/) — hook generator, viral post library patterns
- [AuthoredUp](https://authoredup.com/) — 200+ hook templates, analytics-driven insights
- [Supergrow review](https://brandled.app/blog/supergrow-review) — style learning, multi-brand support comparison
- [HyperWrite Creative Writing Coach](https://www.hyperwriteai.com/aitools/creative-writing-coach) — coaching mode patterns
- [AI Brand Voice Guidelines - Oxford College of Marketing](https://blog.oxfordcollegeofmarketing.com/2025/08/04/ai-brand-voice-guidelines-keep-your-content-on-brand-at-scale/) — voice governance and drift prevention
- [LLM Brand Voice - SingleGrain](https://www.singlegrain.com/branding-2/how-llms-interpret-brand-tone-and-voice/) — how LLMs process voice attributes
- [Brand Voice Alignment in Chatbots - IEEE](https://ieeexplore.ieee.org/document/11103650/) — academic analysis of prompt engineering for voice
- [Claude Skills for Writing Voice](https://aiblewmymind.substack.com/p/claude-skills-ai-write-like-you) — real-world content writing skill patterns
- [How Claude Code Got Better by Protecting More Context](https://hyperdev.matsuoka.com/p/how-claude-code-got-better-by-protecting) — context management strategies
- [CLAUDE.md Best Practices - Arize](https://arize.com/blog/claude-md-best-practices-learned-from-optimizing-claude-code-with-prompt-learning/) — practical CLAUDE.md optimization

### Tertiary (LOW confidence — needs validation)
- [Typeshare features](https://contentcreation.fyi/tools/typeshare) — third-party source; feature claims not directly verified
- [AI video script generators 2026](https://reelbase.io/blog/best-ai-video-generators-for-tiktok-reels) — video script structure patterns
- [Categorizing Markdown for Knowledge Bases](https://dev.to/hexshift/categorizing-markdown-files-for-a-scalable-knowledge-base-2g4m) — filesystem organization patterns

---
*Research completed: 2026-02-26*
*Ready for roadmap: yes*
