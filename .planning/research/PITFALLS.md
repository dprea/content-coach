# Pitfalls Research

**Domain:** Claude Code content coaching skill (multi-brand, filesystem-persisted)
**Researched:** 2026-02-26
**Confidence:** HIGH (official Claude Code docs verified via WebFetch) / MEDIUM (ecosystem patterns from multiple sources)

## Critical Pitfalls

Mistakes that cause rewrites or render the skill unusable.

### Pitfall 1: Context Window Saturation from Eagerly-Loaded Reference Material

**What goes wrong:**
The skill loads brand profiles, hook databases, writing samples, course frameworks, and funnel metadata into context on every invocation. With 3 brands worth of content, hook templates, and course notes, the context window fills before the user even starts writing. Claude begins "forgetting" earlier instructions, voice guidelines blur together, and output quality degrades noticeably.

**Why it happens:**
The natural instinct is to give Claude "everything it needs" upfront -- all brand profiles, all hooks, all samples. With 200K tokens of context window, it feels like there is plenty of room. But the skill descriptions budget is only 2% of context window (~16,000 characters by default), and each session also consumes tokens for conversation, file reads, and extended thinking (default budget: 31,999 tokens). A hook database with 100+ entries, three full brand profiles with writing samples, and course framework notes can easily consume 50-80K tokens before the user types anything.

**How to avoid:**
- Structure skills to load on-demand, not eagerly. Each brand gets its own skill directory with supporting files referenced from SKILL.md but only loaded when Claude determines they are relevant.
- Keep SKILL.md files under 500 lines (official recommendation). Move detailed reference material (hook databases, writing samples, course notes) to separate supporting files.
- Use the skill description to signal when to load, not to contain the content. The description stays in context (a few dozen tokens); the full skill loads only on invocation.
- Design a "context budget" per workflow: a `/write` command for LinkedIn should load only that brand's profile + relevant hooks, not all three brands.

**Warning signs:**
- Claude starts mixing up brand voices mid-conversation
- Claude ignores instructions from CLAUDE.md or skill prompts
- Running `/context` shows warnings about excluded skills
- Outputs become increasingly generic as conversation progresses
- Auto-compaction triggers frequently during writing sessions

**Phase to address:**
Phase 1 (Foundation) -- the file structure and skill architecture must be designed for lazy loading from day one. Retrofitting this is painful because it changes every skill's internal references.

---

### Pitfall 2: Brand Voice Cross-Contamination Across Multi-Brand Sessions

**What goes wrong:**
When switching between brands in a single session (or across sessions that share context via CLAUDE.md), voice attributes bleed between brands. The agency brand starts sounding casual like the personal brand. The freelance dev product brand picks up the fractional CTO's authority tone. Outputs feel "off" in ways that are hard to pinpoint but obvious to anyone who knows the brands.

**Why it happens:**
LLMs interpret brand voice as "statistically recognizable patterns" -- word choice, sentence structure, formality, pacing. When multiple brand profiles coexist in context, the model blends patterns rather than switching cleanly between them. This is especially acute because:
1. Claude's automatic compaction summarizes earlier context, which can merge voice attributes from different brands into a single compressed representation.
2. The personal brand and fractional CTO brand already overlap (same person, potentially splitting later), making cross-contamination nearly invisible until it is severe.
3. Without explicit "forget the previous brand" instructions, residual voice patterns persist from earlier in the conversation.

**How to avoid:**
- One brand per session as a hard rule, enforced by skill design. Each brand-specific slash command (e.g., `/write-agency`, `/write-personal`) should explicitly state "You are writing ONLY for [brand]. Ignore all other brand profiles."
- Include a "golden set" of 3-5 canonical sentences per brand that exemplify the voice. These anchor the LLM's pattern matching more reliably than abstract descriptions like "professional yet approachable."
- Store brand profiles in separate files, not a single combined document. Only load the active brand's file.
- When the personal/CTO brand split happens, the data model should already support it because each brand is an isolated directory, not a section in a shared file.

