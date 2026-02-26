# Phase 6: Hook Skill - Research

**Researched:** 2026-02-26
**Domain:** Claude Code plugin skill authoring -- standalone hook browsing, searching, random selection, and generation skill that operates on the existing hook template and proven hook database
**Confidence:** HIGH

## Summary

Phase 6 replaces the hook skill stub (`.claude/plugins/draft/skills/hook/SKILL.md`) with a fully functional `/draft:hook` skill. The skill provides four distinct interaction modes: (1) browse hooks by framework category, (2) search hooks by keyword or topic across both templates and proven hooks, (3) get a random hook for inspiration, and (4) generate new hooks for a given topic using templates as structural scaffolding. The skill depends on Phase 3 (hook database), which is complete -- 8 template files and the `add-proven-hook` skill are verified and working.

This is a READ-ONLY skill. Unlike `add-proven-hook` (which writes to the filesystem) or `write` (which generates content for a platform), the hook skill reads the existing hook database and presents hooks to the user. The only generative component is mode (4), where Claude creates new hooks by filling in template placeholders for a user-provided topic. The skill never modifies template files or proven hook collection files.

A critical design consideration: Phase 4's write skill builds inline hook selection for its writing flow. Phase 6's hook skill is the STANDALONE version -- for when the user wants to browse, search, or generate hooks without starting a full writing session. The two implementations serve different UX goals: Phase 4's is "get a hook quickly so I can start writing"; Phase 6's is "explore my hook library, find inspiration, collect hooks for later." Phase 6 should be comprehensive where Phase 4 is streamlined.

**Primary recommendation:** Rewrite the hook skill stub with a mode-selection entry point (browse/search/random/generate), implement each mode using Glob, Read, and Grep on the existing hook template and proven hook files, and use brand context to customize generation output. The skill needs Read, Glob, and Grep as allowed tools -- no Write or Edit needed since this is read-only.

## Standard Stack

This is a Claude Code plugin skill project with content files. There are no packages to install.

### Core

| Technology | Version | Purpose | Why Standard |
|------------|---------|---------|--------------|
| Claude Code Plugin Skills | Current (2026) | SKILL.md file at `.claude/plugins/draft/skills/hook/SKILL.md` | Established in Phases 1, 1.1, 2, and 3. Plugin gives `/draft:hook` colon-namespaced command. |
| Claude Built-in Tools (Read, Glob, Grep) | Current | Filesystem reading for browsing, searching, and loading hook content | Skills declare `allowed-tools` in frontmatter. This skill is read-only. |
| `$ARGUMENTS` substitution | Current | Pass brand name to skill | Established pattern: `$ARGUMENTS[0]` for brand name. |

### Supporting

| Pattern | Purpose | When to Use |
|---------|---------|-------------|
| Glob `content/hooks/templates/*.md` | Discover all hook template categories dynamically | Browse mode -- list available categories; Generate mode -- find templates to use as scaffolding |
| Glob `content/brands/{name}/proven-hooks/*.md` | Discover proven hooks for a brand | Browse and search modes -- include brand's own hooks alongside generic templates |
| Grep across `content/hooks/templates/` | Search hook formulas by keyword | Search mode -- find templates containing a keyword across all categories |
| Grep across `content/brands/{name}/proven-hooks/` | Search proven hooks by keyword | Search mode -- find brand's own hooks matching a keyword |
| Read first ~10 lines of template files | Get category name and description | Browse mode -- present category summaries without loading full files |
| Read full template file | Load all templates in a selected category | Browse mode -- after user selects a category, show all templates |

### Alternatives Considered

