# Research Summary: Milestone 2 — Coaching Experience

**Project:** Redhook Content Coach Plugin
**Domain:** Claude Code plugin — AI coaching UX, coaching vs generation paradigm shift
**Researched:** 2026-02-27
**Confidence:** HIGH (stack, architecture, pitfalls); MEDIUM-HIGH (features)

## Executive Summary

Milestone 2 is not a feature expansion — it is a behavioral inversion. Milestone 1 built a plugin where Claude writes content for the author. Milestone 2 reworks that into a plugin where Claude coaches the author to write their own content. Everything in this milestone follows from that one decision. The coaching model demands structural additions (ideas bank, saved drafts) to support multi-session creative work, but the heaviest work is rewriting the SKILL.md behavioral instructions for all four core skills — not new files or directories, but new instructions that override the model's default instinct to generate.

The "stack" is unchanged: markdown files, YAML frontmatter, Claude Code's skill system, filesystem tools (Read/Write/Grep/Glob). No new dependencies, no database, no server. What changes is the instruction content inside SKILL.md files and the addition of three new persistent data stores (ideas bank, saved drafts, and brain dumps) as directories under `content/brands/{name}/`. Three new skills are warranted (braindump, engage, ideas) because their workflows are cognitively distinct enough that adding them as modes to existing skills would push those SKILL.md files past the 500-line limit. Five supporting reference files encode coaching methodology (engagement checklist, hook calibration guide, writer's block prompts, brain dump guide, coaching principles) and live in `.claude/plugins/coach/content/coaching/` following the established progressive disclosure pattern.

The single highest risk is that LLMs default to generation. Without explicit anti-generation guardrails — structural ones, not just exhortations — every coaching skill will drift back to ghostwriting within 2-3 turns. The solution is to design the SKILL.md step sequence around the author's text, not Claude's text: every step starts with the author writing something, the coach responding to what was written. The second-highest risk is that persistence without retrieval creates a graveyard: ideas saved and never resurfaced are wasted context overhead. The mitigation is mandatory: build retrieval in the same phase as persistence.

---

## Key Findings

### Stack (from STACK.md)

Milestone 2 adds zero new technologies. The entire implementation is SKILL.md rewrites plus new directories and markdown files. All validated patterns from Milestone 1 remain unchanged.

**Structural additions:**

- **`content/brands/{name}/ideas/`** — Ideas bank, per-brand, one `.md` file per idea. YAML frontmatter tracks `status` (seed/developing/ready), `source` (brain-dump/reaction/transcript/session/manual), and `updated` date. Retrieval via Grep + Glob on frontmatter fields.
- **`content/brands/{name}/drafts/`** — Saved drafts, extended schema. Adds `updated`, `status` (in-progress/review/done), `source_idea` backlink, `hook_framework`, and a **Coaching History** append-only log. The log is the cross-session resumption mechanism.
- **`content/brands/{name}/brain-dumps/`** — Raw brain dump archives (one file per session). Preserves original input with proposed splits annotated in place. Never pre-splits without user confirmation.
- **`.claude/plugins/coach/content/coaching/`** — Five new plugin-bundled reference files encoding coaching methodology, loaded on demand by skills.
- **Three new skill directories:** `braindump/`, `engage/`, `ideas/`.
- **Version bump:** `plugin.json` to `3.0.0` (major — behavioral breaking change in all four core skills).

**Explicitly rejected additions (with rationale in STACK.md):** No database/SQLite, no MCP server, no session-state files, no auto-save hooks, no `context: fork` on coaching skills (forking loses conversation history; coaching IS the conversation), no model overrides.

---

### Expected Features (from FEATURES.md)

**Must have — P0/P1 (table stakes for the coaching experience):**

- **TS-1: Coaching rework of write, edit, hook, idea skills** — The milestone is this feature. Generation behavior replaced with coaching behavior per the boundary rule: the coach produces questions, structural templates with placeholders, and targeted phrase-level suggestions; never full drafts or complete paragraphs on the author's behalf.
- **TS-2: Saved drafts with session resumption** — Coaching is iterative; the author may write the hook today and the body tomorrow. Without cross-session persistence, the coaching model breaks. The Coaching History section in each draft file is the resumption context.
- **TS-3: Ideas bank** — Second-brain pattern is table stakes for a content coaching tool. Ideas captured during any session must persist and resurface proactively.
- **TS-4: Brain dump parsing** — Accept unstructured input, propose topic splits anchored to brand content pillars, let the author confirm or adjust. The coach proposes; it never auto-splits.
- **TS-5: Writer's block prompts** — Actionable prompts that send the author out into their life for raw material (not AI-generated topic lists). Stored as an editable reference file.