**Warning signs:**
- User notices "this doesn't sound like [brand]" but cannot articulate why
- Agency content uses first-person singular ("I") instead of first-person plural ("we")
- Personal brand content uses formal/corporate phrasing
- Similar hooks appear across different brands with only surface-level changes

**Phase to address:**
Phase 1 (Foundation) for the isolated file structure. Phase 2 (Brand Profiles) for the voice anchoring with golden sentences and canonical samples. Testing with real brand-switching scenarios should happen in Phase 2 validation.

---

### Pitfall 3: CLAUDE.md Bloat Causing Instruction Amnesia

**What goes wrong:**
As the content coaching skill grows, CLAUDE.md accumulates instructions: brand switching rules, slash command documentation, writing conventions, platform format rules, funnel stage definitions, hook usage guidelines. Once it exceeds ~150 lines (or ~500 lines at the outer edge), Claude begins ignoring rules selectively. The most damaging failure: Claude stops following the voice guidelines that make the entire skill valuable.

**Why it happens:**
CLAUDE.md loads into every session regardless of what the user is doing. The official best practice: "For each line, ask: Would removing this cause Claude to make mistakes? If not, cut it. Bloated CLAUDE.md files cause Claude to ignore your actual instructions." With a content coaching skill covering 3 brands, 4+ platforms, 3 funnel stages, hooks, courses, and coaching modes, the temptation to document everything in CLAUDE.md is strong. But CLAUDE.md is the wrong place for domain knowledge that is only relevant sometimes -- that is what skills are for.

**How to avoid:**
- CLAUDE.md should contain ONLY: project-wide conventions (file structure, naming), how to discover available skills, and maybe 5-10 critical rules that apply to every interaction.
- Everything else goes into skills with appropriate `description` fields so Claude auto-loads them when relevant.
- Audit CLAUDE.md monthly. If it is over 100 lines, something belongs in a skill instead.
- Use `@path/to/import` syntax in CLAUDE.md sparingly -- each import embeds the entire file into every session's context.

**Warning signs:**
- Claude repeatedly does something that CLAUDE.md explicitly forbids
- User has to re-explain rules that are already documented
- Adding new instructions to CLAUDE.md makes previously-working features break
- CLAUDE.md exceeds 150 lines

**Phase to address:**
Phase 1 (Foundation) -- establish the CLAUDE.md/skills boundary rule before any content is written. Every subsequent phase should check that new features go into skills, not CLAUDE.md.

---

### Pitfall 4: Template-Dependent Output That Kills Authentic Voice

**What goes wrong:**
The hook database and course frameworks (PAS, AIDA, etc.) produce output that sounds templated. Every LinkedIn post follows the exact same structure. Every hook feels like a fill-in-the-blank. The user's audience recognizes the pattern and engagement drops. Worse, the user stops trusting the tool because the output requires heavy rewriting to sound human.

**Why it happens:**
AI writing tools systematically produce recognizable patterns: over-reliance on certain transitional phrases, predictable paragraph structure, repetitive cadence, and lack of genuine personal voice. When you layer copywriting formulas (PAS, AIDA) and hook templates on top of an LLM's existing tendency toward formulaic output, the result is doubly templated. The tool optimizes for structural correctness (follows the formula!) at the expense of the authentic, surprising voice that actually performs on social media.

**How to avoid:**
- Hooks and frameworks should be treated as starting points, not fill-in-the-blank templates. Skill instructions should explicitly say: "Use this framework as a structural guide, then break the pattern in at least one place to create surprise."
- Store the user's best-performing posts and instruct Claude to match their style, not the template's style. The template provides structure; the writing samples provide voice.
- Include "anti-template" instructions: "Vary sentence length. Do not start consecutive paragraphs the same way. Avoid these AI-tell phrases: [list]. If a hook sounds like it could be from anyone, rewrite it."
- The coaching mode should critique drafts for sounding too templated, not just for structural compliance.

**Warning signs:**
- User consistently rewrites 60%+ of every output (the tool is creating work, not eliminating it)
- All posts from the same brand/platform start to look interchangeable
- User stops using the tool for actual writing and only uses it for ideation
- Engagement metrics drop despite consistent posting