| Recommended | Alternative | Tradeoff |
|-------------|-------------|----------|
| Mode-selection entry point (browse/search/random/generate) | Free-form conversational intent parsing | Explicit modes make the skill predictable and documentable. The user knows what they can do. Free-form parsing risks ambiguity ("show me hooks" could mean browse, random, or search). |
| Read-only skill (no Write/Edit tools) | Skill that can save generated hooks directly | Phase 6 is about BROWSING and INSPIRATION, not saving. If the user generates a hook they love, they can use `/draft:add-proven-hook` to save it. Adding write capability here would duplicate the add-proven-hook workflow and add complexity. |
| Brand argument optional (works without brand for templates-only browsing) | Brand argument required for all modes | Templates are generic -- browsing templates doesn't require a brand. Only proven hooks and generation (which needs voice context) benefit from brand context. Making brand optional expands utility. |
| Inline hook generation (Claude fills in template placeholders) | Separate generation skill or sub-flow | Hook generation is a natural extension of browsing templates. User sees a template, wants it filled in for their topic -- this should happen in the same conversation, not require invoking a separate skill. |

**Installation:**
```bash
# No packages to install. Replace the stub SKILL.md with the full implementation.
# The skill directory already exists:
# .claude/plugins/draft/skills/hook/SKILL.md
```

## Architecture Patterns

### Skill File Structure

```
.claude/plugins/draft/
└── skills/
    └── hook/
        └── SKILL.md    # REWRITE -- replace stub with full implementation
```

No supporting files needed. Unlike the write skill (which needs platform guides as separate files), the hook skill's logic is self-contained. The data it reads (templates and proven hooks) already exists in the content directory. The skill itself should be well under 500 lines.

### Pattern 1: Mode-Selection Entry Point

**What:** The skill opens by asking the user which mode they want, with sensible defaults based on context. This is the interaction pattern for skills with multiple distinct workflows.
**When to use:** First interaction after skill invocation.
**Confidence:** HIGH -- mirrors how browsing/search interfaces universally work. The success criteria explicitly list four distinct capabilities.

**Flow:**
```
1. Load brand context (if brand argument provided)
   - Read content/brands/{name}/profile.md for voice context (needed for generate mode)
   - Check content/brands/{name}/proven-hooks/hooks.md for proven hook availability
   - If brand not provided: skill still works for browse/search/random on templates only

2. Present mode options:
   "What would you like to do?"
   a) Browse hooks by category
   b) Search hooks by keyword or topic
   c) Get a random hook for inspiration
   d) Generate new hooks for a topic

   If the user's initial message already implies a mode (e.g., "show me contrarian hooks"
   or "random hook please"), skip the menu and go directly to the appropriate mode.
```

**Key design decisions:**
- Brand is optional for modes a, b, c when limited to templates
- Brand is needed for proven hooks in modes a, b, c and for voice-customized output in mode d
- If no brand is specified and the user requests a mode that involves proven hooks, ask for the brand at that point
- Natural language routing: If the user says "give me a random hook" instead of selecting option c, recognize the intent and proceed

### Pattern 2: Browse Mode -- Category-First Navigation

**What:** User explores hooks by framework category, drilling down from category list to individual templates/hooks.
**When to use:** Browse mode (option a).
**Confidence:** HIGH -- the template file structure was designed for this exact interaction pattern (one file per category, intro paragraph as summary, `## Templates` section with the actual formulas).

**Flow:**
```
1. List all categories:
   - Glob content/hooks/templates/*.md → extract filenames as category names
   - Read first ~10 lines of each file to get the H1 title and intro paragraph
   - Present as a numbered list with one-line descriptions

   Example output:
   1. **Contrarian** -- Challenge conventional wisdom or popular beliefs
   2. **Curiosity Gap** -- Create an open loop the reader must close
   3. **Story** -- Drop the reader into a specific narrative moment
   4. **Pain Point** -- Name a problem the reader immediately recognizes
   5. **Social Proof** -- Lead with authority, credibility, or proven results
   6. **Value Promise** -- Lead with a direct benefit the reader will get
   7. **Question** -- Open with a question that triggers self-reflection
   8. **Stat Surprise** -- Lead with a surprising statistic or fact

2. User selects a category → Read the full template file

3. Display templates from the selected category:
   - Show the templates under the ## Templates heading
   - Number them for easy reference

4. If brand was provided, also show proven hooks for that brand filtered to the category:
   - Read content/brands/{name}/proven-hooks/hooks.md
   - Filter H2 sections where **Framework:** matches the selected category
   - Display matching proven hooks alongside the templates

5. Offer next actions:
   - "Pick a template to generate a hook for your topic"
   - "Browse another category"
   - "Search instead"
   - "Get a random hook"
```

