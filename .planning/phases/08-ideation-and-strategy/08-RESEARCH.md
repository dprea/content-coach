# Phase 8: Ideation and Strategy - Research

**Researched:** 2026-02-26
**Domain:** Claude Code plugin skill authoring -- content ideation workflow with multi-source idea generation (brand pillars, ICP pain points, knowledge base, best-performing posts), transcript mining for theme extraction, TOFU/MOFU/BOFU funnel stage tagging with mix tracking, and cross-platform content repurposing
**Confidence:** HIGH

## Summary

Phase 8 replaces the `/draft:idea` stub with a full ideation and strategy skill that generates content ideas from multiple sources (brand context, content pillars, ICP pain points, knowledge base frameworks, hook database, best-performing post patterns), mines pasted call transcripts for content themes and quotable moments, tags content by TOFU/MOFU/BOFU funnel stage with cross-brand mix tracking, and reshapes existing content for different platforms or formats. This phase delivers four distinct requirements (SKLL-04, SKLL-05, COCH-03, COCH-04) that can be organized into two or three skill files: the main `/draft:idea` SKILL.md (ideation + transcript mining) and supporting files for funnel taxonomy and repurposing guidance.

Phase 8 depends on Phase 4 (the write skill provides the platform formatting infrastructure that repurposing reuses) and Phase 7 (the knowledge base provides course frameworks and platform playbooks that ideation draws on for enriched suggestions). The knowledge base is particularly important because ideation should surface relevant frameworks and principles when generating ideas -- not just brand context, but strategic methodology from the user's own course notes and playbooks.

A key architectural finding: the ideation skill is the most context-hungry skill in the system. It must draw on brand profiles, content pillars, ICP pain points, hook templates, proven hooks, best-performing posts, knowledge base frameworks, and (optionally) pasted transcripts. This means the skill must be disciplined about selective loading -- load the brand profile and content pillars first, then load additional sources (hooks, best-posts, frameworks) only for the specific ideation mode the user selects. The Phase 4 research established the pattern of conditional loading based on availability; Phase 8 must extend this to conditional loading based on ideation mode.

Another key finding: content pillars do not currently exist in the brand profile schema. The profile has voice, golden sentences, ICP, and platform preferences, but no explicit content pillars or themes section. Phase 8 must either add a `## Content Pillars` section to the brand profile schema (preferred -- keeps all brand strategy in one file) or create a separate strategy file. Since the existing profile is the single source of brand truth and the manifest governs the schema, adding content pillars to the profile is the right approach, with a manifest update to match.

For TOFU/MOFU/BOFU tagging: the architecture research envisioned a `content/funnel/taxonomy.md` reference file, but the actual implementation should be a supporting file within the idea skill directory (consistent with the progressive disclosure pattern from Phase 4). The taxonomy file defines the three stages, their content characteristics, and tagging criteria. Mix tracking works by Globbing and reading frontmatter from existing content files (samples, best-posts, drafts) that have a `funnel_stage` field. The `funnel_stage` frontmatter field was explicitly deferred from Phase 1 (decision [01-01]) to Phase 8.

**Primary recommendation:** Implement the `/draft:idea` skill as a multi-mode conversational workflow with four modes: (1) pillar-based ideation from brand context + knowledge base + hooks + best-posts, (2) transcript mining from pasted call transcripts, (3) funnel mix analysis and stage-targeted ideation, and (4) content repurposing from existing pieces to new platforms/formats. Create supporting files for funnel taxonomy and repurposing platform maps. Add `## Content Pillars` to the brand profile schema and `funnel_stage` to writing sample and best-post frontmatter schemas.

## Standard Stack

This is a Claude Code plugin skill project with supporting files. There are no packages to install.

### Core

| Technology | Version | Purpose | Why Standard |
|------------|---------|---------|--------------|
| Claude Code Plugin Skills | Current (2026) | SKILL.md at `.claude/plugins/draft/skills/idea/SKILL.md` | Established in all prior phases. Plugin gives `/draft:idea` colon-namespaced command. |
| Claude Built-in Tools (Read, Write, Grep, Glob) | Current | Load brand profiles, read knowledge base, read hooks/best-posts, read transcripts, write funnel analysis output | Skills declare `allowed-tools` in frontmatter. |
| Markdown + YAML Frontmatter | N/A | Content storage, frontmatter schema extension (`funnel_stage`), taxonomy reference files | Established in Phase 1. Schemas documented in `content/manifest.md`. |
| `$ARGUMENTS` substitution | Current | Pass brand name to idea skill | Established pattern: `$ARGUMENTS[0]` for brand. |
| Supporting files in skill directory | Current | Funnel taxonomy guide, repurposing platform map | Official Anthropic best practice confirmed in Phase 4 research. |