**Phase to address:**
Phase 3 (Hook Database + Coaching) and Phase 4 (Multi-Platform Output). The anti-template safeguards must be baked into the coaching prompts and writing skill instructions, not bolted on later.

---

### Pitfall 5: Filesystem Schema Lock-in Without Migration Path

**What goes wrong:**
The initial file/directory structure for brand profiles, hooks, samples, and course materials becomes impossible to change once the user has accumulated weeks of content. A decision made in week 1 (e.g., flat file per brand vs. nested directories, JSON vs. Markdown for hooks, how funnel tags are stored) creates a schema that every skill references. Changing it later means updating every skill, potentially losing data, and retraining the user's muscle memory.

**Why it happens:**
Claude Code skills use the local filesystem for persistence. There is no migration framework, no schema versioning, no ALTER TABLE equivalent. Every skill reads and writes files at hardcoded paths. When the structure changes, every skill that touches those files breaks silently -- Claude reads the old file, cannot find what it expects, and produces subtly wrong output instead of a clear error.

**How to avoid:**
- Design the directory structure with the known future in mind: the personal/CTO brand split is coming, so each brand should already be its own directory (`brands/agency/`, `brands/personal/`, `brands/product/`) even if there are only three.
- Use a single canonical "index" or manifest file that maps logical names to file paths. Skills reference the manifest, not hardcoded paths. When structure changes, update the manifest.
- Choose Markdown over JSON for content files (hooks, samples, brand profiles). Markdown is human-readable, easy to edit outside Claude, and Claude handles it natively. Use YAML frontmatter for metadata (tags, dates, funnel stage).
- Document the file structure in a dedicated skill or supporting file, not scattered across multiple skills.

**Warning signs:**
- User asks to reorganize content and realizes it would break everything
- Adding a new brand requires editing 5+ skill files
- Hooks or samples are stored in a format that is hard to browse/edit manually
- No documentation exists for what goes where

**Phase to address:**
Phase 1 (Foundation) -- the directory structure is the single most consequential decision. Get it right before any content populates it. Include a `STRUCTURE.md` or similar reference file.

---

## Technical Debt Patterns

Shortcuts that seem reasonable but create long-term problems.

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| Putting all brand data in one file | Simpler to start, one file to manage | Cross-contamination, hard to split brands, context bloat from loading everything | Never -- the cost of separation later is much higher than structuring from the start |
| Hardcoding platform formats in skill prompts | Quick to write the first `/write` command | Every platform change requires editing every skill; impossible to add a new platform cleanly | Only for initial prototype; refactor by end of Phase 2 |
| Using CLAUDE.md for skill-specific instructions | Faster than creating a proper skill directory | CLAUDE.md bloat, ignored instructions, session-startup overhead | Never -- official docs explicitly warn against this |
| Storing hooks as plain text without metadata | Quick to dump hooks into a file | Cannot search by funnel stage, platform, or category; cannot track which hooks perform best | Only for initial seed data; add YAML frontmatter metadata by Phase 3 |
| Skipping the manifest/index file | One fewer file to maintain | Every path change breaks multiple skills silently | Never -- the manifest is cheap insurance |
| One monolithic `/write` command for all platforms | Simpler skill structure | Platform-specific nuances get lost; LinkedIn post and tweet use identical approach | Acceptable in MVP if the skill internally branches by platform; split by Phase 4 |

## Integration Gotchas