### Pattern 3: Search Mode -- Keyword Across All Sources

**What:** User provides a keyword or topic, skill searches across all template files and proven hooks to find matches.
**When to use:** Search mode (option b).
**Confidence:** HIGH -- Grep is the established search tool in the codebase. Template files and proven hook files are all plain text, fully Grep-searchable.

**Flow:**
```
1. Ask for the search keyword/topic (or extract from user's initial message)

2. Search hook templates:
   - Grep the keyword across content/hooks/templates/*.md
   - Return matching lines with file context (which category the match is from)

3. Search proven hooks (if brand provided):
   - Grep the keyword across content/brands/{name}/proven-hooks/*.md
   - Return matching hook entries

4. Present results grouped by source:
   - Templates section: show matching templates with their category labels
   - Proven hooks section: show matching proven hooks with their framework and source

5. If no results found:
   - Suggest broadening the search term
   - Offer to browse categories instead
   - Offer to generate hooks for the topic
```

### Pattern 4: Random Mode -- Surprise Inspiration

**What:** User gets a random hook for inspiration. Can request random from templates, proven hooks, or all.
**When to use:** Random mode (option c).
**Confidence:** HIGH -- Claude can pick randomly from a loaded list. The Phase 3 research explicitly notes "Random hook selection: Claude's ability to pick randomly from a list."

**Flow:**
```
1. Determine the pool:
   a) Random from templates only (no brand needed)
   b) Random from proven hooks (brand required)
   c) Random from all (brand recommended but templates-only fallback)

2. Load the appropriate content:
   - For templates: Glob all template files, pick one file at random, pick one template from it
   - For proven hooks: Read the brand's hooks.md, pick one H2 section at random
   - For all: combine both pools, pick one at random

3. Present the random hook with context:
   - Show the hook text
   - Show the category/framework it belongs to
   - If it's a template, show it with placeholders and offer to fill them in for a topic
   - If it's a proven hook, show the source and annotation

4. Offer:
   - "Another random hook?"
   - "Browse the {category} category"
   - "Generate hooks for a topic based on this template"
```

### Pattern 5: Generate Mode -- Template-Scaffolded Hook Creation

**What:** User provides a topic, skill generates 3-5 new hooks using template library as structural scaffolding and brand voice for tone.
**When to use:** Generate mode (option d).
**Confidence:** HIGH -- this is the most valuable capability of the skill. The template files provide the structural patterns; Claude fills them in with the user's topic while matching brand voice.

**Flow:**
```
1. Get the topic from the user (or extract from initial message)

2. Get the brand context:
   - If brand provided: Read profile.md for voice, golden sentences
   - If no brand: generate hooks in neutral professional tone, suggest
     re-running with a brand for voice-customized output

3. Select templates for scaffolding:
   - Option A: Use ALL categories (pick 1-2 templates from each, generate 5-8 hooks)
   - Option B: Ask which categories feel right for this topic
   - Option C: Auto-select 2-3 categories based on topic nature
   Recommendation: Option C with override -- Claude picks the best-fit categories
   but the user can request specific categories

4. Generate hooks:
   - For each selected template: fill in placeholders with the user's topic
   - Apply brand voice from golden sentences and tone descriptors
   - Produce 3-5 hooks, each labeled with its framework category
   - Vary the structures (don't generate 5 contrarian hooks)

5. Present the generated hooks:
   - Numbered list with framework labels
   - Each hook on its own line for easy copy-paste

6. Offer:
   - "Generate more hooks?"
   - "Generate more in a specific category?"
   - "Save a hook you like: /draft:add-proven-hook {brand}"
   - "Start writing with one of these: /draft:write {brand}"
```