### Supporting

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| Glob `content/brands/*/profile.md` | Discover available brands when no argument provided | Mode selection: brand resolution |
| Read `content/brands/{name}/profile.md` | Load brand voice, ICP pain points, content pillars, platform preferences | Every ideation mode |
| Glob `content/brands/{name}/samples/*.md` | Discover writing samples for funnel mix tracking | Funnel analysis mode |
| Glob `content/brands/{name}/best-posts/*.md` | Discover best-performing posts for pattern mining and funnel tracking | Pillar ideation mode, funnel analysis mode |
| Grep frontmatter `funnel_stage:` across content files | Aggregate funnel stage tags for mix tracking | Funnel analysis mode |
| Glob `content/hooks/templates/*.md` | Load hook template categories to enrich idea suggestions | Pillar ideation mode |
| Glob `content/brands/{name}/proven-hooks/*.md` | Load brand's proven hooks for remix ideas | Pillar ideation mode |
| Glob `content/frameworks/**/*.md` | Load knowledge base frameworks and playbooks | Pillar ideation mode (Phase 7 dependency) |
| Read user-pasted transcript text | Process transcript input in conversation context | Transcript mining mode |

### Alternatives Considered

| Recommended | Alternative | Tradeoff |
|-------------|-------------|----------|
| Single `/draft:idea` skill with multiple modes (pillar ideation, transcript mining, funnel analysis, repurposing) | Separate skills: `/draft:idea`, `/draft:mine-transcript`, `/draft:funnel`, `/draft:repurpose` | A single skill with mode branching reduces the number of commands the user must remember and mirrors how ideation naturally flows between modes. Four separate skills would fragment the ideation experience and duplicate brand loading logic. The user's mental model is "I need ideas" -- not "I need to specifically mine a transcript." |
| Content pillars added to brand profile.md | Separate `content/brands/{name}/strategy.md` file for pillars and content themes | The profile is already the single source of brand truth (voice, ICP, platforms). Adding 3-5 content pillars keeps everything in one file and avoids a second file that skills must load. The profile is small enough (~80 lines with content) that adding 10-15 lines for pillars is safe. |
| `funnel_stage` field added to existing writing sample and best-post frontmatter schemas | Separate funnel tracking database file | Tagging content at the file level using frontmatter is the established pattern (brand, platform, date, topic already live there). Adding `funnel_stage: tofu` to frontmatter is consistent and enables Grep-based aggregation. A separate tracking file would duplicate data and become stale. |
| Funnel taxonomy as a supporting file in the idea skill directory (`funnel-taxonomy.md`) | Shared `content/funnel/taxonomy.md` as envisioned in architecture research | The architecture research proposed a shared funnel directory, but the actual implementation pattern from Phase 4 uses skill-local supporting files. Keeping the taxonomy in the idea skill directory follows the progressive disclosure pattern and avoids creating a new top-level content directory for a single file. Other skills that need funnel awareness (like write, in the future) can read from the idea skill's supporting file. |
| Repurposing as a mode within `/draft:idea` | Separate `/draft:repurpose` skill | Repurposing starts from an existing piece and generates ideas for new formats -- it is conceptually ideation, not writing. Keeping it in `/draft:idea` means the user's ideation context (brand, pillars, funnel balance) carries over when they choose to repurpose. A separate skill would lose this context. |
| Transcript text pasted directly into conversation | File upload for transcripts | Claude Code conversation context handles pasted text naturally. Requiring file upload adds friction (user must save transcript to a file, provide a path). Pasted text is immediate and matches the existing pattern (add-sample, add-best-post collect pasted content). Transcripts are typically 2,000-10,000 words -- within context window limits. |

## Architecture Patterns

### Recommended Skill Directory Structure

```
.claude/plugins/draft/skills/idea/
├── SKILL.md                # Main ideation workflow with 4 modes (~250-350 lines)
├── funnel-taxonomy.md      # TOFU/MOFU/BOFU definitions, content characteristics, tagging criteria (~40-50 lines)
└── repurpose-map.md        # Platform transformation rules: what changes when reshaping content (~40-50 lines)
```

### Pattern 1: Multi-Mode Conversational Workflow