Common mistakes when connecting to external services or system boundaries.

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| Claude Code skill budget (2% context / 16K chars) | Creating too many skills with long descriptions, causing some to be excluded from context | Keep descriptions concise (1-2 sentences). Use `disable-model-invocation: true` for skills the user invokes manually, removing them from the auto-discovery budget entirely |
| Filesystem reads during writing sessions | Skills read large files (full hook DB, all samples) every time they are invoked, consuming context tokens | Use supporting files referenced from SKILL.md; Claude loads them only when needed. Pre-filter: a `/write-linkedin` skill should reference only LinkedIn-relevant hooks, not the entire database |
| Course material ingestion | Dumping raw PDFs/notes directly into the file structure without processing | Pre-process course material into structured principle files: each framework gets a concise summary (PAS: 5 lines, not 5 pages). Store originals separately as reference |
| Auto-compaction during long writing sessions | Losing brand voice instructions when Claude compacts earlier context | Add compaction instructions in CLAUDE.md: "When compacting, always preserve the active brand profile and voice guidelines." Keep critical voice anchors in the most recent messages |
| Session continuity across writing sessions | Expecting `claude --continue` to perfectly restore a writing session's context | Design skills to be stateless: every invocation should re-load the needed brand context, not depend on conversation history. Store work-in-progress drafts to the filesystem, not conversation memory |

## Performance Traps

Patterns that work at small scale but fail as the content library grows.

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Loading entire hook database per invocation | Slow response times, context warnings, generic hook suggestions | Organize hooks by category/platform/funnel-stage in separate files; skill loads only the relevant subset | 50+ hooks in a single file |
| Storing all writing samples in one file per brand | Context overflow when brand has 20+ samples | Keep only 5-7 "canonical" samples in the active file; archive older ones in a separate directory that skills can reference on-demand | 15+ samples per brand |
| Flat directory structure for hooks | Hard to find relevant hooks, Claude reads irrelevant ones | Nested structure: `hooks/{platform}/{funnel-stage}/` or at minimum `hooks/` with YAML frontmatter filtering | 30+ total hooks across all brands |
| Growing CLAUDE.md with each new feature | Instruction-following degrades across the board | Strict line budget; new features go into skills | CLAUDE.md exceeds 100-150 lines |
| Unprocessed course material as reference docs | Huge token consumption for marginal value; Claude extracts principles inconsistently | Distill courses into principle cards (10-20 lines each) during ingestion | Any course material over 2 pages |

## Security Mistakes

Domain-specific security issues beyond general web security.

| Mistake | Risk | Prevention |
|---------|------|------------|
| Storing client/brand confidential information in files that Claude reads | Claude may inadvertently include confidential details in generated content or surface them in unexpected contexts | Separate confidential strategy notes from voice/style data that Claude accesses; use `.gitignore` for sensitive files |
| Not gitignoring personal brand data | Pushing brand profiles, hook databases, and writing samples to a public or shared repo exposes content strategy | Add `brands/`, `hooks/`, `samples/`, and `courses/` to `.gitignore` by default; only version-control the skill structure and templates |
| Including API keys or credentials in course materials or notes | Raw pasted course content may include login URLs, API keys, or personal info from the original platform | Process all ingested material through a sanitization step before storing |

## UX Pitfalls

Common user experience mistakes in this domain.

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Requiring the user to specify brand, platform, and funnel stage on every command | Friction kills adoption; user reverts to raw Claude conversation | Default to last-used brand + platform; allow overrides. Consider a `/set-brand agency` command that persists for the session |
| Generating full posts when user wanted just a hook or angle | User has to delete/ignore most of the output, feels like wasted time | Separate commands with clear scope: `/hook` generates hooks only, `/write` generates full posts, `/angle` suggests directions without writing |
| Coaching mode that only critiques, never suggests | User gets told what is wrong but not how to fix it; feels like a harsh editor, not a coach | Every critique must include a concrete rewrite suggestion. "This hook is weak" becomes "This hook is weak because [reason]. Try: [rewritten hook]" |
| Over-structured workflow that fights the user's natural process | User's hook-first workflow gets forced into a rigid ideation-then-outline-then-write pipeline | Match the user's stated process: start from hook, build outward. Offer structure optionally, do not require it |
| No way to browse/discover hooks without a specific query | User knows they have hooks saved but cannot remember what is there; cannot browse for inspiration | Provide a `/hooks browse` or `/hooks random 5` command that surfaces hooks without requiring a search term |
| Generating identical output format regardless of platform | LinkedIn post looks like a tweet; tweet looks like a newsletter intro | Platform-specific formatting rules must be baked into each platform skill: character limits, structural conventions, visual formatting (line breaks for LinkedIn, thread structure for X) |