### Pattern 6: Brand Context Loading -- Optional but Enhancing

**What:** The brand argument is optional. When provided, it enriches the experience with proven hooks and voice-customized generation. When absent, the skill still works for template-only browsing, searching, and random selection.
**When to use:** Step 1 of the skill, before mode selection.
**Confidence:** HIGH -- follows the established brand resolution pattern from other skills, but with the twist that brand is optional here.

**Flow:**
```
1. If $ARGUMENTS[0] is provided:
   - Verify brand exists: Glob content/brands/{name}/profile.md
   - If not found: warn user, suggest /draft:new-brand, but continue (templates still work)
   - Read profile.md for voice context (used in generate mode)
   - Check Glob content/brands/{name}/proven-hooks/*.md for proven hook availability
   - Note proven hook availability for later modes

2. If no argument:
   - Proceed with templates only
   - When a mode needs proven hooks or voice context, prompt: "Which brand? (or skip for generic)"
   - Use Glob content/brands/*/profile.md to show available brands if needed
```

### Anti-Patterns to Avoid

- **Loading all 8 template files upfront.** Categories should be listed with summary descriptions first (read first ~10 lines). Full files are loaded only when the user selects a category or when generating hooks. Loading all 8 files (~240 lines of templates plus intros) wastes context.

- **Requiring a brand argument for all operations.** Templates are generic. Browsing and searching templates does not need brand context. Only proven hooks and voice-customized generation benefit from brand context. Making brand mandatory would add unnecessary friction for simple template browsing.

- **Duplicating add-proven-hook functionality.** If the user loves a generated hook, suggest `/draft:add-proven-hook {brand}` to save it. Do NOT add "save this hook" logic to the hook skill -- that is the add-proven-hook skill's responsibility. Single responsibility.

- **Generating hooks without template scaffolding.** The success criteria say "generate new hooks for a given topic USING THE TEMPLATE LIBRARY as structural scaffolding." The templates are not optional -- they provide the structural patterns. Claude should not just free-form generate hooks; it should visibly use the template formulas as its starting point.

- **Conflating the hook skill with the write skill's inline hook selection.** Phase 4's write skill has its own inline hook selection optimized for "pick a hook quickly and start writing." Phase 6's hook skill is a standalone exploration tool. They may share some patterns but serve different purposes. The hook skill should NOT include "now write a post with this hook" -- it should suggest `/draft:write {brand}` instead.

- **Hardcoding the 8 category names.** Categories are discovered dynamically via Glob. This is an explicit prior decision: "Framework categories discovered dynamically via Glob (not hardcoded) -- new template files auto-appear." If someone adds a 9th template file, the hook skill should find it automatically.

## Don't Hand-Roll

Problems that look simple but have existing solutions:

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Category listing | Category registry, config file, or hardcoded list | Glob `content/hooks/templates/*.md` + read first 10 lines | Filenames ARE the categories. Dynamic discovery means new template files auto-appear. Prior decision [03-02]. |
| Hook keyword search | Search index, inverted index, or regex engine | Grep tool across template and proven hook directories | Grep is purpose-built for this. Search templates with `Grep pattern content/hooks/templates/`. Search proven hooks with `Grep pattern content/brands/{name}/proven-hooks/`. |
| Random hook selection | Random number generation, shuffle algorithm | Claude picks randomly from loaded content | Claude can natively select a random item from a list. Phase 3 research confirmed this approach. |
| Template placeholder filling | Template engine, string interpolation library | Claude's natural language generation with template as structural guide | Claude reads the template formula, replaces `{placeholders}` with contextually appropriate words for the given topic. This is native LLM capability. |
| Proven hook filtering by framework | Query language, structured data filtering | Grep for `**Framework:** {category}` in proven hook files | The proven hook format has a `**Framework:** category` line per hook. Grep this to filter by framework. |
| Hook deduplication in search results | Hash-based dedup, set operations | Claude recognizes and consolidates duplicate results | If the same hook text appears in both a template and a proven hook, Claude can note this rather than showing it twice. |