**Should have — P2 (differentiators, after core coaching works):**

- **DF-1: Engagement coaching** — Real-time coaching on open loops, unresolved tension, and CTAs during writing, not just in post-hoc critique. Teaches the author the techniques rather than generating "engaging" text for them.
- **DF-2: Hook calibration** — Qualitative analysis of controversy level and emotional driver for each hook; confirms alignment with author intent. Framed as coaching conversation ("Is this the register you want?"), not a numeric score.
- **DF-3: Post + comment pairing** — When writing a reaction post, also coach the author through an authentic comment on the original. Comment-first, then post; never linked explicitly to avoid manufactured-engagement detection by LinkedIn's algorithm.
- **DF-4: Conversational coaching** — A behavioral mode enabled by CLAUDE.md system prompt rules, not a new skill. Coach defaults to questions; offers to save conversation outputs to ideas bank; bridges to structured skills when a natural action point appears.

**Deliberate anti-features (never build):**

- Auto-generated full posts — ghostwriting with extra steps; authenticity dies
- Automatic hook optimization — AI rewrites the author's hook; author's voice disappears
- AI-written comments on other people's posts — LinkedIn algorithm detects manufactured patterns
- Engagement score predictions — optimizes for metrics, not authentic expression
- Fill-and-publish templates — antithesis of coached authentic voice

---

### Architecture Approach (from ARCHITECTURE.md)

The strategy is: **extend, don't replace.** Existing skill directory structure, file paths, and progressive disclosure patterns are preserved. The coaching rework is primarily a SKILL.md *content* change, not a *structure* change. New persistent data follows the established `content/brands/{name}/` pattern. New plugin-bundled reference files follow the established `critique-rubric.md` pattern.

**Component map for Milestone 2:**