**What:** The idea skill presents the user with multiple ideation modes and branches into the appropriate workflow. Unlike the write skill (which is a linear 7-step pipeline), the idea skill is a hub with four spokes. The user can move between modes within a single session.
**When to use:** The `/draft:idea` skill.
**Confidence:** HIGH -- established by the multi-path pattern in the write skill's hook selection (3 paths), extended to a full mode-selection architecture.

**Workflow:**
```
User invokes /draft:idea [brand]
    |
    v
Step 1: Resolve brand (same pattern as write skill)
    |
    v
Step 2: Load brand context (profile, content pillars, ICP)
    |
    v
Step 3: Present modes:
    |
    ├── (1) Generate ideas -- from brand pillars, ICP pain points, knowledge base, hooks, best-posts
    |       |
    |       v
    |   Ask: topic area or content pillar focus? (optional)
    |   Load: frameworks, hooks, best-posts (conditional)
    |   Output: 5-7 ideas with hook suggestions, funnel stage tags, platform recommendations
    |
    ├── (2) Mine a transcript -- extract content ideas from a pasted call transcript
    |       |
    |       v
    |   Ask: paste the transcript
    |   Process: extract themes, pain points, quotable moments, story seeds
    |   Output: 5-10 content ideas organized by theme, with hook suggestions and funnel tags
    |
    ├── (3) Check my funnel mix -- analyze TOFU/MOFU/BOFU balance across published content
    |       |
    |       v
    |   Scan: Glob samples + best-posts, read funnel_stage frontmatter
    |   Analyze: count by stage, identify gaps
    |   Output: mix breakdown, gap analysis, stage-targeted idea suggestions
    |
    └── (4) Repurpose content -- take an existing piece and reshape for another platform
            |
            v
        Ask: paste the content or point to a file
        Ask: target platform
        Load: repurpose-map.md for transformation rules
        Output: reshaped content draft adapted for the new platform
```

### Pattern 2: Enriched Ideation via Multi-Source Context

**What:** The ideation skill draws on multiple knowledge sources to generate richer, more specific ideas than a generic brainstorm. Instead of just asking "what should I write about?", it cross-references the brand's ICP pain points, content pillars, hook database patterns, best-performing post themes, and knowledge base frameworks.
**When to use:** Mode 1 (Generate ideas) of the idea skill.
**Confidence:** HIGH -- follows the established brand context loading pattern from Phase 4's write skill, extended to include knowledge base (Phase 7) and analytical sources (best-posts, hooks).

**Loading strategy for ideation mode:**
```
Required (always load):
  - content/brands/{name}/profile.md    (~300 tokens, contains ICP, pillars, voice)

Conditional (load based on availability):
  - content/brands/{name}/best-posts/*.md  (read 2-3 for pattern identification)
  - content/brands/{name}/proven-hooks/*.md (read for angle inspiration)
  - content/hooks/templates/*.md            (read 2-3 category headers for framework diversity)

Conditional (Phase 7 dependency):
  - content/frameworks/**/*.md             (read relevant framework cards for strategic depth)

Never pre-load:
  - Writing samples (voice reference, not ideation source)
  - All hook templates (too much context; load headers only)
```

### Pattern 3: Transcript Mining Extraction Framework

**What:** The transcript mining mode processes a pasted call transcript through a structured extraction pipeline that identifies content-worthy themes, pain points, quotable moments, and story seeds. The output is a set of content ideas, not a transcript summary.
**When to use:** Mode 2 (Mine a transcript) of the idea skill.
**Confidence:** MEDIUM -- transcript mining for content ideas is well-established in marketing tools (Gong, Chorus, Copy.ai), but the specific prompt engineering for a Claude Code skill context is novel. The extraction framework below is adapted from established patterns.

**Extraction categories:**
```
From the pasted transcript, extract:

1. Pain points expressed     -- Problems the speaker or their audience mentioned
   → Content angle: "How to solve [pain point]" posts, relatable problem-first hooks

2. Quotable moments          -- Memorable phrases, surprising statements, strong opinions
   → Content angle: Quote-led hooks, contrarian takes, "Here's what [role] told me" posts

3. Recurring themes          -- Topics that came up multiple times or with emphasis
   → Content angle: Pillar content, deep-dive posts, "The X things everyone asks about"

4. Stories and anecdotes      -- Specific situations, client stories, personal experiences
   → Content angle: Story-driven posts, case study seeds, "Last week I had a call where..."

5. Questions asked            -- What the caller or client wanted to know
   → Content angle: FAQ-style posts, "The question I get most often" hooks, educational content

6. Counterintuitive insights  -- Moments where conventional wisdom was challenged
   → Content angle: Contrarian hooks, "Most people think X, but actually Y" posts
```