**Key insight:** Phase 6 is an INTERFACE skill, not a DATA skill. The data (templates and proven hooks) already exists from Phase 3. Phase 6 builds the interaction layer on top of it using Claude's native tools (Glob, Read, Grep) as the query engine.

## Common Pitfalls

### Pitfall 1: SKILL.md Becomes a Monolith

**What goes wrong:** The four modes (browse, search, random, generate) plus brand handling and error cases push the SKILL.md past 400 lines. Claude starts ignoring later instructions as the file competes with conversation context.
**Why it happens:** Each mode has its own multi-step flow. The temptation is to document every edge case and interaction path.
**How to avoid:** Keep each mode description focused. Use bullet lists, not prose paragraphs. Target 200-300 lines total. The modes share common patterns (brand resolution, result presentation, next-action suggestions) -- describe these once and reference them. Do not repeat the Glob/Read/Grep patterns in every mode.
**Warning signs:** SKILL.md exceeds 350 lines. The generate mode section alone is over 100 lines. Same instructions repeated across modes.

### Pitfall 2: Mode Selection Adds Friction

**What goes wrong:** Every invocation starts with a 4-option menu. Users who already know what they want ("random hook") are forced through a selection step.
**Why it happens:** Strict mode routing without natural language intent detection.
**How to avoid:** The skill should parse the user's initial message for intent signals. "/draft:hook agency" with no further message = show menu. "/draft:hook agency -- show me contrarian hooks" = go directly to browse mode with contrarian selected. "/draft:hook agency -- random" = go directly to random mode. The mode menu is a fallback for ambiguous intent, not a mandatory step.
**Warning signs:** User types "random hook" and gets a mode selection menu first. User has to select mode AND THEN re-state what they want.

### Pitfall 3: Search Returns Too Much or Too Little

**What goes wrong:** Keyword search with Grep returns either 50+ matching lines (overwhelming) or 0 results (unhelpful). Single-word searches ("leadership") match too broadly. Multi-word searches ("leadership hiring mistakes") match nothing.
**Why it happens:** Grep is literal pattern matching. Hook templates have curly-brace placeholders, not real topic words. Proven hooks have real words but are sparse (brands may have 0-5 proven hooks).
**How to avoid:** For templates, search for conceptual matches rather than literal keywords. Strategy: first Grep for the literal keyword; if few results, read category intros and suggest relevant categories based on the TOPIC rather than exact keyword match. For example, a search for "hiring" might not match any template literally, but Claude can recognize that pain-point and social-proof categories are relevant to hiring content.
**Warning signs:** Search mode consistently returns 0 results. Users give up and switch to browse mode. Templates with placeholder text never match topic-specific searches.

### Pitfall 4: Generate Mode Ignores Brand Voice

**What goes wrong:** Generated hooks sound generic even when a brand is specified. The templates are filled in with bland, professional language that could belong to any brand.
**Why it happens:** Claude fills in placeholders without referencing the brand's golden sentences, tone, or vocabulary. The template is the structural scaffolding, but the words need to come from the brand's voice.
**How to avoid:** The generate mode instructions must explicitly require: (1) read the brand's golden sentences, (2) match vocabulary level and sentence rhythm, (3) use the brand's tone descriptors when choosing words for placeholders. Example: If the agency brand's golden sentences use short, punchy sentences, generated hooks should be short and punchy. If the personal brand uses first-person narrative, generated hooks should use "I."
**Warning signs:** Generated hooks for agency brand and personal brand sound interchangeable. Golden sentences are loaded but not reflected in output.