| Component | Type | Change |
|-----------|------|--------|
| `skills/write/SKILL.md` | Core skill | Full rewrite — coaching workflow replaces generation workflow |
| `skills/edit/SKILL.md` | Core skill | Full rewrite — question-first coaching, removes full-draft offers |
| `skills/hook/SKILL.md` | Core skill | Modify — add calibration step to generate mode only |
| `skills/idea/SKILL.md` | Core skill | Full rewrite — three new modes added (brain dump, ideas bank, writer's block) |
| `skills/setup/SKILL.md` | Admin skill | Modify — create new directories during bootstrap |
| `skills/new-brand/SKILL.md` | Admin skill | Modify — create ideas/, drafts/, brain-dumps/ subdirectories |
| `skills/braindump/SKILL.md` | New skill | New — brain dump organization workflow |
| `skills/engage/SKILL.md` | New skill | New — engagement coaching skill |
| `skills/ideas/SKILL.md` | New skill | New — ideas bank management (list/develop/promote/clean) |
| `content/coaching/*.md` | Reference files | New — 5 coaching methodology files loaded on demand |
| `content/manifest.md` | Schema doc | Update — ideas schema, extended draft schema, brain dump schema |

**Key data flow (supported but not enforced):** Brain dump → Ideas bank (seed) → Ideas bank (ready) → Write skill → Drafts (in-progress) → Edit skill → Drafts (done) → Add-sample (optional). The `source_idea` backlink in draft frontmatter enables lineage tracing.

**Key design decisions:**

- No `context: fork` on any coaching skill. Forked subagent context loses conversation history; coaching IS the conversation history.
- Coaching reference files in `content/coaching/`, not inline in SKILL.md. Prevents SKILL.md from exceeding the 500-line limit. Reference files load on demand.
- Filesystem IS the state. Draft files with Coaching History sections replace any need for session-state tracking files. The draft content is the artifact; the coaching log is the context for resumption.
- Retrieval ships with persistence. Skills must Glob for existing ideas/drafts at session start and surface them proactively. This is not optional; it prevents the ideas graveyard.
- Shared `coaching-principles.md` file. Anti-ghostwriting rules defined once, referenced by all four rewritten skills. Prevents behavioral drift between skills.

---

### Critical Pitfalls (from PITFALLS.md)

**1. The Coach That Secretly Generates** [CRITICAL — must address in every Phase that rewrites a skill]

LLMs default to generating. Without structural anti-generation design, coaching mode is generation with an extra question upfront. Fix: design every SKILL.md step to start from the author's text. The coach responds to what the author wrote; it never writes first. Include concrete BAD/GOOD examples in instructions. Test by word count: if the coach wrote more words than the author in a session, the skill is generating, not coaching. The `/coach:edit` skill's existing "anti-ghostwriting rule" is a good seed pattern but must be the dominant instruction, not a subsection.

**2. Breaking Working Skills During Rework** [CRITICAL — applies to every Phase that rewrites a skill]

The 11 Milestone 1 skills have interconnected behaviors. Rewriting core skills can silently break cross-skill references, context loading order, and dual-search patterns. Fix: document all cross-skill references before starting any rewrite. Rewrite one skill at a time. Preserve step structure; change step behavior. Keep pre-rework SKILL.md files for diffing. Run the integration regression checklist (brand loading, sample loading, hook dual-search, cross-skill suggestions, voice isolation, graceful degradation) after each rewrite.

**3. Persistence Without Retrieval Creates a Graveyard** [CRITICAL — Phase B]

If ideas bank and saved drafts are built but never resurfaced proactively, they become context overhead with no value. Fix: build retrieval in the same phase as persistence. Every coaching skill must Glob for existing ideas and drafts at session start. Use a lightweight `_index.md` per directory for efficient summary reads without loading all idea files.

**4. Coaching Becomes Interrogation** [HIGH — every skill Phase]

Stacking coaching questions (brand, platform, topic, funnel stage, hook framework, controversy level...) on top of configuration questions produces an interrogation before the author writes a single word. Fix: cap pre-writing questions at 2. Default to last-used brand and platform. Surface engagement coaching and hook calibration contextually when a draft exists, never as upfront mode selection.

**5. Skill Proliferation Overflows Context Budget** [HIGH — roadmap design]

14 skills (up from 11) is safe within the 2% context budget. But if every new capability became its own skill, the count would hit 18-20 and risk description budget overflow. Fix: extend existing skills where possible. New standalone skills (braindump, engage, ideas) are warranted only because their workflows are cognitively distinct. Run `/context` after each new skill is registered to verify no exclusions.

**Secondary pitfalls:**

- **Pitfall 5: Brain dump auto-splits** — Never split without user confirmation; propose, don't decide. Anchor splits to brand content pillars.
- **Pitfall 6: Engagement coaching triggers LinkedIn penalties** — The 2026 LinkedIn algorithm penalizes manufactured engagement (artificial open loops, "Comment YES if..." CTAs, engagement bait hooks). Coach authentic engagement (genuine expertise, specific stories, real vulnerability) not manipulation tactics.
- **Pitfall 7: Conversational coaching becomes unbounded chat** — Add invisible structure: after 10 exchanges without concrete output (a saved idea, a hook, a draft paragraph), redirect. Save intermediates to the ideas bank.
- **Pitfall 13: Draft schema incompatibility** — Existing Milestone 1 drafts use basic frontmatter. Extend additively; treat missing new fields as defaults. Update manifest before implementing any draft management logic.

---

## Implications for Roadmap

The build order is constrained by dependencies. Every coaching reference file must exist before skills reference it. Directory schemas must be defined before skills read/write them. Here is the recommended phase structure with rationale.

### Phase A: Foundations — Data Schemas and Reference Content

**Rationale:** Everything else depends on these. Coaching reference files must exist before skills load them. New directory schemas must be defined before skills that read/write them. Schema incompatibility bugs (Pitfall 13) are cheapest to prevent here, before any skill is rewritten.

**Delivers:**
- Updated manifest (`content/manifest.md`) with ideas schema, extended draft schema, brain dump schema
- Five new coaching reference files in `content/coaching/`: engagement checklist, hook calibration guide, writer's block prompts, brain dump guide, coaching principles
- `setup/SKILL.md` and `new-brand/SKILL.md` updated to create `ideas/`, `drafts/`, `brain-dumps/` directories
- Draft frontmatter schema extended additively (backward-compatible with all Milestone 1 drafts)
- `plugin.json` version bumped to `3.0.0`

**Avoids:** Pitfall 13 (schema incompatibility), Pitfall 2 (skill regressions from late schema discovery)

**Research flag:** Standard patterns — no phase research needed. Schema design is fully specified in STACK.md and ARCHITECTURE.md.

---

### Phase B: Idea Skill Rework + Ideas Bank

**Rationale:** The idea skill is the most self-contained core skill; it has no upstream dependencies on other skills. It is the right place to establish and validate the coaching interaction model before applying it to the more complex write and edit skills. Ideas bank persistence and retrieval are built here because the idea skill is the primary producer of ideas. Proving "retrieval ships with persistence" here establishes the discipline for all later phases.

**Delivers:**
- `/coach:idea` rewritten to coaching-first ideation (discovery questions, not AI-generated idea lists)
- Brain dump mode added to `/coach:idea` (or as `/coach:braindump` skill if size warrants)
- Writer's block prompts mode
- `/coach:ideas` skill for managing the bank (list/develop/promote/clean)
- Ideas bank persistence: `content/brands/{name}/ideas/{slug}.md`
- Ideas bank retrieval: session-start Glob + proactive surfacing of existing ideas

**Features addressed:** TS-1 (idea skill coaching rework), TS-3 (ideas bank), TS-4 (brain dump), TS-5 (writer's block)

**Avoids:** Pitfall 1 (anti-generation design validated here), Pitfall 4 (retrieval built with persistence), Pitfall 5 (propose splits, never auto-split), Pitfall 3 (max 2 upfront questions)

**Research flag:** Standard patterns. Brain dump UX interaction design (confirm-split pattern) should be reviewed carefully against FEATURES.md TS-4 interaction script before authoring the SKILL.md.

---

### Phase C: Hook Calibration

**Rationale:** Hook calibration is a targeted modification to the existing `/coach:hook` skill — small scope, fast to ship. It must precede the write skill rework because the write skill's hook coaching step loads the calibration guide and references the calibration behavior.

**Delivers:**
- `/coach:hook` generate mode extended with qualitative controversy gauge and emotional driver identification
- `hook-calibration-guide.md` loaded on demand during hook evaluation
- Intent confirmation coaching flow ("Is this the controversy level you want for your audience?")
- Hook calibration frames controversy qualitatively, not as a numeric score (per Pitfall 12)

**Features addressed:** DF-2 (hook calibration)

**Avoids:** Pitfall 12 (no calibration data — framed as qualitative coaching conversation), Pitfall 2 (regression checklist on hook skill after modification)

**Research flag:** No research needed. Calibration design is fully specified in FEATURES.md DF-2, ARCHITECTURE.md, and STACK.md.

---

### Phase D: Write Skill Rework

**Rationale:** The write skill is the largest single rework and the most user-facing. It depends on Phase A (schemas), Phase B (ideas can be promoted to drafts), and Phase C (hook calibration in the hook coaching step). It is the exemplar coaching skill — if the anti-generation design is correct here, the edit skill rework in Phase E follows the same pattern.

**Delivers:**
- `/coach:write` rewritten to coaching workflow: section-by-section (hook, body, CTA), author writes, coach evaluates and suggests at phrase level
- Draft resumption at session start: Glob for in-progress drafts, offer to resume, restore context from Coaching History
- Draft persistence: save at section completion, not just at session end
- Post + comment pairing: after main post is finalized, coach an authentic comment on the original post (comment-first frame)
- Engagement coaching final review (loads `engagement-checklist.md`)

**Features addressed:** TS-1 (write skill coaching rework), TS-2 (draft resumption and persistence), DF-3 (post + comment pairing), DF-1 (engagement review at session end)

**Avoids:** Pitfall 1 (structural anti-generation — every step starts from author's text; BAD/GOOD examples in SKILL.md), Pitfall 2 (regression checklist after rewrite), Pitfall 3 (progressive disclosure, 2-question max before writing starts), Pitfall 8 (comment-first frame; authentic comment coached independently from post)

**Research flag:** Highest-risk phase. Recommend careful validation of the anti-generation design by running the word-count test after authoring the SKILL.md. No external research needed.

---

### Phase E: Edit Skill Rework + Engagement Coaching

**Rationale:** The edit skill rework builds on patterns validated in Phase D. Engagement coaching belongs here because the edit skill is the primary consumer of the engagement checklist, and the standalone `/coach:engage` skill (if the edit skill would exceed 500 lines) extends the edit context.

**Delivers:**
- `/coach:edit` rewritten: question-first coaching in both critique mode and guided mode; removes full-draft rewrite offers; suggests specific phrase-level alternatives only
- Explicit engagement coaching check (open loops, tension, comment drivers, CTA specificity) using `engagement-checklist.md`
- Load-from-drafts capability: edit can load a draft by slug from `content/brands/{name}/drafts/`
- `/coach:engage` skill created if adding engagement coaching to edit would push it past 500 lines
- Engagement coaching guidance reflects 2026 LinkedIn algorithm reality (authentic engagement, not bait)

**Features addressed:** TS-1 (edit skill coaching rework), DF-1 (engagement coaching)

**Avoids:** Pitfall 1 (critique mode must not offer "here's the full revised draft"), Pitfall 2 (regression checklist), Pitfall 6 (engagement coaching distinguishes authentic techniques from penalized bait)

**Research flag:** Engagement coaching for LinkedIn must reflect 2026 algorithm reality. Pitfall 6 documents the specific anti-patterns. No further external research needed; guidance is fully documented in PITFALLS.md.

---

### Phase F: Conversational Coaching + Final Audit

**Rationale:** Conversational coaching depends on the ideas bank (for saving conversation outputs) and the coaching interaction model being stable across all skills. It is last because it is a system-level behavior, not an isolated feature. The final context audit validates the complete 14-skill system.

**Delivers:**
- CLAUDE.md updated with conversational coaching behavioral rules: questions first, never generate unsolicited, offer to save ideas from conversation, bridge to structured skills
- Soft redirect structure: after 10 exchanges without concrete output, offer to surface or save
- Context budget audit: run `/context`, verify no excluded skills, validate 14-skill footprint
- Integration regression checklist run across all modified and new skills
- End-to-end session test: ideas bank → draft → coaching → edit → save

**Features addressed:** DF-4 (conversational coaching)

**Avoids:** Pitfall 7 (invisible structure prevents unbounded chat), Pitfall 9 (context pressure audit catches overloaded skills), Pitfall 10 (skill count validated at 14, not 18-20)

**Research flag:** No external research needed. Behavioral design is fully specified in FEATURES.md DF-4 and PITFALLS.md.

---

### Phase Ordering Rationale

- **A before everything:** Schema stability prevents mid-build rework. Reference files must exist before skills load them. Every subsequent phase assumes the schema is stable.
- **B before D:** The "retrieval ships with persistence" principle must be proven in the idea skill before the write skill implements the draft counterpart. Also: ideas must exist in the bank before the write skill can offer to promote one to a draft.
- **C before D:** Write skill hook coaching step references `hook-calibration-guide.md` and the hook skill calibration behavior. Both must exist before write is rewritten.
- **D before E:** Write skill establishes the coaching interaction model. If the anti-generation design reveals problems in Phase D, Phase E benefits from the fix before it is built.
- **F last:** Conversational coaching and the context audit assess the complete system. Running the audit earlier would miss skills added in later phases.

### Research Flags

**No phase requires `/gsd:research-phase`** — all design decisions are fully resolved in the four research files. The implementation work is authoring coaching instructions and defining schemas, not discovering unknown territory.

**Phases needing careful UX design validation during planning (not research):**

- **Phase B:** Brain dump splitting interaction — the confirm-don't-auto-split pattern needs to be spelled out concretely in the SKILL.md before authoring begins.
- **Phase D:** Anti-generation enforcement in the write skill — the BAD/GOOD example design within SKILL.md steps is the make-or-break implementation detail.
- **Phase E:** Engagement coaching techniques — must use authentic engagement patterns (open loops that genuinely serve the reader) and flag the bait patterns the LinkedIn algorithm penalizes (per Pitfall 6).

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | HIGH | Builds on validated Milestone 1 patterns. All decisions verified against official Claude Code docs on 2026-02-27. No new dependencies to evaluate. |
| Features | MEDIUM-HIGH | Coaching patterns validated via Socratic AI framework, Khanmigo educational model, and Princeton NLP research. Hook calibration controversy scale is a synthesized hypothesis that will need tuning through use. |
| Architecture | HIGH | Directly derived from existing codebase analysis (all 11 SKILL.md files inspected) plus official plugin documentation. "Extend, don't replace" strategy de-risks implementation. |
| Pitfalls | HIGH | Pitfall 1 (generation drift) and Pitfall 4 (persistence graveyard) verified against official docs and codebase inspection. LinkedIn algorithm penalties (Pitfall 6) documented from multiple medium-confidence sources. |

**Overall confidence:** HIGH

### Gaps to Address

- **Hook calibration thresholds:** The controversy scale (1-5) and emotional driver taxonomy are synthesized from multiple sources, not an established standard. They will need empirical calibration through use. Mitigated by framing calibration as qualitative conversation, not a numeric score (Pitfall 12 mitigation).
- **LinkedIn engagement coaching specificity:** The 2026 LinkedIn Depth Score is documented from medium-confidence sources. The specific line between authentic engagement and penalized bait should be validated against the existing LinkedIn playbook (`content/frameworks/playbooks/linkedin.md`) before Phase E ships.
- **SKILL.md size projections:** Estimated post-rework sizes (write: ~400 lines, idea: ~400 lines) are projections based on current sizes plus expected additions. If any skill exceeds 500 lines during implementation, extract behavior into additional supporting files following the progressive disclosure pattern.

---

## Sources

### Primary (HIGH confidence)

- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills) — Skill frontmatter fields, context budget (2% of context window), `context: fork` behavior, 500-line SKILL.md recommendation, progressive disclosure patterns.
- [Claude Code Plugins Reference](https://code.claude.com/docs/en/plugins-reference) — Plugin directory structure, component locations, path resolution.
- [Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) — Workflow patterns, anti-patterns, progressive disclosure.
- Existing codebase (`.claude/plugins/coach/`) — Direct inspection of all 11 SKILL.md files, manifest, and content structure. Current sizes: write 217 lines, edit 200 lines, idea 256 lines, hook 219 lines.

### Secondary (MEDIUM confidence)

- [Socratic AI — socraticai.co](https://socraticai.co/) + [Princeton NLP Socratic AI](https://princeton-nlp.github.io/SocraticAI/) — Core coaching vs generation framework: questions before suggestions; author writes, coach responds.
- [Jay Acunzo — Open Loops](https://jayacunzo.com/blog/open-loops-a-simple-technique-to-make-your-stories-more-gripping) + [Ship30for30 — 85 Open Loop Methods](https://www.ship30for30.com/post/85-open-loop-methods-to-hook-your-reader-and-keep-their-attention) — Engagement coaching taxonomy (6 open loop types).
- [LinkedIn Algorithm 2026 — River Editor](https://rivereditor.com/blogs/2026-linkedin-algorithm-what-works-300-posts-tested) + [LinkedIn 2026 Authenticity Update](https://future.forem.com/synergistdigitalmedia/linkedins-2026-algorithm-the-engagement-bait-era-is-finally-over-68) — LinkedIn Depth Score, engagement bait penalties up to 60%.
- [Second Brain Systems for Content Creators](https://www.automateed.com/second-brain-systems-for-content-creators) + [Brain Dump to Strategy — Anchor Change](https://anchorchange.substack.com/p/how-to-turn-a-brain-dump-into-a-strategy) — Ideas bank and brain dump workflow patterns.
- [What I Learned Building Claude Code Plugins — Pierce Lamb](https://pierce-lamb.medium.com/what-i-learned-while-building-a-trilogy-of-claude-code-plugins-72121823172b) — Filesystem-as-state, context window management for multi-session plugin tasks.

### Tertiary (LOW confidence)

- [Kortex AI](https://aidigitalbox.com/2025/05/16/kortex-ai-second-brain-platform-for-content-creators/) — Idea capture correlation patterns. Not directly applicable but confirms ideas-bank as table stakes for content creator tools.
- [Total Recall Plugin](https://github.com/davegoldblatt/total-recall) — Persistent note patterns in Claude Code plugins. Different architecture, but confirms filesystem-based persistence is the standard approach.

---

*Research completed: 2026-02-27*
*Supersedes: Milestone 1 SUMMARY.md (2026-02-26)*
*Ready for roadmap: yes*