### Pattern 4: Funnel Stage Tagging and Mix Tracking

**What:** TOFU/MOFU/BOFU tagging adds a `funnel_stage` field to content file frontmatter (samples, best-posts, drafts). Mix tracking aggregates these tags across all content for a brand to show the distribution balance and identify stage gaps.
**When to use:** Mode 3 (Check my funnel mix) and as a tag suggestion in Modes 1 and 2.
**Confidence:** MEDIUM -- the TOFU/MOFU/BOFU framework itself is HIGH confidence (universally established in content marketing). The tracking mechanism at individual creator level is MEDIUM confidence (no established tooling pattern; this is a novel implementation using filesystem Grep/Glob).

**Tagging criteria (for funnel-taxonomy.md):**

| Stage | Intent | Content Characteristics | Example Content |
|-------|--------|------------------------|-----------------|
| TOFU | Awareness | Broad topics, relatable problems, no product mention, educational, entertaining. Designed to reach new people who do not know you yet. | Hot takes, industry trends, "Most people think X" contrarian posts, listicles, how-to guides |
| MOFU | Consideration | Specific expertise, methodology, frameworks, case studies without hard sell. Designed for people who know you and want to learn from you. | Framework breakdowns, detailed how-tos, "Here's how we solved X" posts, behind-the-scenes process |
| BOFU | Decision | Direct offers, testimonials, case studies with results, CTAs to services/products. Designed for people ready to buy or engage. | Client results, "DM me for X", offer announcements, detailed case studies with ROI, service descriptions |

**Mix tracking implementation:**
```
1. Glob content/brands/{name}/samples/*.md + content/brands/{name}/best-posts/*.md
2. For each file, Grep for "funnel_stage:" in frontmatter
3. Count by stage: TOFU, MOFU, BOFU, untagged
4. Present as distribution:
   - "Agency brand: 8 TOFU (62%), 3 MOFU (23%), 2 BOFU (15%) -- 5 untagged"
5. Compare to recommended balance:
   - Typical healthy mix: 40% TOFU, 40% MOFU, 20% BOFU
   - Flag significant imbalances: "Your agency content is heavy on TOFU. Consider adding MOFU content showcasing your methodology."
6. Offer to generate stage-targeted ideas to fill gaps
```

### Pattern 5: Content Repurposing Transformation

**What:** Content repurposing takes an existing piece of content and reshapes it for a different platform or format. The transformation is not just reformatting -- it involves adapting the structure, length, tone, and CTA for the target platform's conventions.
**When to use:** Mode 4 (Repurpose content) of the idea skill.
**Confidence:** HIGH -- Claude's official use-case documentation specifically covers "Adapt content across platforms" as a core capability. The transformation involves: identifying core ideas from the source, understanding target platform constraints, and generating a new piece that preserves the message while adapting the format.

**Repurposing transformation rules (for repurpose-map.md):**

| Source → Target | What Changes | What Stays |
|-----------------|-------------|------------|
| LinkedIn → Newsletter | Expand: add depth, sections, subject line. Remove: hashtags. Lengthen: 1300 chars → 600-1200 words. Add: subheadings, sign-off. | Core message, key insight, brand voice |
| Newsletter → LinkedIn | Compress: extract one key insight. Remove: sections, subject line. Shorten: 600+ words → 1300-1600 chars. Add: hook (under 210 chars), CTA for engagement. | Core takeaway, best example/story, brand voice |
| LinkedIn → Twitter thread | Atomize: break into 3-7 tweet-sized points. Remove: long paragraphs. Reformat: each point is a standalone tweet. Add: thread numbering, final CTA tweet. | Key points, specific examples, brand voice |
| Best-post → New angle | Identify what worked (from "Why It Worked" annotation). Generate new hook using a different template. Draft new body exploring a different facet of the same topic. | Topic domain, audience, brand voice |

### Anti-Patterns to Avoid