## "Looks Done But Isn't" Checklist

Things that appear complete but are missing critical pieces.

- [ ] **Brand profile:** Often missing "anti-voice" definition (what this brand does NOT sound like) -- verify each brand has both positive and negative voice attributes
- [ ] **Hook database:** Often missing categorization metadata -- verify every hook has platform, funnel stage, and category tags in frontmatter
- [ ] **Writing samples:** Often missing annotation of WHY the sample is good -- verify each sample has notes explaining what makes it effective (not just the raw text)
- [ ] **Course frameworks:** Often stored as raw notes without distillation -- verify each framework has a concise actionable summary (under 20 lines), not just the original course dump
- [ ] **Multi-platform output:** Often missing platform-specific formatting -- verify LinkedIn output uses line breaks for readability, X output respects character limits, newsletter has subject lines, video scripts have timing cues
- [ ] **Funnel tagging:** Often implemented as a label without affecting the output -- verify that tagging a post as TOFU actually changes the content strategy (broader topic, no hard sell) vs. BOFU (specific offer, direct CTA)
- [ ] **Slash commands:** Often missing error handling for bad input -- verify `/write` with no arguments gives helpful guidance, not a confusing error
- [ ] **Coaching mode:** Often only does critique, missing the "suggest angles/ideas" workflow -- verify the coach can help a user who has NO starting point, not just improve an existing draft
- [ ] **Session persistence:** Often assumes context carries between sessions -- verify that closing and reopening Claude Code does not lose the current writing project state (drafts should be saved to files)

## Recovery Strategies

When pitfalls occur despite prevention, how to recover.

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Context window saturation | LOW | `/clear` and restart with focused skill invocation; no data loss, just session reset |
| Brand voice cross-contamination | LOW per session, MEDIUM if user did not notice and published | Start fresh session with only the target brand loaded; review recent outputs for voice consistency |
| CLAUDE.md bloat | MEDIUM | Audit and extract domain-specific content into skills; requires creating new skill files and testing that auto-loading works correctly |
| Template-dependent output | HIGH | Requires rewriting coaching prompts, adding anti-template instructions, and retraining the user's expectations; may need new writing samples that demonstrate varied style |
| Filesystem schema lock-in | HIGH | Write a migration skill that reads old structure and writes to new structure; update all skills that reference file paths; test thoroughly before deleting old files |
| Missing hook metadata | MEDIUM | Backfill frontmatter metadata on existing hooks; tedious but mechanical. Can build a `/hooks migrate` skill to semi-automate it |
| Unprocessed course material | MEDIUM | Create a `/course ingest` skill that processes raw notes into structured principle cards; run against all existing material |

## Pitfall-to-Phase Mapping

How roadmap phases should address these pitfalls.

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| Context window saturation | Phase 1 (Foundation) | Run `/context` after loading all skills; verify no exclusion warnings; test a full writing session stays under 50% context usage |
| Brand voice cross-contamination | Phase 1 (structure) + Phase 2 (profiles) | Write test content for each brand in sequence; have user confirm each output sounds distinctly like the target brand |
| CLAUDE.md bloat | Phase 1 (Foundation) | CLAUDE.md stays under 80 lines; all domain knowledge lives in skills; audit at each phase boundary |
| Template-dependent output | Phase 3 (Hooks + Coaching) | Generate 5 posts using same hook template; verify they are structurally and stylistically distinct; user rates authenticity |
| Filesystem schema lock-in | Phase 1 (Foundation) | Add a hypothetical 4th brand with zero skill file changes needed; only new brand directory + manifest update required |
| Platform format homogeneity | Phase 4 (Multi-Platform) | Generate same content for LinkedIn, X, and newsletter; verify each has platform-appropriate formatting, length, and structure |
| Funnel tags as decoration | Phase 2 or Phase 3 (Funnel Tagging) | Generate TOFU and BOFU posts for same topic; verify meaningfully different strategy, tone, and CTA approach |
| Coaching mode too rigid | Phase 3 (Coaching) | User with no idea asks for help; verify the skill can generate angles, pull relevant hooks, and guide without requiring a pre-existing draft |
| Session state loss | Phase 1 (Foundation) | Start a writing session, close Claude Code, reopen with `--continue`; verify draft state is recoverable from filesystem, not just conversation memory |