### Pitfall 5: Random Mode Always Returns Templates

**What goes wrong:** Random mode disproportionately returns template hooks because there are 55+ templates but maybe 0-5 proven hooks per brand. Proven hooks almost never appear.
**Why it happens:** Uniform random selection from a combined pool heavily favors the larger set.
**How to avoid:** Implement two-stage random: first randomly decide the SOURCE (template vs. proven hook -- 50/50 if proven hooks exist), then randomly select from that source. If the brand has no proven hooks, fall back to templates only. This gives proven hooks equal representation when they exist.
**Warning signs:** User uses random mode 10 times and never sees their own proven hooks. Proven hooks feel invisible.

### Pitfall 6: Generate Mode Produces Repetitive Structures

**What goes wrong:** All 3-5 generated hooks use similar sentence structures because Claude gravitates toward its comfortable patterns, or all generated hooks come from the same template category.
**Why it happens:** Without explicit variety constraints, Claude may fill in 3-5 variations of the same template rather than selecting diverse templates across categories.
**How to avoid:** The generate instructions must specify: "Select templates from at LEAST 3 different categories. Do not generate more than 2 hooks from the same category. Vary sentence length and structure across the generated set."
**Warning signs:** All generated hooks start with "I..." or all follow the question format. The framework labels are all the same category.

## Code Examples

### SKILL.md Frontmatter

```yaml
---
name: hook
description: "Browse, search, or generate hooks from the hook database. Use when the user wants hook inspiration, wants to find a specific hook type, or needs to generate new hooks."
argument-hint: "[brand]"
allowed-tools: [Read, Glob, Grep]
---
```

Rationale for tool selection:
- **Read:** Load brand profile (for voice context in generate mode), load template files, load proven hook files
- **Glob:** Discover template categories dynamically, check for proven hook files, discover brands
- **Grep:** Search hooks by keyword across templates and proven hooks, filter proven hooks by framework category
- **No Write or Edit:** This is a read-only browsing skill. Saving hooks is done via `/draft:add-proven-hook`.

### Browse Mode: Category Discovery

```
1. Glob content/hooks/templates/*.md → returns 8 filenames
2. For each file: Read first 10 lines → extract H1 title + intro paragraph
3. Present numbered list with category name and one-line description
4. User selects category → Read full file → display templates under ## Templates
```

### Search Mode: Cross-Source Keyword Search

```
1. User provides keyword (e.g., "productivity")
2. Grep "productivity" in content/hooks/templates/ → find matching template lines
3. Grep "productivity" in content/brands/{name}/proven-hooks/ → find matching proven hooks
4. Group results: "Template matches" section + "Your proven hooks" section
5. If 0 literal matches: suggest relevant categories based on topic analysis
```

### Random Mode: Two-Stage Selection

```
1. Determine source availability:
   - Templates: always available (8 files, 55+ templates)
   - Proven hooks: Glob content/brands/{name}/proven-hooks/*.md
2. Stage 1: Pick source (50/50 if proven hooks exist, else templates-only)
3. Stage 2: Pick a random item from the chosen source
4. Present with context (category, framework, source info)
5. Offer "Another?" and mode-switching options
```

### Generate Mode: Template-Scaffolded Creation

```
1. Get topic from user
2. Load brand voice context (profile.md -- golden sentences, tone)
3. Select 3-5 templates from 3+ different categories
   - Auto-select categories relevant to the topic
   - Or let user specify preferred categories
4. For each template:
   - Fill in {placeholders} with topic-relevant words
   - Apply brand voice (vocabulary, rhythm, attitude)
5. Present 3-5 generated hooks, labeled by framework category
6. Suggest: save with /draft:add-proven-hook, write with /draft:write
```