- **Loading the entire knowledge base at startup.** The idea skill touches many data sources. Loading everything creates context bloat. Load the brand profile first, then load additional sources based on the selected mode and sub-focus.
- **Generic "give me ideas" without anchoring.** Ideas must be grounded in the brand's specific context -- ICP pain points, content pillars, proven hook patterns, best-performing post themes. Generic brainstorming is what raw Claude already does; the skill's value is specificity.
- **Funnel tags as decoration.** A TOFU tag must actually influence content strategy. When generating ideas for a specific funnel stage, the skill must adjust the content angle, hook style, and CTA approach to match the stage (TOFU: broad/educational, MOFU: expertise/methodology, BOFU: offer/proof).
- **Transcript mining as summarization.** The output is content IDEAS, not a transcript summary. Each extraction should map to a specific content format: a hook template, a post angle, a story seed.

## Don't Hand-Roll

Problems that look simple but have existing solutions:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Content pillar definition | Custom schema for pillar management | A simple markdown list in the brand profile's `## Content Pillars` section | Content pillars are 3-5 themes. A list of strings with optional descriptions is sufficient. No database or structured schema needed. |
| Funnel stage classification | Complex heuristic to auto-detect funnel stage from content text | Claude's native understanding + taxonomy reference file | Claude can reliably classify content into TOFU/MOFU/BOFU given clear definitions. The taxonomy file provides the rubric; Claude does the classification. No algorithm needed. |
| Transcript processing | Custom NLP pipeline, named entity recognition, topic modeling | Claude's native text analysis + structured extraction prompts | Claude excels at extracting themes, pain points, and quotable moments from unstructured text. The skill just needs to provide clear extraction categories and output formatting instructions. |
| Content mix tracking | Database, counters, persistent state | Glob + Grep on existing content files at query time | Content files already have frontmatter. Counting `funnel_stage: tofu` across files is a simple Grep operation. No persistent tracking needed -- compute on demand. |
| Platform transformation rules | Complex conditional logic per platform pair | A reference file (`repurpose-map.md`) that Claude reads | Platform transformation is a knowledge problem, not a logic problem. A reference file with source→target rules gives Claude the context to transform intelligently. |

**Key insight:** Phase 8's features are fundamentally knowledge and analysis tasks, not engineering tasks. The skill needs to provide Claude with the right context (brand profile, content pillars, funnel taxonomy, best-performing post patterns) and the right instructions (extraction categories, transformation rules, mix analysis steps). The heavy lifting is Claude's native text understanding, not custom code.

## Common Pitfalls

### Pitfall 1: Context Window Overload in Ideation Mode

**What goes wrong:** The ideation skill loads brand profile + best-posts + proven hooks + hook templates + knowledge base frameworks + pasted transcript all at once. The context window fills, Claude starts dropping information, and output quality degrades.
**Why it happens:** Ideation is the most cross-referencing skill in the system. It touches more data sources than write (which loads brand + hooks + platform guide).
**How to avoid:** Load in stages based on mode selection:
  - Always: brand profile (~300 tokens)
  - Mode 1 (pillar ideation): add 2-3 best-posts + 1-2 framework cards (~800 tokens)
  - Mode 2 (transcript): add pasted transcript only (variable, could be large)
  - Mode 3 (funnel analysis): add frontmatter scan results (~200 tokens)
  - Mode 4 (repurpose): add source content + repurpose-map (~400 tokens)
  Never load everything at once.
**Warning signs:** Claude producing generic ideas that do not reference the brand's specific content pillars or ICP pain points.

### Pitfall 2: Transcript Too Large for Context

**What goes wrong:** User pastes a 2-hour call transcript (10,000+ words). Combined with the SKILL.md instructions and brand context, this exceeds useful context window capacity.
**Why it happens:** Sales calls and coaching calls can be long. The user does not naturally filter before pasting.
**How to avoid:** If the transcript appears very long, ask the user to paste the most relevant 15-20 minutes or provide specific segments. Alternatively, process the transcript in a two-pass approach: first pass extracts themes (skim), second pass pulls specific quotes and stories for the most promising themes. Include a guidance note in the skill: "For transcripts over ~3,000 words, consider pasting the most relevant sections, or I'll focus on the most content-rich portions."
**Warning signs:** Claude's extraction output becomes vague or repetitive, missing specific quotes and stories from later in the transcript.

### Pitfall 3: Empty Content Library Produces Empty Funnel Analysis

**What goes wrong:** User runs funnel mix analysis but has zero writing samples or best-posts (all brand directories have only .gitkeep files). The analysis returns nothing useful.
**Why it happens:** Funnel tracking requires existing content with `funnel_stage` tags. New brands or brands where the user has not yet used `/draft:add-sample` have no content to analyze.
**How to avoid:** Graceful degradation -- detect empty content library and switch to proactive mode:
  - "Your {brand} has no tagged content yet. Would you like me to: (1) Generate a starter content plan with TOFU/MOFU/BOFU targets, or (2) Help you tag your existing content by running /draft:add-sample to add posts with funnel stage tags?"
  Also: when adding a `funnel_stage` field, make it optional. Existing samples and best-posts do not need retroactive tagging to function.