## Sources

- [Extend Claude with skills - Claude Code Official Docs](https://code.claude.com/docs/en/skills) -- HIGH confidence, official documentation on skill architecture, budget limits, and supporting files
- [Best Practices for Claude Code - Official Docs](https://code.claude.com/docs/en/best-practices) -- HIGH confidence, official guidance on CLAUDE.md sizing, context management, and common failure patterns
- [How Claude Code Got Better by Protecting More Context](https://hyperdev.matsuoka.com/p/how-claude-code-got-better-by-protecting) -- MEDIUM confidence, context management strategies
- [Claude Code Skills and the Problem of Context](https://www.olioapps.com/blog/claude-code-skills-context-problem) -- MEDIUM confidence, practical analysis of skills vs CLAUDE.md tradeoffs
- [The Architecture of Persistent Memory for Claude Code](https://dev.to/suede/the-architecture-of-persistent-memory-for-claude-code-17d) -- MEDIUM confidence, filesystem-based persistence patterns
- [Claude Skills Solve the Context Window Problem](https://tylerfolkman.substack.com/p/the-complete-guide-to-claude-skills) -- MEDIUM confidence, on-demand loading patterns
- [AI Brand Voice Guidelines - Oxford College of Marketing](https://blog.oxfordcollegeofmarketing.com/2025/08/04/ai-brand-voice-guidelines-keep-your-content-on-brand-at-scale/) -- MEDIUM confidence, brand voice governance and drift prevention
- [LLM Brand Voice: How LLMs Interpret Tone](https://www.singlegrain.com/branding-2/how-llms-interpret-brand-tone-and-voice/) -- MEDIUM confidence, how LLMs process voice attributes
- [Brand Voice Alignment in Chatbots - IEEE](https://ieeexplore.ieee.org/document/11103650/) -- MEDIUM confidence, academic comparison of prompt engineering vs fine-tuning for voice
- [Cross-Platform Content Repurposing 2026](https://blog.bskygrowth.com/cross-platform-content-repurposing-maximize-reach-2026-2/) -- MEDIUM confidence, platform-specific content adaptation
- [Content Strategies for Different Social Platforms 2026](https://influenceflow.io/resources/content-strategies-for-different-social-platforms-a-2026-guide-to-platform-specific-success/) -- MEDIUM confidence, platform algorithm differences
- [Common AI Writing Mistakes](https://www.yomu.ai/resources/common-ai-writing-mistakes-and-how-to-avoid-them) -- LOW confidence, general AI writing anti-patterns
- [TOFU/MOFU/BOFU Practical Guide - Semrush](https://www.semrush.com/blog/tofu-mofu-bofu-a-practical-guide-to-the-conversion-funnel/) -- MEDIUM confidence, funnel stage content strategy mistakes
- [CLAUDE.md Best Practices - Arize](https://arize.com/blog/claude-md-best-practices-learned-from-optimizing-claude-code-with-prompt-learning/) -- MEDIUM confidence, practical CLAUDE.md optimization patterns
- [Writing a good CLAUDE.md - HumanLayer](https://www.humanlayer.dev/blog/writing-a-good-claude-md) -- MEDIUM confidence, CLAUDE.md anti-patterns and sizing guidance
- [Claude Code Merges Slash Commands Into Skills - Jan 2026](https://medium.com/@joe.njenga/claude-code-merges-slash-commands-into-skills-dont-miss-your-update-8296f3989697) -- MEDIUM confidence, unified skills system migration

---
*Pitfalls research for: Claude Code content coaching skill (multi-brand, filesystem-persisted)*
*Researched: 2026-02-26*