### Proven Hook Filtering by Framework

```
# To show proven hooks matching a specific framework category:
Grep "**Framework:** contrarian" in content/brands/{name}/proven-hooks/hooks.md
# Then read the surrounding H2 section to get the full hook entry
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Hook skill stub ("Full hook workflow added in Phase 6") | Fully functional 4-mode hook browsing/search/generation skill | Phase 6 (this phase) | Users can browse, search, random-select, and generate hooks standalone without entering the write flow |
| Phase 4 inline hook selection is the only way to interact with hooks | Two hook interfaces: Phase 4 inline (within write flow) + Phase 6 standalone (dedicated exploration) | Phase 6 (this phase) | Hooks become a first-class browsable resource, not just a step in the writing workflow |

**Deprecated/outdated:**
- The hook skill stub content ("Full hook workflow added in Phase 6.") must be completely replaced. No stub content should remain.

## Open Questions

1. **Should the hook skill update list-brands to show proven hook counts?**
   - What we know: list-brands currently counts samples and best-posts. The verification report for Phase 3 mentions proven-hook counts, but the list-brands skill was not updated in Phase 3 to count proven hooks.
   - What's unclear: Whether proven hook counts should be added to list-brands as part of Phase 6 or deferred.
   - Recommendation: This is a nice-to-have but out of scope for Phase 6 (SKLL-02). Phase 6's success criteria are about the hook skill's four modes, not about list-brands enhancements. If the planner wants to include it as a minor task, it would be a small Glob count addition to list-brands. But it is not required.

2. **How should the skill handle brands with no proven hooks?**
   - What we know: All three existing brands currently have no proven hooks (the add-proven-hook skill exists but no hooks have been added yet). The proven-hooks directories contain only .gitkeep files.
   - What's unclear: Whether the skill should gracefully degrade or explicitly prompt the user to add proven hooks.
   - Recommendation: Graceful degradation. In browse mode, note "No proven hooks for {brand} yet -- showing templates only. Add your own with `/draft:add-proven-hook {brand}`." In search mode, search templates only and note the proven hooks are empty. In random mode, use templates only. In generate mode, generate without proven hook reference but suggest adding hooks for better results. This is the pragmatic approach for a new tool where the proven hook library starts empty.

3. **Should generated hooks be presented with or without the template scaffolding?**
   - What we know: The success criteria say "generate new hooks for a given topic using the template library as structural scaffolding."
   - What's unclear: Should the user see which template each generated hook came from?
   - Recommendation: Show the framework category label (e.g., "Contrarian" or "Curiosity Gap") with each generated hook so the user understands the structural approach. Do NOT show the raw template with placeholders alongside the filled-in hook -- that adds noise. If the user wants to see the template, they can browse the category.

4. **What happens if Phase 4 has not been executed when Phase 6 runs?**
   - What we know: Phase 6 depends on Phase 3 (complete), not Phase 4. But Phase 4's write skill references the hook skill. If Phase 4 has not shipped, the write skill is still a stub.
   - What's unclear: Whether Phase 6 should consider Phase 4's inline hook selection at all.
   - Recommendation: Phase 6 should be designed independently of Phase 4. The hook skill is standalone. It should suggest `/draft:write {brand}` as a next step, but it should NOT depend on the write skill being functional. If the write skill is still a stub, that is Phase 4's concern, not Phase 6's.

5. **Should Grep search proven hook text in blockquotes or the full file?**
   - What we know: Proven hook text is stored in blockquote format (> hook text). Grep searching the full file will also match H2 headings, Source lines, Framework lines, and annotations.
   - What's unclear: Whether overly broad matches are a problem for search quality.
   - Recommendation: Search the full file (not just blockquotes). The H2 headings, annotations, and source context all contain useful searchable text. A user searching for "LinkedIn" might want to find hooks that performed well on LinkedIn (Source field), not just hooks containing the word "LinkedIn" in their text. The Grep results will provide enough context for Claude to present relevant matches clearly.

## Sources

### Primary (HIGH confidence)

- **Existing hook template files** (8 files at `content/hooks/templates/`) -- Direct filesystem inspection 2026-02-26. All 8 files verified: contrarian (7 templates, 28 lines), curiosity-gap (8 templates, 30 lines), story (7 templates, 29 lines), pain-point (7 templates, 29 lines), social-proof (6 templates, 27 lines), value-promise (7 templates, 29 lines), question (6 templates, 27 lines), stat-surprise (6 templates, 27 lines). Total: 54 templates across 8 categories. Each file has H1, intro paragraph, "When to use," "Platform notes," and `## Templates` section.
- **Hook skill stub** (`skills/hook/SKILL.md`) -- Direct read 2026-02-26. Confirmed: 18-line stub with frontmatter (name: hook, description with trigger words, argument-hint: [brand], allowed-tools: [Read, Write, Grep, Glob]) and 4-step stub workflow.
- **Phase 3 research** (`.planning/phases/03-hook-database/03-RESEARCH.md`) -- Comprehensive research on hook taxonomy, template file structure, proven hook format, and template-consumption patterns. Directly informs Phase 6 design.
- **Phase 3 verification** (`.planning/phases/03-hook-database/03-VERIFICATION.md`) -- Confirms 13/13 truths verified for hook database: 8 template files, add-proven-hook skill, CLAUDE.md row, and hook library supporting browse/search/random.
- **Phase 4 research** (`.planning/phases/04-core-writing-skill/04-RESEARCH.md`) -- Documents the boundary between Phase 4 inline hook selection and Phase 6 standalone hook skill. Phase 4 explicitly chose NOT to update the hook skill stub, leaving it for Phase 6.
- **Manifest schema** (`content/manifest.md`) -- Hook Template Schema and Proven Hook Schema. Confirms file paths, format, and frontmatter requirements.
- **CLAUDE.md** -- 64 lines. Skill table includes `/draft:hook | [brand] | Browse, search, or generate hooks`. File structure table confirms hook paths.
- **Established skill patterns** (add-proven-hook, list-brands, new-brand, edit-brand, add-sample SKILL.md files) -- Confirmed frontmatter conventions, step-by-step structure, brand resolution pattern, Glob-based discovery, and next-step suggestion pattern.
- **Add-proven-hook SKILL.md** -- 137-line completed skill showing the proven hook collection file format, framework auto-detection pattern via Glob + Read template intros, and Edit-based append pattern. This is the skill Phase 6 should suggest for saving hooks.
- **Phase 3 plan 03-02-PLAN.md** -- Detailed plan for the add-proven-hook skill showing the plan file structure convention (frontmatter with must_haves, objectives, tasks, verification).

### Secondary (MEDIUM confidence)

- **Phase 4 research recommendation on Phase 6 scope** -- Phase 4 research explicitly states: "Phase 6 adds dedicated browsing, keyword search, random hook surfacing, and framework-aware generation." This aligns with the success criteria in the roadmap. Provides confidence that the four-mode design is the expected approach.

### Tertiary (LOW confidence)

None. All findings are based on direct codebase inspection and prior phase research/plans.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- Identical technology to all prior phases (SKILL.md files, Read/Glob/Grep tools, markdown content). No new technology introduced.
- Architecture: HIGH -- The four modes map directly to the four success criteria. The data structures (template files, proven hook files) are verified and their format is well-documented. All file paths confirmed via Glob.
- Pitfalls: HIGH -- Identified from analyzing the specific interaction patterns (mode friction, search quality, random bias, voice application in generation, SKILL.md size management) and from lessons learned in Phase 3 and Phase 4 research.

**Research date:** 2026-02-26
**Valid until:** 2026-03-26 (30 days -- plugin skill patterns are stable; hook database format is locked by Phase 3)