**Warning signs:** The skill outputs "0 TOFU, 0 MOFU, 0 BOFU" without context or next steps.

### Pitfall 4: Content Pillars Not Populated in Profile

**What goes wrong:** The `## Content Pillars` section is added to the brand profile schema but remains empty (placeholders). The ideation skill generates ideas from ICP pain points only, ignoring the pillar-based ideation path.
**Why it happens:** Content pillars are new to the schema. Existing profiles (agency, personal, freelance-dev) all have placeholders. The user must fill them in or the ideation skill must work without them.
**How to avoid:** Design pillar-based ideation to work in two modes:
  - With pillars: anchor ideas to the defined pillars
  - Without pillars: derive implicit pillars from ICP pain points and platform content themes, suggest them to the user, and offer to save them to the profile via `/draft:edit-brand`
  The skill should actively help the user DISCOVER their content pillars, not just consume pre-defined ones.
**Warning signs:** Ideation output feels generic because it is not organized around specific, brand-relevant themes.

### Pitfall 5: Repurposing Produces Reformatted Text, Not Adapted Content

**What goes wrong:** The repurpose mode reformats a LinkedIn post into newsletter length by padding with filler, rather than truly adapting the content -- adding depth, new sections, different framing.
**Why it happens:** Without explicit transformation instructions, Claude defaults to expanding or compressing text rather than reimagining it for the new platform's conventions.
**How to avoid:** The repurpose-map.md must specify what CHANGES, not just what's different in format. For LinkedIn → Newsletter: "Don't just make it longer. Add: a new opening that works for email (newsletter readers chose to open, so the hook can be more nuanced), 2-3 body sections that explore the topic from different angles, specific examples or data the LinkedIn version couldn't fit, and a personal CTA (hit reply, forward to a colleague)."
**Warning signs:** Repurposed content reads like a stretched or compressed version of the original, not like native content for the target platform.

## Code Examples

Verified patterns from the existing codebase and official sources.

### Multi-Mode Entry Point Pattern (from write skill's hook selection, extended)

```markdown
## Step 3: Select ideation mode

Ask the user what kind of ideas they need:

"What would you like to work on?"
1. **Generate content ideas** -- I'll brainstorm ideas based on your brand, pillars, and what's working
2. **Mine a transcript** -- Paste a call transcript and I'll extract content ideas and themes
3. **Check my funnel mix** -- See your TOFU/MOFU/BOFU balance and get stage-targeted ideas
4. **Repurpose content** -- Take an existing piece and reshape it for a different platform
```

### Content Pillar Schema (new section for brand profile)

```markdown
## Content Pillars

3-5 core themes that anchor all content for this brand. Every post should connect to at least one pillar.

1. **[Pillar name]** -- [One-line description of what this pillar covers]
2. **[Pillar name]** -- [One-line description]
3. **[Pillar name]** -- [One-line description]
```

### Funnel Stage Frontmatter Extension

```yaml
# Extended writing sample frontmatter (adding funnel_stage)
---
brand: agency
platform: linkedin
date: 2026-02-15
topic: hiring engineers in a downturn
funnel_stage: mofu    # tofu | mofu | bofu (optional, added in Phase 8)
---
```

### Transcript Mining Output Format

```markdown
## Content Ideas from Transcript

### Theme 1: [Theme name]
**Pain point expressed:** "[Direct quote from transcript]"
**Content ideas:**
- **LinkedIn post:** [Hook] + [angle description] (TOFU)
- **Newsletter deep-dive:** [Topic] exploring [specific aspect] (MOFU)

### Theme 2: [Theme name]
**Quotable moment:** "[Direct quote]"
**Content ideas:**
- **Contrarian post:** [Hook using contrarian template] (TOFU)
- **Case study seed:** [Story from the call that could become a full post] (MOFU)

### Story Seeds
- [Story 1 summary] -- could become a [format] for [platform]
- [Story 2 summary] -- maps to pillar: [pillar name]
```

### Funnel Mix Analysis Output Format

```markdown
## Funnel Mix Analysis: {brand}

| Stage | Count | Percentage | Target | Status |
|-------|-------|-----------|--------|--------|
| TOFU  | 8     | 62%       | ~40%   | Over   |
| MOFU  | 3     | 23%       | ~40%   | Under  |
| BOFU  | 2     | 15%       | ~20%   | On track |

**Untagged content:** 5 files (consider tagging with `/draft:add-sample`)

### Gap Analysis
Your {brand} content is heavy on TOFU (awareness) and light on MOFU (consideration).
This means you're attracting eyeballs but may not be converting followers into leads.

### Stage-Targeted Ideas
**To fill the MOFU gap:**
1. [Idea anchored to brand pillar + MOFU characteristics]
2. [Idea based on best-performing post pattern, repositioned as MOFU]
3. [Idea from ICP pain point, framed as methodology/framework]
```

### Repurposing Workflow

```markdown
## Step (Repurpose mode): Collect source content

Ask: "Paste the content you want to repurpose, or tell me which file to read
(e.g., 'my latest LinkedIn post about hiring')."

After receiving content:
- Identify source platform (from context or ask user)
- Ask target platform: "What platform should I reshape this for?"
- Read repurpose-map.md for the source → target transformation rules
- Generate the adapted content following platform-specific rules
- Present with: adapted content, key changes made, character/word count for target platform
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Generic "brainstorm ideas" prompt | Multi-source ideation anchored to brand context, content pillars, ICP pain points, and best-performing post patterns | 2025-2026 | Ideas are specific and actionable rather than generic listicles |
| Manual transcript review | LLM-powered theme extraction with structured output categories (pain points, quotes, stories, themes) | 2025 | Content mining from calls becomes systematized, not ad-hoc |
| Linear marketing funnel (TOFU→MOFU→BOFU) | Looping/adaptive funnel where consumers move between stages non-linearly | 2025-2026 | Content should cover all stages; strict linear progression is less relevant than balanced coverage |
| Content repurposing as copy-paste reformatting | Platform-native adaptation that changes structure, tone, depth, and CTA for target platform conventions | 2025-2026 | Repurposed content performs better when it feels native to the platform, not like a resized version |

**Deprecated/outdated:**
- Single funnel stage per piece assumption: Content can serve multiple stages depending on context. The tag represents the PRIMARY stage, but the skill should acknowledge overlap.
- Pillar content as long-form only: Content pillars apply to all formats (LinkedIn posts, newsletter editions, tweets). A pillar is a theme, not a format.

## Open Questions

Things that could not be fully resolved:

1. **Content pillars: profile section vs. separate file?**
   - What we know: The profile is the single source of brand truth. Pillars are 3-5 themes (small data).
   - What's unclear: Whether adding more sections to the profile risks making it too long for frequent loading.
   - Recommendation: Add to profile. Current profiles are ~80 lines. Adding 10-15 lines for pillars keeps the total well under any practical limit. If profiles grow much larger in future phases, consider splitting, but not now.

2. **Funnel_stage field: retroactive tagging of existing content?**
   - What we know: Existing samples and best-posts do not have `funnel_stage` in frontmatter. The field was deferred from Phase 1.
   - What's unclear: Whether the skill should prompt the user to retroactively tag existing content, or just apply tags going forward.
   - Recommendation: Make `funnel_stage` optional in the schema (existing files remain valid without it). The funnel analysis mode should count untagged files separately and suggest tagging them. Do not auto-tag -- the user should decide the stage. Offer a guided tagging workflow: "You have 5 untagged posts. Want to tag them now? I'll show each one and suggest a stage."

3. **Phase 7 dependency: what if knowledge base is empty?**
   - What we know: Phase 8 depends on Phase 7 (knowledge base). The frameworks directory currently contains only `.gitkeep`.
   - What's unclear: Whether the user will have populated the knowledge base before using ideation.
   - Recommendation: Graceful degradation, same as Phase 4 handles missing samples. If no framework files exist, skip knowledge base enrichment and note: "No course frameworks found. Ideas are based on your brand profile and content library. Add frameworks with Phase 7 skills for richer ideation."

4. **Repurposing scope: should it produce a full draft or just an outline?**
   - What we know: The write skill produces full drafts. Repurposing involves significant transformation.
   - What's unclear: Whether repurposing should output a complete ready-to-post piece or a structured outline that the user takes to `/draft:write`.
   - Recommendation: Produce a full draft in the target format. The user can always iterate or take it to `/draft:edit` for polish. An outline adds friction without clear value -- the user wants to see what the repurposed content looks like, not plan it.

## Sources

### Primary (HIGH confidence)
- Existing codebase analysis: `.claude/plugins/draft/skills/idea/SKILL.md` (stub), `.claude/plugins/draft/skills/write/SKILL.md` (stub with planned 7-step workflow), `content/manifest.md`, brand profiles, hook templates
- Phase 4 research: `.planning/phases/04-core-writing-skill/04-RESEARCH.md` -- skill authoring patterns, progressive disclosure, anti-template rules, brand context loading
- Architecture research: `.planning/research/ARCHITECTURE.md` -- funnel taxonomy, content flow, data loading patterns
- Features research: `.planning/research/FEATURES.md` -- TOFU/MOFU/BOFU tracking as differentiator, feature dependencies
- Stack research: `.planning/research/STACK.md` -- frontmatter schema patterns, framework storage
- Pitfalls research: `.planning/research/PITFALLS.md` -- context overload, funnel tags as decoration, schema rigidity
- [Claude official use case: Adapt content across platforms](https://claude.com/resources/use-cases/adapt-content-across-platforms) -- 4-step repurposing workflow

### Secondary (MEDIUM confidence)
- [TOFU MOFU BOFU Full-Funnel Marketing Guide 2026 - Spinta Digital](https://spintadigital.com/blog/tofu-mofu-bofu-guide/) -- funnel stage definitions, content types per stage, KPIs
- [37 ToFu, MoFu, and BoFu Content Types - Web Ascender](https://www.webascender.com/blog/27-tofu-mofu-and-bofu-content-types-for-your-sales-funnel-stages/) -- comprehensive content type list by funnel stage
- [Using LLMs to Extract Actionable Themes From Sales Conversations - Insight7](https://insight7.io/using-llms-to-extract-actionable-themes-from-sales-conversations/) -- transcript mining methodology
- [7 LLM Prompts to Transform Transcripts into Pro Content - Brass Transcripts](https://brasstranscripts.com/blog/powerful-llm-prompts-transcript-optimization) -- structured extraction prompt patterns
- [Content Repurposing: One Piece, Ten Formats Guide - Digital Applied](https://www.digitalapplied.com/blog/content-repurposing-one-piece-ten-formats-guide) -- repurposing framework (audit, atomize, reformat)
- [Repurposing Content Across Multiple Platforms 2026 - InfluenceFlow](https://influenceflow.io/resources/repurposing-content-across-multiple-platforms-the-complete-2026-guide/) -- platform-specific adaptation strategies

### Tertiary (LOW confidence)
- [What Is The Best AI Workflow For Automating Content Ideation - AI Marketing Labs](https://ai-marketinglabs.com/lab-experiments/what-is-the-best-ai-workflow-for-automating-content-ideation) -- AI ideation workflow (trend scraping, brainstorming, thematic clustering)
- [Content Ideation 101: 13 Proven Strategies - Shopify](https://www.shopify.com/blog/content-ideation) -- content ideation general strategies
- [What Is a Content Pillar? 2026 Guide - Stack Influence](https://stackinfluence.com/what-is-a-content-pillar-2026-social-media-roi/) -- content pillar framework for creators
- [Content Repurposing AI: Complete Multi-Channel Guide 2026 - Koanthic](https://koanthic.com/en/content-repurposing-ai-complete-multi-channel-guide-2026/) -- AI repurposing patterns

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- uses the same Claude Code plugin skill infrastructure as all prior phases. No new technology needed.
- Architecture: HIGH -- the multi-mode skill pattern, progressive disclosure via supporting files, and frontmatter schema extension are all established patterns extended logically to the ideation domain.
- Pitfalls: HIGH -- context overload, empty data graceful degradation, and "tags as decoration" are all identified in prior pitfalls research. Transcript length is the only novel concern.
- Transcript mining: MEDIUM -- the extraction categories and prompt patterns are well-documented but not verified in a Claude Code skill context specifically. The implementation is straightforward (Claude's native text analysis is the engine), but the specific extraction quality depends on prompt tuning during plan execution.
- Funnel tracking: MEDIUM -- TOFU/MOFU/BOFU definitions are universal. The Grep-based mix tracking mechanism is novel (no prior art for filesystem-based funnel tracking at individual creator level). Confidence in the approach is high; confidence in the specific recommended balance (40/40/20) is medium.

**Research date:** 2026-02-26
**Valid until:** 2026-03-28 (30 days -- stable domain, no fast-moving dependencies)
